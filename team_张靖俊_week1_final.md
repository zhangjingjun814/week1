# Week1 实验报告

> 姓名：张靖俊｜组别：组4｜学号：2025010087
> 实验日期：2026-12-03
> GitHub：https://github.com/zhangjingjun814

## 1. 实验任务

本周实验核心任务是完成 Windows + Ubuntu 20.04 双系统安装、搭建 C++ 开发环境，并掌握基础开发工具的使用，具体目标如下：

1. 完成 Windows 与 Ubuntu 20.04 的双系统安装与启动切换，理解 UEFI 引导与 GRUB 菜单的作用
2. 在 Ubuntu 系统中安装 VS Code 并配置 C++ 开发环境，实现基础程序的编译与运行
3. 掌握 Linux 终端的基础操作与 g++ 编译命令的使用
4. 学习使用 Markdown 语法撰写规范的实验报告

## 2. 实现过程

### 2.1 双系统安装

#### 2.1.1 前期准备

- 硬件环境：支持 UEFI 启动的笔记本电脑（已预装 Windows 11）
- 软件准备：Ubuntu 20.04.6 桌面版 ISO 镜像、Rufus 启动盘制作工具、容量 8GB 以上的 U 盘
- Windows 端操作：通过「磁盘管理」压缩 C 盘空间，划出未分配空间用于安装 Ubuntu；关闭 Windows 快速启动功能，避免跨系统磁盘访问异常

#### 2.1.2 U 盘启动盘制作

1. 打开 Rufus 软件，在设备列表中选中目标 U 盘
2. 引导选择项加载 Ubuntu 20.04 ISO 镜像文件
3. 分区方案选择 GPT，目标系统设置为 UEFI（非 CSM）
4. 保持其余默认设置，点击「开始」，选择以 ISO 镜像模式写入，等待制作完成

#### 2.1.3 BIOS 与启动设置

1. 重启电脑，按热键进入 BIOS 界面
2. 关闭 Secure Boot（安全启动），避免第三方驱动与内核模块加载异常
3. 确认启动模式为纯 UEFI，关闭 CSM 兼容模式
4. 将 U 盘启动项调整至第一启动顺序，保存设置并重启

#### 2.1.4 Ubuntu 系统安装

1. 从 U 盘启动进入 Ubuntu 安装向导，选择语言为简体中文
2. 安装类型选择「其他选项」，进行手动分区
3. 分区方案（UEFI 模式）：
   - 复用 Windows 原有 EFI 分区，挂载点设置为 `/boot/efi`，**不勾选格式化**
   - 创建交换空间（swap），按内存容量分配合适大小
   - 创建根分区，文件系统为 Ext4，挂载点为 `/`，分配剩余全部空间
4. 启动引导器安装位置选择系统主硬盘，确认分区信息后开始安装
5. 设置时区为上海，创建用户账户（用户名 张靖俊）与密码，等待系统安装完成

#### 2.1.5 双系统引导验证

系统安装完成重启后，成功进入 GNU GRUB 2.06 启动菜单，可自由选择进入 Ubuntu 或 Windows 系统，双系统引导功能正常。

![GRUB 双系统启动菜单](https://aka.doubaocdn.com/s/rdBppRxQY7)

菜单中可见四个启动项：

```text
Ubuntu
Ubuntu 的高级选项
Windows Boot Manager (在 /dev/nvme0n1p1)
UEFI Firmware Settings
```

### 2.2 Ubuntu 桌面环境

成功进入 Ubuntu 20.04 桌面环境，默认 GNOME 桌面运行正常，图标栏、顶部状态栏显示正常，硬件驱动与网络功能均可正常使用。

![Ubuntu 桌面界面](https://aka.doubaocdn.com/s/Ult2y0QCsu)

### 2.3 C++ 开发环境搭建

#### 2.3.1 基础编译工具安装

打开终端，执行以下命令安装编译工具链：

```bash
sudo apt update
sudo apt install build-essential gdb
```

安装完成后，系统具备 gcc、g++ 编译器与 gdb 调试器，满足 C/C++ 开发的基础需求。

#### 2.3.2 VS Code 安装与插件配置

1. 通过 Ubuntu 软件中心安装 Visual Studio Code
2. 打开 VS Code 扩展市场，安装微软官方 `C/C++` 扩展
3. 进入 C++ 环境配置引导页面，点击「Select my Default Compiler」，选择系统已安装的 g++ 作为默认编译器；页面提示通过 `sudo apt update` 与 `sudo apt install build-essential gdb` 安装编译工具，并用 `gcc --version` 验证

![VS Code C++ 扩展配置](https://aka.doubaocdn.com/s/xRdHsv6mle)

#### 2.3.3 Hello World 程序测试

1. 在用户主目录创建 `test.cpp` 文件（源码见随附压缩包 `code/test.cpp`），编写测试代码：

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello C++!" << endl;
    return 0;
}
```

2. 终端执行编译与运行命令：

```bash
cd /home/张靖俊
g++ test.cpp -o test
./test
```

3. 终端成功输出 `Hello C++!`，程序编译运行正常。

![终端编译运行结果](https://aka.doubaocdn.com/s/eP14HDu8qC)

## 3. 遇到的问题与解决方法

1. **问题：安装前不确定系统启动模式**
   - 原因：Windows 11 默认均为 UEFI 启动，若误以 Legacy 模式安装 Ubuntu 会导致引导冲突
   - 解决：在 Windows 系统信息中查看 BIOS 模式，确认为 UEFI 后，全程使用 UEFI 方式制作启动盘与安装系统

2. **问题：重启后未出现 GRUB 菜单，直接进入 Windows**
   - 原因：BIOS 启动顺序中 Windows Boot Manager 优先级高于 Ubuntu
   - 解决：进入 BIOS 设置，将 Ubuntu 启动项调整至第一优先级，保存后重启即可正常显示 GRUB 菜单

3. **问题：终端输入 g++ 提示命令不存在**
   - 原因：Ubuntu 桌面版默认未预装 C++ 编译工具
   - 解决：执行 `sudo apt install build-essential` 安装完整编译工具链后，命令即可正常使用

## 4. 总结与心得

本次实验完整完成了 Windows + Ubuntu 20.04 双系统的安装与 C++ 开发环境配置，对 Linux 系统的安装流程、磁盘分区、UEFI 引导机制有了清晰的认识。

通过手动分区与 GRUB 引导的配置，理解了双系统的启动原理；在终端使用 g++ 编译程序的过程，也熟悉了 Linux 下命令行开发的基础流程。VS Code 配合 C++ 扩展的开发环境，兼顾了图形化编辑的便捷性与命令行编译的灵活性，为后续的 Linux 开发学习打下了基础。

后续还将继续学习 Git 版本控制的基础操作，完成代码仓库的创建与提交操作。
