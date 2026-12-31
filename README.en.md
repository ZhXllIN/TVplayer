# TVplayer · Dual-display signage player

[简体中文](README.md)

Run two TVs from one 64-bit Windows 10/11 PC. Channels A and B have independent playlists, display assignments, schedules and sign-in settings. The desktop interface is in Chinese.

## Quick start

1. Download the offline ZIP from [Releases](https://github.com/ZhXllIN/TVplayer/releases/latest). Extract it fully to a permanent, writable folder. It includes LibreOffice, Poppler and libmpv for offline playback.
2. Connect the TVs and choose **Win + P → Extend**. Double-click **Start.cmd**, then open channel A or B.
3. Choose **添加素材** to add files and **目标显示器** to select the display. Click **保存设置并开始 / 等待定时播放** to save and start or wait for the scheduled time.

## Clone and update with Git

Install Git and Git LFS, then run the commands below in PowerShell. Git LFS downloads the two large DLLs. This public repository supports anonymous cloning.

**First clone and launch**

~~~powershell
git lfs install
git clone https://github.com/ZhXllIN/TVplayer.git
cd TVplayer
git lfs pull
.\Start.cmd
~~~

**Update an existing checkout**

Close the player and open PowerShell inside the existing `TVplayer` folder. Local settings and media are stored in the Git-ignored `PlayerData` directory.

~~~powershell
git lfs install
git pull --ff-only
git lfs pull
.\Start.cmd
~~~

## Media and playback

| Media | File types | Playback |
| --- | --- | --- |
| Video | MP4, MKV, MOV, AVI, WMV, M4V, WebM, TS, MPG, MPEG | Advances when the clip ends |
| Images | PNG, JPG, JPEG, BMP | Adjustable duration, 20 seconds by default |
| Presentations and documents | PPT, PPTX, PDF | Converted into static pages on import. Slides use the image duration. Animations and embedded videos are omitted. |

### Document import and playlist controls in v1.1.0

- **Import files.** PDF, PPT and PPTX files are converted in the background, one document at a time. Pages are cached as high-quality JPEGs with a 1920-pixel long edge. Each document occupies one playlist row, with a page count for multipage files. Pages from the same document in older playlists are grouped automatically.
- **Start on a specific page.** Select a document, enter its starting page under **起播页**, then save and start playback. Enter 3 to play from page 3 onward. Enable **单项播放** to hold page 3 on screen.
- **Remove several files.** In the playlist, Ctrl-click individual rows, Shift-click a range, or press Ctrl+A to select all. Click **移除选中文件** to remove the selection. Removing a document removes all its pages from the playlist and preserves the original file.

The playlist loops by default. Select **单项播放** to hold one page or repeat one clip.

### Mute and sleep prevention in v1.2.0

Configure A and B separately. Click **保存设置并开始 / 等待定时播放** to apply and save the options for the next launch.

- **此路视频静音** mutes the selected channel. It defaults to off. To hear only A, mute B. Both channels share the default Windows audio output.
- **防止电脑自动睡眠和关闭显示器** keeps Windows and the display awake by default during playback, scheduled waits and breaks. Stopping or closing a channel releases its request. The other channel can still keep the PC awake.
- **Laptop lid**. To play with the lid closed, set the plugged-in lid action to **Do nothing** in Windows Power Options.

To upgrade from an older ZIP, close the player, extract the full new package to a separate folder and copy over your old `PlayerData` folder. If you use automatic startup, save the affected channels again from the new folder.

## Scheduling and sign-in

For example, enter `08:00-22:00` for playback and `12:00-13:00` for a lunch break. Overnight ranges are supported. An empty playback range means all day. An empty break means no break. Enable **Windows 登录后自动启动此路** and save to restore that channel at the next Windows sign-in. During breaks, the output window hides and the desktop may be visible.

## Running from source and moving to another PC

The repository contains the launcher, console, player scripts and native video bridge source. The checkout includes the complete runtime directory. The player stores settings, imported media and rendered pages in `PlayerData`. To move a configured player, copy its entire directory, select the displays on the destination PC and save the sign-in settings again.

## Third-party components in the offline package

| Component | Location in the ZIP | Purpose and upstream |
| --- | --- | --- |
| LibreOffice 26.2.7 (Impress) | `tools/LibreOffice/` | Converts PPT and PPTX to PDF using The Document Foundation’s Windows x64 build. See the bundled `LICENSE.html`, `license.txt` and `NOTICE` in this directory. [LibreOffice](https://www.libreoffice.org/) |
| Poppler 26.07.0 | `tools/poppler/` | Renders PDF pages to JPEG with `bin/pdftoppm.exe`, its accompanying DLLs and resource directories. [Poppler](https://poppler.freedesktop.org/) |
| mpv (libmpv) | `tools/mpv/libmpv-2.dll` | Decodes and plays video through `PortableVideo.cs`. This DLL comes from the Tsukimi 26.6.1 Windows distribution. The version number identifies Tsukimi. [mpv](https://mpv.io/) · [Tsukimi](https://github.com/tsukinaha/tsukimi) |
