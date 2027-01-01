<div align="center">

<img src="docs/icon.png" width="96" alt="floppy icon">

<h1>floppy</h1>

**Your music projects, with every beat and sample still in them.**

English · [中文](README.zh.md)

<a href="https://github.com/zihan1011-lin/floppy/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/get-en-dark.png"><img src="docs/get-en-light.png" height="44" alt="Download floppy"></picture></a>

<sub>Windows 10 and 11 · Mac with Apple silicon · Free beta · English and Chinese</sub>

</div>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/film-en-dark.webp"><img src="docs/film-en-light.webp" alt="Opening a project in floppy, playing its song, and adding it to a second category"></picture>

Drag a downloaded beat into FL Studio, and the project only remembers where the file is. Clear out Downloads, and the beat is gone. floppy sits in the background, copies those files into the project, and backs everything up. It also puts your FL Studio, Ableton Live and Logic Pro projects in one list, where you can play them without opening them.

**Contents:** [How it works](#how-it-works) · [Auto collect](#auto-collect) · [Backup](#backup) · [Your projects](#your-projects) · [Missing files](#missing-files) · [Before you delete](#before-you-delete) · [Works with](#works-with) · [Install](#install) · [Privacy](#privacy) · [Questions](#questions) · [About this beta](#about-this-beta)

## How it works

1. **Choose your projects folder.** floppy lists the projects in it. Clear any that aren't yours.
2. **Choose a backup drive.** A USB stick, an external drive or any folder on it. You can choose more than one.
3. **Add the folder in FL Studio.** Only for FL Studio, and only once: **Options > File settings > Browser extra search folders**. If an original is deleted, this is where FL finds the copy in your project.
4. **Close the window.** floppy keeps working in the background and starts with your computer. Open it again from the taskbar corner on Windows or the menu bar on a Mac.

After that, save your projects as usual.

## Auto collect

When you save a project in FL Studio, floppy checks which beats, samples and recordings it uses. Any that are outside the project are copied to its `Samples` folder.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/collect-en-dark.webp"><img src="docs/collect-en-light.webp" alt="The files floppy collected, project by project"></picture>

Before you save:

```text
Downloads/
└── beat 140.mp3
My Song/
└── My Song.flp
```

After:

```text
Downloads/
└── beat 140.mp3        still where it was
My Song/
├── My Song.flp         not changed
└── Samples/
    └── beat 140.mp3    the copy
```

- WAV, MP3, FLAC, AIFF, OGG and M4A are supported.
- **Collect now** goes through all your projects at once, for example after copying in a project from someone else.
- Each collected file is stored a second time, so projects take more space.

**Auto collect works with FL Studio only for now.** In Ableton and Logic projects, floppy lists the files that are outside the project, and you bring them in yourself:

- Ableton Live: **File > Collect All and Save**
- Logic Pro: **File > Project Settings > Assets**, select what to copy, and save

## Backup

floppy backs up when the drive is connected, then every time you save. The first backup takes longer. After that, only changed files are copied. If the drive isn't connected, floppy catches up later, and reminds you after 3 days without a backup.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/backup-en-dark.webp"><img src="docs/backup-en-light.webp" alt="Backup settings"></picture>

The backup is an ordinary folder. You can open it without floppy:

```text
floppy backup/
├── Latest/            your projects as they are now
└── Old versions/
    ├── 2026-12-29/    from before that day's changes
    └── 2026-12-30/
```

**Going back.** Open a project, find the date under **Backup history** and click **Restore**. It is saved as a new file next to your current project and doesn't replace it. Earlier versions are kept for 30 days, 90 days or a year.

Plugins and sound libraries aren't backed up. Files that are only in OneDrive or iCloud aren't downloaded or backed up either, and floppy tells you how many it skipped.

## Your projects

**Play.** Hear the song, the beats and every take without opening the project. Any file can be looped.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/listen-en-dark.webp"><img src="docs/listen-en-light.webp" alt="A project with its song playing"></picture>

To hear the whole song, drop a finished one on the project. On Windows, FL Studio can also export an MP3 in the background.

**Organize.** Your folders show up as categories, and follow when you add, rename or delete a folder on your computer. You can also make your own, sort them by dragging, and put an EP or album inside another category. Select several projects to move them in together. A project can be in more than one category. What you change in floppy stays in floppy: your folders and file names don't change.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/sort-en-dark.webp"><img src="docs/sort-en-light.webp" alt="Choosing several categories for a project"></picture>

| On each project | Where it comes from |
| :-- | :-- |
| **Tempo** | The project itself |
| **Key** | The file name. If it isn't there, floppy listens to the song or main beat |
| **Notes, name, categories** | You |
| **Files** | What was collected, what is outside, what is missing |
| **Backup history** | One version a day |

Search by name or note, and sort by last saved, name, BPM or key. On a Mac, you can also filter by Finder tags.

**Versions.** When a client wants changes, make a new version. floppy copies the project file and leaves the original as it is. Each version has its own notes and songs, and in the list it is still one song. Switch between two versions while playing, and the other one goes on at the same place.

**Send.** Give a client just the song, named after the song and version, or the whole project as a ZIP with the sounds it uses.

## Missing files

floppy lists every file your projects need but can't find, with its name and where it was.

| Project | What to do |
| :-- | :-- |
| FL Studio | Click **Choose file** and select the file. floppy saves it in the project |
| Ableton Live, Logic Pro | Put the file back where it was, or locate it in Live or Logic |
| Any | Click **Ignore** if you don't need it. You can bring it back later |

## Before you delete

Choose a folder you want to clear out, such as Downloads. floppy shows which FL Studio projects use files from it, and whether they have been collected. It also tells you when an Ableton project still needs something there. For Logic projects it can't tell yet, so check in Logic first.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/check-en-dark.webp"><img src="docs/check-en-light.webp" alt="Checking the Downloads folder"></picture>

Don't delete files marked **Keep**. They are used inside a plugin, or another file has the same name and FL could pick the wrong one. floppy only checks files your projects use, so look for anything else you need before you delete a whole folder.

## Works with

| | FL Studio | Ableton Live | Logic Pro |
|---|:---:|:---:|:---:|
| Windows | ✓ | ✓ | |
| Mac | ✓ | ✓ | ✓ |
| Organize, play, back up | ✓ | ✓ | ✓ |
| Versions and sending | ✓ | ✓ | ✓ |
| Show missing files | ✓ | ✓ | ✓ |
| Auto collect | ✓ | | |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/mac-en-dark.webp"><img src="docs/mac-en-light.webp" alt="floppy on a Mac"></picture>

## Install

**Windows 10 and 11.** [Download](https://github.com/zihan1011-lin/floppy/releases/latest) the `.exe` and open it. If Windows shows a warning, choose **More info**, then **Run anyway**. floppy updates itself after that.

**Mac.** It needs Apple silicon and macOS 13 or later.

1. [Download](https://github.com/zihan1011-lin/floppy/releases/latest) the `.dmg`, open it and drag floppy to Applications.
2. Open floppy. If macOS won't open it, click **Done**.
3. Go to **System Settings > Privacy & Security** and click **Open Anyway**.
4. Confirm once more with your Mac password or Touch ID.

To update on a Mac, download the new version and replace the old one. Version 0.4.0 on a Mac can't see that there is a new one, so please download it here.

The warnings appear because floppy isn't signed yet.

## Privacy

- Your projects and music stay on your computer and your drives. floppy doesn't upload them.
- There is no account and no tracking.
- The key is worked out on your computer.
- floppy goes online only to look for a new version, once a day. You can turn that off in Settings.

## Questions

**Does floppy change my projects?**
No. It never edits a project file, never deletes your originals, and never overwrites a file with a different one. It only moves a project when you choose **Move to folder**, and you can undo that right after.

**Does it cost anything?**
floppy is free during the beta.

**Do I have to keep it open?**
No. Close the window and it keeps working in the background.

**What if I delete a project by mistake?**
It stays in the backup under **Old versions** for as long as you keep backup history.

**Can I open a project from the backup drive?**
Don't edit it there. Open the one on your computer, or use **Restore**.

**Something in the list isn't my project.**
Choose **Remove from floppy** under **…**. No files are deleted, and you can bring it back in Settings.

**How do I uninstall it?**
Like any other app. Your projects, the collected files and the backup stay where they are.

## About this beta

- Not many people have used floppy yet. Keep any backup you already have, and try it on a less important project first. You use it at your own risk.
- On a Mac, it has only been tried on macOS 26.
- The detected key can be wrong, most often by naming the relative major of a minor key. You can set it by hand.

Something wrong or missing? [Report a problem](https://github.com/zihan1011-lin/floppy/issues). A screenshot helps a lot. Please hide personal details first. Earlier changes are in [What's new](CHANGELOG.md).

<br>

<sub>The projects in the pictures are made up. Their names are borrowed from Frank Ocean, Blood Orange and Jim Legxacy, who have nothing to do with floppy. FL Studio is a trademark of Image-Line, Ableton Live of Ableton, and Logic Pro of Apple. floppy is not affiliated with any of them. Built with [Tauri](https://tauri.app). Fonts: Host Grotesk and Noto Sans SC, [SIL Open Font License](licenses).</sub>

<sub>© 2026 floppy. All rights reserved. floppy is not open source. Please don't modify, resell or upload it elsewhere.</sub>
