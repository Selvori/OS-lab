# Lab 8：inode、目录项与路径

SeeleFS v1 将 Lab 7 的块设备组织成文件和目录。内核沿路径逐级查找目录项，支持创建与删除、偏移读写、截断和同步。在主机上使用 `mkfs.py` 制作镜像，再由内核校验并挂载。磁盘格式按课程概览制定。见 [Lab 8 规格](patches/lab8.yaml) · [实验报告](docs/lab-8-report.md)。

## 磁盘格式与访问

磁盘单位为 512 字节，扇区 0 保留，扇区 1 为超级块，之后是位图、128 项 inode 表和数据区。inode 0 保留，每个 inode 通过 12 个直接块保存最多 6144 字节。目录项固定为 32 字节，名称最长 27 字节，`.` 与 `..` 分别指向当前目录和父目录。

`kernel/fs/fs.c` 校验超级块、布局和根目录后挂载。路径解析逐分量读取目录项，文件 I/O 按偏移分解成扇区操作。创建时先初始化 inode，再发布目录项，删除时先摘除目录项，再回收 inode 和数据扇区。操作按 FS → 块层的顺序加锁。本版采用无日志格式，设备写失败后停用挂载，异常断电后可能需要重建镜像。

## 构建与运行

```bash
cd ~/Work/Seele
make CONFIG=riscv64-qemu-virt-sbi build
make CONFIG=riscv64-qemu-virt-sbi run
```

默认镜像 `build/riscv64-qemu-virt-sbi/seele-fs.img` 首次生成后复用，预置 `/etc/motd`。设置 `DISK=/绝对路径.img` 可挂载已有镜像。`python3 tools/mkfs.py 路径` 只创建新文件。按 **Ctrl-A**，松开后按 **X** 退出 QEMU。

![QEMU 挂载 SeeleFS](pictures/lab8-seelefs.png)

## 验证结果

```bash
python3 tools/test_lab8.py
make CONFIG=riscv64-visionfive2-uboot build image
```

- 路径验收涵盖绝对与相对路径、重复或尾随斜杠、`.` 与 `..`，以及父目录缺失、路径分量不是目录和分量过长。
- 6144 字节文件跨扇区读写、截断与重启读回通过。32 扇区磁盘写满时返回 5120 字节的短写，释放后可复用扇区。127 个可用 inode 全部用尽后也能回收并重新分配。
- 主机独立核对位图和 inode 的扇区归属。损坏的超级块被拒绝挂载，镜像逐字节保持原样。原有进程功能和 UART 回显通过。
- VisionFive 2 验证至 ELF/FIT 构建，本分支的存储运行验收在 QEMU 完成。

见 [验收结果](docs/lab-8-evidence/results.json) · [重启日志](docs/lab-8-evidence/case-2.txt) · [Lab 7 README](docs/lab-7-baseline.md)。
