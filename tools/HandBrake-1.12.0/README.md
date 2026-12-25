# HandBrake 1.12.0（Windows x64 GUI）备份

本目录备份 HandBrake 官方 Windows 64 位图形界面版的发行压缩包，供本机重装与留存核对。

| 项目 | 内容 |
|---|---|
| 软件 | HandBrake（开源视频转码工具） |
| 版本 | 1.12.0（发行日期 2026-12-20） |
| 文件 | `HandBrake-1.12.0-x86_64-Win_GUI.zip` |
| 大小 | 36,891,345 字节 |
| SHA-256 | `435b2ade519e2229fc1cc2268c8440578b4324d7d1a9ab3caf29749719a95c9f` |
| 来源 | https://github.com/HandBrake/HandBrake/releases/tag/1.12.0 |
| 官方仓库 | https://github.com/HandBrake/HandBrake |
| 许可证 | GPL-2.0（压缩包内 `HandBrake/doc/COPYING`） |
| 本机部署位置 | `D:\Tools\HandBrake\`（解压后程序版本 1.12.0.0） |

## 压缩包内容

```
HandBrake/HandBrake.exe
HandBrake/HandBrake.Worker.exe
HandBrake/hb.dll
HandBrake/portable.ini.template
HandBrake/doc/COPYING
```

## 校验方式

下载 `HandBrake-1.12.0-x86_64-Win_GUI.zip` 后计算 SHA-256，应与上表一致；该摘要也已从 GitHub 发行版接口的资产 `digest` 字段核对通过：

```
certutil -hashfile HandBrake-1.12.0-x86_64-Win_GUI.zip SHA256
```

## 使用说明

1. 解压压缩包；
2. 直接运行 `HandBrake\HandBrake.exe`，无需安装；
3. 如需便携模式（设置与预设跟随目录存放），把 `portable.ini.template` 复制并改名为 `portable.ini`，放在 `HandBrake.exe` 同目录，按文件内注释修改。

## 声明

版权归 HandBrake Team 及贡献者所有，依 GPL-2.0 许可分发；本仓库仅作个人本机软件备份。
