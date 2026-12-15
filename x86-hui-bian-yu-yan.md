# x86 汇编语言

- 原文：[x86 Assembly Language Programming](https://docs.freebsd.org/en/articles/x86-assembly/)

## 摘要

本文是关于用 x86 汇编语言为 FreeBSD 编写程序的教程。文章从工具与系统调用入手，逐步讲解过滤器、缓冲输入输出、命令行参数、环境变量、文件处理与 FPU 编程，并给出可直接汇编运行的完整示例。

*本文由 G. Adam Stanislav 于 2001 年撰写，由 mhorne 于 2026 年调整。*

> **注意**
>
> 本文内容属于历史资料。

## 1. 概要

在 UNIX® 下进行汇编语言编程，相关资料极为缺乏。人们普遍认为没有人会愿意使用它，因为各种 UNIX 系统运行在不同的微处理器上，所以为了可移植性，一切都应该用 C 编写。

实际上，C 的可移植性在很大程度上只是个神话。即便把 C 程序从一个 UNIX 移植到另一个 UNIX，也需要修改，无论两者各自运行在什么处理器上。通常，这样的程序里充斥着依赖编译目标系统的条件语句。

即便我们相信所有的 UNIX 软件都应该用 C 或其他高级语言编写，我们仍然需要汇编语言程序员：C 库中访问内核的那部分代码，还能由谁来写呢？

在本文中，我将向你展示如何用汇编语言编写 UNIX 程序，具体来说是 FreeBSD 下的程序。

本文不讲解汇编语言的基础知识。这方面的资料已经足够多（汇编语言的完整在线课程，可参阅 Randall Hyde 的 [The Art of Assembly Language](https://www.randallhyde.com/books/#Bookshelf)；如果你更喜欢纸质书，可以看看 Jeff Duntemann 的 Assembly Language Step-by-Step，ISBN: 0471375233）。不过，读完本文之后，任何汇编语言程序员都能快速高效地为 FreeBSD 编写程序。

版权所有 © 2000-2001 G. Adam Stanislav。保留所有权利。

## 2. 工具

### 2.1. 汇编器

汇编语言编程最重要的工具是汇编器，也就是把汇编语言代码转换为机器语言的软件。FreeBSD 上有两种截然不同的汇编器。

第一种是 GNU [as(1)](https://man.freebsd.org/cgi/man.cgi?query=as&sektion=1&format=html)（`devel/binutils`），它使用传统的 UNIX 汇编语言语法。或者，你也可以使用 [clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html)，它是 GNU 汇编器的兼容替代品，随系统一起提供。

另一种是 [nasm(1)](https://man.freebsd.org/cgi/man.cgi?query=nasm&sektion=1&format=html)（`devel/nasm`）。这种汇编器使用 Intel 语法，其主要优势是能为多种操作系统汇编代码。

本文使用 nasm 语法，因为大多数从其他操作系统来到 FreeBSD 的汇编语言程序员会觉得它更容易理解。而且，坦白地说，这也是我习惯的语法。

### 2.2. 链接器

汇编器的输出与任何编译器的输出一样，需要经过链接才能形成可执行文件。

FreeBSD 自带标准的 [ld(1)](https://man.freebsd.org/cgi/man.cgi?query=ld&sektion=1&format=html) 链接器。它既能处理用 GNU 汇编器汇编出的代码，也能处理用 nasm 汇编出的代码。

## 3. 系统调用

### 3.1. 默认调用约定

默认情况下，FreeBSD 内核使用 C 调用约定。此外，虽然内核是通过 `int 80h` 访问的，但这种约定假定程序会调用一个发出 `int 80h` 的函数，而不是直接发出 `int 80h`。

这种约定非常方便，也远优于 MS-DOS® 所用的 Microsoft® 约定。为什么？因为 UNIX 约定允许用任何语言编写的任何程序访问内核。

汇编语言程序同样可以做到这一点。例如，我们可以打开一个文件：

```asm
kernel:
	int	80h	; 调用内核
	ret

open:
	push	dword mode
	push	dword flags
	push	dword path
	mov	eax, 5
	call	kernel
	add	esp, byte 12
	ret
```

这是一种非常干净且可移植的编码方式。如果你需要把代码移植到使用不同中断或不同参数传递方式的 UNIX 系统，只需修改 kernel 过程即可。

但汇编语言程序员喜欢省下几个时钟周期。上面的例子需要一次 `call/ret` 组合。我们可以再多压入一个 dword 来消除它：

```asm
open:
	push	dword mode
	push	dword flags
	push	dword path
	mov	eax, 5
	push	eax		; 或任意其他 dword
	int	80h
	add	esp, byte 16
```

我们放进 `EAX` 的 `5` 标明要调用的内核函数，在这个例子中就是 `open`。

### 3.2. 替代调用约定

FreeBSD 是极为灵活的系统，它提供了其他调用内核的方式。不过要使用这些方式，系统必须安装 Linux® 模拟。

Linux 是类 UNIX 系统。然而它的内核采用与 MS-DOS 相同的系统调用约定，即在寄存器中传递参数。与 UNIX 约定一样，功能号放在 `EAX` 中。但参数不通过栈传递，而是放在 `EBX, ECX, EDX, ESI, EDI, EBP` 中：

```asm
open:
	mov	eax, 5
	mov	ebx, path
	mov	ecx, flags
	mov	edx, mode
	int	80h
```

与 UNIX® 的方式相比，这种约定有一个重大缺点，至少对汇编语言编程而言如此：每次发起内核调用，你都必须 `push` 这些寄存器，事后再 `pop` 回来。这让代码更臃肿、更慢。尽管如此，FreeBSD 仍把选择权交给你。

如果你确实选择了 Linux 约定，就必须让系统知道这一点。在程序汇编并链接之后，需要对可执行文件打标记：

```sh
% brandelf -t Linux filename
```

### 3.3. 该用哪种约定

如果你专门为 FreeBSD 编码，就应当始终使用 UNIX 约定：它更快，你可以把全局变量保存在寄存器中，不必给可执行文件打标记，也不会强迫目标系统安装 Linux 模拟包。

如果你想编写同时能在 Linux 上运行的可移植代码，大概仍然希望给 FreeBSD 用户尽可能高效的代码。在讲完基础知识之后，我会说明如何做到这一点。

### 3.4. 调用号

要告诉内核你正在调用哪个系统服务，就把它的编号放进 `EAX`。当然，你得先知道这个编号是多少。

#### 3.4.1. syscalls 文件

这些编号列在 `syscalls` 中。`locate syscalls` 会找到该文件的几种不同格式，它们都由 `syscalls.master` 自动生成。

默认 UNIX 调用约定的主文件位于 **/usr/src/sys/kern/syscalls.master**。如果你需要使用 Linux 模拟模式中实现的另一种约定，请阅读 **/usr/src/sys/i386/linux/syscalls.master**。

> **注意**
>
> FreeBSD 与 Linux 不仅使用不同的调用约定，有时还会为同一个函数使用不同的编号。

`syscalls.master` 描述了调用应当如何发起：

```sh
0	STD	NOHIDE	{ int nosys(void); } syscall nosys_args int
1	STD	NOHIDE	{ void exit(int rval); } exit rexit_args void
2	STD	POSIX	{ int fork(void); }
3	STD	POSIX	{ ssize_t read(int fd, void *buf, size_t nbyte); }
4	STD	POSIX	{ ssize_t write(int fd, const void *buf, size_t nbyte); }
5	STD	POSIX	{ int open(char *path, int flags, int mode); }
6	STD	POSIX	{ int close(int fd); }
etc...
```

最左一列告诉我们该把哪个编号放进 `EAX`。

最右一列告诉我们该 `push` 哪些参数。参数是_从右到左_`push` 的。

例如，要 `open` 一个文件，我们需要先 `push` `mode`，再 `push` `flags`，最后 `push` 存放 `path` 的地址。
## 4. 返回值

如果系统调用不返回某种值，它在大多数时候就没有什么用：打开文件的文件描述符、读入缓冲区的字节数、系统时间，等等。

此外，系统还需要在出错时通知我们：文件不存在、系统资源耗尽、我们传入了无效参数，等等。

### 4.1. 手册页

在 UNIX 系统上，查找各类系统调用信息的传统去处是手册页。FreeBSD 在第 2 节描述系统调用，有时也在第 3 节。

例如，[open(2)](https://man.freebsd.org/cgi/man.cgi?query=open&sektion=2&format=html) 是这样说的：

> 若成功，`open()` 返回一个非负整数，称为文件描述符。失败时返回 `-1`，并设置 `errno` 以指明错误。

初到 UNIX 与 FreeBSD 的汇编语言程序员，立刻会提出那个令人困惑的问题：`errno` 在哪里，我怎样才能访问它？

> **注意**
>
> 手册页中给出的信息针对的是 C 程序。汇编语言程序员还需要额外的信息。

### 4.2. 返回值在哪里

遗憾的是，这要看情况……对大多数系统调用来说，返回值在 `EAX` 中，但并非全都如此。第一次使用某个系统调用时，一条好的经验法则是先在 `EAX` 中找返回值。如果不在那里，你就需要进一步查证。

> **注意**
>
> 我只知道有一个系统调用把返回值放在 `EDX` 中：`SYS_fork`。我接触过的其他系统调用都用 `EAX`。不过我还没有把它们全部试过。

> **技巧**
>
> 如果你在这里或其他任何地方都找不到答案，就去研读 libc 源码，看看它是如何与内核交互的。

### 4.3. errno 在哪里

实际上，它哪儿也不在……

`errno` 属于 C 语言，而不属于 UNIX 内核。直接访问内核服务时，错误码在 `EAX` 中返回，而正常的返回值通常也放在同一个寄存器里。

这完全说得通。没有错误，就没有错误码；有错误，就没有返回值。一个寄存器足以装下其中任何一种。

### 4.4. 判断是否出错

使用标准 FreeBSD 调用约定时，成功时 `carry flag` 被清除，失败时被置位。

使用 Linux 模拟模式时，成功时 `EAX` 中的有符号值为非负，并且包含返回值。出错时该值为负，即 `-errno`。

## 5. 编写可移植代码

可移植性通常不是汇编语言的长处。不过，为不同平台编写汇编语言程序仍然是可行的，尤其是在使用 nasm 时。我写过一些汇编语言库，它们可以被汇编到 Windows® 与 FreeBSD 这样截然不同的操作系统上。

如果你只是想让代码运行在两个虽然不同、但基于相似体系结构的平台上，那就更可行了。

例如，FreeBSD 是 UNIX，Linux 是类 UNIX。我只提到了两者之间的三处差异（从汇编语言程序员的角度看）：调用约定、函数编号以及返回值的方式。

### 5.1. 处理函数编号

在许多情况下，函数编号是相同的。不过，即便不同，处理起来也很容易：不要在代码中使用数字，而使用常量，并按目标体系结构以不同方式声明这些常量：

```asm
%ifdef	LINUX
%define	SYS_execve	11
%else
%define	SYS_execve	59
%endif
```

### 5.2. 处理调用约定

调用约定与返回值（`errno` 问题）都可以用宏来解决：

```asm
%ifdef	LINUX

%macro	system	0
	call	kernel
%endmacro

align 4
kernel:
	push	ebx
	push	ecx
	push	edx
	push	esi
	push	edi
	push	ebp

	mov	ebx, [esp+32]
	mov	ecx, [esp+36]
	mov	edx, [esp+40]
	mov	esi, [esp+44]
	mov	ebp, [esp+48]
	int	80h

	pop	ebp
	pop	edi
	pop	esi
	pop	edx
	pop	ecx
	pop	ebx

	or	eax, eax
	js	.errno
	clc
	ret

.errno:
	neg	eax
	stc
	ret

%else

%macro	system	0
	int	80h
%endmacro

%endif
```

### 5.3. 处理其他可移植性问题

上述方案可以应对在 FreeBSD 与 Linux 之间编写可移植代码的大多数情况。不过，有些内核服务的差异更为深刻。

遇到这种情况，你就需要为这些特定的系统调用编写两套不同的处理程序，并使用条件汇编。幸运的是，你的大部分代码并不调用内核，所以通常只需在代码中放少量这样的条件汇编段。

### 5.4. 使用库

你可以干脆把系统调用写成一个库，从而在主代码中完全避开可移植性问题。为 FreeBSD 建一个库，为 Linux 建另一个，再为更多操作系统各建一个。

在库中，为每个系统调用写一个独立的函数（如果你偏爱传统汇编语言术语，也可以叫过程）。参数按 C 调用约定传递，但调用号仍然用 `EAX` 传入。这样，你的 FreeBSD 库就可以非常简单，因为许多看似不同的函数不过是同一段代码上的不同标号：

```asm
sys.open:
sys.close:
[etc...]
	int	80h
	ret
```

你的 Linux 库则需要更多不同的函数。不过即便在这里，你也可以把参数个数相同的系统调用归到一组：

```asm
sys.exit:
sys.close:
[etc... one-parameter functions]
	push	ebx
	mov	ebx, [esp+12]
	int	80h
	pop	ebx
	jmp	sys.return

...

sys.return:
	or	eax, eax
	js	sys.err
	clc
	ret

sys.err:
	neg	eax
	stc
	ret
```

库的方式起初可能显得不方便，因为它要求你额外生成一个供代码依赖的文件。但它有很多好处：首先，你只需写一次，就能用于所有程序。你甚至可以让其他汇编语言程序员使用它，或者反过来用别人写好的库。而库最大的好处或许是，只要另写一个新库，你的代码就能被移植到其他系统上，甚至不必由你亲自移植，也无需改动代码本身。

如果你不喜欢使用库，至少可以把所有系统调用放进一个单独的汇编语言文件，再与主程序链接。同样，移植者只需创建一个新的目标文件与你的主程序链接即可。

### 5.5. 使用包含文件

如果你以源码形式（或随源码）发布软件，可以用宏，并把宏放在一个单独的文件里，然后在代码中包含它。

移植你的软件的人只需写一个新的包含文件。既不需要库，也不需要外部目标文件，而你的代码不必做任何编辑就能移植。

> **注意**
>
> 这是我们在本文中一直采用的办法。我们把包含文件命名为 `system.inc`，并在处理新的系统调用时不断向其添加内容。

我们可以从声明标准文件描述符开始编写 `system.inc`：

```asm
%define	stdin	0
%define	stdout	1
%define	stderr	2
```

接着，为每个系统调用创建一个符号名：

```asm
%define	SYS_nosys	0
%define	SYS_exit	1
%define	SYS_fork	2
%define	SYS_read	3
%define	SYS_write	4
; [etc...]
```

我们再添加一个短小的非全局过程，名字取得很长，以免在代码中意外重名：

```asm
section	.text
align 4
access.the.bsd.kernel:
	int	80h
	ret
```

再创建一个只接受一个参数的宏，参数就是系统调用号：

```asm
%macro	system	1
	mov	eax, %1
	call	access.the.bsd.kernel
%endmacro
```

最后，为每个系统调用创建宏。这些宏不接受参数。

```asm
%macro	sys.exit	0
	system	SYS_exit
%endmacro

%macro	sys.fork	0
	system	SYS_fork
%endmacro

%macro	sys.read	0
	system	SYS_read
%endmacro

%macro	sys.write	0
	system	SYS_write
%endmacro

; [etc...]
```

动手吧，把它输入编辑器并保存为 `system.inc`。随着我们讨论更多系统调用，会不断向其中添加内容。

## 6. 第一个程序

现在可以着手我们的第一个程序了，那个必不可少的 Hello, World!

```asm
	%include	'system.inc'

	section	.data
	hello	db	'Hello, World!', 0Ah
	hbytes	equ	$-hello

	section	.text
	global	_start
_start:
	push	dword hbytes
	push	dword hello
	push	dword stdout
	sys.write

	push	dword 0
	sys.exit
```

它的工作方式如下：第 1 行包含 `system.inc` 中的定义、宏和代码。

第 3 至 5 行是数据：第 3 行开始数据段。第 4 行包含字符串 “Hello, World!” 以及其后的换行符（`0Ah`）。第 5 行创建一个常量，内容是第 4 行字符串的字节长度。

第 7 至 16 行是代码。注意 FreeBSD 的可执行文件使用 _elf_ 文件格式，这要求每个程序都从标号为 `_start` 的位置开始（更准确地说，是链接器如此期望）。这个标号必须是全局的。

第 10 至 13 行请求系统把 `hello` 字符串的 `hbytes` 个字节写入 `stdout`。

第 15 至 16 行请求系统以返回值 `0` 结束程序。`SYS_exit` 系统调用永不返回，所以代码到此为止。

> **注意**
>
> 如果你是带着 MS-DOS 汇编语言背景来到 UNIX 的，你可能习惯于直接写视频硬件。在 FreeBSD 或任何其他 UNIX 变体中，你永远不必为此操心。就你而言，你只是在写一个名为 `stdout` 的文件。它可能是视频屏幕，也可能是 telnet 终端、实际文件，甚至是另一个程序的输入。到底是哪一个，由系统去判断。

### 6.1. 汇编代码

在编辑器中输入代码，保存到名为 `hello.asm` 的文件中。你还需要 `devel/nasm` 来汇编它。

现在可以汇编、链接并运行这段代码了：

```sh
% nasm -f elf hello.asm
% ld -s -o hello hello.o
% ./hello
Hello, World!
%
```

## 7. 编写 UNIX 过滤器

UNIX 应用的一种常见类型是过滤器——一种从 `stdin` 读取数据，以某种方式处理后把结果写入 `stdout` 的程序。

本章我们将开发一个简单的过滤器，并学习如何从 `stdin` 读取、向 `stdout` 写入。这个过滤器把输入的每个字节转换成十六进制数，并在其后跟一个空格。

```asm
%include	'system.inc'

section	.data
hex	db	'0123456789ABCDEF'
buffer	db	0, 0, ' '

section	.text
global	_start
_start:
	; 从 stdin 读取一个字节
	push	dword 1
	push	dword buffer
	push	dword stdin
	sys.read
	add	esp, byte 12
	or	eax, eax
	je	.done

	; 将其转换为十六进制
	movzx	eax, byte [buffer]
	mov	edx, eax
	shr	dl, 4
	mov	dl, [hex+edx]
	mov	[buffer], dl
	and	al, 0Fh
	mov	al, [hex+eax]
	mov	[buffer+1], al

	; 打印出来
	push	dword 3
	push	dword buffer
	push	dword stdout
	sys.write
	add	esp, byte 12
	jmp	short _start

.done:
	push	dword 0
	sys.exit
```

在数据段中我们创建了一个名为 `hex` 的数组。它按升序包含 16 个十六进制数字。数组后面跟着一个缓冲区，我们既用它存放输入，也用它存放输出。缓冲区的前两个字节初始化为 `0`。两个十六进制数字就写在这里（第一个字节同时也是读取输入的地方）。第三个字节是一个空格。

代码段由四部分组成：读取字节、转换为十六进制数、写出结果，最后退出程序。

为了读取字节，我们请求系统从 `stdin` 读取一个字节，并存放到 `buffer` 的第一个字节中。系统在 `EAX` 中返回读取的字节数。只要还有数据到来，这个值就是 `1`；当没有更多输入数据时则是 `0`。因此我们检查 `EAX` 的值。如果是 `0`，就跳到 `.done`，否则继续。

> **注意**
>
> 为简单起见，这里忽略了出错的可能。

十六进制转换把字节从 `buffer` 读入 `EAX`，或者实际上只是读入 `AL`，同时把 `EAX` 其余位清零。我们还把这个字节复制到 `EDX`，因为需要把高四位（半字节）与低四位分开转换。结果存放在缓冲区的前两个字节中。

接着，我们请求系统把缓冲区的三个字节，即两个十六进制数字和空格，写入 `stdout`。然后跳回程序开头，处理下一个字节。

一旦输入耗尽，我们就请求系统退出程序并返回零，这是表示程序成功执行的传统取值。

动手吧，把代码保存到名为 `hex.asm` 的文件中，然后输入以下命令（`^D` 表示按住控制键再按 `D`）：

```sh
% nasm -f elf hex.asm
% ld -s -o hex hex.o
% ./hex
Hello, World!
48 65 6C 6C 6F 2C 20 57 6F 72 6C 64 21 0A Here I come!
48 65 72 65 20 49 20 63 6F 6D 65 21 0A ^D %
```

> **注意**
>
> 如果你是带着 MS-DOS 背景迁移到 UNIX 的，可能会奇怪为什么每行都以 `0A` 而不是 `0D 0A` 结束。这是因为 UNIX 不使用 CR/LF 约定，而使用“换行”约定，其十六进制值是 `0A`。

还能改进吗？可以，其中之一是：现在的输出有点令人困惑，因为一旦转换完一行文本，我们的输入就不再从行首开始了。我们可以修改程序，让它在每个 `0A` 之后打印换行而不是空格：

```asm
%include	'system.inc'

section	.data
hex	db	'0123456789ABCDEF'
buffer	db	0, 0, ' '

section	.text
global	_start
_start:
	mov	cl, ' '

.loop:
	; 从 stdin 读取一个字节
	push	dword 1
	push	dword buffer
	push	dword stdin
	sys.read
	add	esp, byte 12
	or	eax, eax
	je	.done

	; 将其转换为十六进制
	movzx	eax, byte [buffer]
	mov	[buffer+2], cl
	cmp	al, 0Ah
	jne	.hex
	mov	[buffer+2], al

.hex:
	mov	edx, eax
	shr	dl, 4
	mov	dl, [hex+edx]
	mov	[buffer], dl
	and	al, 0Fh
	mov	al, [hex+eax]
	mov	[buffer+1], al

	; 打印出来
	push	dword 3
	push	dword buffer
	push	dword stdout
	sys.write
	add	esp, byte 12
	jmp	short .loop

.done:
	push	dword 0
	sys.exit
```

我们把空格存放在 `CL` 寄存器中。这样做是安全的，因为与 Microsoft Windows 不同，UNIX 系统调用不会修改任何不用于返回值的寄存器。

这意味着我们只需设置一次 `CL`。因此我们新增了标号 `.loop`，处理下一个字节时跳回这里，而不是跳到 `_start`。我们还新增了 `.hex` 标号，这样 `buffer` 的第三个字节既可以是空格，也可以是换行。

把 `hex.asm` 按上述改动更新后，输入：

```sh
% nasm -f elf hex.asm
% ld -s -o hex hex.o
% ./hex
Hello, World!
48 65 6C 6C 6F 2C 20 57 6F 72 6C 64 21 0A
Here I come!
48 65 72 65 20 49 20 63 6F 6D 65 21 0A
^D %
```

看起来好多了。但这段代码相当低效！我们对每一个字节都要发起两次系统调用（一次读取，一次写出）。
## 8. 缓冲输入与输出

通过为输入和输出加缓冲，可以提高代码效率。我们创建一个输入缓冲区，一次读取一整串字节，然后逐个从缓冲区中取出。

我们还创建一个输出缓冲区。输出先存放在其中，直到它装满。这时我们请求内核把缓冲区的内容写入 `stdout`。

当输入耗尽时程序结束。但我们仍需要最后一次请求内核把输出缓冲区的内容写入 `stdout`，否则部分输出会进入输出缓冲区却始终没有发出。别忘记这一点，否则你会纳闷输出为什么少了一部分。

```asm
%include	'system.inc'

%define	BUFSIZE	2048

section	.data
hex	db	'0123456789ABCDEF'

section .bss
ibuffer	resb	BUFSIZE
obuffer	resb	BUFSIZE

section	.text
global	_start
_start:
	sub	eax, eax
	sub	ebx, ebx
	sub	ecx, ecx
	mov	edi, obuffer

.loop:
	; 从 stdin 读取一个字节
	call	getchar

	; 将其转换为十六进制
	mov	dl, al
	shr	al, 4
	mov	al, [hex+eax]
	call	putchar

	mov	al, dl
	and	al, 0Fh
	mov	al, [hex+eax]
	call	putchar

	mov	al, ' '
	cmp	dl, 0Ah
	jne	.put
	mov	al, dl

.put:
	call	putchar
	jmp	short .loop

align 4
getchar:
	or	ebx, ebx
	jne	.fetch

	call	read

.fetch:
	lodsb
	dec	ebx
	ret

read:
	push	dword BUFSIZE
	mov	esi, ibuffer
	push	esi
	push	dword stdin
	sys.read
	add	esp, byte 12
	mov	ebx, eax
	or	eax, eax
	je	.done
	sub	eax, eax
	ret

align 4
.done:
	call	write		; 刷出输出缓冲区
	push	dword 0
	sys.exit

align 4
putchar:
	stosb
	inc	ecx
	cmp	ecx, BUFSIZE
	je	write
	ret

align 4
write:
	sub	edi, ecx	; 缓冲区起始位置
	push	ecx
	push	edi
	push	dword stdout
	sys.write
	add	esp, byte 12
	sub	eax, eax
	sub	ecx, ecx	; 缓冲区现在为空
	ret
```

现在源码中多出第三个段，名为 `.bss`。这个段不会被包含在可执行文件中，因此无法初始化。我们用 `resb` 而不是 `db`。它只是按请求的大小预留未初始化的内存供我们使用。

我们利用了系统不修改寄存器这一点：把原本必须作为全局变量存放在 `.data` 段中的东西放进寄存器。这也正是 UNIX 在栈上传递系统调用参数的约定优于 Microsoft 在寄存器中传递参数的约定的原因：寄存器可以留给我们自己使用。

我们用 `EDI` 和 `ESI` 作为指向下一个待读写字节的指针。用 `EBX` 和 `ECX` 记录两个缓冲区中的字节数，这样就知道何时把输出交给系统、何时从系统再读入输入。

看看现在的运行结果：

```sh
% nasm -f elf hex.asm
% ld -s -o hex hex.o
% ./hex
Hello, World!
Here I come!
48 65 6C 6C 6F 2C 20 57 6F 72 6C 64 21 0A
48 65 72 65 20 49 20 63 6F 6D 65 21 0A
^D %
```

与你的预期不符？直到按下 `^D`，程序才打印输出。这很容易修正：插入三行代码，每次把换行转换成 `0A` 时就把输出刷出。我用 > 标记了这三行（不要把 > 复制进 `hex.asm`）。

```asm
%include	'system.inc'

%define	BUFSIZE	2048

section	.data
hex	db	'0123456789ABCDEF'

section .bss
ibuffer	resb	BUFSIZE
obuffer	resb	BUFSIZE

section	.text
global	_start
_start:
	sub	eax, eax
	sub	ebx, ebx
	sub	ecx, ecx
	mov	edi, obuffer

.loop:
	; 从 stdin 读取一个字节
	call	getchar

	; 将其转换为十六进制
	mov	dl, al
	shr	al, 4
	mov	al, [hex+eax]
	call	putchar

	mov	al, dl
	and	al, 0Fh
	mov	al, [hex+eax]
	call	putchar

	mov	al, ' '
	cmp	dl, 0Ah
	jne	.put
	mov	al, dl

.put:
	call	putchar
>	cmp	al, 0Ah
>	jne	.loop
>	call	write
	jmp	short .loop

align 4
getchar:
	or	ebx, ebx
	jne	.fetch

	call	read

.fetch:
	lodsb
	dec	ebx
	ret

read:
	push	dword BUFSIZE
	mov	esi, ibuffer
	push	esi
	push	dword stdin
	sys.read
	add	esp, byte 12
	mov	ebx, eax
	or	eax, eax
	je	.done
	sub	eax, eax
	ret

align 4
.done:
	call	write		; 刷出输出缓冲区
	push	dword 0
	sys.exit

align 4
putchar:
	stosb
	inc	ecx
	cmp	ecx, BUFSIZE
	je	write
	ret

align 4
write:
	sub	edi, ecx	; 缓冲区起始位置
	push	ecx
	push	edi
	push	dword stdout
	sys.write
	add	esp, byte 12
	sub	eax, eax
	sub	ecx, ecx	; 缓冲区现在为空
	ret
```

现在看看运行结果：

```sh
% nasm -f elf hex.asm
% ld -s -o hex hex.o
% ./hex
Hello, World!
48 65 6C 6C 6F 2C 20 57 6F 72 6C 64 21 0A
Here I come!
48 65 72 65 20 49 20 63 6F 6D 65 21 0A
^D %
```

对一个 644 字节的可执行文件来说，还算不错吧！

> **注意**
>
> 这种缓冲输入输出的做法仍潜藏危险。稍后讨论缓冲的阴暗面时，我会说明并修正它。

### 8.1. 如何把字符退回输入流

> **警告**
>
> 这可能是稍显进阶的话题，主要对熟悉编译原理的程序员有用。如果你愿意，可以跳到下一节，以后再读。

虽然我们的示例程序并不需要，但更复杂的过滤器常常需要向前多看几个字符。换句话说，它们可能需要看看下一个字符（甚至若干个字符）是什么。如果下一个字符具有某个特定值，它就属于当前正在处理的词元；否则就不属于。

例如，你可能在输入流中解析一个文本字符串（比如实现语言编译器时）：如果某个字符后面紧跟另一个字符，或者紧跟一个数字，它就属于你正在处理的词元。如果它后面是空白字符或其他值，那么它就不属于当前词元。

这就带来一个有趣的问题：如何把下一个字符退回输入流，以便稍后再次读取？

一种可能的解决办法是把它存入一个字符变量，再设置一个标志。我们可以修改 `getchar`，让它检查该标志；如果标志已置位，就从那个变量而不是输入缓冲区取出字节，并重置标志。但这样做当然会拖慢速度。

C 语言里有个 `ungetc()` 函数，专门用于此目的。有没有快速的办法在代码中实现它？我希望你先向上翻回去，看看 `getchar` 过程，看能否在读下一段之前找到一个漂亮又快速的解法。然后再回到这里，对比我的解法。

把字符退回输入流的关键，在于我们最初是如何取得字符的：

首先我们通过测试 `EBX` 的值检查缓冲区是否为空。如果为零，就调用 `read` 过程。

如果确实有可用字符，我们就使用 `lodsb`，然后把 `EBX` 的值减一。`lodsb` 指令的效果等同于：

```asm
mov	al, [esi]
	inc	esi
```

我们取出的字节会一直留在缓冲区里，直到下一次调用 `read`。我们不知道那会发生在什么时候，但可以确定它不会早于下一次调用 `getchar`。因此，要把最近读到的字节“退回”输入流，只需减小 `ESI` 的值、增大 `EBX` 的值：

```asm
ungetc:
	dec	esi
	inc	ebx
	ret
```

但要小心！如果我们的向前查看最多只有一个字符，这样做绝对安全。如果我们要检查不止一个即将到来的字符，并连续多次调用 `ungetc`，大多数情况下它能工作，但并非总是如此（而且很难调试）。为什么？

因为只要 `getchar` 不需要调用 `read`，先前读入的所有字节都还在缓冲区里，我们的 `ungetc` 就不会出问题。可一旦 `getchar` 调用了 `read`，缓冲区的内容就变了。

我们始终可以信赖 `ungetc` 对刚用 `getchar` 读到的那个字符有效，但对更早读到的字符则不能保证。

如果你的程序需要向前读取多于一个字节，至少有两条路可选：

如果可能，修改程序，使它只向前读取一个字节。这是最简单的方案。

如果这条路走不通，先确定程序一次最多需要把多少个字符退回输入流。把这个数字稍微放大一点以求稳妥，最好取 16 的倍数，这样对齐得比较整齐。然后修改代码的 `.bss` 段，在输入缓冲区紧前面创建一个小“备用”缓冲区，大致如下：

```asm
section	.bss
	resb	16	; 或者你算出的其他数值
ibuffer	resb	BUFSIZE
obuffer	resb	BUFSIZE
```

你还需要修改 `ungetc`，通过 `AL` 传入要退回的字节值：

```asm
ungetc:
	dec	esi
	inc	ebx
	mov	[esi], al
	ret
```

经过这样的修改，你可以安全地连续调用 `ungetc` 达 17 次（第一次调用仍落在缓冲区之内，其余 16 次可能落在缓冲区，也可能落在那块“备用”区域）。

## 9. 命令行参数

如果我们的 hex 程序能从命令行读取输入文件和输出文件的名称，也就是能处理命令行参数，它会更有用。可……它们在哪儿？

UNIX 系统在启动程序之前，会先把一些数据 `push` 到栈上，然后跳到程序的 `_start` 标号处。是的，我说的是跳转，不是调用。这意味着可以通过读取 `[esp+offset]` 或简单地 `pop` 来访问这些数据。

栈顶的值是命令行参数的个数。传统上它被称为 `argc`，即“argument count”（参数个数）。

紧接着是各个命令行参数，共 `argc` 个。它们通常被称为 `argv`，即“argument value(s)”（参数值）。也就是说，我们得到 `argv[0]`、`argv[1]`、`...`、`argv[argc-1]`。这些并不是参数本身，而是指向参数的指针，即参数在内存中的地址。参数本身是以 NUL 结尾的字符串。

`argv` 列表之后是一个 NULL 指针，也就是一个 `0`。后面还有别的东西，但就目前的目的而言，这些已经够了。

> **注意**
>
> 如果你来自 MS-DOS 编程环境，最主要的差别是每个参数都放在单独的字符串里。第二个差别是参数的个数实际上没有上限。

有了这些知识，我们几乎可以写出下一版 `hex.asm` 了。不过首先，需要在 `system.inc` 中添加几行：

首先，在系统调用号列表中加入两个新条目：

```asm
%define	SYS_open	5
%define	SYS_close	6
```

然后在文件末尾添加两个新宏：

```asm
%macro	sys.open	0
	system	SYS_open
%endmacro

%macro	sys.close	0
	system	SYS_close
%endmacro
```

下面就是修改后的源码：

```asm
%include	'system.inc'

%define	BUFSIZE	2048

section	.data
fd.in	dd	stdin
fd.out	dd	stdout
hex	db	'0123456789ABCDEF'

section .bss
ibuffer	resb	BUFSIZE
obuffer	resb	BUFSIZE

section	.text
align 4
err:
	push	dword 1		; 返回失败
	sys.exit

align 4
global	_start
_start:
	add	esp, byte 8	; 丢弃 argc 和 argv[0]

	pop	ecx
	jecxz	.init		; 没有更多参数

	; ECX 保存输入文件的路径
	push	dword 0		; O_RDONLY
	push	ecx
	sys.open
	jc	err		; 打开失败

	add	esp, byte 8
	mov	[fd.in], eax

	pop	ecx
	jecxz	.init		; 没有更多参数

	; ECX 保存输出文件的路径
	push	dword 420	; 文件模式（八进制 644）
	push	dword 0200h | 0400h | 01h
	; O_CREAT | O_TRUNC | O_WRONLY
	push	ecx
	sys.open
	jc	err

	add	esp, byte 12
	mov	[fd.out], eax

.init:
	sub	eax, eax
	sub	ebx, ebx
	sub	ecx, ecx
	mov	edi, obuffer

.loop:
	; 从输入文件或 stdin 读取一个字节
	call	getchar

	; 将其转换为十六进制
	mov	dl, al
	shr	al, 4
	mov	al, [hex+eax]
	call	putchar

	mov	al, dl
	and	al, 0Fh
	mov	al, [hex+eax]
	call	putchar

	mov	al, ' '
	cmp	dl, 0Ah
	jne	.put
	mov	al, dl

.put:
	call	putchar
	cmp	al, dl
	jne	.loop
	call	write
	jmp	short .loop

align 4
getchar:
	or	ebx, ebx
	jne	.fetch

	call	read

.fetch:
	lodsb
	dec	ebx
	ret

read:
	push	dword BUFSIZE
	mov	esi, ibuffer
	push	esi
	push	dword [fd.in]
	sys.read
	add	esp, byte 12
	mov	ebx, eax
	or	eax, eax
	je	.done
	sub	eax, eax
	ret

align 4
.done:
	call	write		; 刷出输出缓冲区

	; 关闭文件
	push	dword [fd.in]
	sys.close

	push	dword [fd.out]
	sys.close

	; 返回成功
	push	dword 0
	sys.exit

align 4
putchar:
	stosb
	inc	ecx
	cmp	ecx, BUFSIZE
	je	write
	ret

align 4
write:
	sub	edi, ecx	; 缓冲区起始位置
	push	ecx
	push	edi
	push	dword [fd.out]
	sys.write
	add	esp, byte 12
	sub	eax, eax
	sub	ecx, ecx	; 缓冲区现在为空
	ret
```

现在 `.data` 段多了两个变量：`fd.in` 和 `fd.out`。我们在这里存放输入文件和输出文件的描述符。

在 `.text` 段中，我们把对 `stdin` 和 `stdout` 的引用替换成了 `[fd.in]` 和 `[fd.out]`。

`.text` 段现在以一个简单的错误处理程序开头，它除了以返回值 `1` 退出程序之外什么也不做。错误处理程序放在 `_start` 之前，这样它离出错地点就不远。

自然地，程序执行仍然从 `_start` 开始。首先，我们从栈上移除 `argc` 和 `argv[0]`：它们（至少在这个程序里）对我们没有兴趣。

我们把 `argv[1]` 弹出到 `ECX`。这个寄存器特别适合存放指针，因为我们可以用 `jecxz` 来处理 NULL 指针。如果 `argv[1]` 不是 NULL，就尝试打开第一个参数指定的文件。否则，就按原来的方式继续：从 `stdin` 读取，向 `stdout` 写入。如果打开输入文件失败（例如它不存在），我们就跳到错误处理程序并退出。

如果一切顺利，我们再检查第二个参数。如果它存在，就打开输出文件。否则把输出发送到 `stdout`。如果打开输出文件失败（例如它存在但我们没有写权限），同样跳到错误处理程序。

其余代码与之前相同，只是退出前会关闭输入文件和输出文件，并且如前所述使用 `[fd.in]` 和 `[fd.out]`。

我们的可执行文件现在有 768 字节了。

还能继续改进吗？当然！任何程序都能改进。这里有几个可以做的主意：

- 让错误处理程序向 `stderr` 打印一条消息。
- 为 `read` 和 `write` 函数添加错误处理。
- 打开输入文件时关闭 `stdin`，打开输出文件时关闭 `stdout`。
- 添加命令行开关，例如 `-i` 和 `-o`，这样就能以任意顺序列出输入文件与输出文件，或者从 `stdin` 读取、向文件写入。
- 命令行参数不正确时打印用法说明。

我把这些改进留作读者的练习：实现它们所需的知识你都已经具备了。
## 10. UNIX 环境

UNIX 的一个重要概念是环境，它由_环境变量_定义。有些环境变量由系统设置，有些由你设置，还有些由 shell 或任何加载其他程序的程序设置。

### 10.1. 如何找到环境变量

前面说过，程序开始执行时，栈上有 `argc`，其后是以 NULL 结尾的 `argv` 数组，再往后是别的东西。“别的东西”就是_环境_，更准确地说，是一个以 NULL 结尾的指针数组，每个指针指向一个_环境变量_。它通常被称为 `env`。

`env` 的结构与 `argv` 相同，就是一串内存地址，末尾跟一个 NULL（`0`）。这里没有“envc”：我们通过查找最后的 NULL 来确定数组在哪里结束。

这些变量通常采用 `name=value` 格式，但有时 `=value` 部分可能缺失。我们需要考虑这种可能。

### 10.2. webvars

我本可以直接给你看一段代码，像 UNIX 的 env 命令那样打印环境。但我觉得写一个简单的汇编语言 CGI 工具更有意思。

#### 10.2.1. CGI：简要概览

我的网站上有一份[详细的 CGI 教程](https://web.archive.org/web/20230612082452/http://www.whizkidtech.redprince.net/cgi-bin/tutorial)，但这里还是给出 CGI 的极简概览：

- Web 服务器通过设置_环境变量_与 CGI 程序通信。
- CGI 程序把输出发送到 `stdout`，Web 服务器从那里读取。
- 输出必须以 HTTP 头开始，其后跟两个空行。
- 然后它打印 HTML 代码，或者它正在生成的任何其他类型的数据。

> **注意**
>
> 某些_环境变量_使用标准名称，其他的则各不相同，取决于 Web 服务器。这让 webvars 成为相当有用的诊断工具。

#### 10.2.2. 代码

于是我们的 webvars 程序必须先发出 HTTP 头，再发出一些 HTML 标记。然后它必须逐个读取_环境变量_，并把它们作为 HTML 页面的一部分发送出去。

代码见下。我把注释和说明直接写在代码里：

```asm
;;;;;;; webvars.asm ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;
; Copyright (c) 2000 G. Adam Stanislav
; All rights reserved.
;
; Redistribution and use in source and binary forms, with or without
; modification, are permitted provided that the following conditions
; are met:
; 1. Redistributions of source code must retain the above copyright
;    notice, this list of conditions and the following disclaimer.
; 2. Redistributions in binary form must reproduce the above copyright
;    notice, this list of conditions and the following disclaimer in the
;    documentation and/or other materials provided with the distribution.
;
; THIS SOFTWARE IS PROVIDED BY THE AUTHOR AND CONTRIBUTORS ``AS IS'' AND
; ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
; IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
; ARE DISCLAIMED.  IN NO EVENT SHALL THE AUTHOR OR CONTRIBUTORS BE LIABLE
; FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
; DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
; OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
; HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
; LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY
; OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF
; SUCH DAMAGE.
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;
; Version 1.0
;
; Started:	 8-Dec-2000
; Updated:	 8-Dec-2000
;
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
%include	'system.inc'

section	.data
http	db	'Content-type: text/html', 0Ah, 0Ah
	db	'<?xml version="1.0" encoding="utf-8"?>', 0Ah
	db	'<!DOCTYPE html PUBLIC "-//W3C/DTD XHTML Strict//EN" '
	db	'"DTD/xhtml1-strict.dtd">', 0Ah
	db	'<html xmlns="http://www.w3.org/1999/xhtml" '
	db	'xml.lang="en" lang="en">', 0Ah
	db	'<head>', 0Ah
	db	'<title>Web Environment</title>', 0Ah
	db	'<meta name="author" content="G. Adam Stanislav" />', 0Ah
	db	'</head>', 0Ah, 0Ah
	db	'<body bgcolor="#ffffff" text="#000000" link="#0000ff" '
	db	'vlink="#840084" alink="#0000ff">', 0Ah
	db	'<div class="webvars">', 0Ah
	db	'<h1>Web Environment</h1>', 0Ah
	db	'<p>The following <b>environment variables</b> are defined '
	db	'on this web server:</p>', 0Ah, 0Ah
	db	'<table align="center" width="80" border="0" cellpadding="10" '
	db	'cellspacing="0" class="webvars">', 0Ah
httplen	equ	$-http
left	db	'<tr>', 0Ah
	db	'<td class="name"><tt>'
leftlen	equ	$-left
middle	db	'</tt></td>', 0Ah
	db	'<td class="value"><tt><b>'
midlen	equ	$-middle
undef	db	'<i>(undefined)</i>'
undeflen	equ	$-undef
right	db	'</b></tt></td>', 0Ah
	db	'</tr>', 0Ah
rightlen	equ	$-right
wrap	db	'</table>', 0Ah
	db	'</div>', 0Ah
	db	'</body>', 0Ah
	db	'</html>', 0Ah, 0Ah
wraplen	equ	$-wrap

section	.text
global	_start
_start:
	; 首先，发出开始显示环境之前所需的
	; 全部 http 与 xhtml 内容
	push	dword httplen
	push	dword http
	push	dword stdout
	sys.write

	; 现在找出环境指针在栈上位于多远处。
	; 在“argc”之前我们已经压入了 12 个字节
	mov	eax, [esp+12]

	; 我们需要从栈上移除以下内容：
	;
	;	我们为 sys.write 压入的 12 个字节
	;	argc 的 4 个字节
	;	argv 的 EAX*4 个字节
	;	argv 之后 NULL 的 4 个字节
	;
	; 合计：
	;	20 + eax * 4
	;
	; 因为栈向下增长，我们需要把这么多字节
	; 加到 ESP 上。
	lea	esp, [esp+20+eax*4]
	cld		; 本应已经如此，但还是确认一下。

	; 遍历环境，逐个打印出来
.loop:
	pop	edi
	or	edi, edi	; 结束了吗？
	je	near .wrap

	; 打印 HTML 的左半部分
	push	dword leftlen
	push	dword left
	push	dword stdout
	sys.write

	; 接下来很想在环境字符串里找 '='。
	; 但可能根本没有 '='，所以我们先找
	; 结尾的 NUL。
	mov	esi, edi	; 保存字符串起点
	sub	ecx, ecx
	not	ecx		; ECX = FFFFFFFF
	sub	eax, eax
repne	scasb
	not	ecx		; ECX = 字符串长度 + 1
	mov	ebx, ecx	; 保存到 EBX

	; 现在该找 '=' 了
	mov	edi, esi	; 字符串起点
	mov	al, '='
repne	scasb
	not	ecx
	add	ecx, ebx	; 名称长度

	push	ecx
	push	esi
	push	dword stdout
	sys.write

	; 打印 HTML 表格代码的中间部分
	push	dword midlen
	push	dword middle
	push	dword stdout
	sys.write

	; 求值的长度
	not	ecx
	lea	ebx, [ebx+ecx-1]

	; 若为 0 则打印“未定义”
	or	ebx, ebx
	jne	.value

	mov	ebx, undeflen
	mov	edi, undef

.value:
	push	ebx
	push	edi
	push	dword stdout
	sys.write

	; 打印表格行的右半部分
	push	dword rightlen
	push	dword right
	push	dword stdout
	sys.write

	; 丢掉我们压入的 60 个字节
	add	esp, byte 60

	; 取下一个变量
	jmp	.loop

.wrap:
	; 打印 HTML 的其余部分
	push	dword wraplen
	push	dword wrap
	push	dword stdout
	sys.write

	; 返回成功
	push	dword 0
	sys.exit
```

这段代码生成 1,396 字节的可执行文件。其中大部分是数据，即需要发送出去的 HTML 标记。

照常汇编并链接：

```sh
% nasm -f elf webvars.asm
% ld -s -o webvars webvars.o
```

要使用它，需要把 `webvars` 上传到你的 Web 服务器。取决于服务器的配置方式，你可能必须把它放进特殊的 `cgi-bin` 目录，或者给它加上 `.cgi` 扩展名。

然后你需要用浏览器查看它的输出。要在我原先的服务器上查看它的输出，请访问 [http://www.int80h.org/webvars](https://web.archive.org/web/20100818031015/http://www.int80h.org/webvars)。
## 11. 处理文件

我们已经做过一些基本的文件操作：知道如何打开和关闭文件，如何用缓冲区读写文件。但在文件方面，UNIX 提供的功能远不止这些。本节将考察其中一部分，最后给出一个不错的文件转换工具。

我们就从终点开始，也就是从那个文件转换工具说起。如果一开始就知道最终成品要做什么，编程总是会容易些。

我为 UNIX 编写的最早的程序之一，就是 `converters/tuc` 中的 tuc(1)，一个文本到 UNIX 的文件转换器。它把来自其他操作系统的文本文件转换成 UNIX 文本文件，换句话说，是把各种不同的行尾转换成 UNIX 的换行约定。它把输出保存到另一个文件。此外还可以选择把 UNIX 文本文件转换成 DOS 文本文件。

我大量使用过 tuc，但一直只用它从其他操作系统转到 UNIX，从未反向使用。我一直希望它能直接覆盖原文件，而不必由我把输出送到另一个文件。大多数时候，我最后是这样用的：

```sh
% tuc myfile tempfile
% mv tempfile myfile
```

如果能有个 ftuc，即_快速 tuc_，并且这样使用，那就好了：

```sh
% ftuc myfile
```

那么在本文中，我们就用汇编语言来写 ftuc（原始的 tuc 是用 C 写的），并在这个过程中研究各种面向文件的内核服务。

乍看起来，这样的文件转换非常简单：只要去掉回车符就行了，对吧？

如果你回答“是”，那就再想想：这种做法在大多数情况下有效（至少对 MS DOS 文本文件如此），但偶尔会失败。

问题在于，并非所有非 UNIX 文本文件都用回车 / 换行序列结束一行。有些只用回车而不用换行。还有些把若干个空行合并成一个回车加若干个换行。诸如此类。

因此，文本文件转换器必须能处理任何可能的行尾：

- 回车 / 换行
- 回车
- 换行 / 回车
- 换行

它还应能处理以某种上述组合结束行的文件（例如一个回车后跟若干个换行）。

### 11.1. 有限状态机

这个问题用_有限状态机_技术很容易解决，该技术最初由数字电路设计者提出。_有限状态机_是一种数字电路，其输出不仅取决于当前输入，还取决于先前的输入，也就是取决于它的状态。微处理器就是_有限状态机_的一例：我们的汇编语言代码被汇编为机器语言，其中有些语句只产生一个机器语言字节，有些则产生多个字节。微处理器逐个从内存取出这些字节时，其中一些只是改变它的状态，而不产生任何输出。当操作码的全部字节都取出后，微处理器才产生某种输出，或者改变某个寄存器的值，等等。

因此，所有软件本质上都是给微处理器的一串状态指令。不过，_有限状态机_这一概念在软件设计中同样有用。

我们的文本文件转换器可以设计成具有三种状态的_有限状态机_。我们可以把它们叫作状态 0 至 2，但给它们起符号名会让事情更简单：

- `ordinary`（普通）
- `cr`（回车）
- `lf`（换行）

程序从 ordinary 状态开始。在该状态下，程序的动作取决于输入：

- 如果输入不是回车也不是换行，就直接把输入传到输出。状态保持不变。
- 如果输入是回车，状态切换到 cr。该输入随后被丢弃，即不产生任何输出。
- 如果输入是换行，状态切换到 lf。该输入随后被丢弃。

每当我们处于 cr 状态，都是因为上一次输入是一个未被处理的回车。在这个状态下软件做什么，同样取决于当前输入：

- 如果输入不是回车也不是换行，先输出一个换行，再输出该输入，然后把状态切换到 ordinary。
- 如果输入是回车，说明我们连续收到了两个（或更多）回车。我们丢弃该输入，输出一个换行，状态保持不变。
- 如果输入是换行，我们输出该换行并把状态切换到 ordinary。注意这与上面第一种情况并不相同——如果试图把它们合并，我们就会输出两个换行而不是一个。

最后，当我们收到一个前面没有回车的换行时，就处于 lf 状态。这种情况会在文件本身已是 UNIX 格式时出现，也会在连续若干行由单个回车加若干换行表示时出现，或者在行以换行 / 回车序列结束时出现。在这个状态下，我们需要这样处理输入：

- 如果输入不是回车也不是换行，先输出一个换行，再输出该输入，然后把状态切换到 ordinary。这与 cr 状态下收到同类输入时的动作完全相同。
- 如果输入是回车，我们丢弃该输入，输出一个换行，然后把状态切换到 ordinary。
- 如果输入是换行，我们输出该换行，状态保持不变。

#### 11.1.1. 最终状态

上述_有限状态机_对整个文件都适用，但可能忽略最后的行尾。只要文件以单个回车或单个换行结束，就会出现这种情况。我写 tuc 时没想到这一点，结果发现它偶尔会吞掉最后那个行尾。

这个问题很容易修正：在处理完整个文件后检查状态。如果状态不是 ordinary，只需再输出最后一个换行。

> **注意**
>
> 既然已经把算法表述为_有限状态机_，我们完全可以设计一块专用的数字电路（“芯片”）来完成转换。当然，那样做比写一个汇编语言程序昂贵得多。

#### 11.1.2. 输出计数器

因为我们的文件转换程序可能把两个字符合并为一个，所以需要使用输出计数器。把它初始化为 `0`，每向输出发送一个字符就加一。程序结束时，这个计数器会告诉我们该把文件大小设成多少。

### 11.2. 用软件实现 FSM

使用_有限状态机_最难的部分是分析问题并把它表述成一个_有限状态机_。这一步做到了，软件几乎会自己写出来。

在 C 这样的高级语言中，有几种主要做法。一种是用 `switch` 语句来决定该运行哪个函数。例如，

```c
switch (state) {
	default:
	case REGULAR:
		regular(inputchar);
		break;
	case CR:
		cr(inputchar);
		break;
	case LF:
		lf(inputchar);
		break;
	}
```

另一种做法是使用函数指针数组，大致如下：

```c
(output[state])(inputchar);
```

还有一种做法是让 `state` 本身就是一个函数指针，指向合适的函数：

```c
(*state)(inputchar);
```

我们将采用最后这种做法，因为它在汇编语言中非常容易实现，而且速度也很快。我们只需把正确过程的地址保存在 `EBX` 中，然后发出：

```asm
call	ebx
```

这可能比把地址硬编码在代码中更快，因为微处理器不必从内存中取地址——地址已经放在它的某个寄存器里。我说_可能_，是因为借助现代微处理器的缓存，两种方式的速度也许一样。

### 11.3. 内存映射文件

由于我们的程序只处理单个文件，不能采用以前对我们有效的办法，即从输入文件读取、向输出文件写入。

UNIX 允许我们把一个文件或文件的一部分映射到内存。为此，首先需要用适当的读写标志打开文件，然后用 `mmap` 系统调用把它映射到内存。`mmap` 的一个好处是它能自动配合虚拟内存工作：我们可以把比物理内存更大的部分文件映射进来，却仍能通过 `mov`、`lods`、`stos` 这类普通内存操作码访问它。我们对文件内存映像所做的任何改动，都会由系统写回文件。我们甚至不必一直让文件保持打开：只要它仍处于映射状态，就能读也能写。

32 位 Intel 微处理器最多可以访问 4 GB 内存，无论物理还是虚拟。FreeBSD 系统允许我们用其中最多一半来做文件映射。

为简单起见，本教程只转换能够完整映射进内存的文件。超过 2 GB 的文本文件大概并不多。如果程序遇到这样的文件，它只会显示一条消息，建议我们改用原始的 tuc。

如果你查看自己手上的 `syscalls.master`，会发现有两个名为 `mmap` 的系统调用。这源于 UNIX 的演进：先有传统的 BSD `mmap`，系统调用号 71；它被 POSIX® 的 `mmap` 取代，系统调用号 197。FreeBSD 同时支持两者，因为旧程序是按最初的 BSD 版本编写的。但新软件使用 POSIX 版本，我们也用这一版。

`syscalls.master` 中列出的 POSIX 版本是这样的：

```sh
197	STD	BSD	{ caddr_t mmap(caddr_t addr, size_t len, int prot, \
			    int flags, int fd, long pad, off_t pos); }
```

这与 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 的说明略有出入，因为 mmap(2) 描述的是 C 版本。

差异在于 `long pad` 参数，C 版本中没有它。不过 FreeBSD 的系统调用在 `push` 一个 64 位参数之后还会补上一个 32 位的 pad。在这里，`off_t` 是 64 位值。

当我们用完内存映射文件后，用 `munmap` 系统调用解除映射：

> **技巧**
>
> 关于 `mmap` 的深入讨论，可参阅 W. Richard Stevens 的《UNIX 网络编程》第 2 卷第 12 章。

### 11.4. 确定文件大小

因为我们需要告诉 `mmap` 把文件的多少个字节映射进内存，而且我们想映射整个文件，所以必须先确定文件大小。

我们可以用 `fstat` 系统调用获取系统能提供的、关于某个已打开文件的全部信息，其中就包括文件大小。

同样，`syscalls.master` 列出了 `fstat` 的两个版本：传统版本（系统调用 62）和 POSIX 版本（系统调用 189）。自然，我们使用 POSIX 版本：

```sh
189	STD	POSIX	{ int fstat(int fd, struct stat *sb); }
```

这是一次非常直白的调用：我们把 `stat` 结构的地址和一个已打开文件的描述符传给它，它会把 `stat` 结构的内容填好。

不过我必须说，我曾尝试在 `.bss` 段中声明 `stat` 结构，`fstat` 不接受这种做法：它置位进位标志，表示出错。当我把代码改成在栈上分配该结构后，一切就正常了。

### 11.5. 改变文件大小

由于我们的程序可能把回车 / 换行序列合并为单纯的换行，输出可能比输入小。可是我们把输出写进了读取输入的那个文件，所以可能需要改变文件大小。

`ftruncate` 系统调用正好能做到这一点。尽管它的名字有些误导，`ftruncate` 既可以截断文件（把它变短），也可以把文件加长。

是的，我们会在 `syscalls.master` 中找到 `ftruncate` 的两个版本：较旧的版本（130）和较新的版本（201）。我们使用较新的那个：

```sh
201	STD	BSD	{ int ftruncate(int fd, int pad, off_t length); }
```

请注意，这个版本里又出现了 `int pad`。
### 11.6. ftuc

现在编写 ftuc 所需的一切我们都知道了。我们先在 `system.inc` 中添加一些新内容。首先在文件开头或开头附近定义一些常量和结构：

```asm
;;;;;;; open flags
%define	O_RDONLY	0
%define	O_WRONLY	1
%define	O_RDWR	2

;;;;;;; mmap flags
%define	PROT_NONE	0
%define	PROT_READ	1
%define	PROT_WRITE	2
%define	PROT_EXEC	4
;;
%define	MAP_SHARED	0001h
%define	MAP_PRIVATE	0002h

;;;;;;; stat structure
struc	stat
st_dev		resd	1	; = 0
st_ino		resd	1	; = 4
st_mode		resw	1	; = 8，大小为 16 位
st_nlink	resw	1	; = 10，同上
st_uid		resd	1	; = 12
st_gid		resd	1	; = 16
st_rdev		resd	1	; = 20
st_atime	resd	1	; = 24
st_atimensec	resd	1	; = 28
st_mtime	resd	1	; = 32
st_mtimensec	resd	1	; = 36
st_ctime	resd	1	; = 40
st_ctimensec	resd	1	; = 44
st_size		resd	2	; = 48，大小为 64 位
st_blocks	resd	2	; = 56，同上
st_blksize	resd	1	; = 64
st_flags	resd	1	; = 68
st_gen		resd	1	; = 72
st_lspare	resd	1	; = 76
st_qspare	resd	4	; = 80
endstruc
```

再定义新的系统调用：

```asm
%define	SYS_mmap	197
%define	SYS_munmap	73
%define	SYS_fstat	189
%define	SYS_ftruncate	201
```

并添加使用它们的宏：

```asm
%macro	sys.mmap	0
	system	SYS_mmap
%endmacro

%macro	sys.munmap	0
	system	SYS_munmap
%endmacro

%macro	sys.ftruncate	0
	system	SYS_ftruncate
%endmacro

%macro	sys.fstat	0
	system	SYS_fstat
%endmacro
```

下面就是我们的代码：

```asm
;;;;;;; Fast Text-to-Unix Conversion (ftuc.asm) ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;;
;; Started:	21-Dec-2000
;; Updated:	22-Dec-2000
;;
;; Copyright 2000 G. Adam Stanislav.
;; All rights reserved.
;;
;;;;;;; v.1 ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
%include	'system.inc'

section	.data
	db	'Copyright 2000 G. Adam Stanislav.', 0Ah
	db	'All rights reserved.', 0Ah
usg	db	'Usage: ftuc filename', 0Ah
usglen	equ	$-usg
co	db	"ftuc: Can't open file.", 0Ah
colen	equ	$-co
fae	db	'ftuc: File access error.', 0Ah
faelen	equ	$-fae
ftl	db	'ftuc: File too long, use regular tuc instead.', 0Ah
ftllen	equ	$-ftl
mae	db	'ftuc: Memory allocation error.', 0Ah
maelen	equ	$-mae

section	.text

align 4
memerr:
	push	dword maelen
	push	dword mae
	jmp	short error

align 4
toolong:
	push	dword ftllen
	push	dword ftl
	jmp	short error

align 4
facerr:
	push	dword faelen
	push	dword fae
	jmp	short error

align 4
cantopen:
	push	dword colen
	push	dword co
	jmp	short error

align 4
usage:
	push	dword usglen
	push	dword usg

error:
	push	dword stderr
	sys.write

	push	dword 1
	sys.exit

align 4
global	_start
_start:
	pop	eax		; argc
	pop	eax		; 程序名
	pop	ecx		; 要转换的文件
	jecxz	usage

	pop	eax
	or	eax, eax	; 参数太多？
	jne	usage

	; 打开文件
	push	dword O_RDWR
	push	ecx
	sys.open
	jc	cantopen

	mov	ebp, eax	; 保存 fd

	sub	esp, byte stat_size
	mov	ebx, esp

	; 求文件大小
	push	ebx
	push	ebp		; fd
	sys.fstat
	jc	facerr

	mov	edx, [ebx + st_size + 4]

	; 如果 EDX != 0，文件就太长了……
	or	edx, edx
	jne	near toolong
	mov	ecx, [ebx + st_size]
	; ……或者超过 2 GB
	or	ecx, ecx
	js	near toolong

	; 如果文件大小为 0 字节，就什么也不做
	jecxz	.quit

	; 把整个文件映射到内存
	push	edx
	push	edx		; 从偏移 0 开始
	push	edx		; pad
	push	ebp		; fd
	push	dword MAP_SHARED
	push	dword PROT_READ | PROT_WRITE
	push	ecx		; 整个文件的大小
	push	edx		; 由系统决定地址
	sys.mmap
	jc	near memerr

	mov	edi, eax
	mov	esi, eax
	push	ecx		; 供 SYS_munmap 使用
	push	edi

	; 用 EBX 保存状态机地址
	mov	ebx, ordinary
	mov	ah, 0Ah
	cld

.loop:
	lodsb
	call	ebx
	loop	.loop

	cmp	ebx, ordinary
	je	.filesize

	; 输出最后的 lf
	mov	al, ah
	stosb
	inc	edx

.filesize:
	; 把文件截断到新的大小
	push	dword 0		; 高 dword
	push	edx		; 低 dword
	push	eax		; pad
	push	ebp
	sys.ftruncate

	; 关闭文件（ebp 仍在栈上）
	sys.close

	add	esp, byte 16
	sys.munmap

.quit:
	push	dword 0
	sys.exit

align 4
ordinary:
	cmp	al, 0Dh
	je	.cr

	cmp	al, ah
	je	.lf

	stosb
	inc	edx
	ret

align 4
.cr:
	mov	ebx, cr
	ret

align 4
.lf:
	mov	ebx, lf
	ret

align 4
cr:
	cmp	al, 0Dh
	je	.cr

	cmp	al, ah
	je	.lf

	xchg	al, ah
	stosb
	inc	edx

	xchg	al, ah
	; 继续向下执行

.lf:
	stosb
	inc	edx
	mov	ebx, ordinary
	ret

align 4
.cr:
	mov	al, ah
	stosb
	inc	edx
	ret

align 4
lf:
	cmp	al, ah
	je	.lf

	cmp	al, 0Dh
	je	.cr

	xchg	al, ah
	stosb
	inc	edx

	xchg	al, ah
	stosb
	inc	edx
	mov	ebx, ordinary
	ret

align 4
.cr:
	mov	ebx, ordinary
	mov	al, ah
	; 继续向下执行

.lf:
	stosb
	inc	edx
	ret
```

> **警告**
>
> 不要在由 MS-DOS 或 Windows 格式化的磁盘上使用这个程序。在 FreeBSD 下挂载这类驱动器并使用 `mmap` 时，FreeBSD 代码里似乎有个细微的 bug：如果文件超过一定大小，`mmap` 会直接把内存填满零，然后把这些零复制到文件中，覆盖其原有内容。
## 12. 一心一意

作为一个学禅的人，我喜欢一心一意的理念：一次只做一件事，并且把它做好。

这其实也正是 UNIX 的运作方式。典型的 Windows 应用试图做一切想得到的事（因此满是 bug），而典型的 UNIX 程序只做一件事，并且把它做好。

典型的 UNIX 用户基本上是靠写 shell 脚本组装自己的应用：把一个程序的输出通过管道接给另一个程序的输入，从而把各种现成程序组合起来。

在编写自己的 UNIX 软件时，通常应当先看看待解决的问题里有哪些部分可以用现成程序处理，只为那些还没有现成解法的部分编写自己的程序。

### 12.1. CSV

我用最近遇到的一个具体实例来说明这一原则：

我需要从网站下载的一个数据库里提取每条记录的第 11 个字段。这个数据库是一个 CSV 文件，即一列_逗号分隔值_。对于可能在用不同数据库软件的人之间共享数据来说，这是相当标准的格式。

文件的第一行是各字段的名称，以逗号分隔。文件其余部分是逐行列出的数据，值之间也用逗号分隔。

我试过 awk，把逗号作为分隔符。但由于有几行含有被引号括起来的逗号，awk 从那些行中提取到了错误的字段。

因此，我需要自己写软件来从 CSV 文件中提取第 11 个字段。不过按照 UNIX 的精神，我只需要写一个简单的过滤器，完成以下工作：

- 去掉文件的第一行；
- 把所有未被引号括起来的逗号换成另一个字符；
- 去掉所有引号。

严格说来，我可以用 sed 去掉文件的第一行，但在自己的程序里做这件事非常容易，于是我决定自己实现，以缩短管道的长度。

无论如何，写这样一个程序花了我大约 20 分钟。而写一个从 CSV 文件中提取第 11 个字段的程序要花长得多的时间，而且我无法把它复用于从别的数据库提取别的字段。

这一次我决定让它比一般的教程程序多做一点事：

- 它会解析命令行中的选项；
- 参数有误时显示正确的用法说明；
- 产生有意义的错误消息。

它的用法消息如下：

```sh
Usage: csv [-t<delim>] [-c<comma>] [-p] [-o <outfile>] [-i <infile>]
```

所有参数都是可选的，且可以任意顺序出现。

`-t` 参数声明用什么替换逗号，这里的默认值是制表符。例如 `-t;` 会把所有未被引号括起来的逗号替换成分号。

我并不需要 `-c` 选项，但以后它可能派上用场。它让我可以声明要把逗号之外的某个字符替换成别的东西。例如 `-c@` 会把所有 at 符号替换掉（如果你想把一串电子邮件地址拆成用户名和域名，这很有用）。

`-p` 选项保留第一行，即不删除它。默认情况下我们会删除第一行，因为在 CSV 文件中它存放的是字段名而不是数据。

`-i` 和 `-o` 选项让我指定输入文件和输出文件。默认分别是 `stdin` 和 `stdout`，所以这是一个普通的 UNIX 过滤器。

我确保 `-i filename` 和 `-ifilename` 两种写法都能接受，也确保只能指定一个输入文件和一个输出文件。

现在要取出每条记录的第 11 个字段，我可以这样做：

```sh
% csv '-t;' data.csv | awk '-F;' '{print $11}'
```

代码把各选项（文件描述符除外）都存放在 `EDX` 中：逗号放在 `DH`，新的分隔符放在 `DL`，`-p` 选项的标志放在 `EDX` 的最高位，这样检查它的符号就能迅速决定该怎么做。

代码如下：

```asm
;;;;;;; csv.asm ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;
; 把逗号分隔的文件转换成用其他字符分隔的文件。
;
; Started:	31-May-2001
; Updated:	 1-Jun-2001
;
; Copyright (c) 2001 G. Adam Stanislav
; All rights reserved.
;
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

%include	'system.inc'

%define	BUFSIZE	2048

section	.data
fd.in	dd	stdin
fd.out	dd	stdout
usg	db	'Usage: csv [-t<delim>] [-c<comma>] [-p] [-o <outfile>] [-i <infile>]', 0Ah
usglen	equ	$-usg
iemsg	db	"csv: Can't open input file", 0Ah
iemlen	equ	$-iemsg
oemsg	db	"csv: Can't create output file", 0Ah
oemlen	equ	$-oemsg

section .bss
ibuffer	resb	BUFSIZE
obuffer	resb	BUFSIZE

section	.text
align 4
ierr:
	push	dword iemlen
	push	dword iemsg
	push	dword stderr
	sys.write
	push	dword 1		; 返回失败
	sys.exit

align 4
oerr:
	push	dword oemlen
	push	dword oemsg
	push	dword stderr
	sys.write
	push	dword 2
	sys.exit

align 4
usage:
	push	dword usglen
	push	dword usg
	push	dword stderr
	sys.write
	push	dword 3
	sys.exit

align 4
global	_start
_start:
	add	esp, byte 8	; 丢弃 argc 和 argv[0]
	mov	edx, (',' << 8) | 9

.arg:
	pop	ecx
	or	ecx, ecx
	je	near .init		; 没有更多参数

	; ECX 保存指向某个参数的指针
	cmp	byte [ecx], '-'
	jne	usage

	inc	ecx
	mov	ax, [ecx]

.o:
	cmp	al, 'o'
	jne	.i

	; 确认没有被两次要求指定输出文件
	cmp	dword [fd.out], stdout
	jne	usage

	; 找出输出文件的路径——它或者在 [ECX+1] 处，
	; 即 -ofile ——
	; 或者在下一个参数中，
	; 即 -o file

	inc	ecx
	or	ah, ah
	jne	.openoutput
	pop	ecx
	jecxz	usage

.openoutput:
	push	dword 420	; 文件模式（八进制 644）
	push	dword 0200h | 0400h | 01h
	; O_CREAT | O_TRUNC | O_WRONLY
	push	ecx
	sys.open
	jc	near oerr

	add	esp, byte 12
	mov	[fd.out], eax
	jmp	short .arg

.i:
	cmp	al, 'i'
	jne	.p

	; 确认没有被两次要求
	cmp	dword [fd.in], stdin
	jne	near usage

	; 找出输入文件的路径
	inc	ecx
	or	ah, ah
	jne	.openinput
	pop	ecx
	or	ecx, ecx
	je near usage

.openinput:
	push	dword 0		; O_RDONLY
	push	ecx
	sys.open
	jc	near ierr		; 打开失败

	add	esp, byte 8
	mov	[fd.in], eax
	jmp	.arg

.p:
	cmp	al, 'p'
	jne	.t
	or	ah, ah
	jne	near usage
	or	edx, 1 << 31
	jmp	.arg

.t:
	cmp	al, 't'		; 重新定义输出分隔符
	jne	.c
	or	ah, ah
	je	near usage
	mov	dl, ah
	jmp	.arg

.c:
	cmp	al, 'c'
	jne	near usage
	or	ah, ah
	je	near usage
	mov	dh, ah
	jmp	.arg

align 4
.init:
	sub	eax, eax
	sub	ebx, ebx
	sub	ecx, ecx
	mov	edi, obuffer

	; 看看是否要保留第一行
	or	edx, edx
	js	.loop

.firstline:
	; 丢弃第一行
	call	getchar
	cmp	al, 0Ah
	jne	.firstline

.loop:
	; 从 stdin 读取一个字节
	call	getchar

	; 是逗号（或用户指定的其他字符）吗？
	cmp	al, dh
	jne	.quote

	; 把逗号替换为制表符（或用户想要的字符）
	mov	al, dl

.put:
	call	putchar
	jmp	short .loop

.quote:
	cmp	al, '"'
	jne	.put

	; 打印所有内容，直到遇到另一个引号或行尾。如果
	; 是引号，就跳过；如果是行尾，就打印。
.qloop:
	call	getchar
	cmp	al, '"'
	je	.loop

	cmp	al, 0Ah
	je	.put

	call	putchar
	jmp	short .qloop

align 4
getchar:
	or	ebx, ebx
	jne	.fetch

	call	read

.fetch:
	lodsb
	dec	ebx
	ret

read:
	jecxz	.read
	call	write

.read:
	push	dword BUFSIZE
	mov	esi, ibuffer
	push	esi
	push	dword [fd.in]
	sys.read
	add	esp, byte 12
	mov	ebx, eax
	or	eax, eax
	je	.done
	sub	eax, eax
	ret

align 4
.done:
	call	write		; 刷出输出缓冲区

	; 关闭文件
	push	dword [fd.in]
	sys.close

	push	dword [fd.out]
	sys.close

	; 返回成功
	push	dword 0
	sys.exit

align 4
putchar:
	stosb
	inc	ecx
	cmp	ecx, BUFSIZE
	je	write
	ret

align 4
write:
	jecxz	.ret	; 没有内容可写
	sub	edi, ecx	; 缓冲区起始位置
	push	ecx
	push	edi
	push	dword [fd.out]
	sys.write
	add	esp, byte 12
	sub	eax, eax
	sub	ecx, ecx	; 缓冲区现在为空
.ret:
	ret
```

其中大部分取自上面的 `hex.asm`。但有一处重要差别：我不再在每次输出换行时调用 `write`。然而这段代码仍然可以交互使用。

自从开始写这篇文章以来，我为这个交互问题找到了更好的解法。我希望确保每一行只在需要时才单独打印出来。毕竟在非交互使用时，没有必要把每一行都刷出去。

我现在用的新办法是：每当发现输入缓冲区为空时就调用 `write`。这样在交互模式下，程序从用户键盘读入一行、处理它，然后发现输入缓冲区为空，于是刷出输出并读取下一行。

#### 12.1.1. 缓冲的阴暗面

这一改动避免了某个特定场景下神秘的死锁。我把它称为_缓冲的阴暗面_，主要因为它带来的危险并不那么显而易见。

在像上面 csv 这样的程序里，这种情况不太可能发生，所以我们再考虑另一个过滤器：这里假定输入是表示颜色值的原始数据，例如某个像素的_红_、_绿_、_蓝_强度。输出则是输入的反色。

这样的过滤器写起来非常简单。它的大部分内容与我们迄今写过的其他过滤器相同，所以我只展示它的内层循环：

```asm
.loop:
	call	getchar
	not	al		; 取负值
	call	putchar
	jmp	short .loop
```

因为这个过滤器处理的是原始数据，所以不太可能以交互方式使用。

但它可能被图像处理软件调用。而除非它在每次调用 `read` 之前调用 `write`，否则很可能会死锁。

可能发生的情况如下：

1. 图像编辑器用 C 函数 `popen()` 加载我们的过滤器。
2. 它从位图或像素图中读取第一行像素。
3. 它把第一行像素写入通往我们过滤器 `fd.in` 的_管道_。
4. 我们的过滤器从输入中读取每个像素，把它取反，再写入自己的输出缓冲区。
5. 我们的过滤器调用 `getchar` 取下一个像素。
6. `getchar` 发现输入缓冲区为空，于是调用 `read`。
7. `read` 调用 `SYS_read` 系统调用。
8. _内核_挂起我们的过滤器，直到图像编辑器向管道送入更多数据。
9. 图像编辑器从另一条管道读取，那条管道连着我们过滤器的 `fd.out`，这样它就能在向我们送入第二行输入_之前_先把输出图像的第一行设置好。
10. _内核_挂起图像编辑器，直到从我们的过滤器收到一些输出，以便把它转交给图像编辑器。

此时我们的过滤器等着图像编辑器送更多数据来处理，而图像编辑器则等着我们的过滤器把第一行处理的结果送回来。可那结果就躺在我们的输出缓冲区里。

过滤器和图像编辑器将永远互相等待下去（至少直到它们被杀掉）。我们的软件刚刚进入了竞态条件（race condition）。

如果过滤器在向_内核_请求更多输入数据_之前_先刷出自己的输出缓冲区，这个问题就不存在。
## 13. 使用 FPU

说来奇怪，大多数汇编语言文献甚至不提 FPU（即_浮点单元_）的存在，更不用说讨论如何为它编程了。

然而，汇编语言最出彩的时候，恰恰是我们做一些_只有_汇编语言才做得到的事，从而写出高度优化的 FPU 代码。

### 13.1. FPU 的组织结构

FPU 由 8 个 80 位浮点寄存器组成。它们以栈的方式组织：你可以把一个值 `push` 到 TOS（_栈顶_），也可以把它 `pop` 出来。

话虽如此，汇编语言的操作码并不是 `push` 和 `pop`，因为这两个助记符已经被占用了。

你可以用 `fld`、`fild` 和 `fbld` 把一个值 `push` 到 TOS。还有几个其他操作码可以把许多常见_常量_（例如 _pi_）`push` 到 TOS 上。

同样，你可以用 `fst`、`fstp`、`fist`、`fistp` 和 `fbstp` 把一个值 `pop` 出来。实际上只有以 _p_ 结尾的操作码才会真正 `pop` 该值，其余的只是把它 `store` 到别处，而不会把它从 TOS 移除。

我们可以在 TOS 与计算机内存之间传送数据，形式可以是 32 位、64 位或 80 位_实数_，16 位、32 位或 64 位_整数_，或者 80 位_压缩十进制数_。

80 位_压缩十进制数_是_二进制编码十进制_的一个特例，在数据的 ASCII 表示与 FPU 内部数据之间转换时非常方便。它允许我们使用 18 位有效数字。

无论我们在内存中采用何种数据表示，FPU 总是以 80 位_实数_格式把数据存放在寄存器中。

它的内部精度至少为 19 位十进制数字，所以即便我们选择以完整的 18 位精度把结果显示为 ASCII，显示结果依然是正确的。

我们可以对 TOS 执行数学运算：可以计算它的_正弦_，可以对其进行_缩放_（即以 2 的幂乘以或除以它），可以计算它的以 2 为底的_对数_，还有很多其他运算。

我们还可以把 TOS 与任意 FPU 寄存器（包括它自己）相_乘_、相_除_、相_加_或相_减_。

TOS 的官方 Intel 操作码是 `st`，各_寄存器_的操作码是 `st(0)` 至 `st(7)`。因此 `st` 与 `st(0)` 指的是同一个寄存器。

由于某些原因，nasm 的最初作者决定使用不同的操作码，即 `st0` 至 `st7`。换句话说，没有括号，TOS 总是 `st0`，从不简写为 `st`。

#### 13.1.1. 压缩十进制格式

_压缩十进制_格式用 10 个字节（80 位）内存来表示 18 位数字。这里表示的数总是_整数_。

> **技巧**
>
> 你可以先把 TOS 乘以 10 的幂，再用它来表示小数位。

最高字节（第 9 个字节）的最高位是_符号位_：如果置位，该数为_负数_，否则为_正数_。该字节其余各位未使用，被忽略。

剩下的 9 个字节存放该数的 18 位数字：每字节两位。

_较高位数字_存放在高_半字节_（4 位）中，_较低位数字_存放在低_半字节_中。

说到这里，你可能会以为 `-1234567` 在内存中是这样存放的（用十六进制表示）：

```sh
80 00 00 00 00 00 01 23 45 67
```

可惜并非如此！与 Intel 出品的一切东西一样，连_压缩十进制数_也是_小端_的。

也就是说，我们的 `-1234567` 是这样存放的：

```sh
67 45 23 01 00 00 00 00 00 80
```

记住这一点，否则你会绝望地揪自己的头发！

> **注意**
>
> 值得一读的书（如果你能找到的话）是 Richard Startz 的 [8087/80287/80387 for the IBM PC & Compatibles](https://www.amazon.com/exec/obidos/ASIN/013246604X/whizkidtechnomag)。不过它似乎把_压缩十进制数_采用小端存储这一点当成了理所当然。我在下面展示的那个过滤器出了问题，而在我想到即便这类数据也该试试小端顺序_之前_，那种拼命找错的绝望感可不是说着玩的。

### 13.2. 小孔摄影之旅

要写出有意义的软件，我们不仅要了解编程工具，还要了解我们为之开发软件的领域。

我们的下一个过滤器将帮助我们在想要制作_小孔相机_时完成计算，所以在继续之前，我们需要一些_小孔摄影_方面的背景知识。

#### 13.2.1. 相机

描述任何一台相机，最简单的说法是：一个由不透光材料围成的空腔，腔体上开一个小孔。

这个空腔通常很坚固（例如一个盒子），不过有时也可以是柔性的（皮腔）。相机内部相当暗。但那小孔让光线通过一个点（某些情况下可能是几个点）进入。这些光线在孔前形成一幅图像，即相机之外景象的呈现。

如果在相机内放置感光材料（例如胶片），它就能记录下这幅图像。

小孔处常常装有一片_镜头_或一组镜头，通常称为_物镜_。

#### 13.2.2. 小孔

但严格说来，镜头并非必需：最初的相机不用镜头，而用_小孔_。即使在今天，_小孔_仍在使用，既作为研究相机工作原理的工具，也用来获得某种特殊的图像效果。

_小孔_产生的图像处处一样清晰，或者说是_模糊_得一样。小孔存在一个理想尺寸：无论比它大还是比它小，图像都会失去锐度。

#### 13.2.3. 焦距

这个理想的小孔直径是_焦距_平方根的函数，而焦距是小孔到胶片的距离。

```sh
D = PC * sqrt(FL)
```

这里 `D` 是小孔的理想直径，`FL` 是焦距，`PC` 是小孔常数。按 Jay Bender 的说法，其值为 `0.04`；而 Kenneth Connors 测定为 `0.037`。其他人还提出过别的值。另外，这个数值只适用于日光：其他类型的光需要不同的常数，其数值只能靠实验确定。

#### 13.2.4. F 值

F 值是衡量有多少光到达胶片的非常有用的量度。测光表可以确定，例如，用 f/5.6 为特定感光度的胶片曝光可能需要 1/1000 秒。

无论相机是 35 毫米、6x9 厘米还是别的规格，都无关紧要。只要知道 F 值，我们就能确定合适的曝光。

F 值很容易计算：

```sh
F = FL / D
```

换句话说，F 值等于焦距除以小孔直径。这也意味着 F 值越大，要么小孔越小，要么焦距越长，或者两者兼有。这又意味着 F 值越大，曝光时间就必须越长。

此外，虽然小孔直径和焦距是一维测量值，但胶片和小孔都是二维的。这意味着如果你测得 F 值为 `A` 时的曝光时间为 `t`，那么在 F 值为 `B` 时的曝光时间为：

```sh
t * (B / A)²
```

#### 13.2.5. 归一化 F 值

虽然许多现代相机能相当平滑地连续改变小孔直径，从而改变 F 值，但情况并非一直如此。

为了得到不同的 F 值，相机通常带有一块金属片，上面钻有几个尺寸不同的孔。

这些孔的尺寸按上述公式选定，使算出的 F 值恰好是全世界所有相机通用的标准 F 值之一。例如，我手头有一台非常老的 Kodak Duaflex IV 相机，它就有三个这样的孔，分别对应 F 值 8、11 和 16。

更新式的相机可能提供 2.8、4、5.6、8、11、16、22 和 32 等 F 值（以及别的数值）。这些数字并非随意选定：它们都是 2 的平方根的幂，尽管可能经过了一定取整。

#### 13.2.6. F 档

典型相机的设计使得把刻度盘拨到任一归一化 F 值的位置时，手感会发生变化。它会在那个位置自然_停住_。因此，刻度盘上的这些位置被称为 F 档。

由于每一档的 F 值都是 2 的平方根的幂，把刻度盘拨动 1 档，正确曝光所需的光量就会翻倍；拨动 2 档，所需曝光量变为四倍；拨动 3 档则需要把曝光量增加到 8 倍，依此类推。
<!--NEXT-->
