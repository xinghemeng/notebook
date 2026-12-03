# 1. 基础使用
## 1.1 如何编写一个 module
模块源码
```c
// hello_module.c
#include <linux/init.h>      // 包含初始化宏
#include <linux/module.h>    // 最重要的头文件，描述模块信息
#include <linux/kernel.h>    // 提供内核常用宏和函数

// 模块加载函数（初始化函数）
static int __init hello_init(void)
{
    printk(KERN_INFO "Hello, Core&Chip Kernel Module!\n");
    return 0; 
}

// 模块卸载函数（清理函数）
static void __exit hello_exit(void)
{
    printk(KERN_INFO "Goodbye, Core&Chip Kernel Module!\n");
}

// 指定加载和卸载函数
module_init(hello_init);
module_exit(hello_exit);

MODULE_LICENSE("GPL");               // 指定模块的许可证
MODULE_DESCRIPTION("A simple Hello World kernel module"); // 描述
```

模块 Kconfig / Makefile
```Makefile
obj-$(CONFIG_HELLO_MODULE)     += hello_module.o
```

```Kconfig
config HELLO_MODULE
	tristate "Hello Module"
	default m
  	help
    	This is a Linux Kernel Module Template.
```

drivers 目录 Makefile 增加对子目录的引用
```
obj-$(CONFIG_HELLO_MODULE)      += hello_module/
```

drivers/Kconfig 种增加 source 
```
source "drivers/hello_module/Kconfig"
```

## 1.2 模块编译与安装
根据前文完成一个最简的模块编写后，需要对模块进行编译，编译可以选择直接 `make` 编译完整的内核，也可以单独编译指定的模块。

模块的编译又分为 in-tree 和 out-of-tree : 
**in-tree**
按照第一节的方式将源码放在内核源码树内部，并接入内核的 Kconfig 和 上级 Makefile，由内核 Kbuild 原生管理，就是 in-tree（树内编译）。
```
make -C drivers/test_module/hello_module.ko
```

**out-of-tree** 
与树内编译相对的便是 out-of-tree 编译，它一样使用 Kbuild 进行编译，但区别在于模块源码独立于内核源码树之外（没有接入 Kconfig 并被上级 Makefile 引用）；开发和维护模块相对灵活一些，但注意不要在正式量产时使用，会被内核标记 `taints kernel` （内核污染）。
-  make -c 编译时带有 M=$(PWD)（Kbuild 内部会把它识别为 KBUILD_EXTMOD 外部模块模式） 
```
make -C <path_to_kernel_dir> M=$PWD  
-C：指定内核源码目录  
M：指定内核模块目录
```

如果针对当前宿主机正在运行的内核构建外部模块，可使用
```
$ make -C /lib/modules/`uname -r`/build M=$PWD
# 交叉编译（为非本机且架构不同的机器）编译模块此命令不适用
```

编译完模块后，如果想把 .ko 正式安装到系统的标准模块目录里，就在命令里加上`modules_install`。
```
make -C /lib/modules/`uname -r`/build M=$PWD modules_install

# 针对交叉编译场景时，请使用 INSTALL_MOD_PATH 指定目标 rootfs 路径，避免 .ko 误安装到本机
make -C <path_to_kernel_dir> INSTALL_MOD_PATH=/path_to_target_rootfs M=$PWD
```


## 1.3 模块管理命令

| 命令       | 作用                   | 用法/说明                                                                                    |
| -------- | -------------------- | ---------------------------------------------------------------------------------------- |
| insmod   | 直接加载指定的 .ko 文件       | insmod hello.ko；不自动解决依赖。                                                                 |
| rmmod    | 卸载已加载的模块             | rmmod hello若模块正在被使用（引用计数 > 0），则拒绝卸载。                                                     |
| lsmod    | 查看当前系统中所有已加载的模块      | 实际读取 /proc/modules，显示模块名称、内存大小、被谁依赖。                                                     |
| modinfo  | 查看 .ko 文件的元数据信息      | modinfo hello.ko（查看 author, license, vermagic, 参数说明等）。                                   |
| modprobe | 智能加载/卸载模块（推荐用于系统级驱动） | modprobe 模块名 modprobe -r 模块名 (卸载)自动从 /lib/modules/$(uname -r)/modules.dep 分析并自动加载前置依赖模块。 |
| depmod   |                      |                                                                                          |
| dmesg    | 查看内核环形缓冲区日志          |                                                                                          |

# 2. module 的本质：从 .c 到内核

## 2.1 什么是 module ？

```
2.1 什么是 Module？（宏内核下的“可插拔插件”）
     │   引出：想把一块代码插进正在跑的内核，必须解决 3 个难题：
     │     难题 ①：代码里调了内核的 printk()，但编插件时内核不在这，怎么编译通过？
     │     难题 ②：代码里没有 main()，内核怎么认出入口函数、版本和许可证？
     │     难题 ③：内核已经在内存里跑着了，文件怎么塞进去并接上 printk()？
     │
     ▼
    2.2 解决难题 ①：.ko 为什么不能按普通 C 程序编译？（编译链接与 ET_REL）
     │   - 普通 C 编译链接 4 阶段（最后必须找齐所有函数地址，生成可执行文件）
     │   - 为什么 .ko 不行：编译时找不到 printk，所以 .ko 必须停在“半成品”（ELF 可重定位文件 ET_REL），
     │     故意把外部函数留空，等加载时再填
     │
     ▼
    2.3 解决难题 ②：内核怎么认出插件的入口和信息？（ELF 段 + Kbuild + module_init）
     │   - 既然 .ko 是 ELF 文件，就靠内部的“段（Section）”分类装说明书：
     │     .modinfo 装许可证、.init.text 装 __init 函数、__this_module 装模块控制块
     │   - Kbuild 两阶段构建：modpost 扫描 .o 自动生成 .mod.c 里的 __this_module
     │   - 【C 点拨】module_init 如何把 static 函数通过 alias 暴露给 __this_module.init
     │
     ▼
    2.4 解决难题 ③：insmod 怎么把 .ko 塞进运行中的内核？（地址空间 + 加载流程）
         - 用户空间 vs 内核虚拟地址空间对比图（所有模块共享内核空间）
         - load_module() 核心流程：
           安检(vermagic) → 按段搬进内核内存 → 重定位填上难题 ① 留的 printk 空位
           → 解析参数 → 调难题 ② 登记的 mod->init() 启动 → 释放 .init 段内存
```


经过 make 编译后我们可以看到在 hello_module 的目录下多了 hello_module.ko 模块，你一定会有这样的疑问，module 到底是什么？.ko 和 .o 又有什么区别？
在了解内核模块之前，我们需要先简单了解内核的体系结构，主流的系统内核分为宏内核和微内核。微内核的实现是将内核的功能模块化，只保留系统运行所需要的最基础的服务，不同的服务进程运行在不同的地址空间，这一设计保证了系统整体的稳定性，单个服务的故障通常不会拖垮整个系统的运行，但也带来了进程间通信的开销。宏内核也称为单内核，整个内核运行在单独的地址空间上，位于内核空间的服务不需要像微内核那样进行 ipc 通信就能直接调用其余服务的函数。
Linux 是一个单内核，并且由于 Linux 跨平台的特性，它集成了许多厂商的内核驱动，如果将所有的功能都编入内核，那么内核整体会变的异常臃肿且难以维护，所以 Linux 汲取了微内核的优点，通过内核模块机制，支持动态加载内核模块；内核模块就是可以根据需要加载和卸载的内核中的代码片段。
可想把一段代码插入正在运行的内核，就需要考虑 3 个问题：
1、模块编译的时候，代码里调用了内核库函数 printk()，正常的 c 程序构建流程会在链接生成产物时找不到 printk() 的实现报错，module 是怎么编译通过的？
2、在最简的模块示例中，并没有看到 main 入口函数，内核是怎么找到入口并加载模块的？
3、内核已经运行了，加载模块时它又是怎么找到 printk() 的真实地址并执行的？

## 2.2 从 .c 到 .ko：为什么模块只是 ELF“半成品”？
```
- 对比普通 C 程序构建 4 阶段（为什么 .ko 不能是可执行文件，而是 ET_REL 半成品）
- Kbuild 两阶段构建（gcc -c -> modpost 生成 .mod.c 与 __this_module -> ld -r 合成 .ko）
- .ko 内部关键的 ELF 段（.text / .init.text / .data / .rodata / .modinfo / this_module）
- 【C 语言点拨】module_init 如何解决“static 函数隐藏 + 外部统一入口”？（__inittest 类型检查 + alias 别名）
  
解决难题 ①：.ko 为什么不能按普通 C 程序编译？（编译链接与 ET_REL）
     │   - 普通 C 编译链接 4 阶段（最后必须找齐所有函数地址，生成可执行文件）
     │   - 为什么 .ko 不行：编译时找不到 printk，所以 .ko 必须停在“半成品”（ELF 可重定位文件 ET_REL），
     │     故意把外部函数留空，等加载时再填
```



## 2.3 深入 .ko 内部：没有 main 函数，内核如何找到入口？


## 2.4 从磁盘到内核：insmod 如何完成加载与地址重定位？
- 先放一张用户态地址空间 vs 内核态地址空间对比图（解释清楚模块加载在内核共用地址空间里，以及为什么 MOD_INIT_* 执行完就释放）
- 再讲 insmod 到 load_module() 的全过程


# 3. 模块参数与 Callback 机制
## 3.1 参数的用法与 3 种传递路径
```
- 常用宏：module_param / module_param_array / module_param_string / MODULE_PARM_DESC / 权限 perm
- 三种传参方式：内核启动参数(built-in)、insmod 加载时传参、运行时通过 /sys/module/<mod>/parameters/ 读写
```

## 3.2 实现原理：为什么内核能改写我的 static 变量？
```
- 核心思想：C 语言“面向对象”封装（登记卡 kernel_param + 操作方法表 kernel_param_ops）
- 【C 语言点拨】static 限制名字但不限制指针地址；void * + 函数指针表实现类型解耦
- 自动收集机制：__section("__param") + __aligned 对齐排成数组 + 编译期类型检查(__param_check)
- 生效时机：parse_args() 发生在 module_init() 之前
```


## 3.3 运行期修改与自定义 Callback（module_param_cb）
```
- 为什么需要自定义回调（范围校验、日志记录、联动硬件）
- module_param_cb 编写示例（复用 param_set_int / param_get_int）
- 实战避坑：先校验到临时变量再赋值、不可在回调内重复加锁、insmod 传参时回调早于 init 执行
```

# 4. 模块间依赖
## 4.1 什么是模块间依赖

## 4.2 模块间依赖的使用
- 符号导出宏：EXPORT_SYMBOL / EXPORT_SYMBOL_GPL / EXPORT_SYMBOL_NS
- 编译期跨目录依赖：Module.symvers 与 KBUILD_EXTRA_SYMBOLS
- 运行期加载与卸载：insmod 顺序要求 vs depmod + modprobe 自动处理；引用计数防误删
## 4.3 为什么需要符号导出？（同模块 vs 跨模块）
- 对比：多 .c 合并成一个 .ko（靠普通全局符号即可） vs 多个独立 .ko 互调（必须导出白名单）




