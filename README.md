# Lab 5：用户堆管理与带参数系统调用

Seele 为用户进程提供 16 MiB 的匿名私有堆。用户程序用 `mmap` 分配清零的页面，用 `munmap` 撤销映射并复用虚拟地址。地址、容量和调用编号按 Seele 接口制定。见 [实验报告](docs/lab-5-report.md) · [系统设计](design.yaml) · [堆模块规格](modules/user-heap.yaml) · [Lab 5 规格](patches/lab5.yaml)。

## 地址布局与分配

堆区间为 `[0x3000, 0x1003000)`，共 4096 个 4 KiB 页。`heap_top` 是排他上界。PCB 的 `mmap` 指向按虚拟地址排序的空闲链表，节点保存 `begin/npages/next`。初始化时用一个节点描述整段空闲区，全局带锁仓库最多提供 128 个节点。代码、数据、栈、trapframe 和 trampoline 沿用 Lab 4 布局。

1. **分配**按首次适配或指定地址查找空闲区，预留拆分节点，再分配用户物理页并映射为 R/W/U、不可执行。映射完成后更新链表，支持前部、中部、尾部和整块分配。
2. **释放**先验证整段映射并预留必要节点，再清除 PTE、刷新本核 TLB、归还物理页并回收空页表。空闲区插入链表后与相邻区间合并。
3. **回收**在进程退出或故障时释放剩余映射与链表节点。分配或释放失败时回滚已取得的资源，保留调用前的映射与空闲区。

进程由同一个 CPU 在关中断的内核上下文中修改私有页表。全局节点仓库与物理页池各有独立的锁。

## 系统调用

`a7` 传编号，`a0–a2` 传参数，`a0` 返回有符号结果。

| 编号 | 调用 | 参数与结果 |
| --- | --- | --- |
| 1 | `write(fd, address, count)` | fd 1，最多 256 字节，验证完整用户缓冲区后写出 |
| 2–4 | `getpid / ticks / exit` | 沿用 Lab 4 |
| 5 | `mmap(address, npages)` | `address=0` 使用首次适配，其余地址请求固定位置。成功返回起始 VA |
| 6 | `munmap(address, npages)` | 释放从页对齐地址开始、已完整映射的区间。成功返回 0 |

无效页数、地址、范围或释放区间中的空洞返回 `-22`。可用区间、物理页、页表页或节点不足返回 `-12`。若释放需要新节点而仓库已满，原映射保留，此时仍可释放能与现有空闲区相邻合并的范围。接口支持页级匿名映射，采用立即分配。

## 构建与验证

```bash
cd ~/Work/Seele
make CONFIG=riscv64-qemu-virt-sbi build
make CONFIG=riscv64-qemu-virt-sbi run
```

正式用户程序验证多页清零、跨页写入、部分释放复用、固定地址、错误参数和 256 轮分配与释放。运行原有寄存器、时钟和串口检查后，进程带 3 页堆退出，由内核统一回收。按 **Ctrl-A**，松开后按 **X** 退出 QEMU。

```text
HEAP cross-page write OK
HEAP PASS: zero, split, merge, reuse, errors, 256 cycles
Hello from Seele U-mode, pid 1!
USER WAIT: timer and UART active
USER PASS: 4096 round trips, registers, stack, data, errors, timer
process 1 exited: status=0 syscalls=122303 user-timer=109 user-external=5
process resources reclaimed; kernel remains alive
```

![QEMU 用户堆与系统调用](pictures/lab5-user-heap.png)

```bash
python3 tools/test_lab5.py
python3 tools/test_lab5.py --extended
make CONFIG=riscv64-visionfive2-uboot build image
```

- QEMU 双核入口为 `0x80200000`。4096 次寄存器往返及用户时钟、UART 测试通过，退出后 5777 字节回显逐字节匹配。
- 1024 步独立位图模型比对链表、PTE、权限、数据和节点计数。另验证 4096 页整堆的分配与回收，以及各区间拆分及合并分支。
- 128 节点耗尽、8 个堆分配失败点、32 次带堆退出和完整范围预检查通过。释放后读写分别触发 `scause=13/15`，执行堆页触发 `scause=12`。继承的 10 类保护故障与 10 个创建失败点通过。
- VisionFive 2 验证至 ELF/FIT 构建和镜像识别，入口为 `0x40200000`。见 [验收证据](docs/lab-5-evidence)。

`--extended` 会临时修改 `main`、`proc`、`page`、`init` 的源码，请在验收结束后再编辑这些文件。脚本在 `finally` 中恢复原始字节、核对 SHA-256 并重建。正式 ELF 无探针符号，日志在 `build/lab5-checks/`。截图取自另一次 QEMU 运行，动态计数可有差异。

## 代码入口

| 文件 | 职责 |
| --- | --- |
| `kernel/mm/heap.c` | 节点仓库、区间分配、释放与堆销毁 |
| `kernel/mm/user.c`、`arch/riscv64/mm/sv39.c` | 完整范围预检查、用户页解除映射与空表回收 |
| `kernel/proc/proc.c`、`kernel/proc/syscall.c` | 进程堆生命周期、系统调用参数与返回值 |
| `user/init.S`、`tools/test_lab5.py` | 用户态演示、主机验收与故障注入 |

前置实验见 [Lab 4 README](docs/lab-4-baseline.md) · [Lab 4 实验报告](docs/lab-4-report.md)。
