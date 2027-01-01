# Addons for ZIXchiver and zimux

Small APKs that add something to [ZIXchiver](https://github.com/wahyu6070/zixchiver) and
[zimux](https://github.com/wahyu6070/zimux). Each has a repository of its own, with its releases and its bug tracker.

| Addon | What it adds | Version | Needs at least |
|---|---|---|---|
| [**Apktool**](https://github.com/zixchiver/apktool-zixchiver-addon) | Takes apps apart and puts them together again (Apktool: smali and resources), signs them with AOSP keys or your own, does zipalign, and edits the XML in an APK without decompiling. | 1.1 | ZIXchiver 2.1, zimux 1.5.0 |
| [**Codecs**](https://github.com/zixchiver/codecs-zixchiver-addon) | The sound of films that many phones can't play: AC3, E-AC3, DTS, DTS-HD and TrueHD. Also ALAC music. | 1.0 | ZIXchiver 2.1, zimux 1.5.0 |
| [**Debian**](https://github.com/zixchiver/debian-zixchiver-addon) | Debian 13 for the terminal, without root or as real root. It is turned on in Settings > Terminal. | 1.0 | ZIXchiver 2.1, zimux 1.5.0 |
| [**eBook Reader**](https://github.com/zixchiver/ebook-reader-zixchiver-addon) | Reads EPUB and FB2 books: chapters, bookmarks, search, and it opens them where you stopped | 1.0 | ZIXchiver 2.0, zimux 1.4.9 |
| [**Font Viewer**](https://github.com/zixchiver/font-viewer-zixchiver-addon) | Shows font files with sample text in all sizes, their characters, and what is known about them | 1.0 | ZIXchiver 1.9, zimux 1.4.8 |
| [**Git**](https://github.com/zixchiver/git-zixchiver-addon) | Pull, push and commit in the folders of the file manager, also by itself. With SSH keys and tokens | 1.3 | ZIXchiver 1.9, zimux 1.4.8 |
| [**Gofile**](https://github.com/zixchiver/gofile-zixchiver-addon) | Your files at Gofile in the file manager: upload, folders, rename, delete, share by link; several accounts, as a guest or with an API token | 1.0.1 | ZIXchiver 2.0, zimux 1.4.9 |
| [**Markdown Viewer**](https://github.com/zixchiver/markdown-viewer-zixchiver-addon) | Shows .md files as pages, with headings, tables, pictures and code in colors | 1.0.1 | ZIXchiver 1.9, zimux 1.4.8 |
| [**SQLite Editor**](https://github.com/zixchiver/sqlite-editor-zixchiver-addon) | Opens SQLite databases: browse, search and edit rows, run SQL, export to CSV and SQL | 1.0 | ZIXchiver 2.0, zimux 1.4.9 |
| [**SSH**](https://github.com/zixchiver/ssh-zixchiver-addon) | The files of your servers in the file manager, over SSH: browse, upload, download, edit, rename, delete, permissions | 1.0 | ZIXchiver 2.0, zimux 1.4.9 |
| [**USB**](https://github.com/zixchiver/usb-zixchiver-addon) | USB sticks and disks with NTFS, exFAT, EXT4 or FAT32 in the file manager, without root. Also disk images. | 1.0 | ZIXchiver 2.0, zimux 1.4.9 |

## Install

1. Open **Settings > Addons** in the app (it is also in the file manager's side menu).
2. Tap **Install** next to the addon.

Or download the APK from the releases of the addon's repository and open it.

The app says so if it is too old for an addon.

An addon has an icon and code, but nothing to open. Once it is installed, what it adds is in the app by itself. Each addon can
be turned off in Settings > Addons without uninstalling it. The apps only use addons that are signed with their own key.

The apps read the list from `addons.json` in the release [`list`](https://github.com/zixchiver/addons/releases/tag/list).
