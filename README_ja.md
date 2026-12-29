# oppo-a5-5g-blu-research

[English README is available here (README.md)](./README.md)

> **⚠️ 実機検証のスコープに関する重要事項**
> 本リポジトリに記載されている実機検証および低レベル通信プロトコルの解析は、**日本国内キャリア版 OPPO A5 5G（型番：OPG06 / au・UQ mobile版）の単一モデルのみ**を対象に実施したものです。プロトコルおよび Download Agent（DA）の解析にあたって日本向けSIMフリー版（**CPH2735 / Region JP**）のサービス用ファームウェア資産を参照していますが、**CPH2735 やその他のグローバル版 OPPO A5 5G での実機検証は一切行っていません**。

---

## 1. 概要と技術的結論

本リポジトリは、**MediaTek Dimensity 6300（MT6835V/ZA）** と **ColorOS 16（Android 16）** を搭載した日本国内キャリア版 **OPPO A5 5G（OPG06）** を対象に、ブートローダーアンロック（BLU）の実現可能性およびUSB低レベル通信を介したフラッシュメモリ読み出し（Readback）機構を調査した技術解析ログです。

### 主な解析成果と最終結論
* **突破できたプロセス（成功項目）：**
  * 物理ボタン操作によるBROMモード無効化（`bootrom_off`）に対し、`adb reboot edl` を実行することで Preloader の CDC ACM インターフェース（`VID: 0x22D9, PID: 0x0006`）を安定して呼び出すことに成功。
  * 兄弟機である SIMフリー版 `CPH2735`（Region JP）のサービスROMパッケージから、Oplus電子署名済みの MediaTek V6 Download Agent（`DA_BR.bin`）およびパーティション設計図（`MT6835_24313_Android_scatter.xml`）を抽出・解析。
  * オープンソースツール `mtkclient` の2箇所（`Port.py` の同期バイト送信シーケンス、および `xml_lib.py` のシリアルポート受信バッファ長判定）に独自パッチを適用し、Windows の COM ポート（`--serialport`）経由での V6 XML 通信を確立。
  * `OPG06` 実機のメモリ上へ **DA ステージ1**（`0x2000000`）および **DA ステージ2**（`0x40000000`）を転送・起動させることに成功し、チップ固有識別子（`ME_ID` および `SOC_ID`）を取得。
* **ブロックされたセキュリティ機構（限界点）：**
  * DA ステージ2の起動直後、Oplus独自のカスタムセキュリティコマンド（`CMD:SECURITY-GET-DEV-FW-INFO` / `CMD:SECURITY-SET-FLASH-POLICY`）による **DA XML SLA（Serial Link Authentication）** が強制されることを確認。
  * 既知の V6 DA メモリ破壊脆弱性（**Carbonara** および **HeapBait**）は 2026年3月30日ビルドの `DA_BR.bin` ですでに修正済みであり、ステージ2本体（DA2）の末尾も **RSA-2048 デジタル署名** によって保護されていることをバイナリ解析で特定。
  * **結論：** Oplus の認証サーバー側が保持する RSA 秘密鍵（または未対策・流出済みのエンジニアリング用 DA）が存在しない限り、`OPG06` における USB V6 DA 経由のフラッシュ読み出し（`printgpt` / `Readback`）およびブートローダーアンロックは暗号学的にロックされており、現時点では不可能であると結論付けました。

---

## 2. 対象デバイスと検証環境

### 検証対象ハードウェア・ファームウェア

| 項目 | 詳細 |
| :--- | :--- |
| **対象機種** | OPPO A5 5G（日本国内キャリア版：**OPG06** / au・UQ mobile） |
| **SoC / ハードウェアID** | MediaTek Dimensity 6300（`MT6835V/ZA`, HW Code: `0x1209`, Project ID: `24313`） |
| **OS / ビルド番号** | Android 16 / ColorOS 16（`OPG06_16.0.5.1301(EX01)`） |
| **ストレージ構成** | UFS（メインの GPT パーティション領域は `UFS-LUA2`） |
| **USB 低レベル ID** | `VID: 0x22D9`, `PID: 0x0006`（`USB CDC ACM for preloader`） |
| **セキュリティ状態** | `SBC: True`, `SLA (BROM): False`, `DAA: True`, `DA XML SLA: Enabled` |

### ホストPC環境・使用ツール
* **ホストOS：** Windows（x64）
* **ドライバ：** UsbDk（`v1.0.x`）, MediaTek USB VCOM Driver
* **使用ツール：**
  * [bkerler/mtkclient](https://github.com "bkerler mtkclient GitHub")（ローカルで独自パッチを適用。詳細は [`patches/README.md`](./patches/README.md) を参照）
  * MediaTek SP Flash Tool V6（`v6.2228.00` および `v6.2404.00`）
  * Android SDK Platform-Tools（`adb`）
* **参照ファームウェアパッケージ（実機未検証・解析参照用）：**
  * `CPH2735export_11_16.0.5.701(EX01)_2026033123490000`（OPPO A5 5G SIMフリー・日本リージョン版。`DA_BR.bin` および `MT6835_24313_Android_scatter.xml` の構造解析にのみ使用）

---

## 3. 解析タイムライン・検証結果サマリー

| フェーズ | 検証内容・アプローチ | 結果 | 技術的所見・ログ概要 |
| :--- | :--- | :--- | :--- |
| **1. 物理キー突入テスト** | 電源オフ状態で `Vol Up` / `Vol Down` の各組み合わせ接続 | **一部成功** | `Vol Up + Vol Down` 同時押しのみ `0x22D9:0x0006` が一瞬出現するが即タイムアウト。単体押しは通常起動またはRecovery起動。 |
| **2. ADB経由 EDL突入** | USBデバッグ有効化状態で `adb reboot edl` を実行 | **成功** | 物理ボタン操作なしで安定して Preloader VCOM（`COM6` / `0x22D9:0x0006`）待機状態へ移行できることを特定。 |
| **3. 汎用 V6 DA テスト** | `mtkclient` に汎用 `MTK_DA_V6.bin` を指定して接続 | **失敗** | Oplusの電子署名がないためPreloader側が同期パケットを無視（`[Errno 10060] Operation timed out`）。 |
| **4. SP Flash Tool V6** | `v6.2228` に `CPH2735` の `flash.xml`（`DA_BR.bin`）を指定 | **一部成功** | `conn_brom` と `enter DA mode`（DA転送100%）に成功するも、`DA.SLA: Enabled` による `CMD:SECURITY-GET-DEV-FW-INFO` で停止。 |
| **5. `mtkclient` パッチ** | `Port.py`（`0x6` PID対応）と `xml_lib.py`（`usbread(12)`）を修正 | **成功** | `--serialport=COM6` 指定時の `[Errno 5]` および `xread: Wrong length` バグを解消し、V6 XMLハンドシェイクを確立。 |
| **6. DA ステージ1・2起動** | パッチ済み `mtkclient` + `DA_BR.bin` で実機へDA転送 | **成功** | ステージ1（`0x2000000`）およびステージ2（`0x40000000`）の完全起動に成功し、`ME_ID` と `SOC_ID` を抽出。 |
| **7. SLA認証とReadback** | ステージ2起動後の `printgpt`（パーティション読み出し）試行 | **ブロック** | `Carbonara` / `HeapBait` は対策済み。`DA XML SLA`（`No valid sla key found`）によりストレージ読み出しが拒否される。 |

---

## 4. リポジトリ構成とプライバシー保護方針

* USB低レベル通信の詳細トレースおよびバイナリ解析結果は [`docs/analysis_log.md`](./docs/analysis_log.md) にまとめています。
* `mtkclient` への具体的なコード修正内容と適用方法は [`patches/README.md`](./patches/README.md) に記載しています。
* **端末固有情報のマスキング：** 公開ドキュメント内のすべての端末固有識別子（`ME_ID`、`SOC_ID`、シリアル番号、IMEI等）は `0xXXXXXXXXXXXXXXXX` の形式で伏せ字化しています。生の識別子データはローカルの `private/device_identifiers.txt` に保存し、`.gitignore` によってGitの追跡対象から除外しています。

---

## 5. 免責事項（Disclaimer）

* 本リポジトリの情報は、**セキュリティ研究・教育・相互運用性の技術検証のみを目的**として公開しています。
* ファームウェアの改変、ブートローダーアンロックの試行、および低レベル書き込みツールの使用は、**端末の回復不能な故障（ハードブリック）**、端末固有のキャリブレーション領域（`nvram` / `nvdata` / `ocdt`）の破損・消失、およびメーカー・通信キャリア保証の失効を招く重大なリスクを伴います。
* 本リポジトリには、OPPO / Oplus および MediaTek の著作物・プロプライエタリなバイナリファイル（`DA_BR.bin`、各種ファームウェアイメージ、`.auth` ファイル等）は一切含まれていません。
