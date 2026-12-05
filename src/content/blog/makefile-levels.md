---
title: 高效 Makefile 的 7 个层级
description: 从零编写 Makefile，逐步实现 C 项目的自动构建、文件监听、增量编译和头文件依赖。
publishDate: 2026-12-05
tags: ['makefile', 'c', 'automation']
language: 'Simplified Chinese'
---

> **转载说明**：本文转载并翻译自 Richard van der Oost 的文章 [The 7 levels of highly effective Makefiles](https://vanderoost.github.io/articles/2026/08/05/levels-of-effective-makefile-cheatsheet/)，原文发布于 2026-08-05，作者以 MIT License 发布，版权归原作者所有。翻译已获得作者授权。原文源码见 [GitHub](https://github.com/vanderoost/vanderoost.github.io/blob/main/docs/articles/posts/2026-08-05_7-levels-effective-makefile-automation/index.md)。

坊间传闻，今天还在用的 Makefile，都是恐龙还在地球上溜达的年代写出来的。现在没人会真的再从零写 Makefile 了吧？

没错。Makefile 确实让很多人焦虑。但这篇文章会带你体验一次从零编写 Makefile 的过程，用来自动化一个 C 项目的构建。

如果你还不了解 Make，简单说，它是一个根据某些*规则*来*生成文件*的工具。你也可以把它用到别处，自动化各种终端里的重复操作，比如跑测试、部署、构建 Docker 镜像等等。

当你在一个代码库里反复执行某些命令时，第一反应可能是把它们塞进一个 bash 脚本。

这当然可行，但 Makefile 多提供了一些能力：`make` 会自动为所有你想“生成”的文件建立依赖图，然后根据每个文件的最后修改时间，判断到底哪些东西需要重新生成。

所以它更高效，而且还有一些很酷的技巧，我们后面会逐一展开。

## TL;DR：最终版本

原文用 7 个标签页展示了从 L1 到 L7 的演进过程。这里先给出最终版本，正文会从零开始，一步一步构建到它。

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

NAME = main
BIN = bin
OBJ = obj
SRC = src

EXEC = $(BIN)/$(NAME)

BIN_SRCS = $(wildcard $(SRC)/*.c)
LIB_SRCS = $(wildcard $(SRC)/*/*.c)
ALL_SRCS = $(BIN_SRCS) $(LIB_SRCS)

BINS = $(patsubst $(SRC)/%.c,$(BIN)/%,$(BIN_SRCS))
OBJS = $(patsubst $(SRC)/%.c,$(OBJ)/%.o,$(LIB_SRCS))
DEPS = $(patsubst $(SRC)/%.c,$(OBJ)/%.d,$(ALL_SRCS))

all: $(BINS)

$(BINS): $(BIN)/%: $(OBJ)/%.o $(OBJS)
	@mkdir -p $(@D)
	$(CC) $(LDFLAGS) $^ $(LDLIBS) -o $@

$(OBJ)/%.o: $(SRC)/%.c
	@mkdir -p $(@D)
	$(CC) $(CFLAGS) -MMD -c $< -o $@

run: $(EXEC)
	$<

watch:
	find $(SRC) -type f | entr -c make run

clean:
	$(RM) -r $(BIN) $(OBJ)

-include $(DEPS)

.PHONY: all run watch clean
```

如果现在看起来有点吓人，不用担心。我们会从一个只有 `main.c` 的项目开始，逐步扩展到包含多个 `.c`、`.h` 文件以及子目录的完整项目结构。我自己也把这篇文章当作 Makefile 速查表来用。

所有代码也可以在我的 [C Makefile 模板](https://github.com/vanderoost/c-makefile-template) 仓库里找到。

## Level 0：什么都没有

严格来说，这一级连 Makefile 都没有，所以不算数。但即使没有 Makefile，我们已经可以开始使用 `make` 了，因为它自带一堆默认规则。

所以，在没有 Makefile 的情况下，项目目录里只有一个文件：

```
└── main.c
```

在还不知道 `make` 的时候，我们可能会这样把它编译成 `main` 可执行文件：

```console title="终端"
% cc main.c -o main
```

但用了 `make` 之后，我们只要运行 `make main` 就能完成同样的事情：

```console title="终端"
% make main
cc     main.c   -o main
```

最后一行输出展示了 `make` 替我们执行的命令。

它把 `main.c` 编译成了名为 `main` 的可执行文件，运行一下就能验证一切正常：

```console title="终端"
% ./main
hello world
```

这样确实能跑，但 `make` 在没有 Makefile 的情况下，怎么知道该做什么？

答案是：它内置了一些默认的模式匹配规则，然后“神奇地”推断出了构建方式。

你现在不需要完全理解这些，但这里适用的规则大概长这样：

```makefile
%: %.c
	$(LINK.c) $^ $(LOADLIBES) $(LDLIBS) -o $@
```

这里的 `%` 会匹配我们想生成的目标，在这个例子中是 `main`。`%.c` 表示它有一个 `main.c` 作为前置依赖，其中 `%` 同样是模式匹配。我们刚好有 `main.c`，所以这条规则能生效。真正执行“配方”的，是一组最终展开成 `cc     main.c   -o main` 的变量。

如果你好奇，可以运行 `make -p` 查看所有隐式规则和默认变量。

如果你的文件叫 `program.c`，那么运行 `make program`，它就会生成名为 `program` 的可执行文件。

没有 Makefile 也能构建，听起来有点像派对小把戏，但我真的会在实际中使用吗？会。每次我快速写一个 `main.c` 来测试某个想法时，只需要输入 `make main`，它就编译好了。

如果你想换编译器，或者加编译参数呢？没问题。`make` 默认会使用 `CC` 环境变量里的编译器，并使用 `CFLAGS` 里的参数。

所以，如果你想用 `gcc` 而不是 `cc`，可以这样运行：

```console title="终端"
% CC=gcc make main
gcc     main.c   -o main
```

添加参数则可以通过 `CFLAGS` 变量完成：

```console title="终端"
% CC=gcc CFLAGS="-Wall -Wextra" make main
gcc -Wall -Wextra    main.c   -o main
```

不过到了这个程度，直接写一个 Makefile 反而更省事。所以我们进入下一级。

## Level 1：最低限度

现在我们要真正写一个 Makefile，也就是 `make` 的配置文件。对于“最低限度”这一级，我想加入三个功能：

1. 编译完成后自动运行
2. 配置编译参数
3. 清理构建产物，回到初始状态

文件名就叫 `Makefile`，于是项目目录看起来是这样：

```
├── Makefile
└── main.c
```

文件名写成 `makefile` 也能用，但我习惯遵循 `Makefile` 这个命名约定。

一个 Makefile 主要由一堆*规则*组成。一条规则长这样：

```makefile
target: prerequisites
	recipe
```

这里有一个 `target`（目标），通常是一个文件，比如 `main`。它可以有 `prerequisites`（前置依赖），通常是其他文件，但也可以是非文件目标。最后是 `recipe`（配方），也就是构建这个目标要执行的命令，比如一条 `cc` 编译命令。

需要特别注意一点：配方前面的缩进必须是真正的 Tab 字符。用空格会得到 `Makefile:2: *** missing separator.  Stop.`，这是新手写 Makefile 最常见的翻车方式。

为了实现第 1 个功能——自动运行程序——我会添加一个叫 `run` 的目标，它的前置依赖是 `main`，因为运行之前需要先有可执行文件。运行它的动作就是执行 `./main`。

```makefile title="Makefile"
run: main
	./main
```

现在运行 `make run`，会看到：

```console title="终端"
% make run
cc     main.c   -o main
./main
hello world
```

它先编译，然后运行 `./main`。`make` 怎么知道要先编译？因为我们声明了 `main` 是 `run` 的前置依赖，也就是说 `run` 依赖 `main`。所以在运行之前，它会先尝试 `make main`。而 `make main` 在没有 Makefile 时就能工作，现在当然也仍然可以。

更妙的是，第二次运行时：

```console title="终端"
% make run
./main
hello world
```

它只运行了 `main`，没有重新编译。为什么？因为 `make` 会检查 `run` 的前置依赖 `main`。既然 `main` 已经存在，它就不会再“生成”一次。

我们知道 Makefile 里的目标通常对应文件，但 `run` 并不应该是一个文件。如果项目目录里刚好真的有一个叫 `run` 的文件，会发生什么？

```console title="终端"
% make main
cc     main.c   -o main
% touch run
% make run
make: `run' is up to date.
```

现在 `make run` 什么都不做，因为目标 `run` 被认为是“最新”的。原因是目标文件 `run` 比前置依赖文件 `main` 更新。

为了告诉 `make`，`run` 这个目标并不是在引用一个真实文件，我们可以用 `.PHONY` 标记它：

```makefile title="Makefile"
run: main
	./main

.PHONY: run
```

现在无论那个意外出现的 `run` 文件是什么，`make run` 都能正常工作：

```console title="终端"
% make run
./main
hello world
```

虽然在项目根目录放一个 `run` 文件的概率很低，但把所有非文件目标都用 `.PHONY` 标记，是明确意图的好习惯。

第 2 个功能是添加自定义编译参数，很简单：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

run: main
	./main

.PHONY: run
```

就这样。因为我们仍然使用 `make` 的默认规则来生成 `main`，这些参数会自动被采用：

```console title="终端"
% make main
cc -Wall -Wextra    main.c   -o main
```

第 3 个功能是添加一个清理快捷方式，用来撤销所有构建结果。我把它叫做 `clean`，你会在十份 Makefile 里的九份中看到它，所以遵循惯例就好。这个目标和 `run` 一样，不应该对应文件，所以要标记为 `.PHONY`。它要做的事情就是删除 `main` 可执行文件：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

run: main
	./main

clean:
	rm main

.PHONY: run clean
```

目标是 `clean`，没有前置依赖，配方只执行 `rm main`：

```console title="终端"
% make clean
rm main
```

但如果运行 `make clean` 时，`main` 根本不存在呢？

```console title="终端"
% make clean
rm main
rm: main: No such file or directory
make: *** [clean] Error 1
```

这会报错。虽然问题不大，但更稳妥的做法是把配方改成 `rm -f main`，或者使用 `make` 自带的 `$(RM)` 变量：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

run: main
	./main

clean:
	$(RM) main

.PHONY: run clean
```

现在即使没有东西可清理，`make clean` 也不会报错：

```console title="终端"
% make clean
rm -f main
```

在进入下一级之前，我还想加一个收尾改动，用来改变“直接运行 `make`”时的行为。

当目录里有 Makefile 时，直接运行 `make` 会执行文件里的第一条规则。在我们的例子里，这条规则是 `run`。

这有点让人困惑。我想用 `make run` 来运行程序，但直接输入 `make` 时，更合理的做法应该只是编译，而不是顺便运行。

一个常见做法是在 Makefile 顶部加一个 `all` 目标：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

all: main

run: main
	./main

clean:
	$(RM) main

.PHONY: all run clean
```

我们像给 `run` 添加依赖那样，也给 `all` 添加了 `main` 作为前置依赖。所以运行它时，会确保 `main.c` 被编译成 `main`。但它的配方是空的，因此不会再做别的事情：

```console title="终端"
% make
cc -Wall -Wextra    main.c   -o main
```

它只是“生成”我们的程序。这正是输入 `make`（或者 `make all`）之后最符合直觉的行为。同样，`all` 并不指向文件，所以要加入 `.PHONY` 列表。

## Level 2：即时反馈

对我来说，编程时如果有紧凑的反馈循环，效率和乐趣都会高很多。所以我修改代码后，希望它能立刻编译并运行（或者立刻崩溃）。

要做到这一点，我们可以使用一个“文件监听”工具。我一直用 [`entr`](https://github.com/eradman/entr)，并把它配置成 Makefile 里的一条新规则。

让我们给 Makefile 加一个 `watch` 规则，用来监听源文件的变化：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

all: main

run: main
	./main

watch:
	ls *.c | entr make run

clean:
	$(RM) main

.PHONY: all run watch clean
```

运行 `make watch` 后，会发生这些事：

```console title="终端"
% make watch
ls *.c | entr make run
cc -Wall -Wextra    main.c   -o main
./main
hello world
```

前半部分 `ls *.c` 会列出项目目录下所有 `.c` 文件。目前我们只有 `main.c`。

然后它把文件列表通过管道传给 `entr`，后者开始监听这些文件。当某个文件发生变化时，它会执行 `make run`，重新编译并运行 `main`。

运行 `make watch` 后，它会一直保持“活动”状态，等待变化。所以如果我们修改 `main.c`，加一点标点，马上就能看到：

```console title="终端"
% make watch
ls *.c | entr make run
cc -Wall -Wextra    main.c   -o main
./main
hello world
cc -Wall -Wextra    main.c   -o main
./main
Hello, world!
```

这非常实用。我通常会再给 `entr` 传一个 `-c` 参数，让它在每次更新前清屏：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

all: main

run: main
	./main

watch:
	ls *.c | entr -c make run

clean:
	$(RM) main

.PHONY: all run watch clean
```

这样终端就不会被大量输出淹没。

现在，每当我们改错东西，都会立刻得到反馈，像一记轻轻拍在手腕上的提醒，马上抓住错误和 bug。

它也能加快试验速度：随便改一点，保存，立刻编译并运行，马上就能看到结果。

使用 `entr` 时还有一点值得知道：按 <kbd>Space</kbd> 会重新执行命令，按 <kbd>Q</kbd> 会退出。

## Level 3：编译多个文件

到目前为止，我们只用了 `main.c` 一个源文件。这对快速工具或者验证新想法来说很好，但大多数项目都会拆成多个文件。

假设我想实现一些生成随机数的工具。我有一个 `rng.h` 头文件，以及对应的 `rng.c` 实现。

为了简单起见，我仍然把所有文件放在项目根目录：

```
├── Makefile
├── main.c
├── rng.c
└── rng.h
```

现在我们的 `main.c` 里有一行 `#include "rng.h"`。

我们可以手动这样编译：

```console title="终端"
% cc main.c rng.c -o main
```

把它整合进 Makefile 后是这样：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

all: main

main: main.c rng.c

run: main
	./main

watch:
	ls *.c | entr -c make run

clean:
	$(RM) main

.PHONY: all run watch clean
```

我们只是声明了目标 `main`，并把 `main.c` 和 `rng.c` 作为前置依赖。我们没有写配方，因为仍然可以依赖 `make` 内置的隐式规则。所以现在可以运行：

```console title="终端"
% make run
cc -Wall -Wextra    main.c rng.c   -o main
./main
random float: 0.633477
```

不过还能再简化一点。我们不需要显式写出 `main.c` 这个前置依赖，因为 `make` 已经隐含了它。所以更紧凑的规则是这样：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

all: main

main: rng.c

run: main
	./main

watch:
	ls *.c | entr -c make run

clean:
	$(RM) main

.PHONY: all run watch clean
```

一切仍然正常：

```console title="终端"
% make run
cc -Wall -Wextra    main.c rng.c   -o main
./main
random float: 0.503928
```

## Level 4：源码目录

现在迈出整理项目结构的第一步：把源代码移进 `src` 目录：

```
├── Makefile
└── src
    ├── main.c
    ├── rng.c
    └── rng.h
```

这会破坏我们的构建，因为 `make` 找不到源文件了：

```console title="终端"
% make run
make: *** No rule to make target `rng.c', needed by `main'.  Stop.
```

修复方法出乎意料地简单。我们只需要把新的 `src` 目录告诉它，也就是加到 `VPATH` 变量里：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

VPATH = src

all: main

main: rng.c

run: main
	./main

watch:
	ls src/*.c | entr -c make run

clean:
	$(RM) main

.PHONY: all run watch clean
```

同时我们也修改了 `watch` 规则，让它知道新的 `src` 目录。

构建恢复了：

```console title="终端"
% make run
cc -Wall -Wextra    src/main.c src/rng.c   -o main
./main
random float: 0.621248
```

Makefile 里开始出现一些重复，所以我们花点时间加入变量，把重复内容提取出来：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

EXEC = main
SRC = src

VPATH = $(SRC)

all: $(EXEC)

$(EXEC): rng.c

run: $(EXEC)
	./$(EXEC)

watch:
	ls $(SRC)/*.c | entr -c make run

clean:
	$(RM) $(EXEC)

.PHONY: all run watch clean
```

我们增加了一个 `EXEC` 变量表示最终可执行文件。以后如果要改名字，只需要改一处。源码目录也一样，存放在 `SRC` 里。

前面使用 `$(RM)` 时我们已经见过引用 Make 变量的语法，这里同样用它来引用 `EXEC` 和 `SRC`。

## Level 5：分离编译

现在我们把所有 `.c` 源文件放在一条命令里编译。对于这种玩具项目完全没问题，可能也是最快的方式；但对于更大的项目，拆成多步会更合理。

这样一来，当你修改一个源文件时，只需要重新编译那一个文件，然后把所有编译好的目标文件链接起来，而不必每次改动都重新编译全部源码。

还有第二个好处：每个 `.o` 文件都成为一个独立目标，彼此没有依赖，所以 `make -j` 可以利用多核 CPU 并行编译它们。

手动操作时，你可以先把 `.c` 文件编译成 `.o` 目标文件，再链接成最终可执行文件：

```console title="终端"
cc main.c -c -o main.o
cc rng.c -c -o rng.o
cc main.o rng.o -o main
```

也可以只把 `rng` 这个库编译成 `.o` 文件，然后在编译 `main.c` 时把它链接进去：

```console title="终端"
cc rng.c -c -o rng.o
cc main.c rng.o -o main
```

看看写进 Makefile 是什么样子。只需要做一个非常小的改动：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

EXEC = main
SRC = src

VPATH = $(SRC)

all: $(EXEC)

$(EXEC): rng.o

run: $(EXEC)
	./$(EXEC)

watch:
	ls $(SRC)/*.c | entr -c make run

clean:
	$(RM) $(EXEC)

.PHONY: all run watch clean
```

改动小到几乎看不出来：我们把 `rng.c` 换成了 `rng.o`。也就是说，我们告诉 `make`，`main` 可执行文件不再依赖 `rng.c`，而是依赖 `rng.o`。

而 `make` 恰好知道如何通过另一条标准模式规则，把 `.c` 文件编译成 `.o` 文件。所以这能完美工作：

```console title="终端"
% make run
cc -Wall -Wextra   -c -o rng.o src/rng.c
cc -Wall -Wextra    src/main.c rng.o   -o main
./main
random float: 0.143407
```

我们从一条 `cc` 命令变成了两条。现在如果修改 `main.c` 改变输出信息，再运行 `make run`，它会跳过 `rng.c` 的编译，因为对应的 `.o` 文件已经是最新的：

```console title="终端"
% make run
cc -Wall -Wextra    src/main.c rng.o   -o main
./main
the chance is: 0.226574
```

对于一个只有两个 `.c` 文件、代码不到 20 行的项目来说，这种优化有点过度设计。但随着项目增长，它就开始有意义了。

你可能已经注意到，项目目录里多了一个 `rng.o` 文件：

```
├── Makefile
├── main
├── rng.o
└── src
    ├── main.c
    ├── rng.c
    └── rng.h
```

这样可以避免重复编译 `rng` 库，但运行 `make clean` 时也应该把它清理掉：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

EXEC = main
SRC = src

VPATH = $(SRC)

all: $(EXEC)

$(EXEC): rng.o

run: $(EXEC)
	./$(EXEC)

watch:
	ls $(SRC)/*.c | entr -c make run

clean:
	$(RM) $(EXEC) *.o

.PHONY: all run watch clean
```

因为以后可能会加入不止一个库，所以清理时用 `*.o` 删除所有目标文件。

## Level 6：自动发现源文件

我们的 Makefile 状态已经很不错了，但有一点我不喜欢：每次在项目里新增一个库，都必须记得同时修改 Makefile。如果 `make` 能自动发现所有源文件，那该多好？

为了实现这一点，我们会用到一些新的 Makefile 特性，比如 `wildcard` 和 `patsubst`，通过模式匹配来查找文件。

同时我们还要再调整一次源码结构，更清晰地区分入口 `.c` 文件和库 `.c` 文件。

我新增了一个名为 `vec` 的示例库，用来展示构建系统如何自动发现多个库。

新的项目结构如下：

```
├── Makefile
└── src
    ├── main.c
    ├── rng
    │   ├── rng.c
    │   └── rng.h
    └── vec
        ├── vec.c
        └── vec.h
```

约定是：会生成可执行文件的入口文件直接放在 `src` 下，所有库放在 `src` 的子目录里。遵守这个规则，Makefile 就能正确识别这些文件。

结构调整后，`main.c` 里的 `#include "rng.h"` 也要改成 `#include "rng/rng.h"`。

我们的 `.o` 文件可以统一放进专门的 `obj` 目录，减少项目根目录的杂乱。

第一步是根据通配符模式发现所有库源文件。为此使用 `wildcard` 函数：

```makefile
LIBS = $(wildcard $(SRC)/*/*.c)
```

这个函数会展开所有匹配通配符的文件。在我们的例子里，它会匹配 `src/rng/rng.c` 和 `src/vec/vec.c`。

接下来用 `patsubst` 函数推导出需要跟踪的 `.o` 文件名：

```makefile
OBJ = obj
OBJS = $(patsubst $(SRC)/%.c,$(OBJ)/%.o,$(LIBS))
```

这一行稍微复杂一点：它接收三个参数。第一个是要匹配的模式，第二个是转换后的新模式，第三个是要处理的路径列表。

所以 `OBJS` 由 `LIBS` 生成，转换关系如下：

```
src/rng/rng.c -> obj/rng/rng.o
src/vec/vec.c -> obj/vec/vec.o
```

现在把 `OBJS` 作为 `EXEC` 目标的前置依赖：

```makefile
$(EXEC): $(OBJS)
```

不再手动列出每个库的 `.o` 文件，而是使用会动态更新的 `$(OBJS)` 变量。

第二条规则长这样：

```makefile
$(OBJ)/%.o: $(SRC)/%.c
	mkdir -p $(@D)
	$(CC) $(CFLAGS) -c $< -o $@
```

这里发生的事情更多了。由于 `%` 的存在，目标变成了动态的，它会匹配 `obj` 目录下所有 `.o` 文件，并为每个目标动态创建 `src` 目录中对应的 `.c` 前置依赖。比如 `obj/rng/rng.o` 会匹配 `src/rng/rng.c`。

这条规则的配方有两个命令。第一个确保目标所在的目录存在。变量 `$(@D)` 会神奇地引用目标文件所在的目录。

第二个命令把 `.c` 文件编译成 `.o` 文件。这里又用了两个魔法变量：`$<` 匹配第一个前置依赖，`$@` 匹配目标本身。

我们的 `watch` 规则需要递归查找 `src` 下的源文件，所以可以用 `find`：

```makefile
watch:
	find $(SRC) -type f | entr -c make run
```

`clean` 规则也要更新，以匹配新的目录结构：

```makefile
clean:
	$(RM) -r $(EXEC) $(OBJ)
```

我们删除可执行文件和整个 `obj` 目录。因为配方里有 `mkdir -p`，需要时这些 `obj` 目录会被重新创建。

把这些都加进 Makefile，就得到：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

EXEC = main
SRC = src
OBJ = obj

LIBS = $(wildcard $(SRC)/*/*.c)
OBJS = $(patsubst $(SRC)/%.c,$(OBJ)/%.o,$(LIBS))

VPATH = $(SRC)

all: $(EXEC)

$(EXEC): $(OBJS)

$(OBJ)/%.o: $(SRC)/%.c
	mkdir -p $(@D)
	$(CC) $(CFLAGS) -c $< -o $@

run: $(EXEC)
	./$(EXEC)

watch:
	find $(SRC) -type f | entr -c make run

clean:
	$(RM) -r $(EXEC) $(OBJ)

.PHONY: all run watch clean
```

运行 `make` 看看会发生什么：

```console title="终端"
% make
mkdir -p obj/rng
cc -Wall -Wextra -c src/rng/rng.c -o obj/rng/rng.o
mkdir -p obj/vec
cc -Wall -Wextra -c src/vec/vec.c -o obj/vec/vec.o
cc -Wall -Wextra    src/main.c obj/rng/rng.o obj/vec/vec.o   -o main
```

看起来能工作。首先确保 `obj/rng` 目录存在，然后把 `src/rng/rng.c` 编译成 `obj/rng/rng.o`。

对 `obj/vec/vec.o` 也做同样的事情。

最后编译 `main.c`，并把 `rng.o`、`vec.o` 链接成最终可执行文件 `main`。

运行 `make` 后，项目目录看起来是这样：

```
├── Makefile
├── main
├── obj
│   ├── rng
│   │   └── rng.o
│   └── vec
│       └── vec.o
└── src
    ├── main.c
    ├── rng
    │   ├── rng.c
    │   └── rng.h
    └── vec
        ├── vec.c
        └── vec.h
```

一切符合预期。

我还想清理一下那些 `mkdir` 命令，不太希望在 `make` 的输出里看到它们。只要在命令前加上 `@`，就能阻止配方命令被打印出来：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

EXEC = main
SRC = src
OBJ = obj

LIBS = $(wildcard $(SRC)/*/*.c)
OBJS = $(patsubst $(SRC)/%.c,$(OBJ)/%.o,$(LIBS))

VPATH = $(SRC)

all: $(EXEC)

$(EXEC): $(OBJS)

$(OBJ)/%.o: $(SRC)/%.c
	@mkdir -p $(@D)
	$(CC) $(CFLAGS) -c $< -o $@

run: $(EXEC)
	./$(EXEC)

watch:
	find $(SRC) -type f | entr -c make run

clean:
	$(RM) -r $(EXEC) $(OBJ)

.PHONY: all run watch clean
```

现在输出干净多了：

```console title="终端"
% make
cc -Wall -Wextra -c src/rng/rng.c -o obj/rng/rng.o
cc -Wall -Wextra -c src/vec/vec.c -o obj/vec/vec.o
cc -Wall -Wextra    src/main.c obj/rng/rng.o obj/vec/vec.o   -o main
```

最棒的是：Makefile 里完全看不到 `rng` 或 `vec` 这些名字，一切都是动态的。以后新增更多库，它们也会被自动发现并编译。

## Level 7：头文件依赖

当前的 Makefile 还有一个缺陷：当你修改一个头文件（`.h`）时，`make` 不知道需要重新编译对应的库。

一个简单的测试方法是，用 `touch` 更新某个 `.h` 文件的修改时间，然后再次运行 `make`：

```console title="终端"
% make
cc -Wall -Wextra -c src/rng/rng.c -o obj/rng/rng.o
cc -Wall -Wextra -c src/vec/vec.c -o obj/vec/vec.o
cc -Wall -Wextra    src/main.c obj/rng/rng.o obj/vec/vec.o   -o main
% touch src/rng/rng.h
% make
make: Nothing to be done for `all'.
```

它说“没有事情要做”，但我们可能已经完全改掉了那个头文件。

这其实在预料之中。我们的 Makefile 里根本没有提到 `.h` 文件。我们只声明了最终可执行文件依赖对应的 `.c` 文件以及所有 `.o` 文件，而每个 `.o` 文件只依赖对应的 `.c` 文件。

幸运的是，编译器和 `make` 可以配合解决这个问题。

当你把 `main.c` 编译成 `main.o` 时，可以传入 `-MMD` 参数，让编译器除了生成目标文件 `main.o`，还生成一个依赖文件 `main.d`。

```console title="终端"
% cc src/main.c -MMD -c
```

它会输出两个文件：

```
├── Makefile
├── main.d
├── main.o
└── src
    ├── main.c
    ├── rng
    │   ├── rng.c
    │   └── rng.h
    └── vec
        ├── vec.c
        └── vec.h
```

`main.d` 文件一点也不复杂，它就是纯文本：

```makefile title="main.d"
main.o: src/main.c src/rng/rng.h src/vec/vec.h
```

这看起来就像一条 `make` 规则。它声明 `main.o` 依赖 `src/main.c`，同时还依赖两个头文件 `src/rng/rng.h` 和 `src/vec/vec.h`。

编译器之所以“知道”这些，是因为它读取了 `main.c`，其中包含 `#include "rng/rng.h"` 和 `#include "vec/vec.h"` 这样的语句。

`-MMD` 参数其实还有几个变体。单独的 `-M` 会把依赖列表打印到标准输出，不进行编译。`-MD` 会把依赖写入 `.d` 文件，同时照常编译。`-MMD` 和 `-MD` 一样，但会忽略系统头文件。这里正是我们想要的，因为系统头文件无关紧要，我们只关心修改自己的头文件后需要重新编译哪些文件。

现在我们要把这些 `.d` 文件当成 Makefile 里的规则来使用。你大概已经猜到了，可以用 `include` 在 Makefile 中包含其他文件。

我还想让最终可执行文件更灵活一些，允许存在多个最终可执行文件，并把它们统一放进 `bin` 子目录。

所以首先要加入这些：

```makefile title="Makefile"
NAME = main
BIN = bin
OBJ = obj
SRC = src

EXEC = $(BIN)/$(NAME)
```

我们不再直接指定 `EXEC`，而是从 `$(BIN)` 和 `$(NAME)` 推导出来。现在 `main` 可执行文件会位于 `bin/main`。

除了跟踪库的 `.c` 文件，我还想把入口 `.c` 文件也记录到变量里：

```makefile title="Makefile"
BIN_SRCS = $(wildcard $(SRC)/*.c)
LIB_SRCS = $(wildcard $(SRC)/*/*.c)
```

现在可以用 `$(BIN_SRCS)` 区分入口源文件，用 `$(LIB_SRCS)` 区分库源文件。

接着修改 `patsubst` 那一行，并新增一行：

```makefile title="Makefile"
BINS = $(patsubst $(SRC)/%.c,$(BIN)/%,$(BIN_SRCS))
OBJS = $(patsubst $(SRC)/%.c,$(OBJ)/%.o,$(LIB_SRCS))
```

`BINS` 做的事情基本就是：取出所有 `BIN_SRCS`（目前只有 `src/main.c`），把模式 `src/%.c` 替换成 `bin/%`。于是 `src/main.c` 变成 `bin/main`。

`OBJS` 类似：取出所有 `LIB_SRCS`（比如 `src/vec/vec.c`），把 `src/%.c` 替换成 `obj/%.o`。这里的 `%` 可以跨越多层目录，所以 `src/vec/vec.c` 会变成 `obj/vec/vec.o`，因为 `%` 匹配了 `vec/vec`。

有了这些变量，就可以创建一些 `make` 规则了。

首先，`all` 规则现在可以表示：构建所有 `BINS`：

```makefile title="Makefile"
all: $(BINS)
```

目前只有一个文件 `src/main.c`，但如果以后直接在 `src` 下添加更多 `.c` 文件，它们会被视为入口文件并编译成可执行文件。

因为我们现在显式列出了源文件，所以不再需要 `VPATH = $(SRC)`。

接下来要更明确地写出如何把所有 `.o` 文件链接成最终二进制文件。

之前我们大量依赖 `make` 的隐式规则。但现在自定义程度已经足够高，必须把规则写清楚：

```makefile title="Makefile"
$(BINS): $(BIN)/%: $(OBJ)/%.o $(OBJS)
	@mkdir -p $(@D)
	$(CC) $^ -o $@
```

这里用到了之前没见过的语法，叫做*静态模式规则*。它的结构是：

```makefile
targets: target-pattern: prerequisites
```

它允许我们基于变量 `$(BINS)` 明确列出要生成哪些目标文件。每个目标会与*目标模式*匹配，提取出目标名的一部分，称为*词干*（stem）。然后把这个词干替换到每个带模式的前置依赖里（比如 `$(OBJ)/%.o`），得到真正的前置依赖名。

举个例子：目标 `bin/main` 与 `bin/%` 匹配，得到词干 `main`。把词干 `main` 代入模式 `obj/%.o`，得到前置依赖 `obj/main.o`。

这条规则的配方看起来很熟悉：先确保目标目录存在，然后把所有 `.o` 文件链接成最终的二进制可执行文件。

因为现在所有生成物都放在 `bin` 或 `obj` 目录里，`clean` 规则可以直接删除这两个目录：

```makefile
clean:
	$(RM) -r $(BIN) $(OBJ)
```

完整的 Makefile 现在是这样：

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

NAME = main
BIN = bin
OBJ = obj
SRC = src

EXEC = $(BIN)/$(NAME)

BIN_SRCS = $(wildcard $(SRC)/*.c)
LIB_SRCS = $(wildcard $(SRC)/*/*.c)

BINS = $(patsubst $(SRC)/%.c,$(BIN)/%,$(BIN_SRCS))
OBJS = $(patsubst $(SRC)/%.c,$(OBJ)/%.o,$(LIB_SRCS))

all: $(BINS)

$(BINS): $(BIN)/%: $(OBJ)/%.o $(OBJS)
	@mkdir -p $(@D)
	$(CC) $^ -o $@

$(OBJ)/%.o: $(SRC)/%.c
	@mkdir -p $(@D)
	$(CC) $(CFLAGS) -c $< -o $@

run: $(EXEC)
	./$(EXEC)

watch:
	find $(SRC) -type f | entr -c make run

clean:
	$(RM) -r $(BIN) $(OBJ)

.PHONY: all run watch clean
```

运行 `make`，符合预期：

```console title="终端"
% make
cc -Wall -Wextra -c src/main.c -o obj/main.o
cc -Wall -Wextra -c src/rng/rng.c -o obj/rng/rng.o
cc -Wall -Wextra -c src/vec/vec.c -o obj/vec/vec.o
cc obj/main.o obj/rng/rng.o obj/vec/vec.o -o bin/main
```

首先把三个源文件编译成目标文件，然后把它们链接成最终可执行文件。但 `.d` 文件呢？

我们还没处理它们——*暂时*还没有。我们只是先搭好这个基础，才能对所有文件做模式匹配。现在补上最后几块。

我们会为每个 `.c` 文件生成一个 `.d` 文件，所以先创建一个包含所有 `.c` 文件的列表 `ALL_SRCS`：

```makefile
ALL_SRCS = $(BIN_SRCS) $(LIB_SRCS)
```

这很简单，就是把 `$(BIN_SRCS)` 和 `$(LIB_SRCS)` 拼起来。

然后用它们再做一次 `patsubst`，得到 `.d` 文件列表，存进 `DEPS`：

```makefile
DEPS = $(patsubst $(SRC)/%.c,$(OBJ)/%.d,$(ALL_SRCS))
```

替换方式和 `.o` 文件完全一样，只是扩展名变成 `.d`。因为依赖文件会和对应的目标文件一起放在 `obj` 目录下。

接下来要告诉编译器真正生成这些 `.d` 文件。只列出列表没有用，它只是方便后面导入。

我们只需要在 `.o` 编译规则里加上 `-MMD` 参数：

```makefile
$(OBJ)/%.o: $(SRC)/%.c
	@mkdir -p $(@D)
	$(CC) $(CFLAGS) -MMD -c $< -o $@
```

现在会生成 `.d` 文件了。运行 `make`，然后查看 `obj` 目录就能看到：

```
├── Makefile
├── bin
│   └── main
├── obj
│   ├── main.d
│   ├── main.o
│   ├── rng
│   │   ├── rng.d
│   │   └── rng.o
│   └── vec
│       ├── vec.d
│       └── vec.o
└── src
    ├── main.c
    ├── rng
    │   ├── rng.c
    │   └── rng.h
    └── vec
        ├── vec.c
        └── vec.h
```

现在可以用下面的语法把它们包含进 Makefile：

```makefile
-include $(DEPS)
```

这就是我们创建 `$(DEPS)` 变量的原因。

这里使用 `-include` 而不是 `include`。这样当某个 `.d` 文件还不存在时，会被静默忽略。如果使用 `include`，可能会遇到这种情况：

```console title="终端"
% make
Makefile:37: obj/main.d: No such file or directory
Makefile:37: obj/rng/rng.d: No such file or directory
Makefile:37: obj/vec/vec.d: No such file or directory
make: *** No rule to make target `obj/vec/vec.d'.  Stop.
```

现在，见证奇迹的时刻：我们可以用 `make` 构建一切了：

```console title="终端"
% make
cc -Wall -Wextra -MMD -c src/main.c -o obj/main.o
cc -Wall -Wextra -MMD -c src/rng/rng.c -o obj/rng/rng.o
cc -Wall -Wextra -MMD -c src/vec/vec.c -o obj/vec/vec.o
cc obj/main.o obj/rng/rng.o obj/vec/vec.o -o bin/main
```

当我们修改某个头文件时，`make` 也知道需要重新编译：

```console title="终端"
% touch src/rng/rng.h
% make
cc -Wall -Wextra -MMD -c src/main.c -o obj/main.o
cc -Wall -Wextra -MMD -c src/rng/rng.c -o obj/rng/rng.o
cc obj/main.o obj/rng/rng.o obj/vec/vec.o -o bin/main
```

它重新编译了 `src/main.c` 和 `src/rng/rng.c`，因为这两个文件都包含了 `src/rng/rng.h`。

我们的 `watch` 规则现在也能正常工作了。它本来就会在 `src` 目录内任何文件变化时运行 `make run`，所以之前也已经能用。但现在如果修改的是 `.h` 文件，也会触发 `entr` 并正确重新编译。

结束之前再做几个小调整。

如果你的构建需要链接器参数，惯例是把它们拆成两个变量。`LDFLAGS` 存放链接选项，比如 `-L/opt/lib`，放在目标文件*之前*；`LDLIBS` 存放库本身，比如 `-lm`，放在目标文件*之后*，因为链接器会按照看到符号的顺序解析它们。`make` 自己的隐式链接规则也遵循同样的顺序：

```makefile
$(BINS): $(BIN)/%: $(OBJ)/%.o $(OBJS)
	@mkdir -p $(@D)
	$(CC) $(LDFLAGS) $^ $(LDLIBS) -o $@
```

我们还可以简化 `run` 目标：

```makefile
run: $(EXEC)
	$<
```

这完全是可选的，但魔法变量 `$<` 指向第一个前置依赖，也就是 `$(EXEC)`，即 `bin/main`。于是 `bin/main` 会被当作命令执行，从而运行主程序。

---

就这样，我们的 Makefile 完成了！

```makefile title="Makefile"
CFLAGS = -Wall -Wextra

NAME = main
BIN = bin
OBJ = obj
SRC = src

EXEC = $(BIN)/$(NAME)

BIN_SRCS = $(wildcard $(SRC)/*.c)
LIB_SRCS = $(wildcard $(SRC)/*/*.c)
ALL_SRCS = $(BIN_SRCS) $(LIB_SRCS)

BINS = $(patsubst $(SRC)/%.c,$(BIN)/%,$(BIN_SRCS))
OBJS = $(patsubst $(SRC)/%.c,$(OBJ)/%.o,$(LIB_SRCS))
DEPS = $(patsubst $(SRC)/%.c,$(OBJ)/%.d,$(ALL_SRCS))

all: $(BINS)

$(BINS): $(BIN)/%: $(OBJ)/%.o $(OBJS)
	@mkdir -p $(@D)
	$(CC) $(LDFLAGS) $^ $(LDLIBS) -o $@

$(OBJ)/%.o: $(SRC)/%.c
	@mkdir -p $(@D)
	$(CC) $(CFLAGS) -MMD -c $< -o $@

run: $(EXEC)
	$<

watch:
	find $(SRC) -type f | entr -c make run

clean:
	$(RM) -r $(BIN) $(OBJ)

-include $(DEPS)

.PHONY: all run watch clean
```

现在我们可以：

- 用 `make` 自动编译所有内容
- 用 `make run` 编译并运行
- 用 `make watch` 在编辑后自动重新编译并运行
- 用 `make clean` 清理构建产物

而且 Makefile 会自动发现我们的源文件。

感谢阅读。希望这篇文章能给你一点勇气，走进自己的代码库，从零写一个 Makefile，把那些重复的命令自动化掉。

---

**转载信息**：原文 [The 7 levels of highly effective Makefiles](https://vanderoost.github.io/articles/2026/08/05/levels-of-effective-makefile-cheatsheet/) by Richard van der Oost，MIT License。中文翻译已获作者授权，转载请注明出处。

