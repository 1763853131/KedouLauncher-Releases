# 蝌蚪启动器 · Kedou Launcher

Windows 上的本地 AI 引擎启动器。把 ComfyUI、audio.cpp、llama.cpp、stable-diffusion.cpp 等引擎收进同一个界面：启停、日志、显存、模型、插件都在一处。

![蝌蚪启动器](assets/hero.jpg)

**下载最新版 →** https://github.com/1763853131/KedouLauncher-Releases/releases/latest

本仓库只发布安装包，不包含源码。

## 截图

| 启动页 | 画布 |
| --- | --- |
| ![启动页](assets/shot-start.jpg) | ![画布](assets/shot-canvas.jpg) |
| **有声台** | **模型下载** |
| ![有声台](assets/shot-audio.jpg) | ![模型下载](assets/shot-models.jpg) |
| **插件** | **设置** |
| ![插件](assets/shot-plugins.jpg) | ![设置](assets/shot-settings.jpg) |

## 功能

- **启动页**：多个引擎的启停、端口、实时日志与 GPU / 显存占用；卡片数量多时自动切换更紧凑的版式
- **画布**：用提示词、模型、尺寸直接出图，保留生成历史
- **有声台**：接 audio.cpp 做语音合成与音色管理
- **模型**：从 Comfy-Org 等来源下载（支持 HuggingFace 镜像与 ModelScope、断点续传），把外部模型目录写进 ComfyUI 的 `extra_model_paths.yaml`
- **环境**：ComfyUI 与插件更新、依赖安装预演、环境快照与还原
- **界面**：多主题、毛玻璃、可调圆角与动效强度

## 安装

1. 在 [Releases](https://github.com/1763853131/KedouLauncher-Releases/releases/latest) 下载 `KedouLauncher-Setup-<版本>.exe`。
2. 双击运行。安装包未做代码签名，Windows SmartScreen 可能提示，选择「更多信息 → 仍要运行」。
3. 首次启动时选择 ComfyUI 目录（包含 `main.py` 的文件夹）。
4. 回到启动页点「启动」。

安装版自带独立的 Python 3.12 运行时，**不需要预先安装 Python**；它不会影响 ComfyUI 自带的运行环境。

## 系统要求

- Windows 10 / 11，64 位
- 已安装的 ComfyUI 本体（安装包不包含）
- 模型与工作流由用户自行准备
- NVIDIA 显卡可选；没有时显存读数不可用，其余功能不受影响

## 更新

应用内会检查新版本（GitHub Releases / Gitee 清单）。也可以直接下载新版安装包覆盖安装，配置与模型不受影响。

## 数据与隐私

- 不需要注册账号，不收集、不上传个人信息
- 配置、日志、生成结果都留在本机
- 联网只用于检查更新、下载模型 / 插件，以及打开你点击的第三方链接

## 许可与免责

- 本软件免费提供，按现状使用；不对生成内容的合法性、准确性作保证，请遵守所在地法律法规与模型许可。
- 安装包内含 Electron、Python、ffmpeg、MinGit 等第三方组件，分别遵循其开源许可。
- 不包含 ComfyUI、各推理引擎与模型权重，它们由用户自行安装，遵循各自许可。

## 问题反馈

遇到安装或使用问题，请在 [Issues](https://github.com/1763853131/KedouLauncher-Releases/issues) 反馈，附上版本号与日志段。
