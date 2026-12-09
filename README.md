<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionAddIn_Barcode - バーコード・QR コード読取アドオン

👉 [← VisionAddIn 統合本体に戻る](https://github.com/Monaca-App/VisionAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VisionAddIn%20Addon-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Active%20(v0.9.7)-brightgreen.svg)]()

## 📖 概要

**VisionAddIn_Barcode** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **1D / 2D バーコード・QR コード読取専用アドオン（`VisionAnalysis.Barcode.dll`）** です。

市販の USB カメラ（UVC）や固定カメラ映像から、基板や製品ラベルに印字された QR コード・DataMatrix・Code128・JAN コードなどを高速に自動読取りし、シリアル番号やロット番号を標準 `.xlsx` ワークシートの結果セルへ直接転記します。[DBAddIn](https://github.com/Monaca-App/DBAddIn) や [TermAddIn](https://github.com/Monaca-App/TermAddIn) と組み合わせることで、「QR 読取 ➔ 規格マスタ自動取得 ➔ 自動電気試験 ➔ トレーサビリティ DB 自動登録」の起点工程をハンズフリーで自動化できます。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは実装完了済み（Active / v0.9.7）の選択購入型アドオンです。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作します（対応ライセンスファイル：`VisionAddIn_Barcode.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作）。詳細マニュアルは **[Barcode 取扱説明書](./Manual/Barcode/Barcode取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## ✨ 主な機能・特徴

1. **主要 1D / 2D シンボルを高速・高精度にデコード（`ZXing.Net` 動的連携 ＋ `.barcode.txt` サイドカーフォールバック）**
   * `ExternalVisionSdkResolver` 経由で別途配置した `zxing.dll`（`ZXing.Net`）へ動的連携し、QR コード、DataMatrix、Code128、Code39、JAN / EAN、ITF など製造現場の標準シンボルをデコードできます。SDK 未配置時の検証環境でも `.barcode.txt` サイドカーファイルによるフォールバック読取に対応します。
2. **ROI 限定スキャン ＆ タイムアウト付きリトライ読取**
   * 全画面スキャンだけでなく、特定 ROI（ラベル位置）へ限定した高速読取に対応。指定タイムアウト時間内の連続フレーム再試行により、ワークセット直後の揺れでも安定読取が可能です。
3. **アノテーション枠付きエビデンス画像の自動生成**
   * 読取成功位置・デコード文字列・タイムスタンプを重畳した画像を生成し、`Cam_PasteToCell` で Excel 検査成績書へそのまま貼付できます。

---

## 🔌 提供コマンド仕様

| コマンド名 | 引数（Param 1 〜 Param 3） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_ReadBarcode`** | `P1`: ROI 名（省略時は全画面）<br>`P2`: 形式（`AUTO` / `QR` / `DM` / `CODE128` 等）<br>`P3`: タイムアウト ms | 読取文字列 ／ `NG:NOT_FOUND` | 製品シリアル・品番・ロット番号の自動読取とセル転記 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須本体** | [VisionAddIn](https://github.com/Monaca-App/VisionAddIn) |
| **使用エンジン** | `ZXing.Net`（`ExternalVisionSdkResolver` による動的解決）＋ `.barcode.txt` サイドカーフォールバック |
| **対応ライセンス** | `VisionAddIn_Barcode.License`（未配置時は 10 分間試用モード対応） |

---

## 🔗 VisionAddIn 機能別アドオン・ラインナップ

| フェーズ | アドオン名 | 提供コマンド | ページ |
| :---: | :--- | :--- | :---: |
| **Phase 1** | **`VisionAddIn_Barcode`** *(本ページ)* | `Vis_ReadBarcode`（QR / 1D・2D 読取） | 本ページ |
| **Phase 1** | **`VisionAddIn_Color`** | `Vis_CheckColor`（LED 点灯色・点滅判定） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Color) |
| **Phase 1** | **`VisionAddIn_Inspect`** | `Vis_CheckPresence` / `Vis_DiffCheck`（部品有無・差分） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Inspect) |
| **Phase 2** | **`VisionAddIn_7Seg`** | `Vis_Read7Seg`（7 セグ数値読取） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_7Seg) |
| **Phase 2** | **`VisionAddIn_Ocr`** | `Vis_Ocr`（液晶・銘板 OCR） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Ocr) |
| **Phase 2** | **`VisionAddIn_Measure`** | `Vis_MeasureDim`（寸法・角度計測） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Measure) |
| **Phase 3** | **`VisionAddIn_AI`** | `Vis_OnnxInfer`（ONNX 外観 AI 推論） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_AI) |

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
