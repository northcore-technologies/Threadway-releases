<p align="center"><img src="images/icon.png" width="96" alt=""></p>
<h1 align="center">Threadway</h1>
<p align="center">A fast file manager for Windows 11 that copies with many threads and handles paths over 260 characters.</p>
<p align="center">
  <a href="../../releases/latest"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="../../wiki">Wiki</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changes</a> &nbsp;·&nbsp;
  <a href="../../issues">Report a problem</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.png">
  <img src="images/hero-light.png" alt="Threadway with tabs, two panes side by side, bookmarks and drives">
</picture>

Threadway looks and works like the File Explorer you know, with tabs, two panes, bookmarks and thumbnails of your pictures. It is a separate program, so File Explorer stays where it is.

This repository has the installer and the documentation. The source code is not public.

## Download

| File | For |
| --- | --- |
| **Threadway-x.y.z-Setup.exe** | Installs for the current user, without administrator rights |
| **Threadway-x.y.z-Portable.zip** | Runs without being installed. Unpack it and start `Threadway.exe` |

Both are under [Releases](../../releases/latest). You need Windows 11 on a 64-bit Intel or AMD processor. Nothing else has to be installed.

> [!NOTE]
> The installer is not signed yet, so Windows may warn about an unknown publisher. Each release lists SHA-256 checksums, so that you can check that the file is the right one.

## Features

[Copying](#copy-with-many-threads) · [Folder sizes](#see-what-takes-space) · [Search and filter](#find-files) · [Zip and 7z](#open-zip-and-7z-like-folders) · [SFTP servers](#work-on-servers) · [Terminal](#a-terminal-that-follows-you) · [Git](#git-status-beside-the-files) · [Cloud files](#cloud-files) · [Undo](#undo) · [Long paths](#long-paths) · [Your own way](#your-own-way)

### Copy with many threads

Many files are copied at the same time, and large files between two SSDs are shared between threads. The status shows each thread as a strand that glows with how hard it works.

<img src="images/copy.png" alt="1,500 photos being unpacked with eight threads">

Median time in seconds for the same files, measured in December 2026 on one computer with 32 logical processors:

| What is copied | File Explorer | Threadway | |
| --- | ---: | ---: | --- |
| **Between two SSDs** | | | |
| Folder with 10,000 small files, 169 MB | 24.99 | 2.31 | 11 times faster |
| 3,000 selected small files, 51 MB | 11.67 | 0.63 | 19 times faster |
| Folder with 200 photos, 1.7 GB | 1.12 | 0.30 | 3.7 times faster |
| One file of 5.4 GB | 1.73 | 1.03 | 1.7 times faster |
| **To a server, 1 Gbit/s** | | | |
| Folder with 2,000 small files, 34 MB | 17.79 | 2.19 | 8.1 times faster |
| Folder with 40 photos, 337 MB | 3.57 | 3.12 | 1.1 times faster |
| One file of 2.1 GB | 18.97 | 19.10 | No difference |

Your files are looked after on the way. Nothing is overwritten without a question, the size and time of every file are checked afterwards, and a move deletes the original only when the copy has been checked. [How copying works](../../wiki/Copying)

### See what takes space

Turn on folder sizes, and the size of every folder is counted and shown in the list. Sort by size to get the largest first.

<img src="images/folder-sizes.png" alt="A list of folders with their sizes, the largest first">

The map draws every folder and file as a rectangle as large as its size. Click a folder to go there.

<img src="images/map.png" alt="A map of a folder where each file is a coloured rectangle">

### Find files

Search a folder and everything below it by name. A disk with 1.8 million files and folders took 8 seconds.

<img src="images/search.png" alt="Search results from several subfolders">

Or type in the filter box to see only the names that match in the folder you are in.

<img src="images/filter.png" alt="A folder where only the names with the word report are shown">

### Open zip and 7z like folders

Look inside, search, and drag files out, without unpacking first.

<img src="images/archive.png" alt="The contents of a zip file shown as a folder">

Or unpack everything with a right click. It uses several threads, like any other copy.

<img src="images/extract-menu.png" alt="The right-click menu of a zip file with Extract to a folder">

### Work on servers

Connect to a server with SFTP and use it like any other folder: copy both ways, rename, delete, and open files in your own programs. When you save, the file goes back to the server.

<img src="images/server.png" alt="A folder on a web server">

Permissions are changed with check boxes or a number.

<img src="images/permissions.png" alt="The permissions of a file on a server">

The first time you connect you see the fingerprint of the server, and you are warned if it changes later. Passwords are saved only if you ask for it, in the Credential Manager of Windows.

<img src="images/server-trust.png" alt="A question about whether to trust a new server, with its fingerprint">

### A terminal that follows you

Press Ctrl+T, and PowerShell opens under the files. It goes to the folder you go to, and the files follow when you type `cd`.

<img src="images/terminal.png" alt="PowerShell under the file list, showing the result of git status">

### Git status beside the files

See what is modified, new, renamed or ignored, and which branch you are on. It is off until you turn it on, and uses the Git you have installed.

<img src="images/git.png" alt="A Git repository with the state of each file in a column">

### Cloud files

Files from OneDrive and other services that use the cloud files of Windows show whether they are on the computer or only online. Looking at a folder never downloads anything.

<img src="images/cloud.png" alt="Files with symbols for synced, always on this computer and only online">

### Undo

Ctrl+Z undoes renaming, moving, copying, new folders and what you sent to the Recycle Bin, for the last 50 changes.

<img src="images/undo.png" alt="The right-click menu with Undo new folder">

### Long paths

Browse, copy, move and delete far beyond the old limit of 260 characters. This folder has a path of 293.

<img src="images/long-path.png" alt="A folder with a path of 293 characters">

### Your own way

Choose the columns you need, and list or icons for each folder.

<img src="images/view-menu.png" alt="The View menu with columns, folder sizes and terminal">

Pick light or dark, how many threads to use, and whether Windows should open folders with Threadway. That also covers Win+E, and it is easy to turn off again.

<img src="images/settings.png" alt="The settings of Threadway">

Threadway is in Swedish when Windows is in Swedish, otherwise in English.

<img src="images/swedish.png" alt="Threadway in Swedish">

### Updates when you want them

Threadway tells you when there is a new version. You choose when to install it. It is usually a download of around ten megabytes and a restart of a few seconds, and your tabs open again. Copies and other work with files are always finished first.

<img src="images/update.png" alt="A new version of Threadway is available">

## Good to know

- Threadway sends no usage data. It connects to the servers and network folders you open, and asks GitHub now and then whether there is a new version. You can turn that off in the settings.
- Zip and 7z files can be read but not created or changed, and encrypted archives cannot be opened yet.
- More limits, and what to do when something goes wrong, are in [Troubleshooting](../../wiki/Troubleshooting).

## License

Threadway is made by Northcore Technologies AB. See [LICENSE.md](LICENSE.md) for the terms and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) for the software it includes.
