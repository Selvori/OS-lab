# Lab 6：进程管理与时钟抢占调度

Seele 在启动核上轮转调度 16 个 PCB 槽中的进程，支持深拷贝 `fork`、阻塞 `wait` 和 `sleep`、僵尸回收及孤儿收养。用户态时钟中断使没有系统调用的计算进程也能让出 CPU。PID 0 完成演示后持续睡眠，内核继续处理串口和时钟。

容量、ABI 和孤儿收养策略依据课件与项目接口制定。见 [实验报告](docs/lab-6-report.md) · [系统设计](design.yaml) · [进程规格](modules/process.yaml) · [进程内存规格](modules/process-memory.yaml) · [Lab 6 规格](patches/lab6.yaml)。

## 调度与进程生命周期

```text
main → proc_make_first → proc_scheduler
     → 选择 RUNNABLE → swtch → trap_user_return → U-mode
     → ecall 或时钟中断 → trampoline → 用户陷阱处理
     → 阻塞、退出或让出 → swtch → 调度器
```

- PCB 以 `UNUSED`、`USED`、`RUNNABLE`、`RUNNING`、`SLEEPING`、`ZOMBIE` 表示状态，`USED` 用于尚未发布的进程。PID 与槽号分离。调度器从启动栈选择可运行进程，`swtch` 保存 `ra/sp/s0–s11`。每槽内核栈有独立别名和保护页。
- `fork` 深拷贝用户代码、数据、单页栈、堆及空闲链表，为子进程建立独立页表、trapframe 和内核栈。成功后发布子进程，失败时销毁未发布的资源。
- `wait` 在父 PCB 的等待通道上阻塞。子进程 `exit` 进入僵尸态并唤醒父进程，父进程从自己的内核栈回收资源。PID 0 收养孤儿。
- `sleep` 在启动核的时钟通道等待，达到期限后回到 `RUNNABLE`。每个用户态时钟节拍可触发轮转，内核态时钟只计数和唤醒。启动核关中断期间修改进程状态和睡眠条件，其他核继续服务设备。

## 系统调用

`a7` 传编号，`a0–a2` 传参数，`a0` 返回。`write/getpid/ticks/exit/mmap/munmap` 沿用编号 1–6。

| 编号 | 调用 | 结果 |
| --- | --- | --- |
| 7 | `fork()` | 父进程返回子 PID，子进程返回 0。槽用尽返回 `-11`，资源不足返回 `-12` |
| 8 | `wait(status_va)` | 返回子 PID，把 32 位状态写入可写用户地址。传 0 可忽略状态。无子进程返回 `-10`，地址无效返回 `-14` |
| 9 | `sleep(ticks)` | 以启动核 100 Hz 时钟已处理的节拍为单位。传 0 让出 CPU，超过 `0x7fffffff` 返回 `-22` |
| 10 | `yield()` | 主动让出 CPU，恢复后返回 0 |

子进程因用户故障退出时，父进程读到状态 `-1`。PID 0 调用 `exit` 返回 `-1` 并继续运行，PID 0 发生故障时内核报告致命错误。`wait` 先验证完整输出范围，无效地址会保留僵尸供后续回收。

## 构建与运行

```bash
cd ~/Work/Seele
make CONFIG=riscv64-qemu-virt-sbi build
make CONFIG=riscv64-qemu-virt-sbi run
```

正式演示显示父进程在计算子进程运行期间恢复，并完成 32 轮 `fork/wait`。按 **Ctrl-A**，松开后按 **X** 退出 QEMU。

```text
HEAP PASS: zero, split, merge, reuse, errors, 256 cycles
USER PASS: 4096 round trips, registers, stack, data, errors, timer
FORK/WAIT PASS: independent data, stack, heap, status, errors
SLEEP PASS: deadline and idle wakeup
CPU child: begin loop without syscalls
PREEMPT PASS: parent ran while CPU child busy
CPU child: registers and loop result preserved
LIFECYCLE PASS: 32 fork/wait cycles
LAB6 PASS: init pid 0 remains alive
```

![QEMU 进程管理运行画面](pictures/lab6-process-management.png)

## 验证结果

```bash
python3 tools/test_lab6.py
python3 tools/test_lab6.py --extended
make CONFIG=riscv64-visionfive2-uboot build image
```

- QEMU 正式程序通过 256 轮堆分配、4096 次寄存器往返、`fork` 隔离、睡眠唤醒、两亿轮纯计算期间的抢占及进程回收。各测试场景结束后，5777 字节 UART 回显逐字节匹配。限定路由到启动核时也能回显。
- 扩展验收覆盖先 `exit`、先 `wait`、两类孤儿、跨页状态复制、16 槽耗尽与复用和 5 类用户故障。两个纯计算子进程多次被抢占，非计数整数寄存器及栈保持正确。`fork` 的 16 个页分配失败点、128 节点耗尽和部分链表复制失败均恢复资源计数。见 [验收证据](docs/lab-6-evidence)。
- QEMU 与 VisionFive 2 的 ELF 入口分别为 `0x80200000` 和 `0x40200000`，VisionFive 2 FIT 内核载荷为 24972 字节。
- 2026-11-10，VisionFive 2 V1.3B 四核使用共享 Sv39 根 `0x4021a000` 启动。正式用户程序通过 `fork/wait`、睡眠唤醒、时钟抢占和 32 轮回收。串口 1153 字节输入得到预期的 1155 字节回显。故障注入与资源耗尽的结果来自 QEMU。见 [实机启动日志](docs/lab-6-evidence/vf2-boot-2026-11-10.txt) · [实机验收结果](docs/lab-6-evidence/vf2-result-2026-11-10.json)。

`--extended` 会临时修改 `init`、`main`、`page`、`proc` 的源码，请在验收结束后再编辑这些文件。脚本在 `finally` 中恢复原始字节、核对 SHA-256 并重建。早期脚本在对应实验分支运行。前置文档见 [Lab 5 README](docs/lab-5-baseline.md) · [Lab 5 实验报告](docs/lab-5-report.md)。
