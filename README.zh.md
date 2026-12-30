# floppy

[English](README.md)

**让 FL Studio 工程里的伴奏和采样不再丢失。**

把下载的伴奏拖进 FL Studio 后，工程只记录文件的位置。清理了下载文件夹，下次打开工程就找不到它了。

floppy 在后台运行。每次保存工程，它会把用到的伴奏和采样复制到工程的 `Samples` 文件夹，再把所有工程备份到你选择的磁盘。

### [下载 Windows 版](https://github.com/zihan1011-lin/floppy/releases/latest)（6.4 MB）

![自动收集](docs/collect-zh.png)

## 功能

- **自动收集**：照常在 FL Studio 里保存，floppy 会找到工程外面的文件并复制进来。
- **自动备份**：可以选 U 盘或移动硬盘，以及里面的任何文件夹。插上磁盘后和每次保存后都会备份。旧版本保留 30 天，也可以更久。
- **丢失的文件**：查看哪些工程缺少文件。找到文件后，floppy 会把它放回工程。
- **清理前检查**：选择要清理的文件夹，看哪些文件还有工程在用。
- **整理工程**：分类、备注、BPM 和调性。不用打开 FL Studio，就能播放伴奏、录音和采样，也可以循环播放。
- **试听整首歌**：把做好的歌拖进来，或者点一下，让 FL Studio 在后台导出 MP3。

![工程](docs/project-zh.png)

![全部工程](docs/library-zh.png)

## floppy 不会做的事

- 不会修改工程文件（`.flp`）。
- 不会删除原文件，也不会用不同的文件覆盖它。
- 不会上传你的音乐。不需要账号，调性也在你的电脑上识别。

## 开始使用

1. 下载并打开安装程序。floppy 还没有签名，Windows 可能会弹出提示，点击“更多信息”，再点击“仍要运行”。
2. 按提示完成 3 步：工程文件夹、备份磁盘、FL Studio 里的一项设置。
3. 关闭窗口即可，floppy 会继续在后台运行。点击任务栏右下角的图标可以重新打开。

更新时，先在任务栏右下角退出 floppy，再运行新的安装程序。原来的设置会保留。

## 使用前请了解

这是内测版（0.2.0）。内测期间可以免费下载，使用风险自负。

- 支持 Windows 10 和 11 上的 FL Studio，暂不支持 Mac、Logic 和 Ableton。
- 用过的人还不多。请保留原有的备份，先用不重要的工程试一试。
- 自动识别的调性可能不准，最常见的是把小调认成它的关系大调，可以手动更改。

遇到问题，请[告诉我们](https://github.com/zihan1011-lin/floppy/issues)。

## 致谢

使用 [Tauri](https://tauri.app) 制作。字体为 Host Grotesk 和 Noto Sans SC，采用 SIL Open Font License（见 `licenses`）。

截图里的工程是虚构的，歌名借自 Frank Ocean、Blood Orange 和 Jim Legxacy，他们与 floppy 没有关系。FL Studio 是 Image-Line 的商标，floppy 与 Image-Line 没有关联。

© 2026 floppy，保留所有权利。floppy 不是开源软件，请勿修改、转卖或上传到其他地方。
