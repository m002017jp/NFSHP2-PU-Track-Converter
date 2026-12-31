# NFSHP2 PU Track Converter

Drive the tracks of **Need for Speed: Porsche Unleashed** (PU; PC, 2000; *Porsche 2000* in Europe) in **Need for Speed: Hot Pursuit 2** (PC, 2002). The program converts the 15 tracks **from your own copies of both games** and puts them into Track Select, with name, 3-D route and picture. It can also convert **custom tracks** made for Porsche Unleashed.

*日本語の説明は下にあります ・ 繁體中文說明在下方*

**[Download the latest release](../../releases/latest)** — `NFSHP2-PU-Track-Converter-v0.9.9.6.zip`

> [!IMPORTANT]
> You need **both games installed**. No game files are included here, neither tracks nor pictures.
> **Make your own backup of the game folder first** — see [Back up first](#back-up-first).

![Converted tracks in Track Select](images/track-select.jpg)

| | |
|---|---|
| ![Auvergne in Track Select](images/track-select-auvergne.jpg) | ![Monte Carlo Circuit 1 in Track Select](images/track-select-monte-carlo-circuit-1.jpg) |

## What you get

| Track | Length | Type | | Track | Length | Type |
|---|---|---|---|---|---|---|
| Alps | 10.6 km | one way | | Zone Industrielle | 10.4 km | one way |
| Autobahn | 11.0 km | one way | | Monte Carlo Circuit 1 | 3.7 km | laps |
| Auvergne | 11.5 km | one way | | Monte Carlo Circuit 2 | 3.6 km | laps |
| Corsica | 8.5 km | one way | | Monte Carlo Circuit 3 | 4.0 km | laps |
| Côte d'Azur | 8.3 km | one way | | Monte Carlo Circuit 4 | 4.9 km | laps |
| Normandie | 9.9 km | one way | | Monte Carlo Circuit 5 | 3.6 km | laps |
| Pyrénées | 9.2 km | one way | | Skid Pad | 1.4 km | laps |
| Schwarzwald | 10.7 km | one way | | | | |

- **Two ways to put a track in:**
  - **Add after the twelve**: the track gets one of the places 13 to 32, and **the 12 original tracks stay**. Track Select shows these places only with the [NFSHP2 Track Slots Mod](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod). You can add **several tracks at once**.
  - **Replace a place**: the track **takes the place of one of the 12 tracks**, with no other mod. You can put the original back at any time.
- All four directions (forward, backward, and both mirrored), with grid, finish line, police, roadblocks, helicopter route, traffic, sounds, and objects you can knock over.
- The 15 tracks fit the limits of the original game. **No memory patch is needed.**
- **Custom tracks** (new in 0.9.9.6), large ones too: see [Custom tracks](#custom-tracks).

## Requirements

- 64-bit Windows 10 (version 1903 or later) or Windows 11
- Need for Speed: Hot Pursuit 2 (PC) with its four original track folders `Alpine`, `Medit`, `Parkland` and `Tropics` — the program takes the building blocks of every converted track from them
- Need for Speed: Porsche Unleashed / Porsche 2000 (PC). Only its files are read; the game does not have to run on your computer. If it is not installed, copy the folder `GameData\Track` from the disc and select that folder.
- About 10 to 35 MB of disk space per track (a large custom track needs more), and the same again for each version kept in the backup

## How to use

![The program](images/tool-en.png)

1. Close Hot Pursuit 2 and unpack the zip anywhere.
2. Start `NFSHP2-PU-Track-Converter.exe`. It looks for both games by itself; if it does not find one, choose the folder with **Browse...**.
3. Choose a track on the left, then one of the two ways on the right. One track takes up to about half a minute.
   - **Add after the twelve:** press **Add**. The track gets the next free place, 13 to 32. To add several tracks, tick them first; **Select all** ticks the whole list. Install the [NFSHP2 Track Slots Mod](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod) as well, or Track Select will not show it.
   - **Replace a place:** choose one of the 12 places, then press **Install**.
4. Start the game. The new track is in Track Select under its own name.

**To undo it:** *Add after the twelve*: select the track and press **Take it out**; the tracks after it move up one place. *Replace a place*: select the place and press **Put the original back**; *Older states* lists every earlier version of that place.

![Add after the twelve](images/tool-add-en.png)

### Custom tracks

The program can also convert custom tracks made for Porsche Unleashed. Not every custom track works; some can have holes, missing objects or no menu picture.

1. Unpack the custom track into a folder of its own. It needs a `manifest.json` that names its files, or a `.crp` file and a `.fsh` file with the same name.
2. Press **Add custom tracks...** and choose that folder, or the folder that holds several of them. Tracks in the `CustomTracks` folder of Porsche Unleashed are found without this step.
3. The track is now in the list on the left. Convert it like the others.

**Large tracks:** some custom tracks need more memory than Hot Pursuit 2 gives a track. They are orange in the list, and the program asks before it converts them.
- A large track can only be added **after the twelve**, not in a place of the original 12.
- It needs the [NFSHP2 Track Slots Mod](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod) **1.0.0.0 or newer**, which gives the game more memory. **Without that mod, do not start a race on a large track.**
- While a large track is installed, the game uses more memory in every race. Start the game with `nfshp2_laa.exe`, made by the [NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher).
- Converting one can take a few minutes.

Custom tracks belong to their authors. Please follow their terms, and do not share converted tracks.

### "Administrator rights needed"

When it starts, the program checks whether Windows lets it **write to the Hot Pursuit 2 folder** and **read the Porsche Unleashed folder**. Games under `C:\Program Files (x86)` usually need administrator rights. The program then tells you which folder is the problem and offers **Restart as administrator**; nothing is changed before that. You can also right-click `NFSHP2-PU-Track-Converter.exe` and choose *Run as administrator*.

If Windows still refuses, an antivirus program (for example *Controlled folder access* in Windows Security) is probably blocking it.

## Back up first

The program saves every place before it changes it, but a program can have bugs, and other mods may change the same files. Before the first use, copy these four folders of Hot Pursuit 2 (about 160 MB) somewhere outside the game folder:

`tracks` ・ `Text` ・ `actors` ・ `FrontEnd\gui`

Your saved games are in `Documents\EA Games\Need For Speed Hot Pursuit 2`. The program does not touch them, but a copy does no harm.

## What it changes in Hot Pursuit 2

### Files

| File or folder | Change |
|---|---|
| `tracks\PU...\` (e.g. `tracks\PUAlps`) | **new folder** for each converted track |
| `tracks\Tracks.ini` | *Add after the twelve:* a new section `[track12]` to `[track31]`. *Replace a place:* in the section of the chosen place: `name`, `displayName`, `trackDescrip`, `loop`, `length` |
| `Text\text.*`, `Text\unicodeText.*` | *Replace a place only:* two entries per place in every language: the track's name, and the description in the ticker (stored in an entry the PC game does not use) |
| `actors\Tr00` ... `Tr11\Model1\model.o` | *Replace a place only:* the 3-D route of the chosen place |
| `FrontEnd\gui\GUIart.viv` | *Replace a place only:* the picture of the chosen place |
| `NFSPU track backup\` | **new folder** in the game folder: the earlier state of every place and of `Tracks.ini`, and replaced track folders |

Each converted track folder also holds files for mods: `TrackInfo.ini` (name, difficulty, length), `TrackPhoto.bmp` and `TrackPhoto.fsh` (the picture for Track Select), and `TrackWeather.ini` (the time of day and the sky of the original track).

Outside the game folder it writes one small file, `%LOCALAPPDATA%\NFSPU tracks for HP2\settings.txt` (the two folders and the language).

**Never changed:** `nfshp2.exe`, the four original track folders, your saved games, the Windows registry, and everything in Porsche Unleashed. The program does not connect to the internet.

### In the game

**Add after the twelve**
- The original 12 tracks stay as they are. The career, Multiplayer and the main-menu Quick Race button use only those 12 places.
- Records of the added tracks are kept by the Track Slots Mod.

**Replace a place**
- **Every mode that uses the place gets the new track**, not only Quick Race: Hot Pursuit, Championship and Be the Cop events too. They keep the original time limits and goals, so an event can become much easier, harder, or impossible to win. For the career, put the original tracks back.
- **The replaced track is gone from the menu** until you put it back.
- **Best times belong to the place**, not to the track: the list can still show times from the track that was there before.
- **Multiplayer:** every player needs the same tracks in the same places.
- Mods and tools that change the same files can overwrite each other's changes.

## Good to know

- **There may still be unknown bugs.** This is a pre-1.0 version: 15 tracks in four directions, and any number of custom ones, are a lot of road, and the backward and mirrored directions have had much less driving than the forward one. If you run into something, please [report it](../../issues).
- **Weather mods:** the [NFSHP2 Weather Mod](https://github.com/m002017jp/NFSHP2-Weather-Mod) is made for the original tracks, and there is no special support for converted tracks yet. Some effects can look wrong or be missing on them. For converted tracks, please set **Weather** to **Default** for now.
- Hot Pursuit 2 draws the half-transparent pictures of Porsche Unleashed (distant trees, water) with hard edges.
- The ticker's description is in English in every game language.
- This program converts tracks only. For the cars, see the [NFSHP2 PU Car Converter](https://github.com/m002017jp/NFSHP2-PU-Car-Converter).

**Found a problem?** Please open an [issue](../../issues) with the track, the direction, the time on the race clock, and a screenshot. Please do not upload game files or converted tracks.

By default, the program writes no log file; if something goes wrong, it tells you in its window. For a report, you can have it leave extra checking files in the converted track's folder: set the environment variable `NFSHP2_PU_CONVERTER_DIAGNOSTICS=1` before you start it.

## Uninstall

1. Press **Take it out** for every track you added, and **Put the original back** for every place you replaced.
2. Delete the `PU...` folders in `tracks`, the folder `NFSPU track backup`, and the program.

## Antivirus

The program is not signed, so Windows SmartScreen may warn about an unknown publisher. Compare the SHA-256 of the zip with the one on the release page.

## License and disclaimer

Freeware for personal, non-commercial use — see [LICENSE.txt](LICENSE.txt). The source code is not published.

- **No warranty.** You use the program at your own risk; the author is not liable for lost or changed game files or saved games.
- **Unofficial fan project**, not made, endorsed or supported by Electronic Arts Inc. or Dr. Ing. h.c. F. Porsche AG. Need for Speed and Hot Pursuit are trademarks of Electronic Arts Inc.; Porsche is a trademark of Dr. Ing. h.c. F. Porsche AG.
- **No game files are included.** You need a legally obtained copy of both games.
- **Please do not share converted tracks.** They contain data from the games. Share the link to this page instead.

Third-party software in the program: [Dear ImGui](https://github.com/ocornut/imgui) by Omar Cornut (MIT), with [stb](https://github.com/nothings/stb) by Sean Barrett (MIT / public domain) and the fonts ProggyClean by Tristan Grimmer and ProggyForever by Disco Hello and Tristan Grimmer (MIT). Full texts: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

---

## 日本語

**Need for Speed: Porsche Unleashed**（PU。PC、2000 年。ヨーロッパ版は *Porsche 2000*）のコースを **Need for Speed: Hot Pursuit 2**（PC、2002 年）で走れるようにするツールです。**お手持ちの 2 つのゲームのファイルから** 15 コースを変換し、名前・3D ルート・画像付きで Track Select に入れます。Porsche Unleashed 用の**自作コース**も変換できます。

**[最新版をダウンロード](../../releases/latest)**

> **2 つのゲームが両方必要です。** コースや画像などのゲームのファイルは一切含まれていません。
> **最初にゲームフォルダーをご自身でバックアップしてください**（下記）。

**特長**
- **入れ方は 2 通り：**
  - **12 コースの後に追加**：13～32 番目の場所に入り、**元の 12 コースはそのまま**です。Track Select に出すには [NFSHP2 Track Slots Mod](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod) が必要です。**複数のコースをまとめて追加**できます。
  - **場所を置き換える**：**12 コースのうち選んだ 1 つと入れ替わります**。ほかの MOD は不要で、元のコースにはいつでも戻せます。
- 4 方向（正走・逆走・それぞれのミラー）、スタート位置、ゴール、警察、検問、ヘリのルート、一般車、音、倒せる物に対応しています。
- 15 コースは元のゲームのメモリー上限に収まるように作られます。**メモリーのパッチは不要です。**
- **自作コース**（0.9.9.6 から）：大きなコースにも対応しています。[自作コース](#自作コース)をご覧ください。

**必要なもの**
- 64 ビット版 Windows 10（バージョン 1903 以降）または Windows 11
- Hot Pursuit 2（PC 版）。元からあるコースのフォルダー `Alpine`・`Medit`・`Parkland`・`Tropics` が必要です（変換の部品として使います）。
- Porsche Unleashed / Porsche 2000（PC 版）。ファイルを読むだけなので、ゲームが起動しなくてもかまいません。インストールしていない場合は、ディスクの `GameData\Track` フォルダーをコピーして、そのフォルダーを選んでください。
- 1 コースあたり約 10～35 MB の空き容量（大きな自作コースはさらに必要です。バックアップに残る版ごとに同じ量が必要です）

### 使い方

![ツールの画面](images/tool-ja.png)

1. Hot Pursuit 2 を終了し、zip を好きな場所に展開します。
2. `NFSHP2-PU-Track-Converter.exe` を起動します。2 つのゲームは自動で探します。見つからないときは「参照...」でフォルダーを選んでください。
3. 左でコースを選び、右で 2 つの方法のどちらかを選びます。1 コースは長くても 30 秒ほどです。
   - **12 コースの後に追加：**「追加」を押します。13～32 番目の空いている場所に入ります。まとめて追加するときは、先にチェックを付けます（「すべて選択」で全部に付きます）。[NFSHP2 Track Slots Mod](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod) も入れないと Track Select に出ません。
   - **場所を置き換える：** 12 か所から 1 つ選び、「インストール」を押します。
4. ゲームを起動すると、Track Select に新しいコースが出ます。

**元に戻すには：**「12 コースの後に追加」では、コースを選んで「取り除く」を押します（後ろのコースが 1 つずつ前に詰まります）。「場所を置き換える」では、場所を選んで「元に戻す」を押します。「ほかのバックアップ」から以前の状態も選べます。

![12 コースの後に追加](images/tool-add-ja.png)

### 自作コース

Porsche Unleashed 用に作られた自作コースも変換できます。すべての自作コースが使えるわけではなく、穴があいたり、物やメニューの画像が出なかったりすることがあります。

1. 自作コースを専用のフォルダーに展開します。ファイル名を書いた `manifest.json`、または同じ名前の `.crp` と `.fsh` が必要です。
2. 「自作コースを追加...」を押し、そのフォルダー（または複数のコースが入っているフォルダー）を選びます。Porsche Unleashed の `CustomTracks` フォルダーにあるコースは、自動で見つかります。
3. 左の一覧に出たら、ほかのコースと同じように変換します。

**大きなコース：** Hot Pursuit 2 がコースに使えるメモリーを超える自作コースもあります。一覧ではオレンジ色で表示され、変換の前に確認が出ます。
- 「12 コースの後に追加」だけで使えます。元の 12 か所とは置き換えられません。
- ゲームのメモリーを増やす [NFSHP2 Track Slots Mod](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod) の **1.0.0.0 以降**が必要です。**この MOD がないときは、大きなコースでレースを始めないでください。**
- 大きなコースを入れている間は、どのレースでもメモリー使用量が増えます。[NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) で作った `nfshp2_laa.exe` で起動してください。
- 変換に数分かかることがあります。

自作コースの権利は作者にあります。作者の条件に従い、変換したコースは配布しないでください。

**「管理者権限が必要です」と出たら：** 起動時に、Hot Pursuit 2 のフォルダーに書き込めるか、Porsche Unleashed のフォルダーを読めるかを調べます。`C:\Program Files (x86)` の下にあるゲームでは、ふつう管理者権限が必要です。問題のあるフォルダーが表示されるので「管理者として再起動」を押してください。それまでファイルは変更されません。それでも拒否される場合は、ウイルス対策ソフト（Windows セキュリティの「コントロールされたフォルダー アクセス」など）が原因かもしれません。

### 先にバックアップを

ツールは変更前の状態を自動で保存しますが、不具合がないとは限らず、ほかの MOD が同じファイルを変えることもあります。初めて使う前に、Hot Pursuit 2 の次の 4 つのフォルダー（約 160 MB）をゲームフォルダーの外にコピーしてください。

`tracks` ・ `Text` ・ `actors` ・ `FrontEnd\gui`

セーブデータは `ドキュメント\EA Games\Need For Speed Hot Pursuit 2` にあります。ツールは変更しません。

### Hot Pursuit 2 で変わるもの

| ファイル・フォルダー | 変更内容 |
|---|---|
| `tracks\PU...\`（例：`tracks\PUAlps`） | 変換したコースごとの**新しいフォルダー** |
| `tracks\Tracks.ini` | 「追加」：新しいセクション `[track12]`～`[track31]`。「置き換え」：選んだ場所の `name`・`displayName`・`trackDescrip`・`loop`・`length` |
| `Text\text.*`、`Text\unicodeText.*` | 「置き換え」のみ：各言語で 1 か所につき 2 項目：コース名と、流れる説明文（PC 版では使われていない項目に入れます） |
| `actors\Tr00`～`Tr11\Model1\model.o` | 「置き換え」のみ：選んだ場所の 3D ルート |
| `FrontEnd\gui\GUIart.viv` | 「置き換え」のみ：選んだ場所の画像 |
| `NFSPU track backup\` | ゲームフォルダー内の**新しいフォルダー**：場所ごとと `Tracks.ini` の変更前の状態、入れ替えたコースのフォルダー |

変換したコースのフォルダーには、MOD 向けのファイルも入ります：`TrackInfo.ini`（名前・難易度・長さ）、`TrackPhoto.bmp` と `TrackPhoto.fsh`（Track Select の画像）、`TrackWeather.ini`（元のコースの時間帯と空）。

ゲームフォルダーの外には `%LOCALAPPDATA%\NFSPU tracks for HP2\settings.txt`（2 つのフォルダーと言語の設定）だけを書きます。`nfshp2.exe`、元の 4 つのコースフォルダー、セーブデータ、レジストリ、Porsche Unleashed のファイルは**変更しません**。インターネットにも接続しません。

**ゲームへの影響**
- **12 コースの後に追加：** 元の 12 コースはそのままです。キャリア、マルチプレイヤー、メインメニューの Quick Race ボタンは元の 12 か所だけを使います。追加したコースの記録は Track Slots Mod が保存します。
- **場所を置き換える：** **その場所を使うすべてのモードが新しいコースになります**（Quick Race だけでなく、Hot Pursuit・Championship・Be the Cop のイベントも）。制限時間や目標は元のままなので、とても簡単になったり、難しくなったり、クリアできなくなることがあります。キャリアを進めるときは元のコースに戻してください。
- 入れ替えられたコースは、元に戻すまでメニューに出ません。
- ベストタイムは「場所」ごとに記録されるので、前のコースの記録が残って見えることがあります。
- マルチプレイヤーでは、全員が同じ場所に同じコースを入れる必要があります。
- 同じファイルを変更する MOD やツールとは、お互いの変更を上書きすることがあります。

**知っておくこと**
- **まだ見つかっていない不具合があるかもしれません。** 1.0 より前の版で、15 コース × 4 方向や、さまざまな自作コースのすべてを走り込めてはいません。特に逆走とミラーは正走ほど確認できていません。おかしな所があれば [Issues](../../issues) で教えてください。
- **天候 MOD：** [NFSHP2 Weather Mod](https://github.com/m002017jp/NFSHP2-Weather-Mod) は元のコース向けに作られていて、変換したコースにはまだ対応していません。表示がおかしい、または出ない効果があります。今のところ、変換したコースでは **Weather** を **Default** にしてください。
- Porsche Unleashed の半透明の画像（遠くの木、水面）は、Hot Pursuit 2 では輪郭がはっきり描かれます。
- 流れる説明文は、どの言語でも英語です。このツールが変換するのはコースだけです。車には [NFSHP2 PU Car Converter](https://github.com/m002017jp/NFSHP2-PU-Car-Converter) があります。

**不具合の報告：** [Issues](../../issues) に、コース名・方向・レースの時間・スクリーンショットを書いてください。ゲームのファイルや変換したコースはアップロードしないでください。通常、ツールはログファイルを書きません。問題があればウィンドウに表示します。報告用に、追加の確認用ファイルを変換したコースのフォルダーに残すこともできます：起動する前に環境変数 `NFSHP2_PU_CONVERTER_DIAGNOSTICS=1` を設定してください。

**アンインストール：** 追加したコースをすべて「取り除く」で、置き換えた場所をすべて「元に戻す」で戻してから、`tracks` の `PU...` フォルダー、`NFSPU track backup` フォルダー、ツール本体を削除します。

**ウイルス対策ソフト：** 署名のないプログラムなので、Windows SmartScreen の警告が出ることがあります。zip の SHA-256 をリリースページの値と照合してください。

### ライセンスと免責事項

個人の非営利の利用に限り無料です（[LICENSE.txt](LICENSE.txt)、英語）。ソースコードは公開していません。

- **無保証です。** ご自身の責任でお使いください。ゲームのファイルやセーブデータの破損・消失について、作者は責任を負いません。
- **非公式のファンプロジェクト**です。Electronic Arts Inc. および Dr. Ing. h.c. F. Porsche AG とは関係ありません。Need for Speed と Hot Pursuit は Electronic Arts Inc. の商標、Porsche は Dr. Ing. h.c. F. Porsche AG の商標です。
- **ゲームのファイルは含まれていません。** 正規に入手した 2 つのゲームが必要です。
- **変換したコースは配布しないでください。** ゲームのデータが含まれています。代わりにこのページのリンクを共有してください。

使用しているサードパーティ製ソフトウェア：Dear ImGui（MIT）、stb（MIT / パブリックドメイン）、フォント ProggyClean と ProggyForever（MIT）。全文は [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) にあります。

---

## 繁體中文

讓你在 **Need for Speed: Hot Pursuit 2**（PC，2002）裡開 **Need for Speed: Porsche Unleashed**（PU；PC，2000；歐洲版叫 *Porsche 2000*）的賽道。這個工具會**從你自己的兩款遊戲檔案**轉換 15 條賽道，並把名稱、3D 路線和圖片一起放進 Track Select。也可以轉換玩家為 Porsche Unleashed 製作的**自製賽道**。

**[下載最新版](../../releases/latest)**

> **兩款遊戲都要有。** 這裡不包含任何遊戲檔案，沒有賽道，也沒有圖片。
> **使用前請先自行備份遊戲資料夾**（見下方）。

**特色**
- **兩種放法：**
  - **加在 12 條之後**：賽道放在第 13～32 個位置，**原版 12 條都保留**。要有 [NFSHP2 Track Slots Mod](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod)，Track Select 才會顯示這些位置。可以**一次加入好幾條**。
  - **取代一個位置**：賽道**取代 12 條中你選的那一條**，不需要其他 mod，隨時可以還原。
- 支援四種走法（正向、反向，以及兩者的鏡像），起跑位置、終點、警察、路障、直升機路線、一般車輛、音效和可撞倒的物件都有。
- 15 條賽道都符合原版遊戲的記憶體上限，**不需要記憶體修補程式**。
- **自製賽道**（0.9.9.6 新增）：也支援大型賽道，請看[自製賽道](#自製賽道)。

**需求**
- 64 位元 Windows 10（1903 版以後）或 Windows 11
- Hot Pursuit 2（PC 版），而且要有原版的四個賽道資料夾 `Alpine`、`Medit`、`Parkland`、`Tropics`（轉換時要用到裡面的零件）
- Porsche Unleashed / Porsche 2000（PC 版）。工具只讀取檔案，遊戲本身不必能執行。沒有安裝的話，可以把光碟裡的 `GameData\Track` 資料夾複製出來，再選那個資料夾。
- 每條賽道約需 10～35 MB 空間（大型自製賽道需要更多），備份裡保留的每個版本也各需要這麼多

### 使用方法

![工具畫面](images/tool-zh.png)

1. 關閉 Hot Pursuit 2，把 zip 解壓縮到任何地方。
2. 執行 `NFSHP2-PU-Track-Converter.exe`。它會自動尋找兩款遊戲；找不到時，按「瀏覽...」選擇資料夾。
3. 左邊選賽道，右邊選兩種方式之一。一條賽道最多約半分鐘。
   - **加在 12 條之後：** 按「加入」，賽道會放在第 13～32 個位置中下一個空的位置。要一次加入好幾條，請先勾選（「全選」會勾選整個清單）。也要安裝 [NFSHP2 Track Slots Mod](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod)，否則 Track Select 不會顯示。
   - **取代一個位置：** 從 12 個位置選一個，再按「安裝」。
4. 啟動遊戲，新賽道就在 Track Select 裡。

**還原：**「加在 12 條之後」：選擇賽道後按「移除」，後面的賽道會往前補一格。「取代一個位置」：選擇位置後按「還原成原版」，「其他備份」可以選更早的狀態。

![加在 12 條之後](images/tool-add-zh.png)

### 自製賽道

也可以轉換玩家為 Porsche Unleashed 製作的賽道。不是每條自製賽道都能用，有些可能會有破洞、缺少物件或沒有選單圖片。

1. 把自製賽道解壓縮到獨立的資料夾。裡面要有寫明檔案名稱的 `manifest.json`，或同名的 `.crp` 和 `.fsh`。
2. 按「加入自製賽道...」，選擇那個資料夾，或放了好幾條自製賽道的資料夾。放在 Porsche Unleashed 的 `CustomTracks` 資料夾裡的賽道會自動找到。
3. 賽道出現在左邊的清單後，轉換方式和其他賽道相同。

**大型賽道：** 有些自製賽道需要的記憶體，超過 Hot Pursuit 2 能給賽道的上限。這種賽道在清單裡是橘色，轉換前工具會先詢問。
- 只能「加在 12 條之後」，不能取代原本的 12 個位置。
- 需要 [NFSHP2 Track Slots Mod](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod) **1.0.0.0 或更新的版本**，由它替遊戲擴大記憶體。**沒有這個 mod 時，請不要在大型賽道開始比賽。**
- 只要裝著大型賽道，遊戲在每場比賽都會多用一些記憶體。請用 [NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) 做出的 `nfshp2_laa.exe` 啟動遊戲。
- 轉換可能需要幾分鐘。

自製賽道的權利屬於作者，請遵守作者的條件，也不要散布轉換後的賽道。

**出現「需要系統管理員權限」時：** 工具啟動時會檢查能不能寫入 Hot Pursuit 2 資料夾、能不能讀取 Porsche Unleashed 資料夾。遊戲裝在 `C:\Program Files (x86)` 底下時，通常需要系統管理員權限。工具會指出是哪個資料夾，按「以系統管理員身分重新啟動」即可；在那之前不會改動任何檔案。如果還是被拒絕，可能是防毒軟體擋住了（例如 Windows 安全性的「受控資料夾存取權」）。

### 請先備份

工具在修改前會自動保存原本的狀態，但程式難免有問題，其他 mod 也可能改到同樣的檔案。第一次使用前，請把 Hot Pursuit 2 的這四個資料夾（約 160 MB）複製到遊戲資料夾以外的地方：

`tracks` ・ `Text` ・ `actors` ・ `FrontEnd\gui`

遊戲存檔在 `文件\EA Games\Need For Speed Hot Pursuit 2`，工具不會動它，想一起備份也可以。

### 會改變 Hot Pursuit 2 的哪些東西

| 檔案或資料夾 | 改變 |
|---|---|
| `tracks\PU...\`（例如 `tracks\PUAlps`） | 每條轉換賽道的**新資料夾** |
| `tracks\Tracks.ini` | 「加入」：新增 `[track12]`～`[track31]` 的段落。「取代」：所選位置的 `name`、`displayName`、`trackDescrip`、`loop`、`length` |
| `Text\text.*`、`Text\unicodeText.*` | 只有「取代」：每種語言、每個位置各兩個項目：賽道名稱，以及跑馬燈裡的介紹（放在 PC 版用不到的項目） |
| `actors\Tr00`～`Tr11\Model1\model.o` | 只有「取代」：所選位置的 3D 路線 |
| `FrontEnd\gui\GUIart.viv` | 只有「取代」：所選位置的圖片 |
| `NFSPU track backup\` | 遊戲資料夾裡的**新資料夾**：每個位置和 `Tracks.ini` 原本的狀態，以及被換下來的賽道資料夾 |

每個轉換後的賽道資料夾裡，也有給 mod 讀的檔案：`TrackInfo.ini`（名稱、難度、長度）、`TrackPhoto.bmp` 和 `TrackPhoto.fsh`（Track Select 的圖片），以及 `TrackWeather.ini`（原賽道的時段和天空）。

遊戲資料夾以外只會寫入 `%LOCALAPPDATA%\NFSPU tracks for HP2\settings.txt`（兩個資料夾的位置與語言）。`nfshp2.exe`、原版的四個賽道資料夾、遊戲存檔、Windows 登錄檔，以及 Porsche Unleashed 的所有檔案都**不會改動**。工具也不會連上網路。

**對遊戲的影響**
- **加在 12 條之後：** 原版 12 條維持不變。生涯模式、多人連線和主選單的 Quick Race 按鈕只用原本的 12 個位置。加入的賽道的紀錄由 Track Slots Mod 保存。
- **取代一個位置：** **所有用到那個位置的模式都會換成新賽道**，不只 Quick Race，Hot Pursuit、Championship 和 Be the Cop 的賽事也一樣。時間限制和目標維持原本的設定，所以可能變得很簡單、很難，甚至無法過關。要玩生涯模式，請先還原成原版賽道。
- 被取代的賽道在還原之前不會出現在選單裡。
- 最佳成績是跟著「位置」記錄的，所以可能還會看到前一條賽道的成績。
- 多人連線時，每個人都要在同樣的位置安裝同樣的賽道。
- 會修改同樣檔案的 mod 或工具，可能會互相覆蓋。

**其他說明**
- **可能還有沒發現的 bug。** 這是 1.0 之前的版本，15 條賽道各有四種走法，再加上各種自製賽道，沒辦法全部跑透，反向和鏡像的實際試跑又比正向少很多。遇到問題請到 [Issues](../../issues) 回報。
- **天候 mod：** [NFSHP2 Weather Mod](https://github.com/m002017jp/NFSHP2-Weather-Mod) 是針對原版賽道製作的，目前還沒有為轉換後的賽道做特別處理，部分效果可能顯示異常或不出現。在轉換後的賽道上，請先把 **Weather** 設為 **Default**。
- Porsche Unleashed 的半透明圖片（遠景樹木、水面）在 Hot Pursuit 2 裡邊緣會比較硬。
- 跑馬燈的介紹在各種語言下都是英文。這個工具只轉換賽道，車輛請用 [NFSHP2 PU Car Converter](https://github.com/m002017jp/NFSHP2-PU-Car-Converter)。

**回報問題：** 請到 [Issues](../../issues) 寫下賽道、方向、比賽時間，並附上截圖。請不要上傳遊戲檔案或轉換後的賽道。工具預設不會寫入 log 檔，有問題時會直接顯示在視窗裡。回報問題時，可以讓它在轉換後的賽道資料夾裡另外留下檢查用的檔案：啟動前設定環境變數 `NFSHP2_PU_CONVERTER_DIAGNOSTICS=1`。

**移除：** 把加入的賽道都按「移除」、取代過的位置都按「還原成原版」，再刪除 `tracks` 裡的 `PU...` 資料夾、`NFSPU track backup` 資料夾，以及工具本身。

**防毒軟體：** 本程式沒有數位簽章，Windows SmartScreen 可能會警告。請用發佈頁上的 SHA-256 核對 zip。

### 授權與免責聲明

個人非商業用途免費使用，條款見 [LICENSE.txt](LICENSE.txt)（英文）。不提供原始碼。

- **不提供任何保證。** 使用風險由你自行承擔，遊戲檔案或存檔若損毀或遺失，作者不負責任。
- **這是非官方的玩家作品**，與 Electronic Arts Inc. 及 Dr. Ing. h.c. F. Porsche AG 無關。Need for Speed 與 Hot Pursuit 是 Electronic Arts Inc. 的商標，Porsche 是 Dr. Ing. h.c. F. Porsche AG 的商標。
- **不包含任何遊戲檔案。** 你需要有合法取得的兩款遊戲。
- **請不要散布轉換後的賽道**，裡面含有遊戲的資料。想分享的話，請分享這個頁面的連結。

使用的第三方軟體：Dear ImGui（MIT）、stb（MIT／公有領域）、ProggyClean 與 ProggyForever 字型（MIT）。完整條文見 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。
