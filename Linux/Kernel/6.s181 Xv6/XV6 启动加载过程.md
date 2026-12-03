# XV6 (RISC-V) 启动与加载过程详解

xv6 (RISC-V) 的加载与启动过程经历了从 **硬件复位（QEMU 加载） -> 机器模式 (M-mode) -> 监管者模式 (S-mode) -> 用户模式 (U-mode)** 的完整特权级演进。下面按照执行顺序结合源码详细解析整个过程。

---

## 一、QEMU 加载内核与链接布局

当执行 `make qemu` 时，QEMU 模拟器的启动参数决定了物理内存的初始状态。

[Makefile](file:///home/ysw/workspace/xv6-riscv/Makefile#L190-L194)
```makefile
QEMUOPTS = -machine virt -bios none -kernel $K/kernel -m 128M -smp $(CPUS) -nographic
QEMUOPTS += -global virtio-mmio.force-legacy=false
QEMUOPTS += -drive file=fs.img,if=none,format=raw,id=x0
QEMUOPTS += -device virtio-blk-device,drive=x0,bus=virtio-mmio-bus.0
```

* `-bios none`：不使用 OpenSBI 等外部固件。
* `-kernel kernel/kernel`：QEMU 会直接解析 ELF 格式的内核镜像 `kernel/kernel`，将其加载到物理内存地址 `0x80000000` 处（QEMU `virt` 机器中 DRAM 的起始物理地址，低于 `0x80000000` 的地址用于 MMIO 设备映射）。

为了确保内核的第一条指令正好位于 `0x80000000`，链接脚本 `kernel/kernel.ld` 做了如下布局：

[kernel/kernel.ld](file:///home/ysw/workspace/xv6-riscv/kernel/kernel.ld#L1-L21)
```ld
OUTPUT_ARCH( "riscv" )
ENTRY( _entry )

SECTIONS
{
  /*
   * ensure that entry.S / _entry is at 0x80000000,
   * where qemu's -kernel jumps.
   */
  . = 0x80000000;

  .text : {
    kernel/build/entry.o(_entry)
    *(.text .text.*)
    . = ALIGN(0x1000);
    _trampoline = .;
    *(trampsec)
    . = ALIGN(0x1000);
    ASSERT(. - _trampoline == 0x1000, "error: trampoline larger than one page");
    PROVIDE(etext = .);
  }
```

* `ENTRY( _entry )` 指定了 ELF 入口符号为 `_entry`。
* `. = 0x80000000;` 将起始链接地址设为 `0x80000000`，并强制将 `entry.o` 中的 `_entry` 段放在 `.text` 段的最开头。随后依次排列 `.rodata`、`.data`、`.bss`，并在内核末尾导出符号 `end`（供后续物理内存分配器确定可用内存起点）。

---

## 二、汇编入口与初始栈设置（M-mode）

QEMU 完成加载后，所有 CPU 核心（RISC-V 中称为 **hart**）都会在 **机器模式 (Machine Mode, M-mode)** 下从 `0x80000000`（即 `_entry`）开始执行。此时分页机制尚未开启，虚拟地址直接等于物理地址。

[kernel/entry.S](file:///home/ysw/workspace/xv6-riscv/kernel/entry.S#L5-L21)
```assembly
.section .text
.global _entry
_entry:
        # set up a stack for C.
        # stack0 is declared in start.c,
        # with a 4096-byte stack per CPU.
        # sp = stack0 + ((hartid + 1) * 4096)
        la sp, stack0
        li a0, 1024*4
        csrr a1, mhartid
        addi a1, a1, 1
        mul a0, a0, a1
        add sp, sp, a0
        # jump to start() in start.c
        call start
spin:
        j spin
```

`_entry` 只做一件事：**为每个 CPU 核心设置独立的 C 语言初始调用栈**。
1. `stack0` 是在 `start.c` 中定义的全局字节数组，大小为 `4096 * NCPU`。
2. 通过 `csrr a1, mhartid` 读取当前核心编号 `hartid`。
3. 由于栈是向下增长的，编号为 `hartid` 的核心的栈顶被设置为 `stack0 + (hartid + 1) * 4096`。
4. 栈指针 `sp` 就绪后，执行 `call start` 跳转到 C 函数 `start()`。

---

## 三、机器模式初始化与降权到监管者模式（M-mode -> S-mode）

在 `start()` 中，所有核心仍在 M-mode 下运行。由于操作系统内核主体运行在权限较低的 **监管者模式 (Supervisor Mode, S-mode)**，`start()` 的核心任务是配置底层硬件 CSR 寄存器，然后通过 `mret` 指令“伪造”一次异常返回，降权进入 S-mode 的 `main()`。

[kernel/start.c](file:///home/ysw/workspace/xv6-riscv/kernel/start.c#L10-L66)
```c
// entry.S needs one stack per CPU.
__attribute__((aligned(16))) char stack0[4096 * NCPU];

// entry.S jumps here in machine mode on stack0.
void
start()
{
  // set M Previous Privilege mode to Supervisor, for mret.
  unsigned long x = r_mstatus();
  x &= ~MSTATUS_MPP_MASK;
  x |= MSTATUS_MPP_S;
  w_mstatus(x);

  // set M Exception Program Counter to main, for mret.
  // requires gcc -mcmodel=medany
  w_mepc((uint64)main);

  // disable paging for now.
  w_satp(0);

  // delegate all interrupts and exceptions to supervisor mode.
  w_medeleg(0xffff);
  w_mideleg(0xffff);
  w_sie(r_sie() | SIE_SEIE | SIE_STIE);

  // configure Physical Memory Protection to give supervisor mode
  // access to all of physical memory.
  w_pmpaddr0(0x3fffffffffffffull);
  w_pmpcfg0(0xf);

  // enable hardware updates of page table A and D bits
  w_menvcfg(r_menvcfg() | MENVCFG_ADUE);

  // ask for clock interrupts.
  timerinit();

  // keep each CPU's hartid in its tp register, for cpuid().
  int id = r_mhartid();
  w_tp(id);

  // switch to supervisor mode and jump to main().
  asm volatile("mret");
}

// ask each hart to generate timer interrupts.
void
timerinit()
{
  // enable the sstc extension (i.e. stimecmp).
  w_menvcfg(r_menvcfg() | MENVCFG_STCE);

  // allow supervisor to use stimecmp and time.
  w_mcounteren(r_mcounteren() | 2);

  // ask for the very first timer interrupt.
  w_stimecmp(r_time() + 1000000);
}
```

`start()` 具体执行的步骤如下：
1. **设置返回特权级 (`mstatus.MPP`)**：将 `mstatus` 寄存器中的 `MPP` (Machine Previous Privilege) 字段设为 `MSTATUS_MPP_S`，表示执行 `mret` 后切换到 S-mode。
2. **设置返回地址 (`mepc`)**：将 `main` 函数的地址写入 `mepc` 寄存器，`mret` 会将 PC 跳转到该地址。
3. **暂时关闭分页 (`satp = 0`)**：刚进入 S-mode 时页表尚未建立，先保持物理地址直通。
4. **中断与异常委托 (`medeleg` / `mideleg` / `sie`)**：默认情况下 RISC-V 的所有异常和中断都由 M-mode 处理。这里将异常和中断全部委托给 S-mode 处理，并开启 S-mode 的外部中断 (`SIE_SEIE`) 和定时器中断 (`SIE_STIE`)。
5. **配置物理内存保护 (PMP)**：通过 `pmpaddr0` 和 `pmpcfg0` 允许 S-mode 读写和执行全部 56 位物理地址空间（否则 S-mode 访问内存会触发访问异常）。
6. **配置页表硬件标志位 (`menvcfg.ADUE`)**：开启硬件自动更新页表项的 Accessed/Dirty 位。
7. **初始化时钟中断 (`timerinit`)**：启用 RISC-V 的 `sstc` 扩展，允许 S-mode 直接读写 `stimecmp` 寄存器，并预约约 `1,000,000` 个时钟周期后的第一次时钟中断。
8. **保存核心 ID 到 `tp` 寄存器**：S-mode 下无法读取 M-mode 专属的 `mhartid` 寄存器，因此将 `mhartid` 存入通用寄存器 `tp` (Thread Pointer)，后续内核函数 `cpuid()` 直接通过读取 `tp` 获取当前 CPU 编号。
9. **执行 `mret`**：硬件自动将特权级切换为 S-mode，并将 `PC` 设为 `mepc`（即 `main()`）。

---

## 四、内核子系统初始化（S-mode）

进入 `main()` 后，所有 CPU 核心以主从协同的方式完成内核初始化：**0 号核心 (`cpuid() == 0`) 负责初始化所有全局子系统以及自身的硬件寄存器；其他核心自旋等待，待全局初始化完成后只初始化各自核心私有的硬件寄存器**。

[kernel/main.c](file:///home/ysw/workspace/xv6-riscv/kernel/main.c#L7-L45)
```c
volatile static int started = 0;

// start() jumps here in supervisor mode on all CPUs.
void
main()
{
  if (cpuid() == 0) {
    consoleinit();
    printkinit();
    printk("\n");
    printk("xv6 kernel is booting\n");
    printk("\n");
    kinit();            // physical page allocator
    kvminit();          // create kernel page table
    kvminithart();      // turn on paging
    procinit();         // process table
    trapinit();         // trap vectors
    trapinithart();     // install kernel trap vector
    plicinit();         // set up interrupt controller
    plicinithart();     // ask PLIC for device interrupts
    binit();            // buffer cache
    iinit();            // inode table
    fileinit();         // file table
    virtio_disk_init(); // emulated hard disk
    userinit();         // first user process

    __atomic_store_n(&started, 1, __ATOMIC_RELEASE);
  } else {
    while (__atomic_load_n(&started, __ATOMIC_ACQUIRE) == 0)
      ;

    printk("hart %d starting\n", cpuid());
    kvminithart();  // turn on paging
    trapinithart(); // install kernel trap vector
    plicinithart(); // ask PLIC for device interrupts
  }

  scheduler();
}
```

0 号核心依次初始化的模块如下：
1. **控制台与输出 (`consoleinit` / `printkinit`)**：初始化自旋锁与 UART 串口芯片，使内核可以通过 `printk` 打印 `"xv6 kernel is booting"`。
2. **物理内存分配器 (`kinit`)**：将内核结束符号 `end` 到物理内存上限 `PHYSTOP` (`0x88000000`，共 128MB) 之间的所有物理页按 4KB 切分，挂入空闲页链表 `kmem.freelist`。
3. **内核页表与开启分页 (`kvminit` / `kvminithart`)**：
   * `kvminit()` 分配并建立全局内核页表 `kernel_pagetable`，将 UART、VIRTIO、PLIC、内核代码段（R+X）、内核数据与剩余物理内存（R+W）按恒等映射（虚拟地址 = 物理地址）写入页表，同时将跳板页 `trampoline` 映射到虚拟地址空间最高一页 `TRAMPOLINE`。
   * `kvminithart()` 将 `kernel_pagetable` 的物理页号写入 `satp` 寄存器并执行 `sfence.vma` 刷新 TLB，**正式开启 Sv39 三级分页机制**。因为内核区采用恒等映射，开启分页后下一条指令依然能无缝衔接执行。
4. **进程表与内核栈 (`procinit`)**：遍历进程数组 `proc[NPROC]`，初始化锁，并在内核虚拟地址高处为每个进程分配一页物理内存作为内核栈 `kstack`（下方留一页无效的 Guard Page 防止栈溢出）。
5. **中断与陷阱向量 (`trapinit` / `trapinithart`)**：初始化时钟锁，并将当前核心的 `stvec` 寄存器指向 `kernelvec`，使得在内核态发生的中断和异常统一跳转到 `kernelvec` 处理。
6. **外部中断控制器 (`plicinit` / `plicinithart`)**：配置 PLIC (Platform-Level Interrupt Controller)，开启 UART（中断号 10）和 VirtIO 磁盘（中断号 1）的外部中断路由。
7. **文件系统与磁盘底层结构 (`binit` / `iinit` / `fileinit` / `virtio_disk_init`)**：初始化块缓存 (Buffer Cache) 双向链表、内存索引节点表 (Inode Table)、全局打开文件表 (File Table) 以及 VirtIO 磁盘驱动队列。
8. **创建第一个用户进程 (`userinit`)**：准备 1 号进程 `initproc`。
9. **唤醒从核 (`started = 1`)**：通过原子写释放标志位 `started`。其他核心跳出 `while` 循环后，依次调用 `kvminithart()`、`trapinithart()`、`plicinithart()` 开启各自核心的分页、异常入口与中断使能。
10. **进入调度器 (`scheduler`)**：所有核心最终都调用 `scheduler()` 开始调度进程。

---

## 五、创建第一个进程与首次上下文切换

接下来重点看 `userinit()` 是如何构造第一个进程的，以及 `scheduler()` 如何将它调度上 CPU。

[kernel/proc.c](file:///home/ysw/workspace/xv6-riscv/kernel/proc.c#L109-L150)
```c
static struct proc *
allocproc(void)
{
  struct proc *p;

  for (p = proc; p < &proc[NPROC]; p++) {
    acquire(&p->lock);
    if (p->state == UNUSED) {
      goto found;
    } else {
      release(&p->lock);
    }
  }
  return 0;

found:
  p->pid = allocpid();
  p->state = USED;

  // Allocate a trapframe page.
  if ((p->trapframe = (struct trapframe *)kalloc()) == 0) {
    freeproc(p);
    release(&p->lock);
    return 0;
  }

  // An empty user page table.
  p->pagetable = proc_pagetable(p);
  if (p->pagetable == 0) {
    freeproc(p);
    release(&p->lock);
    return 0;
  }

  // Set up new context to start executing at forkret,
  // which returns to user space.
  memset(&p->context, 0, sizeof(p->context));
  p->context.ra = (uint64)forkret;
  p->context.sp = p->kstack + PGSIZE;

  return p;
}
```

[kernel/proc.c](file:///home/ysw/workspace/xv6-riscv/kernel/proc.c#L218-L231)
```c
// Set up first user process.
void
userinit(void)
{
  struct proc *p;

  p = allocproc();
  initproc = p;

  p->cwd = namei("/");

  p->state = RUNNABLE;

  release(&p->lock);
}
```

在 `userinit()` 中：
1. 调用 `allocproc()` 在进程表中找到第一个 `UNUSED` 槽位，分配 `pid = 1`。
2. 为其分配一页 `trapframe`（用于保存用户态寄存器）和一张仅映射了 `TRAMPOLINE` 与 `TRAPFRAME` 的空用户页表 `p->pagetable`。
3. **关键设置**：将内核线程上下文 `p->context.ra`（返回地址寄存器）设为 `forkret` 函数的地址，将 `p->context.sp` 设为该进程内核栈栈顶 `p->kstack + PGSIZE`。
4. 将当前工作目录 `p->cwd` 指向根目录 `"/"`，并将状态置为 `RUNNABLE`。

随后 CPU 进入 `scheduler()` 主循环：

[kernel/proc.c](file:///home/ysw/workspace/xv6-riscv/kernel/proc.c#L444-L454)
```c
    for (p = proc; p < &proc[NPROC]; p++) {
      acquire(&p->lock);
      if (p->state == RUNNABLE) {
        // Switch to chosen process.  It is the process's job
        // to release its lock and then reacquire it
        // before jumping back to us.
        p->state = RUNNING;
        c->proc = p;
        swtch(&c->context, &p->context);
```

当扫描到刚才创建的 1 号进程 `initproc` 时：
* 将其状态设为 `RUNNING`，调用汇编函数 `swtch(&c->context, &p->context)`。
* `swtch` 保存当前 CPU 调度器的寄存器到 `c->context`，然后加载 `p->context` 中的寄存器。此时栈指针 `sp` 切换到了 1 号进程的内核栈，返回地址 `ra` 变成了 `forkret`。
* 当 `swtch` 末尾执行 `ret` 指令时，CPU 便直接跳转到了 `forkret()`！

---

## 六、挂载文件系统、加载 `/init` 并返回用户态（S-mode -> U-mode）

1 号进程开始在内核态执行 `forkret()`：

[kernel/proc.c](file:///home/ysw/workspace/xv6-riscv/kernel/proc.c#L512-L543)
```c
void
forkret(void)
{
  extern char userret[];
  static int first = 1;
  struct proc *p = myproc();

  // Still holding p->lock from scheduler.
  release(&p->lock);

  if (first) {
    first = 0;

    // File system initialization must be run in the context of a
    // regular process (e.g., because it calls sleep), and thus cannot
    // be run from main().
    fsinit(ROOTDEV);

    // We can invoke kexec() now that file system is initialized.
    // Put the return value (argc) of kexec into a0.
    p->trapframe->a0 = kexec("/init", (char *[]){"/init", 0});
    if (p->trapframe->a0 == -1) {
      panic("exec");
    }
  }

  // return to user space, mimicing usertrap()'s return.
  prepare_return();
  uint64 satp = MAKE_SATP(p->pagetable);
  uint64 trampoline_userret = TRAMPOLINE + (userret - trampoline);
  ((void (*)(uint64))trampoline_userret)(satp);
}
```

这里有三个非常精妙的设计：
1. **为什么在 `forkret` 中初始化文件系统 (`fsinit`)？**
   因为 `fsinit()` 需要读取磁盘上的超级块 (Superblock) 并重放恢复日志 (Log Recovery)，而磁盘 I/O 是异步的，等待磁盘中断期间必须调用 `sleep()` 休眠让出 CPU。`sleep()` 要求当前必须处于一个有效的进程上下文 (`myproc() != 0`) 中，因此不能在 `main()` 中直接调用，必须放到第一个进程被调度上 CPU 后的 `forkret()` 中执行。
2. **内核直接调用 `kexec("/init", ...)`**：
   文件系统就绪后，`first` 分支直接调用 `kexec` 从磁盘加载 `/init` ELF 可执行文件到 1 号进程的用户页表中，分配用户栈，并将：
   * `p->trapframe->epc` 设置为 `/init` 的 ELF 入口地址（即 `init.c` 的 `main`）；
   * `p->trapframe->sp` 设置为用户栈顶；
   * `p->trapframe->a0` 设置为 `kexec` 的返回值 `argc`（这里是 1）。
3. **切换到用户态 (`prepare_return` -> `userret`)**：

[kernel/trap.c](file:///home/ysw/workspace/xv6-riscv/kernel/trap.c#L105-L132)
```c
void
prepare_return(void)
{
  struct proc *p = myproc();

  // we're about to switch the destination of traps from
  // kerneltrap() to usertrap(). because a trap from kernel
  // code to usertrap would be a disaster, turn off interrupts.
  intr_off();

  // send syscalls, interrupts, and exceptions to uservec in trampoline.S
  uint64 trampoline_uservec = TRAMPOLINE + (uservec - trampoline);
  w_stvec(trampoline_uservec);

  // set up trapframe values that uservec will need when
  // the process next traps into the kernel.
  p->trapframe->kernel_satp = r_satp();         // kernel page table
  p->trapframe->kernel_sp = p->kstack + PGSIZE; // process's kernel stack
  p->trapframe->kernel_trap = (uint64)usertrap;
  p->trapframe->kernel_hartid = r_tp(); // hartid for cpuid()

  // set up the registers that trampoline.S's sret will use
  // to get to user space.

  // set S Previous Privilege mode to User.
  unsigned long x = r_sstatus();
  x &= ~SSTATUS_SPP; // clear SPP to 0 for user mode
  x |= SSTATUS_SPIE; // enable interrupts in user mode
  w_sstatus(x);

  // set S Exception Program Counter to the saved user pc.
  w_sepc(p->trapframe->epc);
}
```

[kernel/trampoline.S](file:///home/ysw/workspace/xv6-riscv/kernel/trampoline.S#L100-L153)
```assembly
.globl userret
userret:
        # usertrap() returns here, with user satp in a0.
        # return from kernel to user.

        # flush icache, in case this is the first time
        # we're running this proc on this hart.
        fence.i

        # switch to the user page table.
        sfence.vma zero, zero
        csrw satp, a0
        sfence.vma zero, zero

        li a0, TRAPFRAME

        # restore all but a0 from TRAPFRAME
        ld ra, 40(a0)
        ld sp, 48(a0)
        ...
        ld t6, 280(a0)

	# restore user a0
        ld a0, 112(a0)
        
        # return to user mode and user pc.
        # prepare_return() sets up sstatus and sepc.
        sret
```

* `prepare_return()` 将 `stvec` 改为用户态陷阱入口 `uservec`，在 `trapframe` 中备份好内核页表、内核栈顶和 `usertrap` 地址（供下次系统调用或中断陷入内核时使用），并将 `sstatus.SPP` 清零（表示返回 U-mode），将 `sepc` 设为 `p->trapframe->epc`（`/init` 的入口地址）。
* 随后跳转到跳板页中的 `userret`（因为 `TRAMPOLINE` 在内核页表和用户页表中虚拟地址完全相同，切换页表不会导致取指崩溃）。
* `userret` 将用户页表写入 `satp`，从 `TRAPFRAME` 恢复全部 31 个通用寄存器（包括用户栈 `sp` 以及参数 `a0`/`a1`），最后执行 `sret`。
* 硬件执行 `sret` 后，特权级降为 **U-mode**，PC 跳转到 `sepc`，正式开始执行用户态 `/init` 程序！

---

## 七、用户态 `init` 进程与启动 Shell（U-mode）

此时 CPU 已处于用户态，开始执行 `/init`（由 `user/init.c` 编译生成）：

[user/init.c](file:///home/ysw/workspace/xv6-riscv/user/init.c#L12-L54)
```c
char *argv[] = {"sh", 0};

int
main(void)
{
  int pid, wpid;

  if (open("console", O_RDWR) < 0) {
    mknod("console", CONSOLE, 0);
    open("console", O_RDWR);
  }
  dup(0); // stdout
  dup(0); // stderr

  for (;;) {
    printf("init: starting sh\n");
    pid = fork();
    if (pid < 0) {
      printf("init: fork failed\n");
      exit(1);
    }
    if (pid == 0) {
      exec("sh", argv);
      printf("init: exec sh failed\n");
      exit(1);
    }

    for (;;) {
      // this call to wait() returns if the shell exits,
      // or if a parentless process exits.
      wpid = wait((int *)0);
      if (wpid == pid) {
        // the shell exited; restart it.
        break;
      } else if (wpid < 0) {
        printf("init: wait returned an error\n");
        exit(1);
      } else {
        // it was a parentless process; do nothing.
      }
    }
  }
}
```

1. **建立标准输入/输出/错误 (`fd 0, 1, 2`)**：
   尝试打开 `"console"`，如果文件系统中尚不存在该设备文件，则调用系统调用 `mknod("console", CONSOLE, 0)` 创建主设备号为 `CONSOLE` 的设备节点，随后将其打开（获得最小可用文件描述符 `0`，作为标准输入 `stdin`）。接着通过两次 `dup(0)` 复制出文件描述符 `1` (`stdout`) 和 `2` (`stderr`)。
2. **派生并监管 Shell (`fork` + `exec("sh")`)**：
   打印 `"init: starting sh\n"`，然后通过 `fork()` 创建子进程，在子进程中调用 `exec("sh", argv)` 启动交互式命令行 Shell（打印 `$ ` 提示符等待用户输入）。
3. **回收孤儿进程与重启 Shell (`wait`)**：
   `init` 进程自身进入死循环调用 `wait()`，一方面负责为所有孤儿进程回收资源（僵尸进程清理），另一方面如果 `sh` 退出，则跳出内层循环重新 `fork` + `exec` 启动一个新的 `sh`。

至此，xv6 从加电复位到出现 `$ ` 交互提示符的完整加载与启动流程全部完成。

---

## 八、xv6 加载与启动全流程全景图
  ### 一、xv6 启动全流程全景图（按特权级与多核时间线）
```text
    +======================================================================================+
    | 阶段 0：硬件加电与镜像加载 (QEMU)                                                    |
    +======================================================================================+
      QEMU (-kernel kernel/kernel) 解析 ELF，按照 kernel/kernel.ld 将内核加载到物理地址 0x80000000
      所有 CPU 核心 (Hart 0 ~ N-1) 的 PC 均指向 0x80000000 (_entry)，分页关闭 (VA == PA)
                                              │
                                              ▼
    +======================================================================================+
    | 阶段 1：机器模式 (M-mode) —— 栈初始化与底层硬件配置                                  |
    +======================================================================================+
      [kernel/entry.S] _entry (所有 Hart 并行执行)
        ├── 读取 mhartid，计算当前核心的初始栈顶：sp = stack0 + (hartid + 1) * 4096
        └── call start
              │
              ▼
      [kernel/start.c] start() (所有 Hart 并行执行)
        ├── 设置 mstatus.MPP = S-mode (准备降权到监管者模式)
        ├── 设置 mepc = main          (准备跳转到 main 函数)
        ├── 设置 satp = 0             (暂时禁用分页)
        ├── 设置 medeleg / mideleg    (将所有异常与中断委托给 S-mode 处理)
        ├── 配置 PMP (pmpaddr0/cfg0)  (允许 S-mode 访问全部物理内存)
        ├── timerinit()               (启用 sstc 扩展，设置第一次时钟中断 stimecmp)
        ├── 设置 tp = mhartid         (将核心编号保存到 tp 寄存器，供 cpuid() 读取)
        └── 执行 mret 指令 ───────────► 硬件原子操作：特权级切换为 S-mode，PC 跳转到 main()
                                              │
                                              ▼
    +======================================================================================+
    | 阶段 2：监管者模式 (S-mode) —— 主从核协同初始化内核                                  |
    +======================================================================================+
      [kernel/main.c] main()
              │
              ├───────────────────────────────┴───────────────────────────────┐
              ▼ (cpuid() == 0 : 主核 Hart 0)                                  ▼ (cpuid() != 0 : 从核)
      ┌───────────────────────────────────────────────────┐           ┌───────────────────────────┐
      │ 1. consoleinit / printkinit : 初始化串口控制台     │           │ while (started == 0)      │
      │ 2. kinit        : 释放 end~PHYSTOP 物理页到空闲链表│           │   ; // 自旋等待主核完成   │
      │ 3. kvminit      : 创建全局内核页表 kernel_pagetable│           └─────────────┬─────────────┘
      │ 4. kvminithart  : 写 satp，正式开启 Sv39 分页     │                         │
      │ 5. procinit     : 初始化进程表，分配各进程内核栈  │                         │
      │ 6. trapinit     : 初始化 ticks 锁                 │                         │
      │ 7. trapinithart : 设置 stvec = kernelvec          │                         │
      │ 8. plicinit / plicinithart : 配置外部中断控制器   │                         │
      │ 9. binit / iinit / fileinit / virtio_disk_init    │                         │
      │ 10. userinit()  : 创建 1 号进程 initproc          │                         │
      │     ├── allocproc() 分配 proc[0] (pid = 1)        │                         │
      │     ├── 分配 trapframe 与空用户页表 (含跳板页映射)│                         │
      │     ├── 伪造内核上下文：context.ra = forkret      │                         │
      │     │                   context.sp = p->kstack    │                         │
      │     └── 设置 cwd = "/"，状态设为 RUNNABLE         │                         │
      │ 11. started = 1 : 唤醒其他所有核心 ───────────────┼─────────────────────────┤
      └─────────────────────────┬─────────────────────────┘                         ▼
                                │                                     ┌───────────────────────────┐
                                │                                     │ 1. kvminithart (开启分页) │
                                │                                     │ 2. trapinithart(设 stvec) │
                                │                                     │ 3. plicinithart(开中断)   │
                                │                                     └─────────────┬─────────────┘
                                └─────────────────────┬─────────────────────────────┘
                                                      ▼
    +======================================================================================+
    | 阶段 3：监管者模式 (S-mode) —— 进程调度与挂载根文件系统                              |
    +======================================================================================+
      [kernel/proc.c] scheduler() (所有 Hart 进入死循环扫描 proc 表)
        ├── 某核心发现 initproc (pid=1) 状态为 RUNNABLE
        ├── 将其设为 RUNNING，调用 swtch(&c->context, &p->context)
        └── swtch 恢复 p->context 并执行 ret ──► PC 跳转到 p->context.ra (即 forkret)
                                                      │
                                                      ▼
      [kernel/proc.c] forkret() (在 1 号进程的内核栈上执行)
        ├── release(&p->lock) 释放调度器持有的进程锁
        ├── 首次执行 (first == 1)：
        │     ├── fsinit(ROOTDEV) : 读取磁盘超级块、恢复日志 (内部需调用 sleep，故必须在进程上下文执行)
        │     └── kexec("/init", {"/init", 0}) :
        │           ├── 从磁盘读取 /init ELF 文件，映射到 p->pagetable
        │           ├── 分配用户栈，压入参数 "/init"
        │           └── 设置 p->trapframe->epc = /init 的 main 入口地址，sp = 用户栈顶
        ├── prepare_return() [kernel/trap.c] :
        │     ├── 关中断，设置 stvec = TRAMPOLINE 中的 uservec
        │     ├── 在 trapframe 中保存内核页表、内核栈顶、usertrap 地址、当前 hartid
        │     └── 设置 sstatus.SPP = U-mode, sstatus.SPIE = 1, sepc = trapframe->epc
        └── 跳转到跳板页 userret(MAKE_SATP(p->pagetable)) [kernel/trampoline.S]
              ├── csrw satp, a0       (从内核页表切换为用户页表)
              ├── 从 TRAPFRAME 恢复全部 31 个用户通用寄存器 (ra, sp, a0...)
              └── 执行 sret 指令 ─────► 硬件原子操作：特权级切换为 U-mode，PC 跳转到 sepc
                                                      │
                                                      ▼
    +======================================================================================+
    | 阶段 4：用户模式 (U-mode) —— 1 号进程 /init 与启动 Shell                             |
    +======================================================================================+
      [user/init.c] main() (PID = 1)
        ├── mknod("console", CONSOLE, 0) & open("console", O_RDWR) ──► 建立 fd 0 (stdin)
        ├── dup(0) & dup(0)                                        ──► 建立 fd 1 (stdout), fd 2 (stderr)
        └── for (;;) 死循环：
              ├── fork() 创建子进程
              │     ├── [子进程 PID=2] exec("sh", {"sh", 0}) ──► 启动交互式 Shell，输出 "$ " 提示符
              │     └── [父进程 PID=1] wait(0) 阻塞等待，负责回收退出的 Shell 或孤儿进程
```

```text
[硬件加电 / QEMU 启动]
  │
  ├── QEMU 参数: -bios none -kernel kernel/kernel
  ├── 链接脚本 : kernel/kernel.ld 将 _entry 固定在物理地址 0x80000000
  └── 初始状态 : 所有 CPU 核心 (Hart 0 ~ N-1) 处于 M-mode，分页关闭 (VA == PA)，PC = 0x80000000
        │
        ▼
[阶段 1：M-mode 机器模式初始化]
  │
  ├─► kernel/entry.S : _entry                        (所有核心并行执行)
  │     ├── 读取 mhartid 获取当前 CPU 编号
  │     ├── 设置每个核心独立的 C 栈: sp = stack0 + (hartid + 1) * 4096
  │     └── call start
  │
  └─► kernel/start.c : start()                       (所有核心并行执行)
        ├── mstatus.MPP = S-mode                     (设置 mret 返回后的特权级为 S-mode)
        ├── mepc = main                              (设置 mret 的跳转目标地址为 main)
        ├── satp = 0                                 (暂不开启分页)
        ├── medeleg = 0xffff, mideleg = 0xffff       (将异常和中断全部委托给 S-mode)
        ├── sie |= SIE_SEIE | SIE_STIE               (开启 S-mode 外部中断与时钟中断使能)
        ├── pmpaddr0 / pmpcfg0                       (配置物理内存保护，允许 S-mode 访问全部物理内存)
        ├── timerinit()                              (开启 sstc 扩展，设置 stimecmp 预约首次时钟中断)
        ├── tp = mhartid                             (将 hartid 存入 tp 寄存器，供 cpuid() 使用)
        └── asm("mret")                              (特权级降为 S-mode，PC 跳转到 main)
              │
              ▼
[阶段 2：S-mode 内核子系统初始化]
  │
  └─► kernel/main.c : main()
        │
        ├── [分支 A：主核 cpuid() == 0]
        │     ├── consoleinit() / printkinit()       (初始化串口 UART 与控制台锁，打印启动信息)
        │     ├── kinit()                            (将内核末尾 end 到 PHYSTOP 的物理内存按页加入空闲链表)
        │     ├── kvminit()                          (创建全局内核页表 kernel_pagetable，建立恒等映射与跳板页)
        │     ├── kvminithart()                      (将 kernel_pagetable 写入 satp，开启 Sv39 分页)
        │     ├── procinit()                         (初始化进程表 proc[NPROC]，映射各进程的内核栈 kstack)
        │     ├── trapinit() / trapinithart()        (设置 stvec = kernelvec，接管内核态中断与异常)
        │     ├── plicinit() / plicinithart()        (配置 PLIC 中断控制器，使能 UART 和 VirtIO 磁盘中断)
        │     ├── binit() / iinit() / fileinit()     (初始化块缓存 Buffer Cache、inode 表、全局文件表)
        │     ├── virtio_disk_init()                 (初始化模拟磁盘硬件队列)
        │     ├── userinit()                         (创建 1 号进程 initproc，详见阶段 3)
        │     └── started = 1                        (原子写入标志位，通知从核开始初始化)
        │
        └── [分支 B：从核 cpuid() != 0]
              ├── while (started == 0) ;             (自旋等待主核完成全局初始化)
              ├── kvminithart()                      (在当前核心开启 Sv39 分页)
              ├── trapinithart()                     (在当前核心设置 stvec = kernelvec)
              └── plicinithart()                     (在当前核心使能外部设备中断)
                    │
                    ▼
[阶段 3：S-mode 首个进程创建、调度与根文件系统挂载]
  │
  ├─► kernel/proc.c : userinit()                     (刚才由主核在 main 中调用)
  │     ├── allocproc()                              (分配 proc[0]，设置 pid = 1)
  │     │     ├── 分配一页 trapframe                 (用于保存用户态寄存器)
  │     │     ├── proc_pagetable()                   (创建空用户页表，仅映射 TRAMPOLINE 和 TRAPFRAME)
  │     │     ├── p->context.ra = forkret            (伪造切换上下文返回地址，使首次调度跳转到 forkret)
  │     │     └── p->context.sp = p->kstack + PGSIZE (设置 1 号进程的内核栈顶)
  │     ├── p->cwd = namei("/")                      (设置当前工作目录为根目录)
  │     └── p->state = RUNNABLE                      (标记为可运行状态)
  │
  ├─► kernel/proc.c : scheduler()                    (所有核心进入调度主循环)
  │     ├── 遍历 proc[] 找到状态为 RUNNABLE 的 1 号进程 initproc
  │     ├── 将其状态改为 RUNNING，绑定到当前 CPU (c->proc = p)
  │     └── swtch(&c->context, &p->context)          (保存调度器上下文，恢复 1 号进程上下文，ret 跳入 forkret)
  │
  ├─► kernel/proc.c : forkret()                      (1 号进程在内核态的入口)
  │     ├── release(&p->lock)                        (释放 scheduler 加的进程锁)
  │     ├── 首次执行检查 (if (first))：
  │     │     ├── fsinit(ROOTDEV)                    (读取磁盘超级块、恢复事务日志；因需 sleep 故必须在进程上下文执行)
  │     │     └── kexec("/init", {"/init", 0})       (从磁盘加载 /init ELF 到用户页表，分配用户栈)
  │     │           ├── p->trapframe->epc = /init 的 ELF 入口地址 (main)
  │     │           ├── p->trapframe->sp  = 用户栈顶地址
  │     │           └── p->trapframe->a0  = argc (1)
  │     ├── prepare_return() [kernel/trap.c]
  │     │     ├── stvec = TRAMPOLINE + uservec       (切换异常入口为用户态陷阱处理函数 uservec)
  │     │     ├── trapframe 保存内核页表/内核栈/usertrap/hartid (供下次陷入内核使用)
  │     │     ├── sstatus.SPP = U-mode, SPIE = 1     (设置 sret 返回到用户态并开启中断)
  │     │     └── sepc = p->trapframe->epc           (设置 sret 的跳转目标为 /init 入口)
  │     └── 调用跳板页 userret(MAKE_SATP(p->pagetable))
  │
  └─► kernel/trampoline.S : userret                  (位于内核与用户共享虚拟地址的跳板页)
        ├── csrw satp, a0                            (切换页表：从 kernel_pagetable 切换到用户页表)
        ├── ld ra, sp, gp ... a0 (from TRAPFRAME)    (从 TRAPFRAME 恢复全部 31 个通用寄存器)
        └── sret                                     (特权级降为 U-mode，PC 跳转到 sepc)
              │
              ▼
[阶段 4：U-mode 用户态 init 进程与 Shell 启动]
  │
  └─► user/init.c : main()                           (1 号进程在用户态开始执行)
        ├── mknod("console", ...) & open("console")  (创建并打开控制台设备文件，获得 fd = 0 标准输入)
        ├── dup(0) & dup(0)                          (复制出 fd = 1 标准输出、fd = 2 标准错误)
        └── for (;;) 循环：
              ├── fork() 派生子进程
              │     ├── [子进程 pid=2] exec("sh")    (加载执行 /sh，打印 "$ " 提示符等待用户输入命令)
              │     └── [父进程 pid=1] wait(0)       (阻塞等待：若 sh 退出则重启 sh，同时负责回收孤儿进程)
```

---

## 九、启动过程中三次关键控制流跳转总结

| 跳转节点 | 所在文件与函数 | 触发指令 | 跳转前状态 | 跳转后状态 | 核心寄存器设置 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 降权进入内核主函数** | `kernel/start.c` (`start`) | `mret` | **M-mode** (物理地址直通，栈为 `stack0`) | **S-mode** (`main`，栈仍为 `stack0`) | `mstatus.MPP = S`, `mepc = main`, `tp = mhartid` |
| **2. 调度器切换到 1 号进程** | `kernel/proc.c` (`scheduler` -> `swtch`) | `ret` | **S-mode** (调度器线程，栈为 `stack0`) | **S-mode** (1 号进程内核态，栈为 `p->kstack`) | `p->context.ra = forkret`, `p->context.sp = p->kstack + PGSIZE` |
| **3. 降权返回到用户态 `/init`** | `kernel/trampoline.S` (`userret`) | `sret` | **S-mode** (1 号进程内核态，使用内核页表) | **U-mode** (`user/init.c:main`，使用用户页表与用户栈) | `sstatus.SPP = U`, `sepc = trapframe->epc`, `satp = p->pagetable` |

---

## 十、前置关键基础知识详解与经典教材章节对照指南

xv6 的启动代码不到 200 行，但把**编译链接、RISC-V 硬件体系结构、虚拟内存、中断异常、进程调度、文件系统与 Unix 接口**浓缩在了一起。

针对上面这套启动流程，下面按照从底层硬件到上层操作系统的顺序，详细列出需要补充的 **6 大类关键基础知识**，并附上你手头的 **《计算机组成与设计：硬件/软件接口（RISC-V 版）》（简称 COD-RV）**、**《操作系统导论》（简称 OSTEP）** 以及 **《xv6 Book》（xv6 官方配套教材）** 的对应小节指南。

---

### 1. 编译、链接与程序内存布局（看懂 `kernel.ld` 和 `_entry` 的前提）

平时写应用层 C 代码直接从 `main()` 开始，但操作系统没有宿主环境替它做初始化，必须自己管理二进制布局和运行栈：

* **关键基础知识详解**：
  * **ELF 文件格式与段（Section）的概念**：
    * 理解 `.text`（代码段）、`.rodata`（只读数据）、`.data`（已初始化全局变量）、`.bss`（未初始化全局变量）分别存放什么。
  * **链接脚本（Linker Script，`kernel.ld`）的作用**：
    * 为什么链接器可以决定哪段代码放在内存地址 `0x80000000`？
    * 链接脚本导出的符号（如 `etext`、`end`）在 C 语言里为什么能直接当成地址指针来用？
  * **C 语言运行的前提条件（为什么必须先写汇编 `entry.S`）**：
    * C 语言的函数调用、局部变量完全依赖**栈（Stack）**和栈指针寄存器 `sp`。硬件刚通电时 `sp` 里的值是随机或无效的，所以必须先用几行汇编把 `sp` 指向一块合法内存（即 `stack0` 数组），然后才能 `call` C 函数。
* **对应教材章节**：
  * **《计算机组成与设计 RISC-V 版》(COD-RV) 第 2 章（指令：计算机的语言）**：
    * **`2.8 支持计算机硬件的过程`**：必读！详解过程调用 6 个步骤、`sp (x2)` 栈指针、`ra (x1)` 返回地址、`a0~a7` 参数寄存器，以及调用者保存寄存器（`t0~t6`）与被调用者保存寄存器（`s0~s11`）的区别。
    * **`2.10 32 位立即数和寻址的 RISC-V 编址`**：理解 PC 相对寻址与伪指令（对应 `entry.S` 中的 `la sp, stack0`）。
    * **`2.12 翻译并启动程序`**：必读！详解 `C源码 -> 编译器 -> 汇编器 -> 链接器(Linker) -> 加载器(Loader)` 全流程，以及 ELF 目标文件各段在内存中的布局，看懂 `kernel.ld` 是如何排布各个段并指定 `0x80000000` 入口的。

---

### 2. RISC-V 寄存器与特权级架构（看懂 `entry.S`、`start.c`、`trap.c`、`trampoline.S` 的前提）

xv6 运行在 RISC-V 64 位架构上，启动过程本质上是一次“特权级层层下放”的过程：

* **关键基础知识详解**：
  * **通用寄存器与调用约定（Calling Convention）**：
    * 重点认识几个特殊用途的通用寄存器：`sp`（栈指针）、`ra`（Return Address，函数返回地址，执行 `ret` 时 PC 会跳到 `ra` 指向的地址）、`tp`（Thread Pointer，xv6 用来存当前 CPU 核心编号）、`a0~a7`（函数参数与返回值）。
  * **三级特权模式（Privilege Modes）**：
    * **M-mode（机器模式）**：最高权限，CPU 刚上电时所处的模式，只能访问物理地址。
    * **S-mode（监管者/内核模式）**：操作系统内核运行的模式，可以使用虚拟内存分页，但部分硬件配置受限。
    * **U-mode（用户模式）**：普通应用程序（如 `/init`、`sh`）运行的模式，权限最低，不能直接执行特权指令或访问内核内存。
  * **CSR（控制与状态寄存器）与特权返回指令（`mret` / `sret`）**：
    * 理解 `mstatus` / `sstatus`（记录之前处于什么特权级 `MPP`/`SPP`、中断开关状态）、`mepc` / `sepc`（记录异常返回时的目标 PC 地址）。
    * **核心技巧——“伪造异常返回”**：RISC-V 没有直接从高特权级跳到低特权级的 `jmp` 指令。要从 M-mode 降权到 S-mode，必须把目标特权级写入 `mstatus.MPP`，把目标函数地址写入 `mepc`，然后执行 `mret`（假装从一次异常中返回），硬件就会自动降权并跳转。从 S-mode 降权到 U-mode 执行 `sret` 也是完全一样的道理。
  * **物理内存保护（PMP）与异常委托（`medeleg` / `mideleg`）**：
    * 知道为什么 M-mode 需要把中断和异常的处理权“下放（委托）”给 S-mode，以及为什么要开放物理内存访问权限给 S-mode。
* **对应教材章节**：
  * **《操作系统导论》(OSTEP) 第 6 章（机制：受限直接执行）——【全场最核心必读章节】**：
    * **`6.1 基本技巧：受限直接执行`**
    * **`6.2 问题 1：受限的操作`**：用最通俗的语言解释了用户态与内核态硬件隔离、Trap（陷入内核）与 Return-from-trap（从陷阱返回用户态）、硬件如何在内核栈/Trapframe 上保存寄存器、以及为什么内核必须在启动时初始化陷阱表（即 `trapinithart` 设置 `stvec`）。
  * **《计算机组成与设计 RISC-V 版》(COD-RV) 第 4 章（处理器）**：
    * **`4.9 异常（Exceptions）`**：从 CPU 硬件数据通路角度讲解 RISC-V 发生异常/中断时，硬件如何把 PC 存入 `sepc`、把原因存入 `scause` 并跳转到 `stvec` 向量地址。
  * **《xv6 Book》**：
    * **`第 2 章 2.2 User mode, supervisor mode, and system calls`**
    * **`第 4 章 4.1 RISC-V trap machinery` & `4.2 Traps from user space`**（逐行讲 `uservec`、`userret` 和 `trapframe`）。

---

### 3. 物理内存管理与 Sv39 虚拟内存分页（看懂 `kinit`、`kvminit`、`kvminithart`、`userret` 的前提）

这是启动流程中最容易让人晕头转向的部分（地址空间的切换）：

* **关键基础知识详解**：
  * **MMIO（内存映射 I/O）与物理地址空间布局**：
    * 为什么物理地址 `0x80000000` 以下是给串口（UART）、磁盘（VirtIO）、中断控制器（PLIC）用的，而 `0x80000000` 以上才是真正的内存条（DRAM）？
  * **三级页表机制（RISC-V Sv39）与 `satp` 寄存器**：
    * CPU 是如何通过 `satp` 寄存器找到根页表，并把 39 位虚拟地址翻译成 56 位物理地址的？
    * 什么是 **恒等映射（Direct/Identity Mapping，虚拟地址 == 物理地址）**？为什么内核页表要采用恒等映射？（因为刚把页表写入 `satp` 开启分页的那一瞬间，CPU 取下一条指令的地址还是原来的物理地址值，如果虚拟地址不等于物理地址，下一条指令就会取指崩溃）。
  * **跳板页（Trampoline）与双页表切换**：
    * 在 xv6 中，内核有内核页表，用户进程有用户页表。从内核返回用户态时（`userret`），需要执行 `csrw satp` 切换页表。理解为什么这段切换页表的汇编代码必须放在一个叫 `TRAMPOLINE` 的特殊页里（因为只有这一页在内核页表和用户页表里映射在**完全相同的虚拟地址**上，切换 `satp` 前后代码不会跑飞）。
* **对应教材章节**：
  * **《计算机组成与设计 RISC-V 版》(COD-RV) 第 5 章（大容量和高速度：开发存储器层次结构）**：
    * **`5.7 虚拟存储器`**：必读！这一节直接以 **RISC-V Sv39 三级页表** 为例，画出了虚拟页号拆分（9+9+9+12 位）、页表基址寄存器、PTE 权限位（`R/W/X/U/V/A/D`）以及 TLB（快表，对应 `sfence.vma`）的完整硬件结构图。
  * **《操作系统导论》(OSTEP) 第一部分（内存虚拟化）**：
    * **`第 15 章 机制：地址转换`**：理解硬件动态重定位与 OS 的职责边界。
    * **`第 18 章 分页：介绍`**、**`第 19 章 分页：快速地址转换 (TLB)`**、**`第 20 章 分页：较小的表`**：理解多级页表为什么能省内存，以及进程切换时为什么要换页表寄存器并刷 TLB。
  * **《xv6 Book》**：
    * **`第 3 章 Page tables`（`3.1 Paging hardware`, `3.2 Kernel address space`, `3.3 Code: creating an address space`）**：逐行分析 xv6 的 `kvminit` 和 `kvminithart`。

---

### 4. 中断、异常与陷阱帧（看懂 `trapinithart`、`prepare_return`、`trampoline.S` 的前提）

* **关键基础知识详解**：
  * **中断向量寄存器 `stvec`**：
    * 当发生系统调用、除零异常或时钟中断时，硬件会自动把 PC 跳转到 `stvec` 寄存器指向的地址（内核态下指向 `kernelvec`，用户态下指向 `uservec`）。
  * **陷阱帧（`struct trapframe`）与内核栈（`kstack`）**：
    * 用户程序和内核共用一套 CPU 寄存器。当在内核与用户态之间切换时，必须有一个地方用来保存和恢复用户的 31 个通用寄存器和用户 PC（`epc`），这个数据结构就是 `trapframe`。
    * 同时 `trapframe` 还预先存好了内核页表地址 `kernel_satp`、当前进程的内核栈顶 `kernel_sp`、内核陷阱处理函数 `usertrap` 以及 `kernel_hartid`，供下次从用户态陷入内核时使用。
* **对应教材章节**：
  * **《操作系统导论》(OSTEP) 第 6 章 `6.2 问题 1：受限的操作`**
  * **《计算机组成与设计 RISC-V 版》(COD-RV) 第 4 章 `4.9 异常（Exceptions）`**
  * **《xv6 Book》第 4 章 `Traps and system calls`（`4.1 ~ 4.3`）**

---

### 5. 进程控制块、内核线程上下文切换与休眠同步（看懂 `userinit`、`scheduler`、`swtch`、`forkret` 的前提）

这是理解“第一个进程是怎么跑起来的”的核心：

* **关键基础知识详解**：
  * **进程状态机与 `struct proc`**：
    * 一个进程在内核眼里就是一个结构体 `struct proc`，包含它的状态（`UNUSED` / `RUNNABLE` / `RUNNING` / `SLEEPING`）、页表指针（`pagetable`）、陷阱帧（`trapframe`）、内核栈（`kstack`）和内核上下文（`context`）。
    * 区分 `trapframe` 与 `context`：`trapframe` 保存的是进出用户态时的 31 个用户寄存器；`context` 保存的是内核线程在 `swtch` 切换时的 14 个被调用者保存寄存器。
  * **协程/上下文切换原理（`swtch.S`）**：
    * `swtch(&old_context, &new_context)` 到底做了什么？它只保存当前 CPU 的被调用者保存寄存器（`ra`, `sp`, `s0~s11`），然后把新进程的这几个寄存器加载进 CPU，最后执行一条 `ret`。
    * **核心技巧——“伪造首次调度上下文”**：因为 `ret` 指令的本质是“跳转到 `ra` 寄存器指向的地址”，所以在 `allocproc()` 创建第一个进程时，内核故意把 `p->context.ra = forkret`。当调度器 `scheduler()` 第一次调用 `swtch` 切换到 1 号进程时，`swtch` 最后的 `ret` 就会顺理成章地跳进 `forkret()` 函数开始执行。
  * **为什么文件系统初始化 `fsinit` 不能放在 `main` 里，必须放在 `forkret` 里？**
    * 理解 **忙等待（Spin）** 与 **休眠调度（Sleep/Wakeup）** 的区别：读磁盘很慢，需要调用 `sleep()` 让当前进程休眠等待磁盘中断；而 `sleep()` 必须挂起一个正在运行的进程（需要 `myproc()` 存在）。在 `main()` 执行期间还没有任何进程在运行，所以必须等调度器把 1 号进程调度上 CPU、进入 `forkret()` 后，才能初始化文件系统。
* **对应教材章节**：
  * **《操作系统导论》(OSTEP) 第 4 章（抽象：进程）**：
    * **`4.1 ~ 4.5`**：讲解进程的机器状态（内存、寄存器、PC、栈）、进程状态转换图（Running / Ready / Blocked），书里直接贴了 xv6 的 `struct proc` 和 `struct context` 源码！
  * **《操作系统导论》(OSTEP) 第 6 章（机制：受限直接执行）**：
    * **`6.3 问题 2：在进程之间切换`**：必读！详解时钟中断抢占与上下文切换，书末附录直接给出了伪代码和 xv6 的 `swtch` 汇编解释。
  * **《操作系统导论》(OSTEP) 第二部分（并发）与第三部分（持久性）**：
    * **`第 28 章 锁`** & **`第 30 章 条件变量`**：理解自旋锁 `p->lock`、多核同步 `started` 标志位、以及 `sleep()` / `wakeup()` 机制。
    * **`第 36 章 I/O 设备`**、**`第 40 章 文件系统实现`** & **`第 42 章 崩溃一致性：FSCK 和日志`**：理解为什么读磁盘要休眠让出 CPU，以及 `binit`（块缓存）、`iinit`（inode）、超级块（Superblock）和日志恢复（`initlog`）。
  * **《xv6 Book》**：
    * **`第 2 章 2.6 Code: starting xv6, the first process and system call`**（专门讲启动和第一个进程！）
    * **`第 7 章 Scheduling`（`7.1 Multiplexing`, `7.2 Code: Context switching`, `7.3 Code: Scheduling`, `7.4 Sleep and wakeup`）**：专门拆解 `swtch`、`scheduler`、`forkret` 和 `sleep`。

---

### 6. Unix 进程模型与文件描述符（看懂 `kexec` 和 `user/init.c` 的前提）

* **关键基础知识详解**：
  * **`fork` + `exec` + `wait` 三剑客**：
    * 理解 Unix 系统是如何通过 `fork()` 复制进程、通过 `exec()` 将磁盘上的 ELF 文件加载到当前进程内存并替换代码段/数据段/用户栈、以及父进程如何通过 `wait()` 回收子进程的。
  * **标准文件描述符（`fd 0, 1, 2`）与 `dup` 机制**：
    * 理解 Unix “一切皆文件”以及 **“每次 `open` 总是分配当前最小的未使用的整数作为 fd”** 的规则。看懂 `init.c` 是如何利用这个规则连续调用 `open("console")`、`dup(0)`、`dup(0)` 依次构造出 `0`（标准输入）、`1`（标准输出）、`2`（标准错误），并让子进程 `sh` 自动继承它们的。
* **对应教材章节**：
  * **《操作系统导论》(OSTEP) 第 5 章（插叙：进程 API）**：
    * **`5.1 ~ 5.4`**：必读！透彻讲解 `fork()`、`exec()`、`wait()` 的配合方式以及为什么 Unix 把创建进程拆成 `fork` 和 `exec` 两步。
  * **《操作系统导论》(OSTEP) 第 39 章（插叙：文件和目录）**：
    * 详解文件描述符（fd）分配规则、`open`、`dup` 以及父子进程共享打开文件表的机制。
  * **《xv6 Book》**：
    * **`第 1 章 Operating system interfaces`（`1.1 Processes and memory`, `1.2 I/O and File descriptors`）**。

---

### 附：由浅入深的学习与调试路线建议

1. **第一阶段（约 2~3 小时，打通软硬件概念与接口）**：
   * 读 **COD-RV `2.8` & `2.12`**（搞懂栈指针 `sp`、返回地址 `ra` 和 ELF 链接）
   * 读 **OSTEP `第 4、5、6 章`** 与 **《xv6 Book》`第 1、2 章`**（建立用户态/内核态、进程 API、特权级切换 `sret`、上下文切换 `swtch` 和文件描述符的直觉）。看完这一步，启动流程 70% 的疑惑都会解开。
2. **第二阶段（约 2~3 小时，攻克特权级与分页硬件细节）**：
   * 读 **COD-RV `4.9`（异常） & `5.7`（虚拟存储器 Sv39 页表）**（或 **OSTEP `第 18~20 章`**）
   * 配合阅读 **《xv6 Book》`第 3 章（页表）` 和 `第 4 章（陷阱与系统调用）`**，彻底搞明白 `satp`、`stvec`、`trapframe`、`trampoline` 和 `sret`。
3. **第三阶段（约 1~2 小时，搞懂进程调度切换）**：
   * 读 **《xv6 Book》`第 7 章（调度）`**，重点看 `swtch.S` 和 `forkret` 的配合。
4. **第四阶段（单步调试验证，融会贯通）**：
   * 在终端使用 `make qemu-gdb` 配合 GDB，在 `_entry`、`start`、`main`、`userinit`、`forkret`、`userret` 这几个关键节点打上断点，一边单步执行一边观察 `pc`、`sp`、`satp` 的变化，整个启动流程就会彻底烂熟于心。
