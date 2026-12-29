<img src="images/icon.png" width="96" height="96" alt="Make Smaller icon">

# Make Smaller

Make Smaller by Osenpa is a Windows app that saves smaller copies of your files, straight from the right-click menu. It helps when a photo, a PDF or a video is too big to send. The copy keeps the format of the original, and the original stays where it is.

[Get Make Smaller from the Microsoft Store](https://apps.microsoft.com/detail/9P5WCH2BRW66?cid=github-makesmaller) | [Product page](https://osenpa.com/make-smaller) | [Guides](https://osenpa.com/guides)

![A PNG picture reduced from 7.0 MiB to 610.9 KiB with the Balanced profile](images/result.png)

## How it works

Right-click a file in File Explorer and pick one of three profiles:

- **Preserve quality** makes the file smaller without lowering its quality, if that is possible.
- **Balanced** accepts a small loss for a smaller file.
- **Smallest size** goes furthest. Look at the copy before you send it.

It also takes several files or a whole folder, and asks whether to include the subfolders.

![Progress while a batch of four files is processed](images/progress.png)

| Type | Formats |
|---|---|
| Images | JPG, PNG, WebP, GIF, BMP, TIFF, AVIF, HEIC |
| Documents | PDF, Word, Excel, PowerPoint, OpenDocument |
| Audio | MP3, FLAC, WAV, WavPack, M4A |
| Video | MP4, MOV, MKV, WebM |
| Archives | ZIP, 7z |

The [product page](https://osenpa.com/make-smaller) lists every file extension and the limits for each type.

![The question about subfolders before a folder is processed](images/subfolders.png)

## What it does not do

You cannot set a target such as "under 10 MB". If a copy is still too big, try the next profile.

A file that is already well compressed may not get any smaller. Then no copy is saved, and the list gives the reason. Balanced and Smallest size can lower the quality or the resolution.

## Free trial and price model

The trial covers five saved copies, with no time limit. A copy counts only if it is at least 1% smaller than the original. After that, Make Smaller is a one-time purchase in the Microsoft Store. There is no subscription and no Osenpa account.

## Questions

### Does it replace my original?

No. It always saves a separate copy, so you need some free space on the drive.

### Are my files uploaded?

No. The work happens on your PC. The Microsoft Store handles the trial, the purchase and updates.

### Is the result a ZIP file?

No. A JPG stays a JPG and a PowerPoint file stays a PowerPoint file, so the other person can open it as usual. There is a [guide for Word and Excel files](https://osenpa.com/guides/compress-word-excel-files-windows) and one for [PowerPoint](https://osenpa.com/guides/reduce-pptx-file-size-windows).

## Requirements

Windows 10 version 2004 or later, or Windows 11, on an x64 PC. The interface is available in 12 languages.

## Review

Make Smaller was reviewed by [Softpedia](https://www.softpedia.com/get/Compression-tools/Make-Smaller.shtml).

## Help and bug reports

Write to support@osenpa.com, or [open an issue](https://github.com/Osenpa/make-smaller/issues) here. Name the file type, the profile and the size before and after. Issues are public, so do not attach a private file.

Changes in each version are in the [release notes](https://osenpa.com/releases). What the app does online is on the [network and data page](https://osenpa.com/network-and-data).

Make Smaller is closed-source. This repository holds its description, pictures and issue tracker, and no source code. The app itself is in the Microsoft Store.

Also by Osenpa: [Just Converter](https://github.com/Osenpa/just-converter) changes the format instead of the size, and [Clean Metadata](https://github.com/Osenpa/clean-metadata) removes hidden details. [All 11 apps](https://github.com/Osenpa)

Publisher: [Osenpa](https://osenpa.com). All rights reserved.
