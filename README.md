<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/74e7db71-6166-49ae-b6c5-7543b15c60eb">
    <img alt="Parsec Virtual Display Driver" src="https://github.com/user-attachments/assets/57202381-021c-428a-ae38-0fc4b2e0ee0c">
  </picture>
</p>

<p align="center">
  ✨ Parsec 虚拟显示器管理器的 <strong>简体中文版</strong>
</p>

<p align="center">
  <a href="https://github.com/pigstrong9/parsec-vdd/releases">
    <img src="https://img.shields.io/github/v/release/pigstrong9/parsec-vdd?style=for-the-badge&logo=github" />
  </a>
  <a href="https://github.com/pigstrong9/parsec-vdd/releases">
    <img src="https://img.shields.io/github/downloads/pigstrong9/parsec-vdd/total?style=for-the-badge" />
  </a>
</p>

> 本项目基于 [nomi-san/parsec-vdd](https://github.com/nomi-san/parsec-vdd) 修改，提供简体中文界面和中文安装包，属于非官方版本。

## ℹ️ 项目简介

Parsec VDD（Virtual Display Driver）是 Parsec 提供的虚拟显示器驱动，可以在 Windows 10/11 上创建最多 16 个虚拟显示器，支持最高 4K、240Hz，适合游戏串流、无头主机、云主机、多屏办公等场景。

本仓库是 ParsecDisplay 管理器的简体中文编译版，保留原项目的全部功能，并做了以下改动：

- 默认界面语言改为简体中文
- 润色中文翻译，修正提示文案
- 应用名统一为 `ParsecVDisplay`，可在旧版上直接覆盖升级
- 支持使用现代 .NET SDK 构建 .NET Framework 4.7.2 目标

## ✨ 主要功能

- 添加 / 移除虚拟显示器
- 自定义分辨率、刷新率、屏幕方向
- 设置主显示器、镜像屏幕、截图
- 开机自动启动、无屏时自动启用虚拟显示器、保持屏幕常亮
- 托盘菜单快速操作
- 命令行工具 `vdd`
- 简体中文 / English / Tiếng Việt 界面切换

## ⬇️ 下载与安装

前往 [Releases](https://github.com/pigstrong9/parsec-vdd/releases) 下载：

| 文件 | 说明 |
| --- | --- |
| `ParsecVDisplay-zh-CN-v1.0.2-setup.exe` | 安装包，支持覆盖安装，需要管理员权限 |
| `ParsecVDisplay-zh-CN-v1.0.2-portable.zip` | 免安装版，解压后运行 `ParsecVDisplay.exe` |

### 安装前准备

必须先安装 Parsec 虚拟显示器驱动。推荐使用 v0.41 或 v0.45：

| 版本 | 最低系统 | 说明 |
| --- | --- | --- |
| [parsec-vdd-0.41](https://builds.parsec.app/vdd/parsec-vdd-0.41.0.0.exe) | Windows 10 19H2 | 稳定 |
| [parsec-vdd-0.45](https://builds.parsec.app/vdd/parsec-vdd-0.45.0.0.exe) | Windows 10 21H2 | 串流色彩更好，部分系统可能不兼容 |

安装驱动后运行 `ParsecVDisplay.exe`，在托盘图标右键菜单中即可管理虚拟显示器。

> 安装包内附 Parsec VDD v0.45 驱动安装程序。如果尚未安装驱动，可在安装时勾选“重新安装 Parsec VDD v0.45 驱动”。
>
> 覆盖安装会关闭正在运行的旧版程序，已添加的虚拟显示器可能需要重新添加。

### 安装包说明

- 沿用原版 Inno Setup AppId，会识别旧版并覆盖升级
- 默认安装到 `C:\Program Files\ParsecVDisplay`
- 保留已安装的驱动、开机启动设置和用户配置
- 安装包未签名，Windows 可能提示“未知发布者”，请选择“更多信息 → 仍要运行”

## 🖥️ 使用说明

1. 启动后程序驻留在系统托盘。
2. 双击托盘图标打开主界面。
3. 点击“添加虚拟显示器”创建屏幕。
4. 在显示器上右键可修改分辨率、刷新率、方向，或截图、镜像、设为主屏、移除。
5. 托盘菜单 → 语言，可切换简体中文 / English / Tiếng Việt。

### 命令行

安装版位于 `cli\vdd.cmd`；安装时勾选“将命令行工具 vdd 添加到系统 PATH”后，可直接使用 `vdd` 命令。免安装版的 `vdd.cmd` 位于解压目录根目录。

```powershell
# 添加一个虚拟显示器
vdd add

# 列出所有虚拟显示器
vdd list

# 设置 0 号显示器为 1920x1080@144
vdd set 0 1920x1080@144

# 移除最后一个虚拟显示器
vdd remove

# 移除全部虚拟显示器
vdd remove all
```

完整命令见 [docs/VDD_CLI_USAGE.md](./docs/VDD_CLI_USAGE.md)。

## 🔧 从源码编译

### 环境要求

- Windows 10/11
- [.NET SDK 8.0+](https://dotnet.microsoft.com/download)（或 Visual Studio 2022 + .NET Framework 4.7.2 开发包）
- 首次构建需要联网还原 NuGet 包

### 编译

```powershell
dotnet build app\ParsecDisplay.csproj -c Release
```

产物位于 `app\bin\ParsecDisplay.exe`。

也可以使用 Visual Studio / MSBuild：

```powershell
msbuild app\ParsecDisplay.csproj /t:Restore
msbuild app\ParsecDisplay.csproj /t:Build /p:Configuration=Release
```

## ⚠️ 已知限制

- **不支持 HDR**：Parsec VDD 的 EDID 固定，无法直接开启 HDR。
- **自定义分辨率**：默认最多支持 5 个预设，写入 `HKLM\SOFTWARE\Parsec\vdd`。
- **与 Parsec 隐私模式不兼容**：使用前请关闭 Parsec Host 的 Privacy Mode。
- **无头主机需先登录**：程序是 GUI 进程，需要用户会话；可配置自动登录或计划任务。

更多细节见上游文档：

- [docs/PARSEC_VDD_SPECS.md](./docs/PARSEC_VDD_SPECS.md)
- [docs/PARSEC_VDD_RE.md](./docs/PARSEC_VDD_RE.md)
- [docs/VDD_LIBRARY_USAGE.md](./docs/VDD_LIBRARY_USAGE.md)
- [docs/VDD_CLI_USAGE.md](./docs/VDD_CLI_USAGE.md)

## 📄 许可证与致谢

- 本项目基于 [nomi-san/parsec-vdd](https://github.com/nomi-san/parsec-vdd)，遵循 MIT License。
- 驱动由 Parsec 提供，版权归 Parsec Cloud, Inc. 所有。
- 本仓库为非官方简体中文编译版，与 Parsec 官方无关。

English README: [README.en.md](./README.en.md)
