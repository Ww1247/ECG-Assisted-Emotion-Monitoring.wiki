# Raspberry Pi 的交叉编译

## 交叉编译简介

在本项目中，我们采用了与 Raspberry Pi 交叉编译的方式进行开发。交叉编译是在一种高性能平台（如 Ubuntu 系统）上编译生成的二进制文件用于在另一种低性能平台（如 Raspberry Pi）上运行的一种编译手段。与传统的本地编译方式不同的是，交叉编译使用编译工具链生成程序，使其能够在目标设备（Raspberry Pi）上运行。

由于 Raspberry Pi 的硬件性能限制，直接在 Raspberry Pi 上进行编译可能会比较慢，尤其是在处理大型项目时。通过在性能更强的 Ubuntu 系统上进行交叉编译，可以显著提高编译速度，节省开发时间。Raspberry Pi 和开发平台（Ubuntu）可能会有不同的系统环境和库版本。在开发过程中，需要确保在目标平台上运行的程序与开发平台上编译时使用的库和依赖一致，减少编译时的错误。

我们的项目是在 Ubuntu 24.04 系统上搭建交叉编译环境，以便生成适用于 Raspberry Pi OS (64位) 的二进制文件。交叉编译工具链可以通过 Ubuntu 软件包管理工具或手动安装进行配置，使用的是适合 Raspberry Pi 架构的编译工具 `aarch64-linux-gnu`。

## 主机端交叉编译环境配置
[![Windows 11](https://custom-icon-badges.demolab.com/badge/Windows%2011-0078D6?logo=windows11&logoColor=white)](#)
[![Ubuntu 24.04](https://img.shields.io/badge/Ubuntu%2024.04-E95420?logo=ubuntu&logoColor=white)](#)

在本部分中，将详细介绍基于不同操作系统的交叉编译方法。主要有两种方案可供选择：

1. Windows (VS Code) + WSL (Ubuntu)
2. 直接在 Ubuntu 系统中使用 VS Code 进行开发

<br>对于使用 Windows 操作系统的用户，推荐采用 VS Code + WSL (Ubuntu) 的组合。WSL（Windows Subsystem for Linux）是一个为 Windows 提供 Linux 子系统的功能，可以完整运行 Ubuntu，并且具备 Ubuntu 的所有核心功能。VS Code 是一款功能强大的集成开发环境（IDE），支持 Windows 和 Ubuntu 系统，并且被广泛推荐作为开发工具。该 IDE 提供了丰富的插件支持，其中包括终端功能和远程连接插件，使其成为在两种操作系统下的开发首选。在我们的项目中倾向于使用第一种方案，这种方案能够节省掉我们重新安装和配置 Ubuntu 系统的时间和精力。

### WSL 的安装

首先，需要启用 Windows 子系统 Linux (WSL) 功能。在开始菜单搜索栏中输入 "PowerShell"，右键点击 PowerShell，选择 "以管理员身份运行"。输入以下命令来启用 WSL 和虚拟机平台功能：

```powershell
wsl --install
```

> [!NOTE]  
> Hyper-V 是 WSL 2 所必需的，如果你的 Windows 版本支持，可以通过以下命令启用：
> ```powershell
> dism.exe /online /enable-feature /featurename:Microsoft-Hyper-V-All /all /norestart
> ```
> 执行完上述命令后，重启计算机以完成设置。


### 安装 Ubuntu 发行版本

使用以下命令列出所有可用的发行版

```powershell
wsl --list --online
```

执行以下命令来安装最新版本的 Ubuntu-24.04

```powershell
wsl --install -d Ubuntu-24.04
```

安装完成后，可以通过指令运行 Ubuntu

```powershell
wsl
```

或者直接在开始菜单中搜索并打开 Ubuntu。在首次启动时，Ubuntu 会要求你创建一个 Ubuntu 用户，并设置密码。

> [!CAUTION]  
> 创建 Ubuntu 用户的步骤很重要，如果不创建用户和密码，系统将以 `root` 权限运行 Ubuntu，在这个权限下，你可以直接访问所有的底层文件，这将导致难以对用户文件进行管理。

### 配置 WSL 2 （可选，推荐）

WSL 2 提供更好的性能和兼容性，支持 Linux 内核。你可以选择将 WSL 版本设置为 2。

执行以下命令来将 WSL 的默认版本设置为 2

```powershell
wsl --set-default-version 2
```

如果你之前安装的是 WSL 1 版本的 Ubuntu，可以通过以下命令将其升级为 WSL 2：

```powershell
wsl --set-version Ubuntu-22.04 2
```

### VS Code 的环境搭建

首先，下载并安装 [VS Code](https://code.visualstudio.com/download)，并在 VS Code 中安装以下几款插件：

- C++
- CMake

## Ubuntu 配置

通过指令运行

```powershell
wsl
```

进入 Ubuntu-24.04 子系统，并安装 Ubuntu-24.04 开发所需要的库：

```bash
sudo add-apt-repository universe

sudo apt update
sudo apt upgrade

sudo apt-get install build-essential cmake
sudo apt-get install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf # 可选 arm 编译器
sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
sudo apt-get install qtcreator net-tools
sudo apt-get install qt5-qmake qtbase5-dev
sudo apt-get install qtbase5-dev-tools qtconnectivity5-dev
```