# Lab 2：物理页管理与 Sv39 内核页表

Seele 从 4 KiB 物理页池分配内存，建立 Sv39 三级页表。启动核构建内核页表，各 CPU 分别启用同一个根，在开启地址转换后继续运行。

## 物理页分配

QEMU 的 128 MiB DRAM 从 `0x80000000` 开始，排他上界为 `0x88000000`。OpenSBI 占用前 2 MiB，内核映像从 `0x80200000` 延伸到 `kernel_end`。对齐 `kernel_end` 后，将剩余可用页按 1:3 划给内核页池和用户页池，页表页取自内核池。

两个页池各有自旋锁、空闲单链表和计数。每个空闲页的首个机器字存放后继地址。`page_alloc()` 移除表头并清零整页，空池返回 `NULL`。`page_free()` 检查范围和对齐，以 `0xa5` 填充后归还所属页池。取出或插入链表节点均为常数时间。实现见 [物理页分配器](kernel/mm/page.c)。

## 页表与权限

本阶段使用 Sv39 低地址规范区和 4 KiB 叶子页。`sv39_walk()` 按三个 9 位 VPN 从根向下查找，低 12 位为页内偏移。`sv39_map()` 拒绝未对齐、越界、重复映射和 W-only 权限。叶子预置 A 位，可写叶子同时预置 D 位。见 [Sv39 实现](arch/riscv64/mm/sv39.c)。

| 区域 | 恒等映射权限 |
| --- | --- |
| `.text` | R/X |
| `.rodata` | R |
| `.data`、BSS、启动栈和其余 DRAM | R/W |
| UART、PLIC | R/W |
| OpenSBI、CLINT | 未映射 |

链接脚本按页对齐各段边界，`kernel_vm_init()` 建表后查询代表地址，校验物理地址与权限。QEMU 和 VisionFive 2 的 PLIC 基址均为 `0x0c000000`，QEMU 映射范围为 `0x04000000` 字节。CLINT 由 OpenSBI 管理。见 [内核映射策略](kernel/mm/vm.c)。

```text
启动核  page_allocator_init → kernel_vm_init → kernel_vm_activate
        → SBI HSM 启动从核 → release-store started → arch_park
从核    acquire-load started → kernel_vm_activate → arch_park
```

`kernel_vm_activate()` 将根页表的物理页号写入本核 `satp`，再执行 `sfence.vma`。恒等映射让切换前后的 PC、栈、全局变量及 HSM 从核入口沿用原地址。用户页池在本阶段为后续用户进程预留。

## 构建与运行

```bash
cd ~/Work/Seele
make CONFIG=riscv64-qemu-virt-sbi build
make CONFIG=riscv64-qemu-virt-sbi run
make CONFIG=riscv64-visionfive2-uboot build
```

QEMU 5.1.0 使用 `-m 128M -smp 2 -bios default`，ELF 入口为 `0x80200000`。下面的双核输出取自一次实测，启动核和打印顺序可以变化。按 **Ctrl-A**，松开后按 **X** 退出 QEMU。

```text
cpu 1 is booting!
memory: kernel 0x000000008020c000-0x0000000082189000, 8061 free pages
memory: user   0x0000000082189000-0x0000000088000000, 24183 free pages
cpu 1 enabled Sv39 with root 0x000000008020c000
cpu 0 enabled Sv39 with root 0x000000008020c000
```

## 验证结果

- QEMU 双核使用同一根页表，构建启用 `-Wall -Wextra -Werror`。ELF 各段边界按 4 KiB 对齐。
- 两核对两个页池并发分配和释放。每核执行 512 轮，每轮 16 页，检查范围、对齐、唯一性、整页清零与计数恢复。分别取空两个池后得到 `NULL`，释放后计数恢复。
- 临时写入 `.text`，GDB 在 `early_trap` 捕获 `scause=15`（store page fault）及 `satp=0x800000000008020c`，验证代码页写保护。探针已移除，正式版本已重建。
- VisionFive 2 验证至 ELF 构建。实验当时缺少 `dtc`，FIT 打包和板端运行留待后续。
