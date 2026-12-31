---
title: 使用主机 clang 进行嵌入式开发
tags: [host, embed, clang, llvm, cross-compile]
---

# 交叉编译器的架构区别

gcc 编译器一个编译器的肚子里面只能塞下一个平台的代码生成器。
因此，要进行交叉编译，就必须要专门编译一个 gcc 生成目标平台的代码，所谓交叉编译器是也。

拿到gcc源码进行编译的时候，有3个问题要回答：
- 编译器本体要在什么平台上运行
- 编译器源码现在是在什么平台上编译的
- 编译器要为什么平台生成代码

这三个问题，是通过 configure 参数的 --host, --build, --target 来回答的。
这三个问题的最后一个，是编译器专有的。前面2个，是所有源码在编译的时候都要回答的问题。

而 clang，得益于 llvm 的设计，不需要回答第三个问题。
因为它默认，就支持生成所有平台的代码。
因此，手里拿着 clang 的源码的时候，其实回答的三个问题是这样的：
- 编译器本体要在什么平台上运行
- 编译器源码现在是在什么平台上编译的
- 参数缺省时为什么平台生成代码

而本机安装的 clang/gcc，他这三个问题，回答的都是  x86_64-linux-gnu

但是，gcc 回答完这三个问题后，他就废了。就真的只能编译出 x86 的代码了。
clang，却只是“默认产出 x86 代码” 而已。

它依然拥有产出全部平台代码的能力。只需要在编译的时候，指定 --target 即可。
对头， gcc 的 --target 是在编译的时候指定的。
clang 的 --target 是在运行的时候可选择的。

# 使用 clang --target arm-none-eabi 进行交叉编译
使用 gcc 编译单片机项目的时候，需要专门安装一个 arm-none-eabi 版本的交叉编译器工具链。

对，gcc 本体只能完成代码编译，他还需要 binutils 来完成链接和汇编等任务。
因此，binutils 也需要回答三个问题。因此只有交叉编译器是不够的。
还需要搭配一整套才能交叉编译。故而这个集齐了整个工具的套件，就被称为交叉编译器工具链。

但是， clang 和他搭配的 llvm-* 系列工具，一样有全平台的能力。
因此，本机的 clang 和 llvm 工具，就可以直接编译出 arm-none-eabi 平台的代码。


如果代码打算完全的裸跑，只用本机的 clang 就完全够了。
但是，通常来说，我们会把一部分功能外包给 libc 而不是全部自己实现。

故而，哪怕使用本机 clang，也还是需要一个 arm-none-eabi 版本的 libc 来支持。

所幸，单片机并不使用 glibc ，也不是 uClibc ，而是 newlib-nano。
直接把 newlib-nano 整个打包放到项目里用吧 :)

# 样例

废话不多，请看例子：

[https://github.com/microcai/clang-mcu-project-example](https://github.com/microcai/clang-mcu-project-example)

