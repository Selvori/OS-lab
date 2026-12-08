# Lab 7：块设备与缓冲

Seele 通过现代 VirtIO-MMIO 读写 QEMU virt 的 4 MiB 原始磁盘。块层以 512 字节为单位读写，提供 16 项写穿 LRU 缓存和显式 `flush`，供后续文件系统使用。驱动与缓存按课程概览及 QEMU 设备接口实现。见 [Lab 7 规格](patches/lab7.yaml) · [实验报告](docs/lab-7-report.md)。

## 读写路径

`drivers/block/virtio.c` 扫描八个 MMIO 槽并建立 split virtqueue。请求使用 DMA 缓冲区，驱动轮询完成队列。QEMU 5.1.0 的运行参数显式选择现代 MMIO 传输。

`kernel/fs/block.c` 用同一把自旋锁串行处理缓存和设备请求。读缺失时将扇区载入缓存，写成功后更新缓存，写失败则作废对应缓存项。`flush` 将同步请求发给设备。

## 构建与运行

```bash
cd ~/Work/Seele
make CONFIG=riscv64-qemu-virt-sbi build
make CONFIG=riscv64-qemu-virt-sbi run
```

默认磁盘 `build/riscv64-qemu-virt-sbi/disk.img` 首次运行时创建，后续复用。设置 `DISK=/绝对路径.raw` 可使用已有原始镜像。按 **Ctrl-A**，松开后按 **X** 退出 QEMU。

![QEMU 报告块设备容量](pictures/lab7-block-cache.png)

## 验证结果

```bash
python3 tools/test_lab7.py
make CONFIG=riscv64-visionfive2-uboot build image
```

- QEMU 5.1.0 识别 8192 个扇区，ELF 入口为 `0x80200000`。LRU 测试记录 2 次命中、18 次缺失、2 次替换。非法请求检查通过，65540 次读取跨过 16 位队列索引回绕。
- 两核各读写 64 个扇区。显式同步后，主机逐字节核对，重启读回一致。有盘和无盘都通过 Lab 6 正式程序及 5777 字节 UART 回显。
- VisionFive 2 验证至 ELF/FIT 构建，入口为 `0x40200000`。本分支的 VisionFive 2 后端报告零容量。

验收脚本使用独立测试镜像，临时修改 `main.c`，在 `finally` 中逐字节恢复后重建。见 [验收结果](docs/lab-7-evidence/results.json) · [写盘日志](docs/lab-7-evidence/write.txt) · [重启日志](docs/lab-7-evidence/restart.txt) · [Lab 6 README](docs/lab-6-baseline.md)。
