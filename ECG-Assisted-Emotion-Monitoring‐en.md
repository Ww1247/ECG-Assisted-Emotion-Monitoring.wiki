# Raspberry Pi Cross‐Compilation

## Cross-Compilation Overview

In this project, we used cross-compilation with Raspberry Pi. Cross-compilation is a means of compiling binaries from one high-performance platform (e.g. Ubuntu) to run on another low-performance platform (e.g. Raspberry Pi). Unlike traditional native compilation, cross-compilation uses a chain of compilation tools to generate a programme that will run on the target device (Raspberry Pi).

Due to the hardware performance limitations of the Raspberry Pi, compiling directly on the Raspberry Pi can be slow, especially when working on large projects. By cross-compiling on the more powerful Ubuntu system, you can significantly improve compilation speed and save development time. the Raspberry Pi and the development platform (Ubuntu) may have different system environments and library versions. During the development process, you need to ensure that the application running on the target platform is consistent with the libraries and dependencies used when compiling on the development platform to reduce compile-time errors.

Our project is to build a cross-compilation environment on an Ubuntu 24.04 system in order to generate binaries for the Raspberry Pi OS (64-bit). The cross-compilation toolchain can be configured via the Ubuntu package management tool or manually installed, using the compilation tool `aarch64-linux-gnu` for the Raspberry Pi architecture.

## Host-side Cross-compile Environment Configuration

[![Windows 11](https://custom-icon-badges.demolab.com/badge/Windows%2011-0078D6?logo=windows11&logoColor=white)](#)
[![Ubuntu 24.04](https://img.shields.io/badge/Ubuntu%2024.04-E95420?logo=ubuntu&logoColor=white)](#)

This section details the cross-compilation methods based on different operating systems. There are two main methods available:

1. Windows (VS Code) + WSL (Ubuntu)
2. Developing directly in Ubuntu with VS Code

<br>For users of Windows operating systems, the combination of VS Code + WSL (Ubuntu) is recommended. WSL (Windows Subsystem for Linux) is a Linux subsystem for Windows that runs Ubuntu in its entirety, with all of Ubuntu's core features. VS Code is a powerful Integrated Development Environment (IDE) that supports both Windows and Ubuntu systems and is widely recommended as a development tool. The IDE offers extensive plug-in support, including terminal functionality and remote connection plug-ins, making it the preferred choice for development on both operating systems. We preferred the first option in our project, which saved us the time and effort of reinstalling and reconfiguring the Ubuntu system.

### WSL Installation

Firstly, the Windows Subsystem Linux (WSL) feature needs to be enabled. Type ‘PowerShell’ in the Start Menu search bar, right-click PowerShell, and select ‘Run as Administrator’. Enter the following commands to enable the WSL and VM platform features:

```powershell
wsl --install
```

> [!NOTE]  
> Hyper-V is required for WSL 2 and can be enabled with the following command if your version of Windows supports it:
> ```powershell
> dism.exe /online /enable-feature /featurename:Microsoft-Hyper-V-All /all /norestart
> ```
> After executing the above commands, restart your computer to complete the setup.

### Installing the Ubuntu Distribution

Use the following command to list all available distributions.

```powershell
wsl --list --online
```

Run the following command to install the latest version of Ubuntu-24.04.

```powershell
wsl --install -d Ubuntu-24.04
```

Once the installation is complete, you can run Ubuntu with the command.

```powershell
wsl
```

Or just search for and open Ubuntu in the Start menu.On first boot, Ubuntu will ask you to create an Ubuntu user and set a password.

> [!CAUTION]  
> The step of creating an Ubuntu user is **important**, if you don't create a user and a password, the system will run Ubuntu with `root` privileges, under which you will have direct access to all the underlying files, which will make it difficult to manage user files.

### Configuring WSL 2 (Optional, Recommended)

WSL 2 offers better performance and compatibility and supports the Linux kernel. You can choose to set the WSL version to 2. Execute the following command to set the default version of WSL to 2.

```powershell
wsl --set-default-version 2
```

If you have previously installed a WSL 1 version of Ubuntu, you can upgrade it to WSL 2 with the following command.

```powershell
wsl --set-version Ubuntu-22.04 2
```

### VS Code Environment Setup

First, download and install [VS Code](https://code.visualstudio.com/download) and install the following plugins in VS Code:

- C++
- CMake

## Ubuntu Configuration

Run Ubuntu-24.04 with the command.

```powershell
wsl
```

Enter the Ubuntu-24.04 subsystem and install the libraries required for Ubuntu-24.04 development:

```bash
sudo add-apt-repository universe

sudo apt update
sudo apt upgrade

sudo apt-get install build-essential cmake
sudo apt-get install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf # Optional ARM compiler
sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
sudo apt-get install qtcreator net-tools
sudo apt-get install qt5-qmake qtbase5-dev
sudo apt-get install qtbase5-dev-tools qtconnectivity5-dev
```