# floppy

[中文](README.zh.md)

**Your FL Studio projects, with every beat and sample still in them.**

When you drag a downloaded beat into FL Studio, the project only remembers where the file is. Clear out your Downloads folder, and the project can't find it next time.

floppy runs in the background. Each time you save a project, it copies the beats and samples you used into that project's `Samples` folder. Then it backs everything up to a drive you choose.

### [Download for Windows](https://github.com/zihan1011-lin/floppy/releases/latest) (6.4 MB)

![Auto collect](docs/collect-en.png)

## What it does

- **Collects by itself.** Save in FL Studio as usual. floppy finds the files from outside the project and copies them in.
- **Backs up by itself.** Choose a USB stick or an external drive, and any folder on it. It runs when the drive is plugged in and after every save. Earlier versions of a project are kept for 30 days, or longer if you like.
- **Shows missing files.** See which projects have lost a sample. When you find the file again, floppy puts it in place.
- **Checks before you delete.** Pick a folder you want to clear out and see which files your projects still need.
- **Keeps projects in order.** Categories, notes, tempo and key. Play any beat, take or sample without opening FL Studio, and loop it if you like.
- **Lets you hear the whole song.** Drop in a finished song, or have FL Studio export an MP3 in the background with one click.

![A project](docs/project-en.png)

![All projects](docs/library-en.png)

## What it never does

- It never changes a project file (`.flp`).
- It never deletes your originals and never overwrites a file with a different one.
- It never uploads your music. There is no account, and the key is worked out on your computer.

## Getting started

1. Download the installer and open it. floppy isn't signed yet, so Windows may show a warning. Choose **More info**, then **Run anyway**.
2. Follow the three steps: your projects folder, a backup drive, and one setting in FL Studio.
3. Close the window. floppy keeps working, and you can open it again from the corner of the taskbar.

To update, quit floppy from the taskbar corner and run the new installer. Your settings stay.

## Good to know

This is a beta (0.2.0). It is free to download while it is being tested, and you use it at your own risk.

- It works on Windows 10 and 11 with FL Studio. Mac, Logic and Ableton aren't supported yet.
- It hasn't been tried by many people. Keep any backup you already have, and try it on a less important project first.
- The detected key can be wrong, most often by naming the relative major of a minor key. You can set it by hand.

Found a problem? [Open an issue](https://github.com/zihan1011-lin/floppy/issues).

## Credits

Built with [Tauri](https://tauri.app). Fonts: Host Grotesk and Noto Sans SC, under the SIL Open Font License (see `licenses`).

The projects in the pictures are made up. The song names are borrowed from Frank Ocean, Blood Orange and Jim Legxacy, who have nothing to do with floppy. FL Studio is a trademark of Image-Line, and floppy is not affiliated with Image-Line.

© 2026 floppy. All rights reserved. floppy is not open source. Please don't modify, resell or upload it elsewhere.
