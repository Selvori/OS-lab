# Lab 4：第一个用户态进程

Seele 建立独立的 Sv39 用户页表，通过 `swtch` 和 trampoline 启动第一个 U-mode 进程。用户程序以 `ecall` 请求内核服务，并从陷阱返回后继续执行。结束时，内核切回启动栈再回收进程资源。ABI 与实现依据课件及现有接口制定。见 [实验报告](docs/lab-4-report.md) · [系统设计](design.yaml) · [Lab 4 规格](patches/lab4.yaml)。

## 进程与陷阱

首进程由启动核运行，其余核继续处理设备中断。PCB 保存 PID、运行核、状态、页表、堆上界、用户栈页数、内核栈、`ctx` 和 `tf`。`swtch` 用 `ctx` 保存内核继续执行所需的 `ra`、`sp`、`s0–s11`。用户陷阱帧保存整数寄存器及进内核所需的 `satp`、栈、处理函数、hart 和 `gp`。用户态 FS/VS 关闭，陷阱处理期间保持 `SIE=0`。

```text
proc_make_first → proc_run → swtch → trap_user_return → user_return → sret → U-mode
ecall → user_vector → 切换内核 satp/sp/gp/tp → trap_user_handler → syscall_dispatch
退出或故障 → proc_finish → swtch → 启动栈 → proc_destroy
```

内核态陷阱继续使用 `kernel_vector`。trampoline 在两套页表中同址映射，使页表切换期间仍可取指，切换后刷新 TLB。进程退出或发生用户故障时，回收页表及私有页，两个页池计数恢复，内核继续处理串口和时钟。

## 用户地址空间

页大小为 4096 字节，地址上界为 `VA_MAX = 1UL << 38`。

| 区域 | 起始 VA | 权限 |
| --- | --- | --- |
| 空页 | `0` | 未映射 |
| 用户代码与只读常量 | `0x1000` | R/X/U |
| 用户数据 | `0x2000` | R/W/U |
| 堆起点 | `0x3000` | 预留，未映射 |
| 内核栈保护页 | `0x3fffffb000` | 未映射 |
| 进程内核栈 | `0x3fffffc000` | R/W，U=0 |
| 单页用户栈 | `0x3fffffd000` | R/W/U |
| trapframe | `0x3fffffe000` | R/W，U=0 |
| trampoline | `0x3ffffff000` | R/X，U=0 |

用户栈从 trapframe 边界向低地址增长。内核栈与 trampoline 在内核页表中也有高地址映射，内核 C 代码通过物理恒等映射访问 trapframe。内核 DRAM 和 MMIO 对 U-mode 不可访问。

## 系统调用

`a7` 传编号，`a0–a2` 传参数，`a0` 返回有符号结果。普通中断保留 `epc`，系统调用将 `epc` 增加 4 后返回。

| 编号 | 调用 | 行为 |
| --- | --- | --- |
| 1 | `write(fd, address, count)` | 接受 fd 1，最多 256 字节，返回写入字节数 |
| 2 | `getpid()` | 返回 1 |
| 3 | `ticks()` | 返回本核已处理的时钟中断数 |
| 4 | `exit(status)` | 切回启动上下文，回收进程 |

`write` 先验证完整缓冲区的 U/R 权限，再经物理别名复制。错误码为 `-9`（fd）、`-14`（地址）、`-22`（长度）。未知调用返回 `-38`。

## 构建与验证

```bash
cd ~/Work/Seele
make CONFIG=riscv64-qemu-virt-sbi build
make CONFIG=riscv64-qemu-virt-sbi run
```

用户程序检查寄存器、栈、数据和系统调用，等待 100 个时钟节拍后退出。退出后串口仍可回显。按 **Ctrl-A**，松开后按 **X** 退出 QEMU。

```text
process 1 entering U-mode: entry=0x0000000000001000 stack=0x0000003fffffe000
Hello from Seele U-mode, pid 1!
USER WAIT: timer and UART active
USER PASS: 4096 round trips, registers, stack, data, errors, timer
process 1 exited: status=0 syscalls=208845 user-timer=102 user-external=6
process resources reclaimed; kernel remains alive
```

计数随运行时机变化。截图取自另一次 QEMU 正式运行。

![QEMU 首进程运行截图](pictures/lab4-user-process.png)

```bash
python3 tools/test_lab4.py
python3 tools/test_lab4.py --extended
make CONFIG=riscv64-visionfive2-uboot build image
```

- QEMU 5.1.0 双核启动，入口为 `0x80200000`。4096 次系统调用往返通过，用户进程运行期间能处理时钟和 UART，退出后 5777 字节回显逐字节匹配。
- 扩展验收覆盖 10 类用户故障、10 个分配失败点、32 次创建与销毁，以及映射权限和 `copyin` 边界。故障进程结束后内核继续回显。见 [验收证据](docs/lab-4-evidence)。
- VisionFive 2 验证至 ELF/FIT 构建和镜像识别，入口为 `0x40200000`。此前内核的上板结果见 [Lab 3 基线](docs/lab-3-vf2-baseline.md)。

`--extended` 会临时修改源码，请在验收结束后再编辑涉及的文件。脚本在 `finally` 中恢复原始字节、核对 SHA-256 并重建。日志在 `build/lab4-checks/`，正式 ELF 无探针符号。

## 代码入口

| 文件或目录 | 职责 |
| --- | --- |
| `kernel/proc/`、`kernel/mm/user.c` | PCB 生命周期、系统调用、用户映射和 `copyin` |
| `arch/riscv64/user_trap.c`、`arch/riscv64/trampoline.S` | 用户陷阱、切换页表、恢复现场 |
| `arch/riscv64/switch.S`、`arch/riscv64/include/asm/usertrap.h` | 内核上下文切换、C 与汇编共用的陷阱帧偏移 |
| `user/`、`modules/` | 用户程序与链接脚本、模块规格 |
