<div align="center">

<img src="docs/icon.png" width="96" alt="floppy 图标">

<h1>floppy</h1>

**工程里的伴奏和采样，不再丢失。**

[English](README.md) · 中文

<a href="https://github.com/zihan1011-lin/floppy/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/get-zh-dark.png"><img src="docs/get-zh-light.png" height="44" alt="下载 floppy"></picture></a>

<sub>Windows 10 和 11 · Apple 芯片的 Mac · 内测免费</sub>

</div>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/film-zh-dark.webp"><img src="docs/film-zh-light.webp" alt="在 floppy 里打开工程、播放歌曲、加入第二个分类"></picture>

把下载的伴奏拖进 FL Studio，工程只记录文件的位置。清理了下载文件夹，伴奏就找不到了。

floppy 在后台运行，避免这种情况。

<br>

## 自动收集

照常在 FL Studio 里保存，用到的伴奏和采样会自动复制到工程自己的文件夹。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/collect-zh-dark.webp"><img src="docs/collect-zh-light.webp" alt="每个工程收集到的文件"></picture>

## 自动备份

插上 U 盘或移动硬盘，每次保存都会备份。旧版本保留 30 天，也可以更久。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/backup-zh-dark.webp"><img src="docs/backup-zh-light.webp" alt="备份设置"></picture>

## 直接试听

不用打开工程，就能听整首歌、伴奏和每一条录音。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/listen-zh-dark.webp"><img src="docs/listen-zh-light.webp" alt="正在播放工程里的歌"></picture>

## 整理工程

所有工程都在一个列表里，带 BPM、调性和备注。一个工程可以放进多个分类。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/sort-zh-dark.webp"><img src="docs/sort-zh-light.webp" alt="给工程选择多个分类"></picture>

## 也支持 Logic 和 Ableton

Logic Pro 和 Ableton Live 的工程也在同一个列表里，可以试听、查看丢失的文件、自动备份。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/mac-zh-dark.webp"><img src="docs/mac-zh-light.webp" alt="Mac 上的 floppy"></picture>

## 清理前检查

选择要清理的文件夹，看哪些文件还有工程在用。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/check-zh-dark.webp"><img src="docs/check-zh-light.webp" alt="检查下载文件夹"></picture>

<br>

## 支持的软件

| | FL Studio | Ableton Live | Logic Pro |
|---|:---:|:---:|:---:|
| Windows | ✓ | ✓ | |
| Mac | ✓ | ✓ | ✓ |
| 整理、试听、备份 | ✓ | ✓ | ✓ |
| 显示丢失的文件 | ✓ | ✓ | ✓ |
| 自动收集 | ✓ | | |

**自动收集目前只支持 FL Studio。** floppy 不会修改 Ableton 和 Logic 工程，只列出不在工程里的文件，需要自己存进去：

- Ableton Live：选择 **File > Collect All and Save**
- Logic Pro：选择 **File > Project Settings > Assets**，勾选要存进工程的类型，再保存

## 你的文件很安全

- 不会修改工程文件。
- 不会删除原文件，也不会用不同的文件覆盖它。
- 不会上传你的音乐，也不需要账号。只在检查新版本时联网，可以关闭。

## 安装

**Windows**：打开安装程序。如果 Windows 弹出提示，点击“更多信息”，再点击“仍要运行”。

**Mac**：打开下载的文件，把 floppy 拖到“应用程序”。如果 macOS 不让打开，点击“完成”，再到“系统设置 > 隐私与安全性”，点击“仍要打开”，再确认一次，并输入 Mac 的登录密码或使用触控 ID。需要 macOS 13 或更高版本和 Apple 芯片，目前只在 macOS 26 上试过。

出现这些提示，是因为 floppy 还没有签名。Windows 版可以自动更新，Mac 版需要下载新版本替换旧的。

## 关于内测

用过的人还不多。请保留原有的备份，先用不重要的工程试一试，使用风险自负。自动识别的调性可能不准，可以手动更改。

[更新记录](CHANGELOG.zh.md) · [反馈问题](https://github.com/zihan1011-lin/floppy/issues)

<br>

<sub>截图里的工程是虚构的，歌名借自 Frank Ocean、Blood Orange 和 Jim Legxacy，他们与 floppy 没有关系。FL Studio 是 Image-Line 的商标，Ableton Live 是 Ableton 的商标，Logic Pro 是 Apple 的商标，floppy 与它们没有关联。使用 [Tauri](https://tauri.app) 制作。字体为 Host Grotesk 和 Noto Sans SC，采用 SIL Open Font License。</sub>

<sub>© 2026 floppy，保留所有权利。floppy 不是开源软件，请勿修改、转卖或上传到其他地方。</sub>
