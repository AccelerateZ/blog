---
title: Linux 进程：创建、退出、回收与守护化
description: 从 task_struct、fork/exec、进程状态和 wait 讲起，讨论孤儿进程、僵尸进程、守护进程、进程组、会话、PID 命名空间以及容器中的 PID 1。
publishDate: 2026-12-08
tags: ['linux', 'process', 'kernel', 'c']
language: 'Simplified Chinese'
---

进程是 Linux 中资源管理和程序执行的基本对象。内核调度的基本单位是任务（task），而在 Linux 中进程和线程都由 `task_struct` 表示，这一点在后面的 PID 与 TGID 中会展开。许多系统问题最终都可以归结为进程的创建、状态迁移或回收：服务脚本为什么留下了一个后台进程，容器为什么在退出时等待十秒，机器负载很高但 CPU 空闲，`ps` 中为什么出现状态为 `Z` 的条目，等等。

本文按进程的生命周期展开。第一节说明内核如何描述一个进程；第二节到第五节讨论 `fork`、`execve`、进程状态、退出和 `wait`；第六节到第八节分别讨论孤儿进程、僵尸进程和守护进程；第九节以后补充进程组、会话、PID 命名空间以及容器环境中的行为。文中的 C 程序在 Ubuntu 24.04（Linux 7.0，glibc 2.39）上编译运行，输出经过删减，只保留与结论相关的部分。内核版本不同，`task_struct` 的字段和个别实现会变化，但本文涉及的用户态语义基本稳定。

## 一、进程的描述

程序是磁盘上的静态文件，进程是内核为程序建立的一次执行环境。这个环境不只包含代码段和数据段，还包括页表、打开的文件、当前工作目录、信号处理方式、用户身份、命名空间和 cgroup 归属等。内核调度器并不直接运行“程序”，它运行的是这些执行环境对应的任务。

### 1.1 task_struct 与 PID

内核用 `struct task_struct` 描述一个任务。该结构位于 `include/linux/sched.h`，是内核中最大的结构体之一，字段会随编译配置变化。下面只列出与本文关系较大的部分：

```c title="task_struct 节选"
struct task_struct {
    pid_t pid;
    pid_t tgid;

    struct task_struct __rcu *real_parent;
    struct task_struct __rcu *parent;
    struct list_head children;
    struct list_head sibling;

    struct mm_struct *mm;
    struct files_struct *files;
    struct fs_struct *fs;
    struct signal_struct *signal;
    struct sighand_struct *sighand;
    struct nsproxy *nsproxy;

    unsigned int __state;   /* 旧版本为 volatile long state */
    int exit_state;
    int exit_code;
    int exit_signal;
    /* ... */
};
```

其中最容易混淆的是 `pid` 和 `tgid`。在 Linux 内核中，线程和进程使用同一种数据结构描述，每个线程都有自己的 `task_struct`，也都有自己的 `pid`。`tgid` 是线程组 ID，也就是用户态通常所说的进程 ID。主线程的 `pid` 与 `tgid` 相等；由 `pthread_create` 或 `clone(CLONE_THREAD)` 创建出来的线程拥有不同的 `pid`，但共享同一个 `tgid`。

因此，`getpid()` 返回的是 `tgid`，而 `gettid()` 返回的是内核视角的 `pid`。`ps -eLf` 的输出中，`PID` 列是 `tgid`，`LWP` 列是 `pid`；`/proc/PID/task/` 目录下的每个子目录则对应一个线程。下面的程序可以直接验证这一点：

```c title="threads.c"
#define _GNU_SOURCE
#include <pthread.h>
#include <stdio.h>
#include <sys/syscall.h>
#include <unistd.h>

static void *worker(void *arg) {
    (void)arg;
    printf("worker: getpid=%d gettid=%ld\n", getpid(), syscall(SYS_gettid));
    return NULL;
}

int main(void) {
    printf("main:   getpid=%d gettid=%ld\n", getpid(), syscall(SYS_gettid));

    pthread_t t;
    if (pthread_create(&t, NULL, worker, NULL) != 0) {
        perror("pthread_create");
        return 1;
    }
    pthread_join(t, NULL);
    return 0;
}
```

编译并运行：

```text
$ gcc -O2 -Wall -pthread -o threads threads.c
$ ./threads
main:   getpid=811348 gettid=811348
worker: getpid=811348 gettid=811349
```

主线程和 worker 线程的 `getpid()` 相同，`gettid()` 不同。这也解释了为什么在 Linux 上“进程”和“线程”的边界并不像教科书里那样绝对：它们都是 `task_struct`，区别主要在于创建时 `clone` 的共享标志。

`real_parent` 和 `parent` 也值得说明。`real_parent` 是真正的父进程，`getppid()` 读取的就是它；`parent` 是当前对任务进行 `ptrace` 的调试器，如果没有调试器，它等于 `real_parent`。当 `gdb` 附加到一个进程时，`/proc/PID/status` 中的 `TracerPid` 会变成调试器的 PID，而进程的 `getppid()` 仍然返回原来的父进程。这一点在分析“为什么 PPID 看起来不对”时很有用。

`mm`、`files`、`fs`、`signal`、`sighand` 和 `nsproxy` 分别指向地址空间、文件描述符表、文件系统信息、信号状态、信号处理函数和命名空间。`fork` 会复制这些结构，或者增加引用计数；`clone` 则可以通过标志选择共享哪些部分。所谓“线程共享地址空间”，在实现上就是多个 `task_struct` 的 `mm` 指向同一个 `mm_struct`。

内核线程同样使用 `task_struct`，但它们的 `mm` 为 `NULL`，没有用户态地址空间，也不处理用户信号。`ps` 习惯把内核线程的名字放在方括号里，例如 `[kthreadd]`、`[kworker/0:0]`。PID 2 是 `kthreadd`，它是大多数内核线程的父进程；PID 1 则是用户空间的 init，在主流发行版上通常是 `systemd`。

### 1.2 /proc 中的进程视图

`/proc/PID` 是内核暴露进程信息的主要接口。以一个正在睡眠的进程为例：

```text
$ sleep 60 &
[1] 812122
$ grep -E '^(Name|State|Tgid|Pid|PPid|Threads|SigQ|SigPnd|SigBlk|SigIgn|SigCgt):' /proc/812122/status
Name:	sleep
State:	S (sleeping)
Tgid:	812122
Pid:	812122
PPid:	812121
Threads:	1
SigQ:	0/1003
SigPnd:	0000000000000000
SigBlk:	0000000000000000
SigIgn:	0000000000000006
SigCgt:	0000000000000000
```

`State` 是进程状态，`Tgid` 和 `Pid` 在单线程进程中相同，`PPid` 是父进程 ID，`Threads` 是线程数。`SigPnd`、`SigBlk`、`SigIgn` 和 `SigCgt` 分别是未决信号、阻塞信号、忽略信号和捕获信号的位图。示例中的 `SigIgn` 为 `0x6`，对应 SIGINT 和 SIGQUIT；非交互 shell 启动后台作业时通常会忽略这两个信号，子进程继承了这个设置。

`/proc/PID/stat` 的内容更紧凑，但解析时要小心：

```text
$ cat /proc/812122/stat
812122 (sleep) S 812121 812120 812120 0 -1 4194304 ...
```

字段依次是 PID、comm、状态、PPID、进程组 ID、会话 ID、控制终端号、前台进程组 ID 等。`comm` 允许包含空格和括号，因此不能简单地按空格切分。稳妥的做法是先找到最后一个 `)`，再从它后面开始解析。这个问题在监控脚本里很常见，尤其是进程名来自用户输入时。

`/proc/PID/wchan` 给出进程当前阻塞在内核的哪个函数，`/proc/PID/stack` 则给出内核栈（通常需要 root 权限，并且依赖内核配置）。后面讨论不可中断睡眠时，这两个文件会派上用场。

## 二、进程的创建：fork

### 2.1 fork 的返回值

`fork` 的原型是：

```c
#include <sys/types.h>
#include <unistd.h>

pid_t fork(void);
```

调用成功后，父进程得到子进程的 PID，子进程得到 0；调用失败返回 -1 并设置 `errno`。由于父进程中 `fork` 的返回值不可能是 0，子进程中也不可能是自己的 PID，程序可以用返回值区分两个执行流。

```c title="fork_basic.c"
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>

int main(void) {
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {
        printf("child:  pid=%d ppid=%d\n", getpid(), getppid());
    } else {
        printf("parent: pid=%d child=%d\n", getpid(), pid);
    }
    return 0;
}
```

运行结果：

```text
$ gcc -O2 -Wall -o fork_basic fork_basic.c
$ ./fork_basic
parent: pid=811319 child=811320
child:  pid=811320 ppid=811319
```

父子进程的输出顺序并不是固定的。`fork` 返回后，两个任务都处于可运行状态，谁先被调度取决于调度器和系统负载。示例中父进程先打印，只是这一次运行的结果；不能据此假设父进程一定先执行。

### 2.2 写时复制

`fork` 并不立即复制父进程的整个地址空间。内核在 `copy_mm` 中复制页表，把父子进程的页表项都标记为只读，然后让两者共享物理页面。任何一方写入某个页面时，会触发缺页异常，内核再为写入方复制该页面。这就是写时复制（copy-on-write，COW）。

COW 避免了大量无用的内存复制，但 `fork` 仍然不是免费的。页表本身需要复制，进程的虚拟内存越大，页表复制和后续缺页的开销越高。一个占用几十 GB 虚拟内存的进程执行 `fork`，即使几乎不写内存，也可能出现明显的延迟。`fork` 之后紧接着 `execve` 的场景尤其浪费：地址空间刚被复制，马上又被整个替换。这也是 `posix_spawn` 和 `vfork` 存在的现实原因。

### 2.3 子进程继承了什么

`fork` 之后，子进程获得父进程地址空间的一个副本、文件描述符表的一个副本、相同的当前工作目录和根目录、相同的 `umask`、资源限制、`nice` 值、进程组和会话 ID。信号处理函数也会被继承，但未决信号会被清除；定时器和文件锁不会被继承；内存锁（`mlock`）也不会被子进程继承。

文件描述符的处理有一个容易忽略的细节：`fork` 复制的是文件描述符表，不是 `struct file`。父子进程的同一个 fd 指向同一个打开文件描述（open file description），因此文件偏移量和文件状态标志是共享的。下面的程序可以验证这一点：

```c title="fork_offset.c"
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    const char *path = "/tmp/proctest_offset.txt";
    int fd = open(path, O_CREAT | O_TRUNC | O_WRONLY, 0644);
    if (fd < 0) {
        perror("open");
        return 1;
    }
    if (write(fd, "0123456789", 10) != 10) {
        perror("write");
        return 1;
    }

    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return 1;
    }
    if (pid == 0) {
        if (write(fd, "CHILD", 5) != 5)
            perror("write");
        _exit(0);
    }

    waitpid(pid, NULL, 0);
    if (write(fd, "PARENT", 6) != 6)
        perror("write");
    close(fd);

    fd = open(path, O_RDONLY);
    char buf[64];
    ssize_t n = read(fd, buf, sizeof buf - 1);
    if (n < 0)
        n = 0;
    buf[n] = 0;
    printf("%s\n", buf);
    close(fd);
    return 0;
}
```

运行结果：

```text
$ ./fork_offset
0123456789CHILDPARENT
```

子进程先写入 `CHILD`，文件偏移从 10 变成 15；父进程随后写入 `PARENT`，从 15 继续。如果父子进程各自拥有独立的偏移量，父进程会从 10 开始写，覆盖子进程的内容。共享偏移量在多进程写同一个日志文件时可能造成交错，必要时应当使用 `O_APPEND`，或者让每个进程独立 `open` 文件。

### 2.4 stdio 缓冲区与 fork

`fork` 复制地址空间时，C 库的 stdio 缓冲区也会被复制。如果在 `fork` 之前有未刷新的缓冲数据，父子进程各有一份副本，退出时可能各刷新一次。下面的程序在管道或文件中运行时，会输出两遍 `hello`：

```c title="fork_stdio.c"
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("hello");   /* 没有换行，也没有 fflush */
    fork();
    return 0;
}
```

```text
$ ./fork_stdio | cat
hellohello
```

原因不是 `fork` 复制了输出，而是 `printf` 的数据还留在 stdio 缓冲区中，`fork` 把缓冲区一起复制了。两个进程退出时都调用 `exit`，各自刷新缓冲区，于是下游收到两份。若在 `fork` 前调用 `fflush(NULL)`，或者子进程使用 `_exit` 而不是 `exit`，就不会出现重复输出。

缓冲行为还与输出目标有关。stdout 连接终端时通常是行缓冲，遇到换行就刷新；连接管道或文件时通常是块缓冲。把上面的 `printf("hello")` 改成 `printf("hello\n")`，在终端上只会输出一次，因为换行已经触发了刷新；但重定向到文件时，仍然可能输出两次。这一点在写日志和调试输出时经常造成误判。

### 2.5 fork 失败、vfork 与 posix_spawn

`fork` 失败时通常返回 `EAGAIN` 或 `ENOMEM`。`EAGAIN` 可能来自 `RLIMIT_NPROC` 限制、PID 耗尽，或者 cgroup 的 pids 控制器达到上限；`ENOMEM` 则表示内核无法分配新的任务结构或页表。生产环境中出现 `fork: Resource temporarily unavailable` 时，应当同时检查用户进程数限制、`/proc/sys/kernel/pid_max` 和 cgroup 的 `pids.max`。

`vfork` 是另一种创建进程的方式。它不复制地址空间，子进程直接共享父进程的内存，父进程在子进程调用 `execve` 或 `_exit` 之前保持挂起。由于共享地址空间，子进程修改任何变量都会影响父进程；如果子进程从 `vfork` 返回后再执行其他代码，行为是未定义的。在早期的 Unix 实现中，`fork` 需要真正复制地址空间，`vfork` 的设计目的就是避免这次复制；现代内核使用写时复制，`vfork` 的性能优势已经不像早期那样明显，且语义更危险，因此它已经被标记为废弃，新代码不应使用。

`posix_spawn` 在接口上把“创建进程”和“加载程序”合并成一次调用，glibc 的实现通常使用 `clone(CLONE_VM | CLONE_VFORK)`，避免了 `fork` 的页表复制。对于“启动一个外部程序并等待它结束”这种常见需求，`posix_spawn` 比 `fork` + `execve` 更合适。

多线程程序中调用 `fork` 需要特别小心。`fork` 之后，子进程只保留调用 `fork` 的那个线程，其他线程都消失了；但其他线程可能持有 `malloc`、stdio 或应用自己的锁。子进程如果调用非异步信号安全的函数，就可能永久阻塞。POSIX 允许在 `fork` 和 `execve` 之间调用的函数只有一小部分异步信号安全的接口。因此，多线程程序通常应当使用 `posix_spawn`，或者在 `fork` 之后立即 `execve`，不要在中间做复杂操作。

## 三、进程的替换：execve

### 3.1 exec 家族

`execve` 是真正的系统调用，其余 `execl`、`execv`、`execvp`、`execvpe`、`fexecve` 都是 C 库提供的封装。它们的作用相同：用一个新的程序映像替换当前进程的用户态地址空间，PID 保持不变。

```c title="exec_basic.c"
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("before exec: pid=%d\n", getpid());
    fflush(stdout);

    execl("/bin/echo", "echo", "after exec", (char *)NULL);

    perror("execl");
    return 1;
}
```

```text
$ ./exec_basic
before exec: pid=814335
after exec
```

`after exec` 是 `/bin/echo` 的输出，不是原程序继续执行。`execve` 成功后不会返回；只有失败时才会返回 -1，原程序继续运行。因此，`exec` 之后紧跟的 `perror` 实际上只会在失败时执行。

内核处理 `execve` 时，会读取可执行文件、建立新的 `mm_struct`、把 `argv` 和 `envp` 复制到新栈上、设置入口地址，然后返回用户态从新程序的入口开始执行。PID、PPID、进程组、会话、控制终端、当前工作目录、`umask`、资源限制和 `nice` 值都保持不变。已经打开的文件描述符默认也会保留，除非设置了 `FD_CLOEXEC`。

信号处理方式在 `execve` 时会被重置：被捕获的信号恢复为默认动作，被忽略的信号继续保持忽略；信号掩码保持不变；备用信号栈被禁用；POSIX 定时器不会被保留。这个差异有实际影响：如果程序先把 SIGCHLD 设为 `SIG_IGN`，然后 `execve` 一个新程序，新程序会继承“忽略 SIGCHLD”的设置，它创建的子进程可能被内核自动回收。这个问题在编写 wrapper 或 supervisor 时容易出现。

### 3.2 文件描述符与 CLOEXEC

`fork` 之后、`execve` 之前打开的文件描述符，如果没有设置 `FD_CLOEXEC`，会泄漏到新程序中。典型场景是父进程打开了一个监听 socket 或日志文件，随后启动子程序，子程序意外继承了这个 fd，导致端口无法释放，或者日志文件无法轮转。

现代代码应当在 `open` 时直接加上 `O_CLOEXEC`：

```c
int fd = open(path, O_WRONLY | O_CREAT | O_APPEND | O_CLOEXEC, 0644);
if (fd < 0) {
    perror("open");
    return 1;
}
```

不要写成 `open` 之后再 `fcntl(fd, F_SETFD, FD_CLOEXEC)`。在多线程程序中，这两步之间存在竞态：另一个线程可能在这期间 `fork` 并 `execve`，把尚未设置 `CLOEXEC` 的 fd 泄漏出去。`O_CLOEXEC` 是原子操作，能够避免这个窗口。

### 3.3 fork + exec 与 system

Unix 的经典进程创建方式是 `fork` 加 `execve`：子进程继承父进程的环境，然后加载新程序。`system` 和 `popen` 也是在这个基础上实现的，它们通常会启动 `/bin/sh -c`，因此会引入 shell 的解析、信号处理和注入风险。需要精确控制子进程参数、环境和退出状态时，应当自己 `fork`、`execve`、`waitpid`，而不是依赖 `system`。

`system` 还有一个容易忽略的问题：它在执行期间会阻塞 SIGCHLD，并忽略 SIGINT 和 SIGQUIT；调用者如果处在信号处理函数中，行为更复杂。POSIX 并不要求 `system` 是异步信号安全的，因此不应在信号处理函数里调用它。

## 四、进程的状态

### 4.1 状态码

`ps` 的 `STAT` 列和 `/proc/PID/stat` 的第三个字段使用同一套状态码。常见取值如下：

| 状态 | 含义 |
| --- | --- |
| `R` | 正在运行或处于可运行队列中 |
| `S` | 可中断睡眠，等待事件或资源 |
| `D` | 不可中断睡眠，通常等待 I/O |
| `T` | 被作业控制信号停止，或收到 SIGSTOP |
| `t` | 被调试器停止（ptrace） |
| `Z` | 僵尸状态，已退出但尚未被父进程回收 |
| `X` | 已死亡，通常只在极短的瞬间出现 |
| `I` | 空闲的内核线程 |

`ps` 还会在状态码后面附加修饰符：`<` 表示高优先级，`N` 表示低优先级，`L` 表示有内存页被锁定，`s` 表示会话首进程，`l` 表示多线程，`+` 表示位于前台进程组。下面的输出同时展示了 `s` 和 `+`：

```text
$ ps -o pid,ppid,pgid,sid,tty,tpgid,stat,comm -p $$
    PID    PPID    PGID     SID TT         TPGID STAT COMMAND
 811786  811784  811786  811786 pts/1     811786 Ss+  bash
```

`bash` 是会话首进程（`s`），也是当前前台进程组的成员（`+`）。在启用作业控制的交互式 shell 中，后台作业通常会被放入新的进程组，`PGID` 与 shell 不同，`STAT` 中也不会出现 `+`；它是否带 `+` 取决于它是否属于当前终端的前台进程组。

### 4.2 可中断睡眠与不可中断睡眠

`S` 和 `D` 都表示睡眠，区别在于是否响应信号。`S` 对应 `TASK_INTERRUPTIBLE`，进程在等待事件时可以是被信号唤醒的；`D` 对应 `TASK_UNINTERRUPTIBLE`，进程不会因为信号而离开睡眠状态，只有它等待的条件满足后才会被唤醒。

`D` 状态最常见的原因是块设备 I/O、NFS、FUSE 或某些驱动中的等待。进程进入 `D` 状态后，`SIGKILL` 也只能处于未决状态，必须等它从内核等待中返回，信号才会被处理。如果底层 I/O 永远不返回，进程就会一直停在 `D` 状态；此时 `kill -9` 会返回成功，但进程不会消失。遇到这种情况，只能修复底层存储或驱动，必要时重启系统。

内核中还有 `TASK_KILLABLE`，它是 `TASK_UNINTERRUPTIBLE` 与 `TASK_WAKEKILL` 的组合，允许致命信号唤醒等待；NFS 等路径会使用它。因此，`D` 状态并非在所有情况下都绝对不可中断，具体取决于任务使用的等待状态。

`ps` 的 `WCHAN` 列和 `/proc/PID/wchan` 可以指出进程阻塞在哪个内核函数。例如一个正常睡眠的进程：

```text
$ ps -o pid,stat,wchan:24,comm -p 812122
    PID STAT WCHAN                    COMMAND
 812122 S    hrtimer_nanosleep        sleep
```

`/proc/PID/stack` 能给出更完整的内核栈，但需要 root 权限，并且内核需要启用相应的调试信息。对于持续处于 `D` 状态的进程，还可以查看 `dmesg` 中的 hung task 报告；内核的 hung task detector 会在任务阻塞超过阈值时打印调用栈。

需要强调的是，`D` 状态本身不一定是故障。磁盘 I/O 较慢时，进程短暂进入 `D` 是正常的。问题在于它停留的时间是否合理，以及底层 I/O 是否已经失去响应。Linux 的负载均值统计包含处于不可中断睡眠的任务，因此一块反应迟钝的磁盘可以让 load average 很高，而 CPU 使用率接近零。这是“负载高但 CPU 空闲”的常见原因之一。

### 4.3 停止、调试与僵尸

`T` 状态来自作业控制或 `SIGSTOP`。在终端中按下 Ctrl-Z，内核会向前台进程组发送 SIGTSTP，进程进入停止状态；shell 通过 `fg` 或 `bg` 让它继续运行。`SIGSTOP` 和 `SIGKILL` 一样不能被捕获、阻塞或忽略，因此 `kill -STOP` 总能停止目标进程。

`t` 状态表示进程被调试器通过 ptrace 停止。它与 `T` 的区别不在用户可见的“停住”这件事，而在内核记录的原因：`t` 是为了让调试器检查进程状态，`T` 是作业控制或显式停止信号。

`Z` 是僵尸状态。进程已经执行完退出流程，但父进程还没有调用 `wait` 收取退出状态。僵尸进程没有用户态地址空间，不能再执行指令，也不能被信号杀死；它保留的是任务结构和退出信息。下一节先讨论正常的退出与回收，再单独讨论僵尸。

## 五、退出与回收

### 5.1 exit 与 _exit

C 程序从 `main` 返回，或者调用 `exit`，会执行一系列清理动作：调用 `atexit` 注册的函数，刷新并关闭 stdio 流，然后进入内核的退出流程。`_exit` 则直接发起系统调用，不执行这些用户态清理。

在 `fork` 出来的子进程中，如果不需要保留父进程的 stdio 缓冲区，应当使用 `_exit`。否则子进程会刷新一份从父进程复制来的缓冲区，造成重复输出；它还会执行父进程通过 `atexit` 注册的函数，而这些函数可能并不适合在子进程中运行。

```c
pid_t pid = fork();
if (pid == 0) {
    /* 子进程只做自己的事 */
    _exit(0);
}
```

`exit` 和 `_exit` 在系统调用层面还有一层区别。glibc 的 `exit` 和 `_exit` 最终都调用 `exit_group`，终止整个线程组；Linux 还提供了原始的 `exit` 系统调用，它只终止调用它的那个线程。多线程程序中，如果某个线程直接调用 `SYS_exit`，其他线程会继续运行；调用 `exit`、`_exit` 或从 `main` 返回则会结束整个进程。`strace` 中普通程序退出时通常显示 `exit_group(0)`。

### 5.2 退出状态

`wait` 和 `waitpid` 返回的状态是一个整数，但它的编码并不是简单的退出码。正常退出时，退出码放在高 8 位；被信号终止时，低 7 位保存信号编号，第 8 位表示是否产生了 core dump。C 库提供了一组宏来解析：

- `WIFEXITED(status)`：是否正常退出；
- `WEXITSTATUS(status)`：正常退出时的退出码；
- `WIFSIGNALED(status)`：是否被信号终止；
- `WTERMSIG(status)`：导致终止的信号编号；
- `WCOREDUMP(status)`：是否产生了 core dump；
- `WIFSTOPPED(status)`、`WSTOPSIG(status)`：是否被停止以及停止信号。

下面的程序分别演示正常退出、`abort` 和空指针写入：

```c title="wait_status.c"
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

static void show(const char *tag, int status) {
    if (WIFEXITED(status))
        printf("%s: exited, code=%d\n", tag, WEXITSTATUS(status));
    else if (WIFSIGNALED(status))
        printf("%s: signaled, sig=%d, core=%s\n", tag, WTERMSIG(status),
               WCOREDUMP(status) ? "yes" : "no");
    else if (WIFSTOPPED(status))
        printf("%s: stopped, sig=%d\n", tag, WSTOPSIG(status));
}

int main(void) {
    int status;
    pid_t pid;

    pid = fork();
    if (pid == 0)
        _exit(42);
    waitpid(pid, &status, 0);
    show("exit(42)", status);

    pid = fork();
    if (pid == 0)
        abort();
    waitpid(pid, &status, 0);
    show("abort", status);

    pid = fork();
    if (pid == 0) {
        volatile int *p = NULL;
        *p = 1;
        _exit(0);
    }
    waitpid(pid, &status, 0);
    show("null write", status);

    return 0;
}
```

```text
$ ./wait_status
exit(42): exited, code=42
abort: signaled, sig=6, core=yes
null write: signaled, sig=11, core=yes
```

`core` 的值取决于系统的 core dump 配置；这里显示 `yes`，表示内核在等待状态中设置了 core dump 标志。

shell 中的 `$?` 只能容纳 8 位退出码。正常退出时，它就是 `exit` 参数的低 8 位；被信号终止时，shell 通常返回 128 加信号编号。例如 SIGKILL 是 9，所以 `$?` 为 137；SIGSEGV 是 11，所以 `$?` 为 139。容器退出码 137 通常表示进程被 SIGKILL 杀死，常见原因是 OOM killer 或 `docker stop` 超时。

`exit(256)` 的退出码是 0，因为内核只保留低 8 位。用退出码传递大于 255 的信息并不可靠；需要更丰富的结果时，应当通过文件、管道或日志传递。

### 5.3 wait 与 waitpid

`wait` 等待任意一个子进程状态变化，`waitpid` 可以指定 PID 或进程组：

```c
#include <sys/types.h>
#include <sys/wait.h>

pid_t wait(int *wstatus);
pid_t waitpid(pid_t pid, int *wstatus, int options);
```

`waitpid` 的第一个参数有四种常见取值：

- `pid > 0`：等待指定 PID；
- `pid == -1`：等待任意子进程；
- `pid == 0`：等待与调用者同一进程组的任意子进程；
- `pid < -1`：等待进程组 ID 等于 `-pid` 的任意子进程。

`options` 中的 `WNOHANG` 让调用立即返回：有子进程状态变化时返回其 PID，没有时返回 0，出错返回 -1。`WUNTRACED` 让 `waitpid` 也报告被停止的子进程，`WCONTINUED` 报告被 SIGCONT 继续的子进程。`waitid` 提供了更细的控制，其中 `WNOWAIT` 可以在不回收子进程的情况下查看状态，调试和监控工具会用到。

`waitpid` 是进程级操作，不是线程级操作。一个线程创建的子进程，可以被同一进程中的另一个线程 `wait`。如果只想等待当前线程的子进程，可以使用 `__WNOTHREAD` 标志。这个行为在多线程服务器中容易引起误解：线程 A 创建了子进程，线程 B 调用 `waitpid(-1, ...)` 也可能把它收走。

### 5.4 SIGCHLD 与回收循环

子进程退出时，或者子进程被停止/继续时（除非设置了 `SA_NOCLDSTOP`），内核向父进程发送 SIGCHLD。SIGCHLD 是标准信号，不排队：多个子进程在短时间内退出，父进程可能只收到一个 SIGCHLD。因此，信号处理函数不能只调用一次 `waitpid`，而要循环回收所有已经结束的子进程。

一个常见的错误写法是在信号处理函数中调用 `printf`。`printf` 不是异步信号安全的，可能死锁或破坏 stdio 状态。信号处理函数应当尽量只做标记，或者只调用 `waitpid`、`write`、`_exit` 等异步信号安全的函数。下面是带竞争修复的回收循环：

```c title="reap_loop.c"
#define _GNU_SOURCE
#include <errno.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/wait.h>

static volatile sig_atomic_t chld_seen;

static void on_chld(int sig) {
    (void)sig;
    chld_seen = 1;
}

int main(void) {
    struct sigaction sa;
    memset(&sa, 0, sizeof sa);
    sa.sa_handler = on_chld;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_RESTART | SA_NOCLDSTOP;
    if (sigaction(SIGCHLD, &sa, NULL) < 0) {
        perror("sigaction");
        return 1;
    }

    sigset_t chld, oldmask;
    sigemptyset(&chld);
    sigaddset(&chld, SIGCHLD);
    if (sigprocmask(SIG_BLOCK, &chld, &oldmask) < 0) {
        perror("sigprocmask");
        return 1;
    }

    int left = 5;
    for (int i = 0; i < left; i++) {
        pid_t pid = fork();
        if (pid < 0) {
            perror("fork");
            return 1;
        }
        if (pid == 0) {
            usleep(100000 * (i + 1));
            _exit(i);
        }
    }

    while (left > 0) {
        pid_t pid;
        int status;
        while ((pid = waitpid(-1, &status, WNOHANG)) > 0) {
            left--;
            if (WIFEXITED(status))
                printf("child %d exit %d\n", pid, WEXITSTATUS(status));
        }
        if (left > 0) {
            while (!chld_seen)
                sigsuspend(&oldmask);
            chld_seen = 0;
        }
    }

    sigprocmask(SIG_SETMASK, &oldmask, NULL);
    return 0;
}
```

这段代码的关键是 `sigsuspend`：它在等待信号的同时原子地解除 SIGCHLD 的阻塞。信号处理函数只设置 `chld_seen`，主循环先 `waitpid` 清空已经退出的子进程，再在标志为 0 时调用 `sigsuspend`。如果先检查标志再调用 `pause`，子进程可能在两步之间退出，SIGCHLD 已经处理完，`pause` 就会永久睡眠。把 SIGCHLD 阻塞、在循环中先 `waitpid`、再 `sigsuspend`，可以避免这个丢失唤醒的问题。

### 5.5 自动回收

如果父进程对子进程的退出状态不感兴趣，可以把 SIGCHLD 的处置设置为 `SIG_IGN`，或者安装带 `SA_NOCLDWAIT` 标志的处理函数：

```c
struct sigaction sa = {0};
sa.sa_handler = SIG_IGN;
sa.sa_flags = SA_NOCLDWAIT;
sigemptyset(&sa.sa_mask);
sigaction(SIGCHLD, &sa, NULL);
```

在 Linux 上，显式把 SIGCHLD 设为 `SIG_IGN` 会让内核在子进程退出时直接回收，不产生僵尸。此时再调用 `waitpid` 会返回 -1，`errno` 为 `ECHILD`：

```text
$ ./sigchld_ignore
waitpid: No child processes
child pid=811347
```

需要注意“默认忽略”和“显式忽略”的区别。SIGCHLD 的默认处置是 `SIG_DFL`，其效果也是忽略，但内核不会因此自动回收子进程；只有显式设置 `SIG_IGN` 或 `SA_NOCLDWAIT` 才会。POSIX 对这个行为的规定比较宽松，Linux 的实现是自动回收。另一个细节是，被忽略的信号处置会跨 `execve` 保留；如果 wrapper 程序把 SIGCHLD 设为 `SIG_IGN` 后启动新程序，新程序可能继承自动回收行为。

## 六、孤儿进程

普通进程的退出与回收路径在第五节已经说明。当父进程先退出，或者父进程没有执行回收时，这条路径会出现两个特殊状态：孤儿进程和僵尸进程。

### 6.1 父进程先退出

孤儿进程指父进程已经终止，而子进程仍在运行的进程。父进程退出时，内核不能让它留下的子进程继续指向一个已经不存在的父进程，因此会在 `exit_notify` 中为这些子进程寻找新的父进程。默认情况下，新的父进程是当前 PID 命名空间的 init，也就是 PID 1；如果存在 subreaper，则选择最近的、仍然存活的祖先 subreaper。

```c title="orphan.c"
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main(void) {
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {
        printf("child: pid=%d ppid=%d\n", getpid(), getppid());
        fflush(stdout);
        sleep(2);
        printf("child: pid=%d ppid=%d (after parent exit)\n",
               getpid(), getppid());
        fflush(stdout);
        _exit(0);
    }

    printf("parent: pid=%d child=%d, exiting\n", getpid(), pid);
    fflush(stdout);
    _exit(0);
}
```

```text
$ ./orphan
parent: pid=811325 child=811326, exiting
child: pid=811326 ppid=811325
child: pid=811326 ppid=1 (after parent exit)
```

子进程最初看到的 PPID 是父进程，父进程退出后变成 1。这个变化不是子进程主动做了什么，而是内核在父进程退出时重新挂接的结果。

“孤儿进程会被 init 收养”是一个常用的简化说法，但在现代系统上并不总是准确。启用了用户级 systemd 的桌面环境中，`systemd --user` 可能作为 subreaper 存在，孤儿进程会被挂到它下面，PPID 不是 1。在容器中，PID 1 是容器命名空间的 init，孤儿进程会挂到容器内的 PID 1，而不是宿主机的 PID 1。因此，看到 PPID 不为 1 时，不一定是程序有问题，先确认它所在的 PID 命名空间和 subreaper 关系。

孤儿进程本身不是错误状态。父进程先退出是正常的并发结果，init 或 subreaper 会负责后续回收。真正需要担心的是：孤儿进程被一个不回收子进程的进程收养，或者收养者本身也很快退出，导致僵尸堆积。这些问题会在下一节展开。

### 6.2 subreaper

Linux 3.4 引入了 `PR_SET_CHILD_SUBREAPER`。一个进程把自己设置为 subreaper 后，它的后代中失去父进程的进程会优先挂到它下面，而不是直接挂到 PID 1。systemd 的用户实例、tini、dumb-init 等都会在不同程度上利用这个机制。

```c title="subreaper.c"
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/prctl.h>
#include <sys/wait.h>

int main(void) {
    if (prctl(PR_SET_CHILD_SUBREAPER, 1) < 0) {
        perror("prctl");
        return 1;
    }
    printf("subreaper pid=%d\n", getpid());
    fflush(stdout);

    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return 1;
    }
    if (pid == 0) {
        pid_t g = fork();
        if (g < 0) {
            perror("fork");
            _exit(1);
        }
        if (g == 0) {
            printf("grandchild pid=%d ppid=%d\n", getpid(), getppid());
            fflush(stdout);
            sleep(1);
            printf("grandchild pid=%d ppid=%d after child exit\n",
                   getpid(), getppid());
            fflush(stdout);
            _exit(0);
        }
        printf("child pid=%d ppid=%d, exits now\n", getpid(), getppid());
        fflush(stdout);
        _exit(0);
    }

    waitpid(pid, NULL, 0);
    sleep(2);

    pid_t p;
    while ((p = waitpid(-1, NULL, WNOHANG)) > 0) {
        printf("subreaper reaped pid=%d\n", p);
        fflush(stdout);
    }
    return 0;
}
```

```text
$ ./subreaper
subreaper pid=811327
child pid=811328 ppid=811327, exits now
grandchild pid=811329 ppid=811328
grandchild pid=811329 ppid=811327 after child exit
subreaper reaped pid=811329
```

孙进程的父进程退出后，PPID 从 811328 变成 811327，也就是 subreaper。随后 subreaper 调用 `waitpid` 回收了它。`PR_SET_CHILD_SUBREAPER` 的设置不会被 `fork` 出来的子进程继承，每个想充当 subreaper 的进程都需要自己设置；PID 命名空间的 init 则天然承担这个角色。

### 6.3 PDEATHSIG 与竞争条件

`prctl(PR_SET_PDEATHSIG, sig)` 可以让进程在父进程终止时收到指定信号。它常被用来实现“父进程退出后子进程也跟着退出”，但使用时有几个限制。

```c title="pdeathsig.c"
#define _GNU_SOURCE
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/prctl.h>

static void handler(int sig) {
    (void)sig;
    const char msg[] = "child: got parent-death signal\n";
    ssize_t n = write(STDOUT_FILENO, msg, sizeof msg - 1);
    (void)n;
    _exit(0);
}

int main(void) {
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return 1;
    }
    if (pid == 0) {
        struct sigaction sa = {0};
        sa.sa_handler = handler;
        sigemptyset(&sa.sa_mask);
        sigaction(SIGUSR1, &sa, NULL);

        pid_t parent = getppid();
        if (prctl(PR_SET_PDEATHSIG, SIGUSR1) < 0) {
            perror("prctl");
            _exit(1);
        }
        if (getppid() != parent) {
            const char msg[] = "child: parent already gone\n";
            ssize_t n = write(STDOUT_FILENO, msg, sizeof msg - 1);
            (void)n;
            _exit(0);
        }

        printf("child: pid=%d ppid=%d, waiting\n", getpid(), parent);
        fflush(stdout);
        for (;;)
            pause();
    }

    printf("parent: pid=%d child=%d, exiting\n", getpid(), pid);
    fflush(stdout);
    _exit(0);
}
```

```text
$ ./pdeathsig
parent: pid=811330 child=811331, exiting
child: pid=811331 ppid=811330, waiting
child: got parent-death signal
```

父进程退出后，子进程收到 SIGUSR1 并退出。但这段代码里有一个必须处理的竞争窗口：子进程在 `fork` 之后、调用 `prctl` 之前，父进程可能已经退出。此时子进程已经被挂到 init 或 subreaper 下，`PR_SET_PDEATHSIG` 不会再收到原父进程的死亡信号。上面代码在设置之后重新检查 `getppid()`，如果已经变化就立即退出，从而覆盖这个窗口。

`PDEATHSIG` 还有两个容易忽略的细节。第一，“父进程”指的是创建子进程的那个线程，而不是整个父进程。如果父进程是多线程的，创建子进程的线程退出时就会触发信号，即使父进程的其他线程还在运行。第二，子进程被 subreaper 收养后，后续 subreaper 终止时也可能触发 PDEATHSIG；具体行为取决于内核版本和收养关系。因此，`PDEATHSIG` 适合做辅助保护，不能替代 cgroup、systemd 或容器运行时提供的生命周期管理。

## 七、僵尸进程

### 7.1 僵尸的成因

子进程退出时，内核会释放它的地址空间、文件表、文件系统信息、命名空间等资源，但不会立即释放 `task_struct`。内核需要保留退出状态、资源使用统计和 PID，等待父进程通过 `wait` 读取。这个阶段的任务处于 `EXIT_ZOMBIE` 状态，在 `ps` 中显示为 `Z`，命令名后面通常带 `<defunct>`。

僵尸进程不是“还在运行的进程”。它没有用户态地址空间，不能被调度，也不会执行任何指令。它保留的是内核中的记账信息。父进程调用 `wait` 或 `waitpid` 后，内核执行 `release_task`，释放 `task_struct` 并归还 PID，僵尸才真正消失。

```c title="zombie.c"
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return 1;
    }
    if (pid == 0) {
        printf("child pid=%d exits\n", getpid());
        fflush(stdout);
        _exit(0);
    }

    printf("parent pid=%d child pid=%d\n", getpid(), pid);
    fflush(stdout);
    sleep(300);
    waitpid(pid, NULL, 0);
    return 0;
}
```

启动后观察：

```text
$ ./zombie &
$ ps -o pid,ppid,pgid,sid,tty,stat,comm -p 811675 -p 811677
    PID    PPID    PGID     SID TT       STAT COMMAND
 811675  811671  811671  811671 ?        S    zombie
 811677  811675  811671  811671 ?        Z    zombie
```

子进程 811677 已经退出，状态为 `Z`；父进程 811675 仍在睡眠，没有调用 `wait`。查看 `/proc/811677/status`：

```text
Name:	zombie
State:	Z (zombie)
Tgid:	811677
Pid:	811677
PPid:	811675
Threads:	1
```

此时对僵尸进程执行 `kill -9`：

```text
$ kill -9 811677
$ ps -o pid,ppid,stat,comm -p 811677
    PID    PPID STAT COMMAND
 811677  811675 Z    zombie
```

`kill` 可能返回成功，但进程仍然是 `Z`。原因是僵尸已经退出，信号投递找不到可执行的用户态上下文；SIGKILL 只能让一个还活着的任务进入退出流程，无法让一个已经完成退出流程的任务再退出一次。

真正能让这个僵尸消失的操作是让父进程回收它。父进程可以调用 `waitpid`，也可以退出。父进程退出后，僵尸会被挂到 init 或 subreaper 下，由后者调用 `wait` 回收：

```text
$ kill 811675
$ ps -o pid,ppid,stat,comm -p 811677
    PID    PPID STAT COMMAND
```

这也是“终止僵尸需要先处理其父进程”这一说法的来源。更准确地说，关键不是终止父进程，而是让父进程执行 `wait`；如果父进程有缺陷、无法修复，终止它让 init 接管，是一种补救手段。父进程如果处于不可中断睡眠，连 `SIGKILL` 都无法让它退出，僵尸就会一直保留。

### 7.2 回收方式

父进程回收子进程有几种方式：

1. 调用 `wait` 或 `waitpid` 等待子进程结束；
2. 安装 SIGCHLD 处理函数，在函数中循环调用 `waitpid(-1, ..., WNOHANG)`；
3. 把 SIGCHLD 显式设为 `SIG_IGN`，或使用 `SA_NOCLDWAIT`，让内核自动回收；
4. 使用 `waitid` 配合 `WNOWAIT` 先查看状态，再决定何时回收。

前两种方式在第五节已经讨论过。第三种方式适合父进程完全不关心子进程退出状态的场景，但要注意它会改变 `waitpid` 的行为：子进程被自动回收后，`waitpid` 返回 -1，`errno` 为 `ECHILD`。第四种方式主要用于调试器、监控工具和需要读取退出信息但不能立即回收的场合。

如果父进程使用 SIGCHLD 处理函数，务必循环调用 `waitpid`，并且处理 `EINTR`。标准信号不排队，多个子进程同时退出时，处理函数可能只被调用一次；只调用一次 `waitpid` 会留下僵尸。循环直到 `waitpid` 返回 0（没有更多状态变化）或 -1（`errno` 为 `ECHILD`）为止。

### 7.3 僵尸的资源代价

单个僵尸占用的内存很少，主要是 `task_struct` 和相关的内核记账数据，通常远小于进程的用户态内存占用。它的危害不在于内存，而在于 PID 和任务槽位：僵尸的 PID 在 `wait` 之前不能被复用，任务结构也一直留在进程表中。大量僵尸会耗尽 PID，或者触及 cgroup 的 pids 上限，导致新的 `fork` 失败。

在 64 位系统上，`/proc/sys/kernel/pid_max` 的默认值通常是 4194304，看起来很大；但容器和 systemd 服务往往设置了更小的 `pids.max` 或 `TasksMax`。一个每秒创建子进程、从不回收的服务，可以在较短时间内把配额耗尽。此时 `fork` 返回 `EAGAIN`，日志中可能出现 `Resource temporarily unavailable` 或 cgroup 的 `fork rejected by pids controller`。

`RLIMIT_NPROC` 也会限制任务数量，并且它统计的是线程/任务，而不仅是传统意义上的进程。一个多线程程序可能在没有创建很多“进程”的情况下触及这个限制。排查时应当同时查看 `ulimit -u`、`/proc/sys/kernel/threads-max`、cgroup 的 `pids.current` 和 `pids.max`。

### 7.4 容器中的僵尸

容器中的 PID 1 是容器 PID 命名空间的 init，它承担收养孤儿和回收僵尸的职责。如果容器的主进程是一个不调用 `wait` 的应用，而它又创建了子进程，子进程退出后就可能变成僵尸。孤儿进程被挂到 PID 1 后，如果 PID 1 不回收，也会留下僵尸。

Docker 的 `--init` 会在容器中放入一个小型 init（通常是 tini），由它转发信号并回收孤儿。Kubernetes 中可以使用 `shareProcessNamespace`，但命名空间的 PID 1 是否回收子进程取决于具体实现；不能假定所有容器运行时都会替应用回收孤儿进程。

```dockerfile
FROM alpine
RUN apk add --no-cache tini
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["/usr/local/bin/myapp"]
```

如果容器主进程是一个 shell，并且 shell 没有使用 `exec` 启动应用，shell 会成为 PID 1，应用成为它的子进程。`docker stop` 默认向 PID 1 发送 SIGTERM，等待 10 秒后再发送 SIGKILL。shell 通常不会把 SIGTERM 转发给子进程，应用可能在没有任何清理机会的情况下被杀死，容器退出码为 137。使用 exec 形式启动，或者在脚本中使用 `exec`，可以避免这一层额外的 shell。

## 八、守护进程

### 8.1 定义

守护进程是在后台长期运行、通常不与控制终端交互的进程。传统的 Unix 守护进程在启动时主动脱离控制终端和会话，常以 `d` 结尾命名，例如 `sshd`、`crond`、`syslogd`。它们通常由系统启动脚本拉起，运行到关机或显式停止为止。

“后台运行”只是表面特征。一个进程即使用 `&` 放到后台，也仍然属于当前会话，拥有控制终端，终端关闭时可能收到 SIGHUP。守护进程的关键在于脱离控制终端、脱离登录会话，并且不依赖启动它的 shell。

### 8.2 传统 daemonize 步骤

传统的守护化流程包含以下几步：

1. `fork` 一次，父进程退出，子进程继续；
2. 子进程调用 `setsid`，创建新会话和新进程组，脱离控制终端；
3. 再 `fork` 一次，父进程退出，最终进程不再是会话首进程；
4. 调用 `chdir("/")`，避免持有某个挂载点，也避免相对路径带来的问题；
5. 调用 `umask(0)`，让守护进程自己决定文件权限；
6. 关闭不需要的文件描述符，把标准输入、输出和错误重定向到 `/dev/null`；
7. 写入 PID 文件，方便管理脚本停止和重启。

`setsid` 要求调用者不是进程组首进程。第一次 `fork` 出来的子进程通常满足这个条件；如果调用者的进程组关系比较特殊，`setsid` 可能返回 `EPERM`，健壮的实现会检查返回值并处理这种失败。

第二次 `fork` 的原因常被误解。`setsid` 之后，子进程成为新会话的首进程。会话首进程如果打开一个终端设备，并且没有设置 `O_NOCTTY`，就可能重新获得控制终端。再 `fork` 一次后，最终进程不再是会话首进程，因此不能通过打开终端设备获得控制终端。这个细节在终端设备、串口程序和伪终端场景中很重要。

关闭文件描述符也有实际原因。守护进程如果继承了启动者的 socket、管道或日志文件，可能导致端口无法释放、管道对端无法收到 EOF，或者日志轮转失败。把 0、1、2 重定向到 `/dev/null` 还可以防止后续 `open` 返回 0、1、2，导致库函数把数据写到错误的地方。

```c title="daemonize.c"
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/stat.h>
#include <sys/types.h>
#include <unistd.h>

static void daemonize(void) {
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork1");
        exit(1);
    }
    if (pid > 0)
        _exit(0);

    if (setsid() < 0) {
        perror("setsid");
        _exit(1);
    }

    pid = fork();
    if (pid < 0) {
        perror("fork2");
        _exit(1);
    }
    if (pid > 0)
        _exit(0);

    umask(0);
    if (chdir("/") < 0) {
        perror("chdir");
        _exit(1);
    }

    long maxfd = sysconf(_SC_OPEN_MAX);
    if (maxfd < 0)
        maxfd = 1024;
    for (int fd = 3; fd < maxfd; fd++)
        close(fd);

    int fd = open("/dev/null", O_RDWR);
    if (fd < 0)
        _exit(1);
    dup2(fd, STDIN_FILENO);
    dup2(fd, STDOUT_FILENO);
    dup2(fd, STDERR_FILENO);
    if (fd > STDERR_FILENO)
        close(fd);
}

int main(void) {
    daemonize();

    int fd = open("/tmp/proctest_daemon.pid",
                  O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd >= 0) {
        dprintf(fd, "%d\n", getpid());
        close(fd);
    }

    for (;;)
        sleep(60);
    return 0;
}
```

运行后查看进程属性：

```text
$ ./daemonize
$ pid=$(cat /tmp/proctest_daemon.pid)
$ ps -o pid,ppid,pgid,sid,tty,tpgid,stat,comm -p "$pid"
    PID    PPID    PGID     SID TT         TPGID STAT COMMAND
 811369       1  811368  811368 ?             -1 S    daemonize
```

守护进程的 PPID 是 1，TTY 是 `?`，TPGID 是 -1，说明它没有控制终端。PGID 和 SID 都是 811368，这个值是第一次 `fork` 出来的子进程的 PID；该进程调用 `setsid` 后成为会话首进程，随后退出。最终进程继承了会话和进程组 ID，但它本身不是会话首进程，因此 `STAT` 中没有 `s`。`/proc/PID/cwd` 和 `/proc/PID/root` 都指向 `/`，这是 `chdir("/")` 的结果。

传统代码常用 `for (fd = 3; fd < maxfd; fd++) close(fd)` 关闭文件描述符。文件描述符上限较大时，这个循环会做很多无用功；Linux 5.9 以后可以使用 `close_range(3, ~0U, 0)`，glibc 2.34 起提供了对应的封装。新代码可以优先使用这个接口。

### 8.3 daemon(3)、nohup、setsid 与 disown

glibc 提供了 `daemon(3)`：

```c
int daemon(int nochdir, int noclose);
```

它内部执行一次 `fork`，父进程退出，子进程调用 `setsid`，然后根据参数决定是否 `chdir("/")` 和把标准输入输出重定向到 `/dev/null`。它没有第二次 `fork`，因此执行 `daemon()` 的进程在返回后仍然是会话首进程；如果之后打开终端设备且没有 `O_NOCTTY`，仍可能重新获得控制终端。它也不会关闭 0、1、2 之外的文件描述符。对于简单的实验程序，`daemon(3)` 足够；对于真正的服务，通常应当使用 systemd 或专门的 init 库。

`nohup`、`setsid` 和 `disown` 经常被混用，它们解决的问题并不相同：

- `nohup cmd &`：让 `cmd` 忽略 SIGHUP，并在 stdout 连接终端时把输出重定向到 `nohup.out`。它不会创建新会话，进程仍然属于当前会话，仍然有控制终端；如果它读写终端，仍可能收到 SIGTTIN 或 SIGTTOU。
- `setsid cmd`：在新的会话中运行 `cmd`，脱离控制终端。如果调用者已经是进程组首进程，`setsid` 会先 `fork` 一次。
- `disown`：把作业从 shell 的作业表中移除，shell 退出时不会向它发送 SIGHUP。进程仍然留在原会话中，控制终端也仍然存在。

`setsid(2)` 系统调用在调用者已经是进程组首进程时返回 `EPERM`，命令行工具会先 `fork` 一次来规避这个限制。

`&` 只是把作业放到后台，不改变会话和控制终端。交互式 shell 退出时是否向后台作业发送 SIGHUP，取决于 shell 的实现和配置；终端关闭时，内核会向控制终端上的会话首进程发送 SIGHUP，前台进程组也会受到影响。需要长期运行的服务，不应依赖 `nohup` 或 `&` 的偶然行为，而应当使用 systemd、容器运行时或其他 supervisor。

### 8.4 systemd 下的守护进程

现代 Linux 发行版通常由 systemd 管理服务。systemd 使用 cgroup 跟踪服务的所有进程，而不只是主 PID；因此，传统守护进程通过两次 `fork` 脱离父进程的做法，在 systemd 下不再必要，甚至可能带来问题。`Type=simple` 会把 `ExecStart` 启动的进程视为主进程；如果该进程很快 `fork` 并退出，systemd 可能认为服务已经结束，从而触发重启或停止。

推荐的做法是让程序在前台运行，把日志写到 stdout/stderr，由 systemd 收集到 journal：

```ini
[Unit]
Description=my daemon
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/mydaemon
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

如果程序需要告诉 systemd 服务已经初始化完成，可以使用 `Type=notify` 和 `sd_notify`：

```c
#include <systemd/sd-daemon.h>

sd_notify(0, "READY=1");
```

对应的 unit 配置为 `Type=notify`。如果程序需要周期性上报存活状态，可以使用 `WatchdogSec=` 和 `sd_notify(0, "WATCHDOG=1")`。这些机制比 PID 文件可靠，因为 systemd 直接掌握主进程和 cgroup，不依赖 PID 文件中的数字。

只有在维护旧程序时，才需要 `Type=forking` 和 `PIDFile=`。即使使用 `Type=forking`，也应当确保程序在第二次 `fork` 之后写入 PID 文件，并且使用 `flock` 或 `O_EXCL` 避免多个实例竞争。PID 文件本身并不可靠：PID 会被复用，文件可能残留；systemd 的 cgroup 跟踪没有这个问题。

守护进程和孤儿进程的关系也值得澄清。守护进程在启动时主动让父进程退出，因此它在一段时间内是孤儿；但它不是僵尸。守护进程退出后，由 init 或 subreaper 回收。守护进程如果创建子进程却不回收，子进程仍然会变成僵尸，所以“守护进程”并不意味着“自动处理子进程”。

## 九、进程组、会话与控制终端

### 9.1 进程组

进程组是一组相关进程的集合，进程组 ID 等于组首进程的 PID。shell 的作业控制以进程组为单位：一个管道中的多个进程通常属于同一个进程组，Ctrl-C 产生的 SIGINT 会发送给整个前台进程组，而不是只发给第一个进程。

`setpgid` 可以创建或加入进程组，`getpgrp` 返回当前进程组 ID。`waitpid` 的 `pid` 参数为 0 或负数时，等待的单位也是进程组。向进程组发送信号可以使用负 PID：

```bash
kill -TERM -- -12345
```

这会向进程组 12345 中的所有进程发送 SIGTERM。管理脚本如果需要停止一个作业的全部进程，使用进程组比逐个 PID 更可靠。

### 9.2 会话与控制终端

会话是一组进程组的集合，会话 ID 等于会话首进程的 PID。`setsid` 可以创建新会话，使调用者成为会话首进程；新会话最初没有控制终端，会话首进程之后如果打开终端设备且未设置 `O_NOCTTY`，才可能获得控制终端。控制终端是进程与终端设备之间的关联，`/dev/tty` 指向当前进程的控制终端；没有控制终端的进程访问 `/dev/tty` 会失败。

在启用作业控制的脚本中，`ps -o pid,ppid,pgid,sid,tty,tpgid,stat,comm -p $$ -p $!` 的输出如下：

```text
$ ./jobcontrol.sh
    PID    PPID    PGID     SID TT         TPGID STAT COMMAND
 812016  812000  812016  812016 pts/1     812018 Ss   jobcontrol.sh
 812017  812016  812017  812016 pts/1     812018 S    sleep
```

`jobcontrol.sh` 是会话首进程（`SID` 等于自己的 PID，`STAT` 中有 `s`），`sleep` 是它启动的后台作业，拥有自己的进程组（`PGID` 为 812017），但不是会话首进程。`TPGID` 是当前前台进程组的 ID，示例中指向正在运行的 `ps` 命令所在的进程组。Ctrl-C 会发送 SIGINT 给 `TPGID` 对应的进程组；后台进程如果尝试读终端，会收到 SIGTTIN，默认行为是停止。

控制终端还决定了 SIGHUP 的投递。终端断开时，内核向控制终端上的会话首进程发送 SIGHUP；会话首进程退出时，前台进程组会收到 SIGHUP。`nohup` 通过忽略 SIGHUP 来避免退出，但它不改变会话关系；`setsid` 则直接脱离控制终端。理解这一点，才能解释为什么有些后台进程在终端关闭后仍然活着，有些却立刻退出。

### 9.3 孤儿进程组

POSIX 还定义了一个较少被提及的概念：孤儿进程组。一个进程组如果没有任何成员的父亲位于同一会话的不同进程组中，它就是孤儿进程组。换句话说，组内所有进程的父进程要么已经退出，要么也在同一个组里。

当孤儿进程组中有被停止的进程时，内核会向该组发送 SIGHUP，随后发送 SIGCONT。原因是：如果组里没有成员的父亲在组外，就没有任何进程会继续等待它们，停止的作业可能永远无法恢复。发送 SIGHUP 和 SIGCONT 可以让它们终止或继续，避免留下无法管理的停止进程。

这个规则在编写作业控制、终端复用器和容器 init 时可能会遇到。大多数应用开发者不需要直接处理它，但在分析“为什么后台作业在 shell 退出后被挂断或继续”时，孤儿进程组的规则提供了解释。

## 十、内核中的创建与退出路径

### 10.1 fork 的内核路径

glibc 的 `fork` 最终通过 `clone` 系统调用进入内核。用 `strace` 可以看到类似下面的调用：

```text
$ strace -f -e trace=clone,execve,exit_group ./fork_basic
execve("./fork_basic", ["./fork_basic"], ...) = 0
clone(child_stack=NULL, flags=CLONE_CHILD_CLEARTID|CLONE_CHILD_SETTID|SIGCHLD, ...) = 813592
parent: pid=813590 child=813592
[pid 813590] exit_group(0)              = ?
child:  pid=813592 ppid=813590
exit_group(0)                           = ?
```

内核中的入口是 `kernel_clone`（旧版本叫 `do_fork`），核心工作是 `copy_process`：

1. `dup_task_struct` 分配新的 `task_struct` 和内核栈；
2. 复制或共享凭据、地址空间、文件描述符表、文件系统信息、信号处理结构和命名空间；
3. 调用 `alloc_pid` 分配 PID，并设置 `exit_signal`；
4. `copy_thread` 设置子进程的寄存器上下文，使其从 `fork` 的返回点开始执行；
5. `wake_up_new_task` 把子进程放入运行队列。

`copy_process` 会检查 `RLIMIT_NPROC`、PID 上限和 cgroup 的 pids 控制器。任一项超限，`fork` 返回 `EAGAIN`。子进程被唤醒后，调度器可能先运行子进程，再让父进程从 `fork` 返回，因此父子进程的输出顺序没有保证。

`clone` 的标志决定了哪些资源被共享。`CLONE_VM` 共享地址空间，`CLONE_FILES` 共享文件描述符表，`CLONE_FS` 共享文件系统信息，`CLONE_SIGHAND` 共享信号处理函数，`CLONE_THREAD` 让新任务加入调用者的线程组。`pthread_create` 最终就是带这些标志的 `clone`。`CLONE_NEWPID`、`CLONE_NEWNS` 等标志则创建新的命名空间，容器运行时大量使用它们。

### 10.2 execve 的内核路径

`execve` 进入内核后，经过 `do_execveat_common`、`bprm_execve`、`exec_binprm`，最终由 `search_binary_handler` 找到对应的二进制格式处理器。ELF 文件由 `load_elf_binary` 处理，它会读取程序头、建立新的 `mm_struct`、映射代码段和数据段、设置栈和入口地址，然后调用 `start_thread` 进入用户态。

`execve` 不会创建新进程，也不会改变 PID。它做的是“替换当前进程的用户态映像”。因此，`fork` 和 `execve` 是两个独立动作：`fork` 负责复制执行环境，`execve` 负责把执行环境换成另一个程序。`posix_spawn` 把两者合并，但内核层面仍然是创建任务加加载程序。

### 10.3 退出的内核路径

进程调用 `exit` 或从 `main` 返回后，最终进入 `do_exit`。`do_exit` 会设置 `PF_EXITING` 标志，释放地址空间、文件表、文件系统信息、命名空间等资源，然后调用 `exit_notify`。

`exit_notify` 做两件关键的事：为子进程寻找新的父进程，以及向父进程发送 SIGCHLD。寻找新父进程的路径是 `forget_original_parent`，它会在当前 PID 命名空间中找 `child_reaper`，或者沿祖先链找最近的 subreaper。找到之后，子进程的 `real_parent` 被更新，`getppid()` 随之改变。

随后，任务进入 `EXIT_ZOMBIE` 状态，调用 `schedule` 让出 CPU。这个任务不会再被调度，直到父进程调用 `wait`。父进程的 `wait4` 进入 `wait_consider_task`，对僵尸任务执行 `wait_task_zombie`，读取退出状态，然后调用 `release_task`，释放 `task_struct` 并归还 PID。此时任务进入 `EXIT_DEAD`，从进程表中消失。

`exit_signal` 决定子进程退出时向谁发送什么信号。普通 `fork` 使用 SIGCHLD；`clone` 可以指定其他信号，甚至不发送通知。如果父进程被 `ptrace` 调试，`parent` 指向调试器，通知会发给调试器，而 `real_parent` 仍然是原来的父进程。这就是调试器能够捕获子进程退出事件，而 `getppid()` 仍然返回原父进程的原因。

### 10.4 信号与回收

SIGCHLD 由内核在子进程状态变化时发送。标准信号不排队，所以多个子进程同时退出时，父进程可能只收到一个 SIGCHLD。父进程必须循环调用 `waitpid`，直到没有更多可回收的子进程。这个行为不是实现缺陷，而是标准信号模型的自然结果；实时信号才提供排队语义。

`SIGCHLD` 的默认处置是忽略，但默认忽略不会自动回收子进程。显式设置 `SIG_IGN` 或 `SA_NOCLDWAIT` 才会让内核在子进程退出时直接释放任务结构。这个区别在第五节已经讨论过，在阅读旧代码时尤其容易混淆。

## 十一、PID 的分配、复用与命名空间

### 11.1 pid_max 与 PID 分配

PID 是正整数，内核通过位图分配。`/proc/sys/kernel/pid_max` 控制上限：64 位系统默认通常是 4194304，32 位系统通常是 32768。PID 按顺序分配，到达上限后回绕，跳过仍在使用的 PID。`/proc/sys/kernel/ns_last_pid` 记录了 PID 分配器最后分配的 PID，主要用于检查点和恢复场景。

PID 数量上限并不等于可以同时创建这么多进程。每个任务都要占用内核内存、栈和调度资源，cgroup 和 `RLIMIT_NPROC` 往往会先达到限制。调整 `pid_max` 只能解决 PID 编号耗尽的问题，不能解决资源耗尽的问题。

### 11.2 PID 复用与 pidfd

PID 会被复用。一个进程退出后，如果没有其他引用，PID 可以很快分配给新进程。这让“通过 PID 管理进程”的代码存在竞态：先用 `kill(pid, 0)` 检查进程存在，再发送信号，但在这两步之间，原进程可能已经退出，PID 被另一个进程复用，信号就发错了对象。

`pidfd` 是 Linux 5.x 引入的解决方案。`pidfd_open` 打开一个指向进程的 file descriptor，后续操作通过这个 fd 进行，不再依赖 PID 数字。`pidfd_send_signal` 可以向 pidfd 对应的进程发送信号，`poll` 可以等待进程退出，`waitid(P_PIDFD, ...)` 可以回收子进程。

```c title="pidfd_demo.c"
#define _GNU_SOURCE
#include <poll.h>
#include <stdio.h>
#include <stdlib.h>
#include <signal.h>
#include <sys/syscall.h>
#include <unistd.h>

int main(void) {
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return 1;
    }
    if (pid == 0) {
        sleep(1);
        _exit(0);
    }

    int pfd = (int)syscall(SYS_pidfd_open, pid, 0);
    if (pfd < 0) {
        perror("pidfd_open");
        return 1;
    }

    struct pollfd p = {.fd = pfd, .events = POLLIN};
    if (poll(&p, 1, -1) < 0) {
        perror("poll");
        return 1;
    }
    printf("pidfd is readable, child %d has exited\n", pid);
    close(pfd);
    return 0;
}
```

```text
$ ./pidfd_demo
pidfd is readable, child 811351 has exited
```

`pidfd` 把“进程身份”从可复用的整数变成一个稳定的文件描述符。编写 supervisor、服务管理器和需要精确控制子进程的程序时，应当优先使用 pidfd，而不是保存 PID 后反复 `kill`。

### 11.3 PID 命名空间

PID 命名空间让进程看到独立的 PID 编号。`clone(CLONE_NEWPID)` 或 `unshare --pid` 创建新的 PID 命名空间后，命名空间内的第一个进程看到自己的 PID 是 1，它就是这个命名空间的 init。宿主机仍然能看到这些进程，只是 PID 不同；命名空间内的进程看不到宿主机和其他命名空间的进程。

```text
$ sudo unshare --pid --fork --mount-proc bash
# echo $$
1
# ps -ef
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 15:22 ?        00:00:00 bash
root           2       1 83 15:22 ?        00:00:00 ps -ef
```

在宿主机上查看同一个进程的 `/proc/PID/status`，会看到 `NSpid` 字段：

```text
NSpid:	812130	1
```

第一个数字是宿主机命名空间中的 PID，第二个是内层命名空间中的 PID。如果存在多层嵌套，`NSpid` 会按从外到内的顺序列出每一层的 PID。

PID 命名空间的 init 承担特殊职责：它必须回收命名空间内的孤儿进程；如果它退出，内核会向命名空间内的所有进程发送 SIGKILL，命名空间随之消亡。内核还会对 PID 1 的信号处理做特殊处理：如果 PID 1 没有为某个信号安装处理函数，该信号的默认动作会被忽略，只有来自祖先命名空间的 SIGKILL 和 SIGSTOP 能够强制终止它。这个规则是理解容器中 PID 1 行为的关键。

### 11.4 cgroup 的 pids 控制器

cgroup v2 的 pids 控制器限制一个 cgroup 中可创建的任务数量。`pids.max` 是上限，`pids.current` 是当前数量，`pids.events` 记录触及上限的次数。僵尸任务在被回收之前仍然占用一个任务槽位，因此大量僵尸会直接消耗 pids 配额。

```text
$ cat /sys/fs/cgroup/pids.max
max
$ cat /sys/fs/cgroup/pids.current
42
```

在容器中，运行时通常会设置更小的 `pids.max`。如果应用创建子进程的频率高于回收频率，`pids.current` 会逐渐上升，最终 `fork` 返回 `EAGAIN`。排查时应当同时查看 `pids.current`、`pids.max`、`pids.events` 和进程状态，确认是僵尸堆积、线程泄漏还是正常的高并发。

## 十二、容器中的进程

### 12.1 容器不是一种新的进程

容器没有对应的内核对象。所谓容器，通常是一组进程加上 PID、mount、network、UTS、IPC、user 等命名空间，再配合 cgroup 做资源限制。从内核的角度看，容器中的进程仍然是普通的 `task_struct`，只是它们看到的 PID、文件系统、网络接口和主机名与宿主机不同。

PID 命名空间是容器隔离的核心之一。容器内的 PID 1 是命名空间的 init，负责回收孤儿；容器内的其他进程看到的 PID 从 1 开始编号。宿主机可以通过 `/proc/PID/ns/pid` 查看命名空间关系，也可以使用 `nsenter` 进入容器的命名空间。

### 12.2 PID 1 的特殊性

容器中的 PID 1 与普通进程有三点不同：

1. 它是命名空间的 init，必须回收孤儿进程；
2. 如果它没有为某个信号安装处理函数，该信号的默认动作会被忽略；
3. 如果它退出，命名空间内的所有进程都会被内核杀死。

第二点经常导致 `docker stop` 变慢。`docker stop` 默认向容器 PID 1 发送 SIGTERM，等待 10 秒，然后发送 SIGKILL。如果 PID 1 是一个 shell，而 shell 没有为 SIGTERM 安装处理函数，SIGTERM 会被忽略；shell 也不会自动把信号转发给子进程。10 秒后，SIGKILL 杀死整个容器，退出码为 137。

```dockerfile
# 不推荐：shell 成为 PID 1，应用是它的子进程
CMD myapp --flag

# 推荐：应用直接成为 PID 1
CMD ["myapp", "--flag"]

# 如果确实需要 shell 做初始化，使用 exec
CMD ["sh", "-c", "exec myapp --flag"]
```

使用 exec 形式，或者让 tini、dumb-init 作为 PID 1，可以确保信号被正确处理，孤儿被回收。`docker run --init` 会自动注入 tini；Kubernetes 中可以通过 `shareProcessNamespace` 和 sidecar 实现类似效果，但具体行为取决于运行时。

### 12.3 容器中的僵尸

容器中的僵尸问题通常来自两个地方：应用自己创建子进程但不 `wait`，以及应用作为 PID 1 不回收被挂到它下面的孤儿。前者的解决办法是修复应用的回收逻辑；后者需要一个小型 init 或运行时提供的 `--init`。

tini 的典型用法是在 Dockerfile 中把它作为 entrypoint：

```dockerfile
FROM debian:stable-slim
RUN apt-get update && apt-get install -y --no-install-recommends tini \
    && rm -rf /var/lib/apt/lists/*
ENTRYPOINT ["/usr/sbin/tini", "--"]
CMD ["/usr/local/bin/myapp"]
```

tini 会转发信号给子进程，并在子进程退出后回收孤儿。它的行为比 shell 更接近一个合格的 PID 1。dumb-init 类似，选择哪一个通常取决于基础镜像和已有依赖。

### 12.4 OOM、信号与退出码

容器中的进程被 SIGKILL 杀死时，退出码通常是 137。SIGKILL 可能来自 `docker stop` 超时、`docker kill`、Kubernetes 的驱逐，或者 cgroup 的 OOM killer。区分这些原因需要查看运行时事件、内核日志和 cgroup 的 `memory.events`。

```text
$ dmesg -T | grep -i 'killed process'
[Wed Dec  8 15:30:12 2026] Killed process 812345 (myapp) total-vm:...
```

如果容器因为 OOM 被杀死，`memory.events` 中的 `oom_kill` 计数会增加；如果是因为 `docker stop` 超时，运行时的 stop 事件会显示 SIGKILL。退出码本身只能说明进程被 SIGKILL 杀死，不能区分具体来源。

## 十三、观察方法

进程问题通常需要依据状态、调用栈和资源限制来判断，单靠猜测很难定位。下面这些命令和接口在实际排查中比较有用。

`ps` 适合查看进程树和状态：

```bash
ps -eo pid,ppid,pgid,sid,tty,tpgid,stat,wchan:24,comm --forest
ps -eLf
ps -T -p PID
```

`/proc` 适合查看单个进程的细节：

```bash
cat /proc/PID/status
cat /proc/PID/stat
cat /proc/PID/wchan
cat /proc/PID/stack        # 通常需要 root
ls -l /proc/PID/fd
cat /proc/PID/maps
ls -l /proc/PID/ns
```

`strace` 适合观察系统调用：

```bash
strace -f -e trace=process ./program
strace -f -p PID
```

`bpftrace` 适合在不停止进程的情况下观察全局事件：

```bash
bpftrace -e 'tracepoint:sched:sched_process_exec { printf("exec %d %s\n", pid, comm); }'
bpftrace -e 'tracepoint:sched:sched_process_exit { printf("exit %d %s\n", pid, comm); }'
```

`dmesg` 适合查看 OOM、hung task 和内核异常：

```bash
dmesg -T | tail -100
```

分析一个进程问题时，通常按以下顺序检查：先看状态是 `R`、`S`、`D`、`T` 还是 `Z`；再看 PPID 指向谁，是 PID 1、subreaper 还是容器内的 init；然后看 `wchan` 和内核栈，判断它阻塞在哪里；最后检查文件描述符、内存映射、cgroup 限制和内核日志。按这个顺序检查，通常可以在发送信号之前确定问题的性质。

## 结语

进程的创建、替换、退出和回收是四个独立动作。`fork` 只负责创建，`execve` 只负责替换，`exit` 只负责终止，`wait` 才负责回收。孤儿进程、僵尸进程和守护进程并不是额外的进程类型，而是这些动作以及会话、终端关系在不同顺序、不同组合下产生的结果。

把这些关系理清之后，`ps` 中的状态码、PPID、PGID、SID 和 TTY 就不再是孤立的字段：它们分别描述了任务的生命周期、父子关系、作业控制关系和终端关系。容器中的 PID 1、subreaper、`PDEATHSIG`、`pidfd` 也只是这些机制在现代系统中的组合与延伸。

真正遇到问题时，先确定进程处于生命周期的哪个阶段，再决定是等待、回收、转发信号还是终止父进程。大多数所谓“进程无法终止”的情况，都能在这个框架里找到解释。

## 参考资料

- W. Richard Stevens, *Advanced Programming in the UNIX Environment*, 3rd ed., Chapter 8.
- Randal E. Bryant, David R. O'Hallaron, *Computer Systems: A Programmer's Perspective*, 3rd ed., Chapter 8.
- Linux man-pages: `fork(2)`, `execve(2)`, `wait(2)`, `prctl(2)`, `signal(7)`, `pid_namespaces(7)`.
- Linux kernel source: `kernel/fork.c`, `kernel/exit.c`, `kernel/signal.c`, `kernel/pid.c`.
