# 拡張サンプルガイド：VisionAnalysis.Barcode

## 概要
1D/2D バーコード・QR コード読取サンプル です。同梱の `TestImages/` を使用することで、実機カメラ不要で動作検証できます。

## 同梱ファイル
* `Vision_Barcode.csv`: `VisionAnalysis.Barcode` 向けシーケンス定義
* `Vision_Barcode.vemu.xml`: `VisionEmulator` 読込用 2 ステップ回帰パック（ポート `18105`）
* `TestImages/`: 良品（`01_ok.png`）・不良（`02_ng.png`）合成テスト画像

## 実行手順
1. `Vision.exe` の「フォルダを開く」から `TestImages` フォルダを選択して撮像・判定を確認します。
2. `VisionEmulator.exe` を使用する場合は `Vision_Barcode.vemu.xml` を読み込んで配信を開始します。

## 引数補足
* `Vis_ReadBarcode` の第 3 引数（タイムアウト `3000`）は現行ホスト実装では任意予約引数として扱われます。