# Lab 9：文件管理与 Shell

Seele 从 SeeleFS 启动用户态 `/bin/sh`，支持文件与目录操作，并通过 `fork → exec → wait` 运行磁盘程序。QEMU 使用 VirtIO 磁盘，VisionFive 2 可从 microSD 上的独立 4 MiB GPT 分区挂载 SeeleFS。文件 ABI、Shell 命令和程序格式按课程概览与项目接口制定。见 [Lab 9 规格](patches/lab9.yaml) · [实验报告](docs/lab-9-report.md)。

## 构建与使用

```bash
cd ~/Work/Seele
make CONFIG=riscv64-qemu-virt-sbi build
make CONFIG=riscv64-qemu-virt-sbi run
```

QEMU 首次运行创建 `build/riscv64-qemu-virt-sbi/seele-shell.img`，后续复用。设置 `DISK=/绝对路径.img` 可使用已有镜像。磁盘挂载或 `/bin/sh` 加载失败时，内核启动内嵌的 Lab 6 演示。按 **Ctrl-A**，松开后按 **X** 退出 QEMU。

```text
seele$ mkdir /notes
seele$ cd /notes
seele$ write report "hello world"
seele$ append report again
seele$ cat report
hello world
again
seele$ echo "external command"
external command
```

内置命令还包括 `help`、`ls [path]`、`pwd`、`rm path` 和 `sync`。可用绝对或相对路径运行前台程序，裸命令名在 `/bin` 查找。命令行支持引号、反斜杠、退格及 Ctrl-C 取消输入。

![QEMU 用户态 Shell](pictures/lab9-user-shell.png)

## 文件与程序

- 每进程有 16 个文件描述符，普通文件使用全局 48 项打开对象。独立的 `open` 使用独立偏移，`fork` 和 `dup` 共享打开对象及偏移，进程退出时释放引用。
- UART 中断将输入写入 512 字节队列。队列为空时，读取进程释放队列锁，睡眠一个时钟节拍后重试。
- `exec` 校验头部与参数，准备栈和堆后再替换用户映像。程序采用固定入口的单页 RX 格式，成功替换后保留原文件描述符和工作目录。失败时原上下文可继续执行。

## QEMU 验证

```bash
python3 tools/test_lab9.py
```

描述符及打开对象耗尽与回收、共享偏移、坏用户指针、`exec` 成功替换及失败保留均通过。主机核对 520 字节跨扇区数据与位图，QEMU 重启后数据一致。旧镜像回退通过 Lab 6 扩展验收。见 [验收结果](docs/lab-9-evidence/results.json) · [Shell 操作](docs/lab-9-evidence/commands.txt) · [重启日志](docs/lab-9-evidence/restart.txt) · [Lab 8 README](docs/lab-8-baseline.md)。

## VisionFive 2 microSD 验证

```bash
make CONFIG=riscv64-visionfive2-uboot build image
python3 tools/test_vf2_gpt.py
```

板端从 U-Boot 加载 FIT 到 RAM，使用已有 V1.3B DTB 启动。SDIO1 后端沿用 U-Boot 配置的时钟与引脚，验证主备 GPT 的头和分区表后，只向块层提供符合规格的 `seelefs` 分区。实测分区起点 LBA 为 `112263168`，长度为 8192 个 512 字节扇区。GPT 缺失、损坏或分区不符合要求时会走回退路径。

2026-11-17，VisionFive 2 V1.3B 四核启动，从卡执行 `/bin/sh` 和 `/bin/echo`。Shell 向 `/vf2-check/data` 写入 1000 字节并执行 `sync`。按 RST 后重新加载同一 FIT，重新挂载并只读打开文件，1000 字节与首轮及主机期望逐字节一致。验证覆盖同步后的物理复位。见 [SD 存储验收](docs/lab-9-evidence/vf2-sd-2026-11-17/README.md) · [读回记录](docs/lab-9-evidence/vf2-sd-2026-11-17/persistence.json) · [早期基础实机验收](docs/lab-9-evidence/vf2-2026-11-17/README.md)。
