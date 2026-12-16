[日本語](#tool-ja)
<a id="tool-en"></a><br>
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////<br>
# DiagonalizerMZ (beta)
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////<br>

A tool that makes diagonal walk graphics (4 extra directions) from RPG Maker MZ walk sheets.<br>
It can also make characters taller, and make 8-direction walk sheets from 3D models (.glb / .vrm).<br>
RPG Maker MV walk sheets use the same format, so they work too.

## [Sample1]<br>
<img src="../DiagonalizerMZ/DiagonalizerMZ_01.gif" alt="Sample1"><br>

## [Sample2]<br>
<img src="../DiagonalizerMZ/DiagonalizerMZ_02.gif" alt="Sample2" width="400">

## Download

Download [here](https://github.com/KopiLuwak668/Tools/releases/latest)

Windows only.

## Features

- Diagonal frames from walk sheets (single `$` sheets and 8-character sheets)
- Taller proportions (stretches the body below the neck)
- Per-character settings, 8-direction preview, walk animation
- Save and load settings
- Load a 3D model (.glb / .vrm) and export 8-direction pixel-art walk sheets (4 directions and 4 diagonals)
- Japanese / English

## How to use

### From a walk sheet

1. Open a PNG on the "From walk sheet" tab
2. Adjust the diagonals, and the proportions if you like
3. Put the exported images in `img/characters`
4. Show them with a plugin that supports diagonal images

### From a 3D model

1. Open a .glb / .vrm on the "From 3D model" tab (choose the whole folder for .glb files with separate textures)
2. Adjust the camera and pixel-art settings
3. Put the two exported sheets (4 directions and diagonals) in `img/characters`

To walk with the diagonal images in your game, you need a plugin that supports 8-direction movement.

## What works well

- Works well: characters that stand upright (humans, beastfolk, fairies, slimes, front-facing winged monsters)
- Not recommended: characters that are long from front to back (four-legged animals, long birds, dragons)

## How images are made

No AI is used for the images. From walk sheets, diagonals are built by rearranging the pixels of your original art; nothing new is painted, and the same art and settings always give the same result. From 3D models, the model you load is rendered from 8 directions and turned into pixel art.

The tool's own code was written with AI assistance.

## Terms

- Please do not redistribute this tool. Download it from the Releases page here.
- No need to tell me when you use it (but I'd be happy to hear about it).
- Follow the terms of the art you load. Whether it may be edited, and whether edited versions may be shared, depends on each asset.
---
[TOP](#tool-en)<br>
[HOME](https://github.com/KopiLuwak668/RPGMZ#en)<br>
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////<br>

[日本語](#tool-ja)

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

[English](#tool-en)<a id="tool-ja"></a><br>
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////<br>
# DiagonalizerMZ (beta)
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////<br>

RPGツクールMZの歩行グラから、斜め4方向の画像を作るツールです。頭身を上げることもできます。<br>
3Dモデル（.glb / .vrm）から8方向の歩行グラを作ることもできます。<br>
RPGツクールMVの歩行グラも同じ形式なので使えます。

## [サンプル1]<br>
<img src="../DiagonalizerMZ/DiagonalizerMZ_01.gif" alt="サンプル1"><br>

## [サンプル2]<br>
<img src="../DiagonalizerMZ/DiagonalizerMZ_02.gif" alt="サンプル2" width="400">

## ダウンロード
ダウンロードは [こちら](https://github.com/KopiLuwak668/Tools/releases/latest)

Windows 用です。

## できること

- 歩行グラ（`$` 付きの1キャラ用、8キャラ用）から斜め4方向を作る
- 頭身アップ（首から下を伸ばす）
- キャラごとの設定、8方向プレビュー、歩行アニメ確認
- 設定の保存と読み込み
- 3Dモデル（.glb / .vrm）を読み込んで、8方向の歩行グラ（4方向と斜め4方向）をドット絵で書き出す
- 日本語 / English

## 使い方

### 歩行グラから

1. 「歩行グラから」タブで PNG を読み込む
2. 斜めの調整、必要なら頭身アップ
3. 書き出した画像を `img/characters` に入れる
4. 斜め移動に対応したプラグインで表示する

### 3Dモデルから

1. 「3Dモデルから」タブで .glb / .vrm を読み込む（テクスチャが別ファイルの .glb はフォルダごと選ぶ）
2. カメラの角度とドット化の設定を調整する
3. 書き出した2枚（4方向と斜め）を `img/characters` に入れる

ゲーム内で斜め画像を使って歩かせるには、8方向移動に対応したプラグインが別に必要です。

## 得意なキャラ・苦手なキャラ

- 向いている：人型、獣人、妖精、スライム、正面向きで羽を広げたキャラなど、体が縦に立っているキャラ
- 苦手：四つ足の動物、横に長い鳥やドラゴンなど、横向きの絵で体が横に長いキャラ（DiagImg を付けずに横向きのまま使うのがおすすめ）

## 画像の作り方について

AIは使っていません。歩行グラからは、元の絵のピクセルを並べ替えて斜め向きを作っています。新しい色や絵を描き足すことはなく、同じ絵と設定なら何度やっても同じ結果になります。3Dモデルからは、読み込んだモデルを8方向から描いてドット絵にしています。

※ ツール自体のプログラムは、AIの支援を受けて書いています。

## 規約

- このツールの再配布は禁止です。ダウンロードはこのページの Releases からお願いします。
- 使用報告は必要ありません（教えてもらえるとうれしいです）。
- 読み込む素材の規約は必ず守ってください。加工してよいか、加工したものを公開・配布してよいかは、素材ごとに違います。
---
[TOP](#tool-ja)<br>
[HOME](https://github.com/KopiLuwak668/RPGMZ#ja)<br>
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////<br>

[English](#tool-en)