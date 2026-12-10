# 拡張サンプルガイド：VisionAnalysis.Barcode

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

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

## 参照ドキュメント・準拠規格

* **最優先参照**: Manual/Apr/VisionAddIn/マクロスクリプト取扱説明書.Md
* **個別コマンドリファレンス**: Manual/Apr/VisionAddIn/{Cam,Read,Inspect,AI}/*.Md
* **規約マスター**: Apr/rule/サンプル生成規約.md

## システム絶対制約（全製品共通）

* 日本語標準、.csv は **Shift-JIS（CP932・BOM なし）＋ CRLF**、.md / .xml は **UTF-8 with BOM ＋ CRLF** で保存すること。
* PARAM 6 大鉄則、PARAM 行と SEQUENCE 行の **空行 1 行区切り**、独立行コメント原則、正式コマンド名（Cam_* / Vis_*）厳守、相対パス（FILE:.\TestImages, .\models\*.onnx 等）厳守。

## 対象仕様および入力ソース・COMMAND 設計仕様

* **入力ソース・画像前提**: VisionEmulator（Vision_Barcode.vemu.xml、127.0.0.1:18105）または同梱 TestImages/（良品・不良品画像および必要に応じサイドカーテキスト／ONNX モデル）を使用。
* **主要スクリプト**: Vision_Barcode.csv（基準比較・色判定・読取・計測・AI 推論・セル貼付フロー）。

## 出力チェックリスト・検証要件

* SeqAnalyzer check エラー 0 件、.csv Shift-JIS+CRLF、.vemu.xml XML パースエラー 0 件、RelativeImagePath 実在確認、実機カメラなしでの正常系・異常注入系再現合格を確認すること。
