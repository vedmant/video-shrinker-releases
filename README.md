<p align="center">
  <img src="images/icon.svg" alt="" width="96">
</p>

<h1 align="center">Video Shrinker</h1>

<p align="center">Smaller videos on your iPhone, Mac and Windows PC, keeping HDR, date, place and sound.</p>

<p align="center">
  <a href="https://github.com/vedmant/video-shrinker-releases/releases/latest"><strong>Download for Mac or Windows</strong></a> ·
  <a href="https://testflight.apple.com/join/WN8vT1Kv"><strong>iPhone beta on TestFlight</strong></a>
</p>

<p align="center">
  <a href="https://video-shrinker.vedware.com/">Website</a> ·
  <a href="https://video-shrinker.vedware.com/support">Support</a> ·
  <a href="https://video-shrinker.vedware.com/privacy">Privacy</a>
</p>

![The Mac app converting a queue of videos](images/mac-queue.png)

## Install

### Mac

You need a Mac with **Apple silicon** and **macOS 14 or later**.

1. Open the [latest release](https://github.com/vedmant/video-shrinker-releases/releases/latest) and download `VideoShrinker-<version>.dmg`.
2. Open it and drag **Video Shrinker** to **Applications**.
3. Open the app. Nothing else needs to be installed.

The app is signed and notarized by Apple.

### Windows (beta)

You need **64-bit Windows 10 or later**.

1. Open the [latest release](https://github.com/vedmant/video-shrinker-releases/releases/latest) and download `VideoShrinker-windows-<version>.zip`.
2. Extract the whole zip and run `Video Shrinker.exe`. There is nothing to install.
3. When the firewall asks, allow it on private networks.

### iPhone (beta)

[Join the TestFlight beta](https://testflight.apple.com/join/WN8vT1Kv). It needs iOS 17 or later.

## What it does

- Drop videos or folders on the window and press **Start**.
- Save a copy beside the original or into a folder, or replace the original (it moves to the Trash or Recycle Bin).
- On a Mac, choose **x265** for the best quality for the size, or **Hardware** for speed. The Windows app uses x265.
- Every copy is checked: it has to play through, keep its length, picture size, HDR, sound and date, and be clearly smaller. Otherwise it is not kept.

Spatial (3D) videos are skipped. Dolby Vision is kept when converting with x265.

## iPhone and computer together

Pair the iPhone with your Mac or PC and pick videos on the iPhone: they are sent over your own Wi-Fi, converted on the computer and sent back. The iPhone can also convert on its own.

## Private

No account, no tracking, no cloud. Videos travel only between your own devices, encrypted. See the [privacy policy](https://video-shrinker.vedware.com/privacy).

## Help

See [support](https://video-shrinker.vedware.com/support) or write to <videoshrinker-support@vedware.com>.

## Licences and source code

The Mac and Windows downloads include [FFmpeg](https://ffmpeg.org) and [x265](https://bitbucket.org/multicoreware/x265_git), under the GNU General Public License, version 2 or later. Their complete source, with the script that builds them, is in the `-source.tar` file for that download, on the same release. The "Source code" archives that GitHub adds to a release contain only the files of this page.

The other included programs are listed under [open-source licences](https://video-shrinker.vedware.com/licenses).

This repository holds the downloads of Video Shrinker, not its source code.

© 2026 Vedware
