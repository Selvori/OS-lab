# Lab 3：中断异常初步

Seele 为每个 CPU 安装 S-mode 陷阱入口，接收 PLIC 路由的 UART 中断，并通过 SBI TIME 以 100 Hz 为目标频率安排本核时钟。实验在 QEMU 双核上验证了现场恢复、串口回显和关中断后的时钟恢复。见 [详细实验报告](docs/lab-3-report.md)。

## 陷阱入口

每核将 `stvec` 设为 Direct 模式的 `kernel_vector`。陷阱发生时，硬件记录 `sepc`、`scause` 等 CSR，并关闭本核中断。汇编入口在内核栈上建立 288 字节、16 字节对齐的陷阱帧。

| 偏移（字节） | 内容 |
| --- | --- |
| 0–248 | `x0` 至 `x31`，其中 `x0` 槽为零，`x2` 保存原 `sp` |
| 256 | `sstatus` |
| 264 | `sepc` |
| 272 | `scause` |
| 280 | `stval` |

`trap_kernel_handler()` 用 `scause` 的最高位识别中断，以编号 5 和 9 分派 S-mode 时钟及外部中断。汇编恢复 CSR 和整数寄存器，普通中断沿用原 `sepc`，`sret` 按 `SPIE` 恢复中断状态。无法处理的陷阱输出诊断并停止故障核。本阶段处理内核整数上下文，返回前保持 `SIE=0`。

## UART 与时钟

```text
UART FIFO → PLIC → kernel_vector → trap_kernel_handler → plic_claim
          → uart_intr → uart_getc → console_intr → printf → plic_complete → sret
SBI TIME → kernel_vector → trap_kernel_handler → timer_interrupt_handler
         → 重新预约 → 本核计数加一 → sret
```

启动核配置 UART 优先级，各 CPU 设置自己的 PLIC S-mode context 和阈值。领取到 UART 请求后，处理函数读空接收 FIFO，再执行 `plic_complete()`。`plic_claim()` 返回 0 时表示没有待领取请求，可直接返回。UART 接收使用中断，发送采用轮询。`uart_getc()` 返回 0–255 的数据或 `-1` 表示无数据。控制台同步回显，输入 CR 转换为换行，输出换行使用 CRLF。MMIO 访问使用 `volatile` 与 `fence`，保证设备服务先于中断完成通知。

每核通过 OpenSBI 的 SBI TIME 预约绝对到期时间 `time + TIMEBASE_HZ / TIMER_HZ`。`timer_ticks(cpu)` 原子读取该核已处理的次数。重新预约以当前 `time` 为基准，延迟期间错过的节拍不会补发。

| 参数 | QEMU virt | VisionFive 2 / JH7110 |
| --- | --- | --- |
| UART IRQ | 10 | 32 |
| UART 访问宽度 | 8 位 | 32 位 |
| UART 寄存器间隔 | 1 字节 | 4 字节 |
| PLIC S-mode context（硬件 hart ID） | 2 × hart + 1 | 2 × hart |
| 平台 timebase | 10 MHz | 4 MHz |
| 100 Hz 预约间隔 | 100000 | 40000 |

## 每核初始化

启动核初始化打印、页池、共享内核页表、PLIC 和 UART 接收，再通过 SBI HSM 启动从核。`started` 的 release/acquire 配对发布共享状态。从核等待后启用共享页表。每核安装陷阱入口、配置本地 PLIC 路由及首次 TIME 预约，设置 `sie.SEIE/STIE` 后再开启 `sstatus.SIE`。回显复用打印锁，`push_off()/pop_off()` 防止本核持锁重入，跨核互斥由自旋锁保证。

| 文件 | 职责 |
| --- | --- |
| `arch/riscv64/kernel_vector.S`、`arch/riscv64/include/asm/trap.h` | 保存与恢复现场、定义陷阱帧偏移 |
| `arch/riscv64/trap.c`、`arch/riscv64/timer.c`、`arch/riscv64/boot/sbi.c` | 安装入口、分发中断、预约时钟 |
| `drivers/irq/plic.c`、`drivers/serial/uart16550.c`、`kernel/lib/console.c` | 中断路由、串口收发和回显 |
| `arch/riscv64/include/asm/io.h`、`kernel/main.c` | MMIO 顺序与启动流程 |

## 构建与验证

```bash
cd ~/Work/Seele
make CONFIG=riscv64-qemu-virt-sbi build
make CONFIG=riscv64-qemu-virt-sbi run
make CONFIG=riscv64-visionfive2-uboot build
```

两核各输出下列就绪信息，输入字符可观察回显。按 **Ctrl-A**，松开后按 **X** 退出 QEMU。

```text
cpu 0 SBI timer ready: 100 Hz
cpu 0 UART external interrupt route ready
cpu 1 SBI timer ready: 100 Hz
cpu 1 UART external interrupt route ready
```

- QEMU 5.1.0 双核启动，ELF 入口为 `0x80200000`。正式版本回显 5777 字节，逐字节匹配。双核时钟计数从 `[36,36]` 增至 `[336,336]`，空闲时继续递增。[UART 与时钟记录](docs/lab-3-evidence/2026-10-10-uart-timer.txt)
- 临时探针通过现场恢复、锁和中断开关、双核并发页分配及打印检查。恢复源码后重新构建运行。[并发测试结果](docs/lab-3-evidence/2026-10-09-multicore.json) · [正式启动日志](docs/lab-3-evidence/2026-10-10-make-run.txt)
- 本分支验证至 VisionFive 2 ELF 构建。FIT 与板端运行属于后续分支的验收范围。
