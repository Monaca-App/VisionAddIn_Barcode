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

> [!TIP]
> **専用ハンディスキャナ不要！1 台のカメラで「QR・バーコード読取 → 外観検査 → Excel 記録」をハンズフリー自動化！**  
> **VisionAddIn_Barcode** を導入すると、基板や製品ラベルの **QR コード・DataMatrix・Code128・JAN（EAN）** など 17 種の 1D / 2D コードをカメラから高速に読み取り、シリアル番号やロット番号を Excel セルへ自動転記できます。  
> スキャナの持ち替え作業をゼロにし、[DBAddIn](https://github.com/Monaca-App/DBAddIn) や [TermAddIn](https://github.com/Monaca-App/TermAddIn) と連携した完全トレーサビリティ検査を実現します。

**VisionAddIn_Barcode** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **1D / 2D バーコード・QR コード読取専用アドオン（`VisionAnalysis.Barcode.dll`）** です。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは実装完了済み（Active / v0.9.7）の選択購入型アドオンです。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作します（対応ライセンスファイル：`VisionAddIn_Barcode.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作）。詳しい手順・光沢ラベル対策・フォーマットフィルタ活用法は **[Barcode 取扱説明書](./Manual/Barcode/Barcode取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## 🌟 導入メリット（Before / After）

| 比較項目 | 導入前（ハンディスキャナ手読み） | 導入後（VisionAddIn_Barcode 導入） |
| :--- | :--- | :--- |
| **作業動線・タクト** | ワーク設置 → スキャナを握る → 読む → 置く → 検査開始 | ワークを置いて実行 1 回で「コード読取＋外観検査＋記録」まで全自動 |
| **別ラベルの誤読** | 隣接する別のバーコードを誤ってスキャンしてしまう | ROI 限定＋フォーマットフィルタ（例：`QR` 限定）で誤読をブロック |
| **エラー原因の把握** | なぜ読めなかったのかが現場で分かりにくい | `NG:NOT_FOUND` / `NG:FORMAT_MISMATCH` / `NG:TIMEOUT` で明確に返却 |

---

## 🏭 こんな現場・業務におすすめ（活用シーン）

| 現場・業務 | 対象シンボル | 具体的な活用イメージ |
| :--- | :--- | :--- |
| **製造ラインのトレーサビリティ管理** | `QR` / `DM`（DataMatrix） | 基板の 2D コードを読み取り、シリアル番号と検査成績書を自動紐付け |
| **出荷梱包・箱詰め照合チェック** | `CODE128` / `JAN13` | 製品本体と外箱のバーコードを読み取り、入れ違いを自動検出 |
| **部品受入・ロット番号転記** | `CODE128` / `CODE39` | リール・梱包袋のロット番号を受入台帳 Excel へ自動入力 |
| **複数ラベルが貼られた製品の読み分け** | ROI 指定 ＋ 種別フィルタ | 製造番号（QR）と型番（Code128）を別々の ROI で確実に読み分け |

---

## ✨ 主な機能・特徴

1. **17 種の 1D / 2D シンボル対応 ＆ 種別フィルタ（`ZXing.Net` 動的連携 ＋ `.barcode.txt` フォールバック）**
   * `QR` / `DataMatrix`（`DM`） / `Code128` / `Code39` / `Code93` / `JAN13`（`EAN13`） / `JAN8`（`EAN8`） / `UPC` / `PDF417` / `Aztec` / `ITF` / `Codabar` に対応。複数形式の区切り指定（例：`"QR|CODE128"`）や、SDK 未配置時の `.barcode.txt` サイドカー検証にも対応します。
2. **「全画面スキャン」と「ROI 限定スキャン」の使い分け ＋ タイムアウト制御**
   * ラベル位置が不定なら ROI 省略で全画面探索、位置が決まっているなら ROI 限定で高速読取。タイムアウト時間（ms）指定にも対応します。
3. **アノテーション枠付きエビデンス画像の自動生成**
   * 読取結果と枠を重ねた画像を生成し、`Cam_PasteToCell` で Excel 検査成績書へそのまま貼付できます。

---

## 🚀 最短 3 ステップ導入イメージ ＆ マクロ記述例

1. **カメラのピントをラベルに合わせて固定する（AF ロック）**
2. **必要に応じてラベル位置に ROI を登録する（全画面なら省略可）**
3. **Excel シートから `Vis_ReadBarcode` を実行するだけ！**

```csv
,SEQUENCE, 010, Cam_Open, "FILE:.\TestImages"
,SEQUENCE, 020, Cam_SetROI, "ROI_QR", "0.20,0.20,0.60,0.60"
,SEQUENCE, 030, Cam_Capture
,SEQUENCE, 040, Vis_ReadBarcode, "ROI_QR", "QR", "3000"
,SEQUENCE, 050, Cam_PasteToCell, "B10", "320,240"
,SEQUENCE, 060, Cam_Close
```

* **成功時のセル出力例**: `OK: LOT2026-0001`
* **失敗時のセル出力例**: `NG:NOT_FOUND` ／ `NG:FORMAT_MISMATCH` ／ `NG:TIMEOUT`

---

## 🔌 提供コマンド仕様

| コマンド名 | 引数（Param 1 〜 Param 3） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_ReadBarcode`** | `P1`: ROI 名（省略時は全画面）<br>`P2`: 形式フィルタ（`AUTO` / `QR` / `DM` / `CODE128` / `JAN13` 等、複数区切り可）<br>`P3`: タイムアウト ms（任意） | `OK: <読取文字列>` ／ `NG:NOT_FOUND` ／ `NG:FORMAT_MISMATCH` ／ `NG:TIMEOUT` | 製品シリアル・品番・ロット番号の自動読取とセル転記 |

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

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/VisionAddIn_Barcode/raw/main/Setup/VisionAddIn_Barcode_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`VisionAddIn_Barcode_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_Barcode/raw/main/Setup/VisionAddIn_Barcode_Setup.zip)）が直接ダウンロードされます。展開後、`VisionAnalysis.Barcode\setup.exe`（または `VisionAnalysis.Barcode.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn)** （`Vision.Setup` および `VisionAddIn.Setup`）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/VisionAddIn_Barcode_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_Barcode/raw/main/Setup/VisionAddIn_Barcode_Setup.zip)（収録内容: `VisionAnalysis.Barcode/setup.exe`, `VisionAnalysis.Barcode/VisionAnalysis.Barcode.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **Vision** をすべて終了します。
2. ダウンロードした **`VisionAddIn_Barcode_Setup.zip`** を展開し、 **`VisionAnalysis.Barcode/`** フォルダ内の **`setup.exe`** （または **`VisionAnalysis.Barcode.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。Windows SmartScreen の警告が表示された場合は、「詳細情報」→「実行」をクリックして続行してください。
   * ※ 拡張 DLL は `C:\Program Files (x86)\Monaca_App_Store\Monaca Common\` へ、サンプル資材は `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\VisionAddIn\Read\Barcode\` へ配置されます。
3. インストール完了後、Excel（または `Vision.exe`）を起動し、`Vis_ReadBarcode` コマンドが利用可能であることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」から **`Monaca VisionAnalysis.Barcode`** を選択してアンインストールしてください。

---

## 💳 ライセンス・購入プラン（VisionAddIn_Barcode）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`VisionAddIn`）・`Vision.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥49,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_barcode) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥4,400** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_barcode) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥1,500** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_barcode) |

* ※ **ライセンスファイル名**: `VisionAddIn_Barcode.License`
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\VisionAddIn_Barcode.License`（または `%USERPROFILE%\Desktop\Monaca\VisionAddIn_Barcode.License`、`VisionEmulator` と共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ。ご購入前の `whoami` 確認手順は [VisionAddIn 本体 README](https://github.com/Monaca-App/VisionAddIn) をご参照ください）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **詳細マニュアル**: [Barcode 取扱説明書](./Manual/Barcode/Barcode取扱説明書.Md)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
