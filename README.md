# Lab 1：机器启动、格式化输出与自旋锁

Seele 从 OpenSBI 进入 RISC-V S-mode，初始化 16550 UART，并通过 SBI HSM 启动从核。QEMU 的两个 CPU 各输出一条完整的启动信息。随后的实验沿用这套启动入口、控制台和自旋锁。

## 启动与同步

```text
OpenSBI → _entry → start → arch_early_init → main
  启动核  print_init → printf → SBI HSM 启动从核 → release-store started
  从核    secondary_entry → start → main → acquire-load started → printf
  每核    arch_park
```

| 模块 | 职责 |
| --- | --- |
| `arch/riscv64/boot/entry.S` | 冷启动清零 BSS，记录 `boot_hart`。两个入口都为当前 hart 设置独立的 16 KiB 栈及 `tp`、`gp` |
| `arch/riscv64/boot/start.c` | 初始化早期 S-mode 状态，调用 `main()` |
| `kernel/main.c` | 用 `arch_is_boot_cpu()` 识别启动核。启动核通过 `started` 发布已初始化的共享状态，从核等待后再打印 |
| `kernel/lock/spinlock.c` | 通过带 acquire/release 语义的原子操作建立跨核互斥。`push_off()/pop_off()` 防止持锁期间本核中断重入，最外层解锁后恢复原中断状态 |
| `kernel/lib/print.c`、`kernel/lib/console.c` | 打印锁覆盖整个 `printf()`，支持 `%d`、`%x`、`%p`、`%c`、`%s` 和 `%%`。断言失败时由 `panic()` 通过 SBI 输出诊断，绕过打印锁 |
| `drivers/serial/uart16550.c` | 轮询 16550 UART 的发送状态，通过 MMIO 写入字符 |

## 构建与验证

```bash
cd ~/Work/Seele
make CONFIG=riscv64-qemu-virt-sbi build
riscv64-linux-gnu-readelf -h build/riscv64-qemu-virt-sbi/kernel.elf | grep 'Entry point'
make CONFIG=riscv64-qemu-virt-sbi run
```

QEMU 5.1.0 与 OpenSBI 双核启动通过。ELF 入口为 `0x80200000`。若启动输出止于 OpenSBI，先核对入口。早期构建中，GNU build-id 将入口推到 `0x80200024`，链接时加入 `--build-id=none` 后恢复到装载地址。

```text
cpu 1 is booting!
cpu 0 is booting!
```

OpenSBI 可以选择任一启动 hart，两行顺序随之变化。按 **Ctrl-A**，松开后按 **X** 退出 QEMU。

临时格式化测试输出 `d=-12345 x=2a p=0x0000000080200000 c=A s=hello %`。测试后恢复 `main.c` 的原始字节，重新构建并核对文件摘要。
