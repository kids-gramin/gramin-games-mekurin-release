# めくりん / Mekurin(Linux 版の配布物)

トランプの神経衰弱で、記憶力を楽しくきたえるアプリ「めくりん」の、Linux 版の AppImage を置いています。ソースコードは置いていません。

- めくりんのページ: https://gramin.jp/page/app/mekurin/
- 作っているところ: ぐらみん株式会社(https://gramin.jp/)
- 使用許諾: https://gramin.jp/page/app/mekurin/license/
- プライバシーポリシー: https://gramin.jp/page/app/mekurin/privacy/
- お問い合わせ: support@gramin.jp

[English follows](#english)

## ダウンロード

[Releases](../../releases) から、いちばん新しい版の `mekurin-<版>-x86_64.AppImage` をダウンロードしてください。

Ubuntu を使っているなら、Snap Store から入れるほうが手軽です。新しい版も自動で届きます。

```sh
sudo snap install mekurin
```

## 動く環境

- x86_64(64 ビットの Intel・AMD)の Linux
- glibc 2.39 以上のディストリビューション(Ubuntu 24.04 以降、Debian 13 以降、Fedora 40 以降、RHEL 10 以降など)
- OpenGL ES のライブラリ(`libGLESv2.so.2`。Ubuntu は `libgles2`、Fedora は `libglvnd-gles`)と、AppImage を開くための `fusermount3`(`fuse3`)。デスクトップの環境にはたいてい最初から入っています。libfuse2 は要りません
- 記録の書き出し・読み込みのファイルの画面には、xdg-desktop-portal を使います(GNOME・KDE などのデスクトップでは最初から動いています)

## 使い方

1. ダウンロードしたファイルに、実行の許可を付けます。ファイルマネージャーなら、ファイルのプロパティで「プログラムとして実行できる」に印を付けます。端末なら次のとおりです。

   ```sh
   chmod +x mekurin-*-x86_64.AppImage
   ```

2. ファイルをダブルクリックするか、端末で `./mekurin-<版>-x86_64.AppImage` と打つと起動します。

アプリのメニューに出したいときは、[Gear Lever](https://flathub.org/apps/it.mijorus.gearlever) などの AppImage を管理するアプリを使ってください。

## 新しい版にする

AppImage は自動では新しくなりません。新しい版をダウンロードして、前のファイルと置き換えてください。記録と設定はそのまま引き継がれます。

## 記録の置き場所と消し方

記録と設定は `~/.local/share/jp.gramin.games.mekurin/` に置かれます。インターネットには送りません。

めくりんを消すときは、AppImage のファイルを消してください。記録も消すときは、上のフォルダも消してください。

## English

Mekurin is a card-matching (Concentration) game that helps you train your short-term memory. This repository only distributes the Linux AppImage. It contains no source code.

- Website: https://gramin.jp/page/app/mekurin/
- Developer: gramin, inc. (https://gramin.jp/)
- License: https://gramin.jp/page/app/mekurin/license-en/
- Privacy policy: https://gramin.jp/page/app/mekurin/privacy-en/
- Contact: support@gramin.jp

### Download

Download the latest `mekurin-<version>-x86_64.AppImage` from [Releases](../../releases).

On Ubuntu, installing from the Snap Store is easier and keeps the app up to date: `sudo snap install mekurin`

### Requirements

- x86_64 Linux
- glibc 2.39 or later (Ubuntu 24.04+, Debian 13+, Fedora 40+, RHEL 10+, and so on)
- The OpenGL ES library (`libGLESv2.so.2`: `libgles2` on Ubuntu, `libglvnd-gles` on Fedora) and `fusermount3` (`fuse3`). Desktop systems usually have them. libfuse2 is not required
- xdg-desktop-portal for the file dialogs used to export and import records (already running on GNOME, KDE, and most desktops)

### Usage

1. Make the file executable, either in your file manager's properties or with `chmod +x mekurin-*-x86_64.AppImage`
2. Double-click the file, or run `./mekurin-<version>-x86_64.AppImage`

AppImages are not updated automatically. To update, download the new version and replace the old file. Your records and settings are kept.

Records and settings are stored in `~/.local/share/jp.gramin.games.mekurin/` and never leave your computer. To uninstall, delete the AppImage file, and delete that folder if you also want to remove your records.
