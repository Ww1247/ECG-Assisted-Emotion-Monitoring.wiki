# Raspberry Pi 的交叉编译

### 交叉编译简介

在本项目中，我们采用了与 Raspberry Pi 交叉编译的方式进行开发。交叉编译是在一种高性能平台（如 Ubuntu 系统）上编译生成的二进制文件用于在另一种低性能平台（如 Raspberry Pi）上运行的一种编译手段。与传统的本地编译方式不同的是，交叉编译使用编译工具链生成程序，使其能够在目标设备（Raspberry Pi）上运行。

由于 Raspberry Pi 的硬件性能限制，直接在 Raspberry Pi 上进行编译可能会比较慢，尤其是在处理大型项目时。通过在性能更强的 Ubuntu 系统上进行交叉编译，可以显著提高编译速度，节省开发时间。Raspberry Pi 和开发平台（Ubuntu）可能会有不同的系统环境和库版本。在开发过程中，需要确保在目标平台上运行的程序与开发平台上编译时使用的库和依赖一致，减少编译时的错误。

我们的项目是在 Ubuntu 24.04 系统上搭建交叉编译环境，以便生成适用于 Raspberry Pi OS (64位) 的二进制文件。交叉编译工具链可以通过 Ubuntu 软件包管理工具或手动安装进行配置，使用的是适合 Raspberry Pi 架构的编译工具 `aarch64-linux-gnu`。

### 主机端交叉编译环境配置

如果使用的是 Windows 系统，则推荐使用 VS Code + WSL (Windows Subsystem Linux)。

##### VS Code 的环境搭建
