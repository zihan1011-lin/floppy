<div align="center">

<img src="docs/icon.png" width="96" alt="floppy 图标">

<h1>floppy</h1>

**工程里的伴奏和采样，不再丢失。**

[English](README.md) · 中文

<a href="https://github.com/zihan1011-lin/floppy/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/get-zh-dark.png"><img src="docs/get-zh-light.png" height="44" alt="下载 floppy"></picture></a>

<sub>Windows 10 和 11 · Apple 芯片的 Mac · 内测免费 · 支持中文和英文</sub>

</div>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/film-zh-dark.webp"><img src="docs/film-zh-light.webp" alt="在 floppy 里打开工程、播放歌曲、加入第二个分类"></picture>

把下载的伴奏拖进 FL Studio，工程只记录文件的位置。清理了下载文件夹，伴奏就找不到了。floppy 在后台运行，把这些文件复制到工程里，并自动备份。它还把 FL Studio、Ableton Live 和 Logic Pro 的工程放在同一个列表里，不用打开工程就能试听。

**目录：** [使用步骤](#使用步骤) · [自动收集](#自动收集) · [自动备份](#自动备份) · [管理工程](#管理工程) · [丢失的文件](#丢失的文件) · [清理前检查](#清理前检查) · [支持的软件](#支持的软件) · [安装](#安装) · [隐私](#隐私) · [常见问题](#常见问题) · [关于内测](#关于内测)

## 使用步骤

1. **选择工程文件夹。** floppy 会列出里面的工程，不是你的可以取消勾选。
2. **选择备份磁盘。** U 盘、移动硬盘，或者里面的任何文件夹，可以选多个。
3. **在 FL Studio 中添加文件夹。** 只有 FL Studio 需要，只做一次：**Options > File settings > Browser extra search folders**。以后删除了原文件，FL 会在这里找到工程里的那一份。
4. **关闭窗口。** floppy 会继续在后台运行，开机后自动启动。要重新打开，Windows 点击任务栏右下角的图标，Mac 点击屏幕顶部菜单栏的图标。

之后照常保存工程即可。

## 自动收集

在 FL Studio 中保存工程后，floppy 会检查用到的伴奏、采样和录音，把不在工程里的复制到工程的 `Samples` 文件夹。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/collect-zh-dark.webp"><img src="docs/collect-zh-light.webp" alt="每个工程收集到的文件"></picture>

保存前：

```text
下载/
└── beat 140.mp3
我的歌/
└── 我的歌.flp
```

保存后：

```text
下载/
└── beat 140.mp3        还在原来的位置
我的歌/
├── 我的歌.flp          没有改动
└── Samples/
    └── beat 140.mp3    复制的一份
```

- 支持 WAV、MP3、FLAC、AIFF、OGG 和 M4A。
- 点击“立即收集”，可以把所有工程检查一遍，例如刚拷进来别人发的工程。
- 每个收集的文件都会多存一份，会占用更多空间。

**自动收集目前只支持 FL Studio。** 对于 Ableton 和 Logic 工程，floppy 会列出不在工程里的文件，需要自己存进去：

- Ableton Live：选择 **File > Collect All and Save**
- Logic Pro：选择 **File > Project Settings > Assets**，勾选要存进工程的类型，再保存

## 自动备份

连接备份磁盘后自动备份，之后每次保存工程都会备份。第一次需要较长时间，之后只复制有变化的文件。磁盘没有连接时，下次连接会自动补上。超过 3 天没有备份，floppy 会提醒你。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/backup-zh-dark.webp"><img src="docs/backup-zh-light.webp" alt="备份设置"></picture>

备份就是普通的文件夹，不用 floppy 也能打开：

```text
floppy backup/
├── Latest/            工程现在的样子
└── Old versions/
    ├── 2026-12-29/    当天改动之前的文件
    └── 2026-12-30/
```

**找回以前的工程。** 打开工程，在“备份历史”里选择日期，点击“恢复”。恢复的工程会另存为新文件，不会覆盖现在的。旧版本可以保留 30 天、90 天或一年。

插件和音色库不会备份。只在 OneDrive 或 iCloud 云端的文件，floppy 不会下载，也不会备份，只提示跳过了多少个。

## 管理工程

**试听。** 不用打开工程，就能听整首歌、伴奏和每一条录音，也可以循环播放。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/listen-zh-dark.webp"><img src="docs/listen-zh-light.webp" alt="正在播放工程里的歌"></picture>

想听整首歌，把做好的歌拖到工程页面即可。在 Windows 上，还可以让 FL Studio 在后台导出 MP3。

**归类。** 电脑上的文件夹会显示为分类，新建、改名或删除文件夹后，分类会跟着变。也可以自己新建分类，拖动排序，或者把一张 EP、专辑放进另一个分类。可以一次选择多个工程放进去，一个工程也可以放进多个分类。在 floppy 里做的改动只保存在 floppy 里，电脑上的文件夹和文件名不会变。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/sort-zh-dark.webp"><img src="docs/sort-zh-light.webp" alt="给工程选择多个分类"></picture>

| 工程信息 | 来源 |
| :-- | :-- |
| **速度（BPM）** | 工程本身 |
| **调性** | 文件名。没有写的话，根据歌曲或主要的伴奏识别 |
| **备注、名称、分类** | 自己填写 |
| **文件** | 已收集的、不在工程里的、丢失的 |
| **备份历史** | 每天一份 |

可以搜索工程名和备注，按最近保存、名称、BPM 或调性排序。在 Mac 上还可以按访达的标签筛选。

**版本。** 客户要改的时候，新建一个版本。floppy 会复制一份工程文件，原来的不动。每个版本有自己的备注和歌曲，在列表里还是一首歌。播放时切换到另一个版本，会从同一个位置接着放，方便对比。

**发给客户。** 可以只发歌，文件名会带上歌名和版本；也可以把整个工程和用到的声音打包成一个 ZIP。

## 丢失的文件

floppy 会列出工程需要、但找不到的文件，包括文件名和原来的位置。

| 工程 | 处理方法 |
| :-- | :-- |
| FL Studio | 点击“选择文件”，选中找到的文件，floppy 会把它存进工程 |
| Ableton Live、Logic Pro | 把文件放回原位置，或者在软件里重新指定 |
| 全部 | 不需要的文件可以点击“忽略”，以后也能恢复 |

## 清理前检查

选择要清理的文件夹，例如“下载”。floppy 会显示哪些 FL Studio 工程用到了里面的文件，以及是否已经收集。Ableton 工程还需要里面的文件时，也会提醒。Logic 工程用到的文件目前还查不出来，请先在 Logic 里确认。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/check-zh-dark.webp"><img src="docs/check-zh-light.webp" alt="检查下载文件夹"></picture>

标着“请保留”的文件不要删除：它们用在插件里，或者有重名但内容不同的文件，FL 可能会找错。floppy 只检查工程用到的文件，删除整个文件夹之前，请确认里面没有其他需要的东西。

## 支持的软件

| | FL Studio | Ableton Live | Logic Pro |
|---|:---:|:---:|:---:|
| Windows | ✓ | ✓ | |
| Mac | ✓ | ✓ | ✓ |
| 归类、试听、备份 | ✓ | ✓ | ✓ |
| 版本、发给客户 | ✓ | ✓ | ✓ |
| 显示丢失的文件 | ✓ | ✓ | ✓ |
| 自动收集 | ✓ | | |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/mac-zh-dark.webp"><img src="docs/mac-zh-light.webp" alt="Mac 上的 floppy"></picture>

## 安装

**Windows 10 和 11。** [下载](https://github.com/zihan1011-lin/floppy/releases/latest) `.exe` 并打开。如果 Windows 弹出提示，点击“更多信息”，再点击“仍要运行”。之后 floppy 会自动更新。

**Mac。** 需要 Apple 芯片和 macOS 13 或更高版本。

1. [下载](https://github.com/zihan1011-lin/floppy/releases/latest) `.dmg` 并打开，把 floppy 拖到“应用程序”。
2. 打开 floppy。如果 macOS 不让打开，点击“完成”。
3. 到“系统设置 > 隐私与安全性”，点击“仍要打开”。
4. 再确认一次，并输入 Mac 的登录密码或使用触控 ID。

在 Mac 上更新时，下载新版本，替换旧的即可。Mac 上的 0.4.0 不会提示有新版本，请在这里下载。

出现这些提示，是因为 floppy 还没有签名。

## 隐私

- 工程和音乐只保存在你的电脑和磁盘上，不会上传。
- 无需账号，也不收集使用数据。
- 调性在你的电脑上识别。
- 只在检查新版本时联网，每天一次，可以在设置里关闭。

## 常见问题

**会修改我的工程吗？**
不会。floppy 不会修改工程文件，不会删除原文件，也不会用不同的文件覆盖它。只有你自己选择“移动到文件夹”时，它才会移动工程，移动后可以马上撤销。

**需要付费吗？**
内测期间免费。

**需要一直开着吗？**
不需要。关闭窗口后，它会继续在后台运行。

**误删了工程怎么办？**
备份的 **Old versions** 里还有，保留时间和备份历史一样。

**可以直接打开备份磁盘里的工程吗？**
不要在那里编辑。请打开电脑上的工程，或者使用“恢复”。

**列表里有不是我的工程，怎么办？**
在“…”里选择“从 floppy 移除”。文件不会删除，可以在设置里恢复。

**怎么卸载？**
和其他软件一样。工程、收集的文件和备份都会留在原来的位置。

## 关于内测

- 用过的人还不多。请保留原有的备份，先用不重要的工程试一试，使用风险自负。
- Mac 版目前只在 macOS 26 上试过。
- 自动识别的调性可能不准，最常见的是把小调认成它的关系大调，可以手动更改。

发现错误或缺少的功能，请[反馈问题](https://github.com/zihan1011-lin/floppy/issues)。附上截图会很有帮助，截图前请遮住个人信息。以往的改动见[更新记录](CHANGELOG.zh.md)。

<br>

<sub>截图里的工程是虚构的，歌名借自 Frank Ocean、Blood Orange 和 Jim Legxacy，他们与 floppy 没有关系。FL Studio 是 Image-Line 的商标，Ableton Live 是 Ableton 的商标，Logic Pro 是 Apple 的商标，floppy 与它们没有关联。使用 [Tauri](https://tauri.app) 制作。字体为 Host Grotesk 和 Noto Sans SC，采用 [SIL Open Font License](licenses)。</sub>

<sub>© 2026 floppy，保留所有权利。floppy 不是开源软件，请勿修改、转卖或上传到其他地方。</sub>
