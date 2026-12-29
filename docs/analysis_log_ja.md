# 技術解析ログ：OPPO A5 5G (OPG06) USB低レベル通信および V6 DA 調査記録

[English Technical Analysis Log is available here (analysis_log.md)](./analysis_log.md)

> **検証スコープに関する注記：** 本ドキュメントに記載されているすべての実機トレース、USBディスクリプタダンプ、および Download Agent（DA）実行ログは、日本国内キャリア版 **OPPO A5 5G（OPG06 / au・UQ mobile版 / `OPG06_16.0.5.1301(EX01)`）** の実機のみで取得したものです。日本向けSIMフリー版（`CPH2735export_11_16.0.5.701(EX01)_2026033123490000`）のサービスファームウェア資産は、静的構造解析および DA 互換性検証の参照用としてのみ使用しています。

---

## 1. 低レベルポートの探索と物理ボタン突入テスト

### 1.1 検証環境構築（`UsbDk` + `mtkclient`）
Windows（x64）環境では、MediaTek 端末の低レベルポート（`BROM` / `Preloader`）はUSB接続後わずか数秒でタイムアウトし、通常充電やOS起動へ移行してしまうため、手動でドライバを割り当てる猶予がありません。そこで、カーネルレベルでUSBデバイスを瞬間フックして `libusb` へ受け渡す **UsbDk**（`UsbDk_x.x.xx_x64.msi`）を導入し、`bkerler/mtkclient`（`pip install -r requirements.txt libusb-package`）と組み合わせて検証環境を構築しました。

### 1.2 電源オフ状態からの物理ボタン組み合わせ検証
電源を完全に切った状態の `OPG06` に対し、`python3 mtk.py printgpt --debugmode` を待機させた状態で各ボタン操作をテストした結果、以下のハードウェア挙動が確認されました。

* **ボタンを何も押さずに接続：** ホスト側の待機を無視し、数秒後に通常起動（ColorOS 16）へ移行。
* **`Vol Down` のみ / `Vol Up` のみ押しながら接続：** 約10秒後に通常起動、または OPPO 純正 Recovery 画面（`选择语言`）へ移行。
* **`Vol Up + Vol Down` 同時押し（および `Power + Vol Up + Vol Down`）：** 低レベル USB CDC ACM インターフェースが一瞬出現するものの、最初のハンドシェイクで即座にタイムアウト（`Errno 10060`）。

#### USBディスクリプタおよびハンドシェイク失敗ログ（`Vol Up + Vol Down` 時）
```text
DeviceClass - [LIB]:   CONFIGURATION 1: 500 mA ==================================
   bLength              :    0x9 (9 bytes)
   bDescriptorType      :    0x2 Configuration
   wTotalLength         :   0x43 (67 bytes)
   bNumInterfaces       :    0x2
   bConfigurationValue  :    0x1
   iConfiguration       :    0x3 USB CDC ACM for preloader
   bmAttributes         :   0xc0 Self Powered
   bMaxPower            :   0xfa (500 mA)
    INTERFACE 0: CDC Communication =========================
     bLength            :    0x9 (9 bytes)
     bDescriptorType    :    0x4 Interface
     bInterfaceNumber   :    0x0
     bAlternateSetting  :    0x0
     bNumEndpoints      :    0x1
     bInterfaceClass    :    0x2 CDC Communication
     bInterfaceSubClass :    0x2
     bInterfaceProtocol :    0x1
     iInterface         :    0x5 CDC ACM Comm Interface
      ENDPOINT 0x83: Interrupt IN ==========================
       bLength          :    0x7 (7 bytes)
       bDescriptorType  :    0x5 Endpoint
       bEndpointAddress :   0x83 IN
       bmAttributes     :    0x3 Interrupt
       wMaxPacketSize   :   0x40 (64 bytes)
       bInterval        :   0x10
    INTERFACE 1: CDC Data ==================================
     bLength            :    0x9 (9 bytes)
     bDescriptorType    :    0x4 Interface
     bInterfaceNumber   :    0x1
     bAlternateSetting  :    0x0
     bNumEndpoints      :    0x2
     bInterfaceClass    :    0xa CDC Data
     bInterfaceSubClass :    0x0
     bInterfaceProtocol :    0x0
     iInterface         :    0x4 CDC ACM Data Interface
      ENDPOINT 0x1: Bulk OUT ===============================
       bLength          :    0x7 (7 bytes)
       bDescriptorType  :    0x5 Endpoint
       bEndpointAddress :    0x1 OUT
       bmAttributes     :    0x2 Bulk
       wMaxPacketSize   :  0x200 (512 bytes)
       bInterval        :   0x0
      ENDPOINT 0x81: Bulk IN ===============================
       bLength          :    0x7 (7 bytes)
       bDescriptorType  :    0x5 Endpoint
       bEndpointAddress :   0x81 IN
       bmAttributes     :    0x2 Bulk
       wMaxPacketSize   :  0x200 (512 bytes)
       bInterval        :   0x0
Port - [LIB]: Handshake attempt 1 failed: [Errno 10060] Operation timed out
Port - [LIB]: Handshake attempt 2 failed: [Errno 10060] Operation timed out
Port - [LIB]: Handshake attempt 3 failed: [Errno 10060] Operation timed out
Port - [LIB]: Handshake attempt 4 failed: [Errno 10060] Operation timed out
Port - [LIB]: Handshake attempt 5 failed: [Errno 10060] Operation timed out
Port - Handshake failed after retries
Preloader - [LIB]: Status: Handshake failed, retrying...
```

### 1.3 `adb reboot edl` による安定した Preloader 呼び出し
開発者オプションで「USBデバッグ」（および「OEMロック解除」）を有効化した状態から `adb reboot edl` を実行することで、カーネル側に緊急ダウンロード再起動フラグがセットされる挙動を確認しました。

```cmd
C:\platform-tools>adb devices
List of devices attached
0xXXXXXXXXXXXXXXXX      device

C:\platform-tools>adb reboot edl
```

* **観察された挙動：** 再起動時の電源オフ（ブート前待機）時間が物理ボタン操作時よりも明らかに長く維持され、ボタンを一切押さずに `USB CDC ACM for preloader`（`VID: 0x22D9, PID: 0x0006`）へ安定して突入できることを特定しました。
* **汎用 V6 ローダーでの検証結果（`MTK_DA_V6.bin` / `MTK_AllInOne_DA.bin`）：** `adb reboot edl` 経由であっても、未改変の `mtkclient` では `Access denied with default backend, connected via fallback backend` に続いて `[Errno 10060] Operation timed out`（または初回試行時に `[Errno 5] Input/Output Error`）となり通信が成立しませんでした。

---

## 2. 参照ファームウェアパッケージの解析（`CPH2735` / Project `24313`）

Oplus 電子署名済みの V6 Download Agent および UFS パーティションレイアウトを入手するため、日本向けSIMフリー版である兄弟機（`CPH2735export_11_16.0.5.701(EX01)_2026033123490000`, `Region JP`, `MT6835`）のサービス用ROMパッケージを展開・解析しました。

### 2.1 抽出された主要ファイル一覧
```text
C:\mtk\cph2735\IMAGES\all-in-one-signature.bin          (121,728 bytes)
C:\mtk\cph2735\IMAGES\MTK_AllInOne_DA.bin
C:\mtk\cph2735\IMAGES\oplus24313.bin                    (8,388,608 bytes)
C:\mtk\cph2735\IMAGES\preloader_k6835v2_64.bin
C:\mtk\cph2735\IMAGES\preloader_k6835v2_64_bootrom_off.bin
C:\mtk\cph2735\IMAGES\efuse.xml
C:\mtk\cph2735\IMAGES\MT6835_24313_Android_scatter.xml
C:\mtk\cph2735\IMAGES\Projectconfig.xml
C:\mtk\cph2735\IMAGES\auth_sv5.auth
C:\mtk\cph2735\IMAGES\download_agent\DA_BR.bin          (810,712 bytes)
C:\mtk\cph2735\IMAGES\download_agent\flash.xml
```

### 2.2 `flash.xml` の構成内容
`C:\mtk\cph2735\IMAGES\download_agent\flash.xml` の中身を確認したところ、本プラットフォームは V6 XML フラッシュアーキテクチャを採用しており、使用する Download Agent として `MTK_AllInOne_DA.bin` ではなく **`DA_BR.bin`** が明示的に指定されていることが判明しました。

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<flash-mode>
    <project>k6835v2_64</project>
    <dagent>DA_BR.bin</dagent>
    <scatter>../MT6835_24313_Android_scatter.xml</scatter>
    <build_version>alps-mp-t0.mp1.tc16sp-pr5-V1.62</build_version>
    <build_time>2026-03-30 22:16:53</build_time>
    <version>1.0</version>
    <contact>Fengping.Yu</contact>
</flash-mode>
```

### 2.3 補助バイナリファイルのヘッダ・マジックバイト解析
* **`all-in-one-signature.bin`（121,728 バイト）：**
  ```text
  b'\x88\x16\x88X\xc0F\x17\x00aee\x00...'
  ```
  先頭に MediaTek イメージマジック `0x58881688`（`aee`）を持ち、Oplus 純正フラッシュツールが `CMD:SECURITY-SET-ALLINONE-SIGNATURE` 経由で送信するROMパッケージ全体の電子署名マニフェストであることを確認。
* **`oplus24313.bin`（8,388,608 バイト / `0x800000`）：**
  ```text
  b'TDCO\x01\x00\x00\x00\x10\x00\x00\x00\x16\x00\x00\x00\xf9^\x00\x00...'
  ```
  先頭に `TDCO`（リトルエンディアンで `OCDT`：Oppo Custom Device Table）を持ち、サイズ `0x800000`（8 MB）は `0x5d700000` に配置される `ocdt` パーティションの生データと一致。

### 2.4 全 UFS パーティションマップ（`MT6835_24313_Android_scatter.xml` — `UFS-LUA2`）
`MT6835_24313_Android_scatter.xml` から抽出した主要パーティションの物理開始アドレス（Hex）とサイズ（Hex）：

| パーティション名 | `physical_start_addr` | `partition_size` | パーティション名 | `physical_start_addr` | `partition_size` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `preloader` | `0x0` | `0x100000` | `lk_a` | `0x4c900000` | `0x1000000` |
| `pgpt` | `0x0` | `0x8000` | `boot_a` | `0x4d900000` | `0x4000000` |
| `misc` | `0x8000` | `0x80000` | `vendor_boot_a` | `0x51900000` | `0x4000000` |
| `para` | `0x88000` | `0x80000` | `init_boot_a` | `0x55900000` | `0x800000` |
| `oplusreserve1` | `0x108000` | `0x800000` | `dtbo_a` | `0x56100000` | `0x800000` |
| `oplusreserve2` | `0x908000` | `0x10000000` | `tee_a` | `0x56900000` | `0x500000` |
| `oplusreserve3` | `0x10908000` | `0x4000000` | `connsys_bt_a` | `0x56e00000` | `0x800000` |
| `oplus_custom` | `0x14908000` | `0x100000` | `connsys_wifi_a` | `0x57600000` | `0x800000` |
| `expdb` | `0x14a08000` | `0x8000000` | `connsys_gnss_a` | `0x57e00000` | `0x800000` |
| `frp` | `0x1ca08000` | `0x100000` | `cdt_engineering_a`| `0x58600000` | `0xc00000` |
| `nvcfg` | `0x1cb08000` | `0x2000000` | `sec1` | `0x59200000` | `0x200000` |
| `nvdata` | `0x1eb08000` | `0x5000000` | `proinfo` | `0x59400000` | `0x300000` |
| `persist` | `0x23b08000` | `0x3000000` | `nvram` | `0x59700000` | `0x4000000` |
| `vbmeta_a` | `0x26b08000` | `0x800000` | `ocdt` | `0x5d700000` | `0x800000` |
| `vbmeta_system_a`| `0x27308000` | `0x800000` | `oplusreserve5` | `0x5df00000` | `0x4000000` |
| `vbmeta_vendor_a`| `0x27b08000` | `0x800000` | `oplusreserve6` | `0x61f00000` | `0x4000000` |
| `metadata` | `0x29b08000` | `0x44f8000` | `param` | `0x65f00000` | `0x100000` |
| `protect1` | `0x2e000000` | `0x800000` | `boot_para` | `0x66000000` | `0x100000` |
| `protect2` | `0x2e800000` | `0x800000` | `dram_para` | `0x66100000` | `0x1f00000` |
| `seccfg` | `0x2f000000` | `0x800000` | `logo_a` | `0x68000000` | `0x2000000` |
| `otp` | `0x2f800000` | `0x2b00000` | `md1img_b` | `0x6a000000` | `0xc800000` |
| `pstore` | `0x32300000` | `0x8500000` | `spmfw_b` | `0x76800000` | `0x100000` |
| `md1img_a` | `0x3a800000` | `0xc800000` | `mcf_ota_b` | `0x76900000` | `0x2000000` |
| `spmfw_a` | `0x47000000` | `0x100000` | `pi_img_b` | `0x78900000` | `0x100000` |
| `mcf_ota_a` | `0x47100000` | `0x2000000` | `dpm_b` | `0x78a00000` | `0x400000` |
| `pi_img_a` | `0x49100000` | `0x100000` | `scp_b` | `0x78e00000` | `0x600000` |
| `dpm_a` | `0x49200000` | `0x400000` | `ccu_b` | `0x79400000` | `0x400000` |
| `scp_a` | `0x49600000` | `0x600000` | `vcp_b` | `0x79800000` | `0x600000` |
| `ccu_a` | `0x49c00000` | `0x400000` | `sspm_b` | `0x79e00000` | `0x200000` |
| `vcp_a` | `0x4a000000` | `0x600000` | `mcupm_b` | `0x7a000000` | `0x100000` |
| `sspm_a` | `0x4a600000` | `0x200000` | `gz_b` | `0x7a100000` | `0x2000000` |
| `mcupm_a` | `0x4a800000` | `0x100000` | — | — | — |
| `gz_a` | `0x4a900000` | `0x2000000` | — | — | — |

---


## 3. SP Flash Tool V6 による Readback 検証とランタイムトレース

**SP Flash Tool V6（`v6.2228.00`）** に `flash.xml`（`DA_BR.bin`）と `auth_sv5.auth` を読み込ませ、`init_boot_a`（Region: `UFS-LUA2`, Start Address: `0x55900000`, Length: `0x800000`）を対象とした Readback を待機させた状態で `adb reboot edl` を実行しました。

### 3.1 検証結果の比較
* **SP Flash Tool `v6.2228.00`：** `COM6` 上の `vid_22d9&pid_0006` を即座に捕捉し、`DA_BR.bin` の転送（`Download DA 100%, 365.53 KB`）および DA モード突入に成功したものの、直後に `error code[-1], error msg[<unspecified file>(1): unexpected end of data]` で停止。
* **SP Flash Tool `v6.2404.00`：** COMポートのスキャン段階（`scan device com port failed, error code: -1`）でタイムアウト終了。

### 3.2 `v6.2228.00` ランタイムトレースログ（重要箇所抜粋）
```text
12/29/2026 03:46:33.327 SPFlashToolV6[D]: Connection::connect(): scan device succeed, symbolic_link: COM://\\?\usb#vid_22d9&pid_0006#0xXXXXXXXXXXXXXXXX#{a5dcbf10-6530-11d2-901f-00c04fb951ed}@(COM6)
12/29/2026 03:46:33.327 SPFlashToolV6[D]: Connection::conn_brom(): connect brom START, connection options: , auth file: C:\mtk\cph2735\IMAGES\auth_sv5.auth, cert file: .
12/29/2026 03:46:33.575 SPFlashToolV6[D]: Connection::conn_brom(): connect brom successed.
12/29/2026 03:46:33.575 SPFlashToolV6[D]: Connection::conn_da(): enter DA mode START, flash DA mode: FLASH-MODE-DA, flash XML: C:\mtk\cph2735\IMAGES\download_agent\flash.xml
...
12/29/2026 03:46:34.682 SPFlashToolV6[D]: Connection::conn_da(): enter DA mode successed.
12/29/2026 03:46:34.682 SPFlashToolV6[D]: CmdExecutor::execute(): current command name: CMD:GET-SYS-PROPERTY@DA.SLA, command XML:
<?xml version="1.0" encoding="utf-8"?>
<da>
    <version>1.0</version>
    <command>CMD:GET-SYS-PROPERTY</command>
    <arg>
        <key>DA.SLA</key>
        <target_file>MEM://0xc0b7020:0x200000</target_file>
    </arg>
</da>
12/29/2026 03:46:34.690 SPFlashToolV6[D]: DASLACmdHandler::checkDASLAEnabled(): DA SLA enabled status: Enabled.
12/29/2026 03:46:34.692 SPFlashToolV6[D]: CmdExecutor::execute(): current command name: CMD:SECURITY-GET-DEV-FW-INFO, command XML:
<?xml version="1.0" encoding="utf-8"?>
<da>
    <version>1.0</version>
    <command>CMD:SECURITY-GET-DEV-FW-INFO</command>
    <arg>
        <target_file>MEM://0xc0b3020:0x200000</target_file>
    </arg>
</da>
12/29/2026 03:46:34.692 SPFlashToolV6[D]: CmdExecutor::execute(): CMD:SECURITY-GET-DEV-FW-INFO command execute failed, return error code: -1, error msg: <unspecified file>(1): unexpected end of data.
```

> **SP Flash Tool 停止原因の特定：**
> `CPH2735` 由来の `DA_BR.bin` は `OPG06` の Preloader 署名検証を通過して DA モード起動まで完全に成功しており（`enter DA mode successed`）、同一の Oplus OEM 公開鍵を共有していることが確認されました。しかし、起動した `DA_BR.bin` が `DA.SLA: Enabled` を返したため、SP Flash Tool が続けて `CMD:SECURITY-GET-DEV-FW-INFO` を発行したものの、一般公開版 SP Flash Tool には Oplus 独自のサーバー認証プラグイン（SLAトークン生成機能）が存在しないため、空の応答データ（`unexpected end of data`）となって処理が中断しています。

---

## 4. `DA_BR.bin` の静的バイナリ構造解析

`DA_BR.bin`（総サイズ：810,712 バイト）のバイナリを改変して `DA.SLA` チェックを無効化できるか検証するため、Python を用いて内部構造を解析しました。

### 4.1 コンテナヘッダおよびセクションテーブル（`0x00` – `0xFF`）
```text
0x00..0x1F : b'MTK_DOWNLOAD_AGENT\x00...'
0x20..0x5F : b'MTK_DA_v6_2026-03-30 22:16:58 DA_05 KEY_02\x00...'
0x6C..0x6F : 0x00001209 (チップファミリー HW Code: MT6835)
```

セクションテーブル（`0x7C` – `0xB7` のリトルエンディアン 32bit 整数列）をデコードした結果、以下の2ステージ構成であることが判明しました。
* **Region 0 / 1（DA ステージ1 — Preloader が署名検証）：**
  * ファイル内オフセット：`0x000000bc`（188 バイト目）
  * サイズ：`0x0006a6fc`（435,964 バイト）
  * ロード先アドレス：`0x02000000`（SRAM）
  * 末尾署名サイズ：`0x100`（256 バイト）
* **Region 2（DA ステージ2 — DA ステージ1 が署名検証し DRAM へ展開）：**
  * ファイル内オフセット：`0x0006a7b8`（436,152 バイト目）
  * サイズ：`0x0005b720`（374,560 バイト；本体 `0x5b620` バイト + 末尾署名 `0x100` バイト）
  * ロード先アドレス：`0x40000000`（DRAM）
  * 合計サイズ検算：`436,152 + 374,560 = 810,712 バイト`（ファイル終端と1バイトの誤差なく一致）。

### 4.2 埋め込まれた Oplus カスタムコマンドと末尾 RSA-2048 署名
* **Oplus 独自拡張 XML コマンド群（オフセット `714,000` – `714,500`、DA ステージ2内部）：**
  ```text
  CMD:HOST-SUPPORTED-COMMANDS
  CMD:NOTIFY-INIT-HW
  CMD:SECURITY-SET-ALLINONE-SIGNATURE
  CMD:GET-SYS-PROPERTY\x00DA.SLA\x00ENABLED
  CMD:SECURITY-GET-DEV-FW-INFO
  CMD:SECURITY-SET-FLASH-POLICY
  CMD:OPLUS-WRITE-HASH256-ID
  CMD:OPLUS-GET-CPUID
  CMD:OPLUS-STORAGE-INFO
  ```
* **Oplus カスタムセキュリティ関数文字列（オフセット `721,800` – `721,900`）：**
  ```text
  get_sys_prop_dui_enabled\x00DISABLED\x00[oplus]%s:%d\n\x00cust_security_get_dev_fw_info\x00MT6835
  ```
* **DA ステージ2 末尾の RSA-2048 デジタル署名（`data[-320:].hex()`）：**
  `DA_BR.bin` の末尾 `0x100`（256）バイト（`ffffffffffffffffffffffffffffffff00000002` の直後）には、2048ビットの RSA 署名ブロック（`5402ff57...03eb0cc1`）が付与されています。そのため、DA ステージ2のバイナリを1バイトでも直接改変するとステージ1の署名検証で弾かれ、起動不能になります。

---

## 5. `mtkclient` のデバッグ・独自パッチ適用と実機起動トレース

SP Flash Tool V6 のログから Windows 標準 VCOM シリアルポート（`COM6`）経由であれば `0x22d9:0x0006` と正常に通信できることが判明したため、`mtkclient` に `--serialport=COM6` を指定して段階的にデバッグとパッチ適用を実施しました。

### 5.1 原因特定とパッチ1：ハンドシェイク同期シーケンス（`mtkclient/Library/Port.py`）
* **発生現象：** `0x22d9:0x0006` への接続時に `Handshake attempt 1 failed: [Errno 5] Input/Output Error` が発生。
* **原因：** `Port.py`（`run_handshake` 関数、158〜160行目）において、`if self.cdc.pid not in brom_pids:` の条件分岐により、通常の BROM 同期バイト列 `b"\xa0\x0a\x50\x05"` の前に余分な `b"\xa0"` を1バイト先送り（計5バイト送信）していました。`0x0006` は標準 BROM と同じ4バイト同期を期待しているため、1バイトずれによるプロトコルエラーを引き起こしていました。
* **修正内容：** `brom_pids` リストに `0x6` を追加（`brom_pids = [0x3, 0x6, 0xF200, 0xD1E9, 0xD1E2, 0xD1EC, 0xD1DD]`）。

### 5.2 原因特定とパッチ2：シリアル受信時の XML ヘッダ長判定（`mtkclient/Library/DA/xmlflash/xml_lib.py`）
* **発生現象：** ステージ1（`0x2000000`）へジャンプ後、実機から `CMD:START` を含む XML パケット（合計 `0x72` = 114バイト：12バイトの XFlash ヘッダ `efeeeefe0100000066000000` + 102バイトの XML 本文）が返却されているにもかかわらず、`DAXML - [LIB]: xread: Wrong length` で停止。
* **原因：** `xml_lib.py`（`xread` 関数、114〜115行目）で `hdr = self.usbread()` がバイト数指定なしで呼ばれていました。`libusb` 経由では1パケット（12バイト）ずつ読まれますが、Windows の `pyserial`（`--serialport=COM6`）経由では受信バッファ内の114バイト全体が一括で読み込まれ、`if len(hdr) not in [12, 16]:` の判定で失敗していました。
* **修正内容：** 114行目を `hdr = self.usbread(12)` に変更し、12バイトのヘッダのみを正確に切り出すよう修正。

### 5.3 パッチ適用済み `mtkclient` による実機起動ログ（DA ステージ1・ステージ2起動）
実行コマンド：
```cmd
python3 mtk.py printgpt --serialport=COM6 --loader=C:\mtk\cph2735\IMAGES\download_agent\DA_BR.bin
```

取得された実行出力（端末固有IDはマスキング済み）：
```text
DAconfig - Using custom loader: C:\mtk\cph2735\IMAGES\download_agent\DA_BR.bin
Preloader - Status: Waiting for PreLoader VCOM, please reconnect mobile/iot device to brom mode
DeviceClass - Detected 0x22d9:0x6 device at: COM6
Port - Device detected :)
Port - Handshake successful.
Preloader - Detected regular mode !
Preloader -     CPU:                    MT6835V/ZA(MTK Dimensity 6100+)
Preloader -     HW version:             0x0
Preloader -     WDT:                    0x1c007000
Preloader -     Uart:                   0x11002000
Preloader -     Brom payload addr:      0x100a00
Preloader -     DA payload addr:        0x2001000
Preloader -     Var1:                   0xa
Preloader - Disabling Watchdog...
Preloader - HW code:                    0x1209
Preloader - Target config:              0x5
Preloader -     SBC enabled:            True
Preloader -     SLA enabled:            False
Preloader -     DAA enabled:            True
Preloader -     SWJTAG enabled:         False
Preloader -     EPP_PARAM at 0x600 after EMMC_BOOT/SDMMC_BOOT:  False
Preloader -     Root cert required:     False
Preloader -     Mem read auth:          False
Preloader -     Mem write auth:         False
Preloader -     Cmd 0xC8 blocked:       False
Preloader - Get Target info
Preloader -     HW subcode:             0x8a00
Preloader -     HW Ver:                 0xcb00
Preloader -     SW Ver:                 0x0
Preloader - ME_ID:                      0xXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
Preloader - SOC_ID:                     0xXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
DaHandler - Device is protected.
DaHandler - Device is in Preloader-Mode.
DAXML - Uploading xflash stage 1 from DA_BR.bin
DAXML - Successfully uploaded stage 1, jumping ..
Preloader - Jumping to 0x2000000
Preloader - Jumping to 0x2000000: ok.
DAXML - DA Stage 1 successfully loaded.
Exploitation - V6 Device is patched against carbonara :(
Exploitation - Device is patched against HeapBait
DAXML - Uploading stage 2...
Progress: |██████████| 100.0% Upload: (0x5B620/0x5B620), 54.34 KB/s  s left
DAXML - Successfully booted to stage 2
DAXML - DA XML SLA is enabled
No valid sla key found, using dummy auth ....
```

---

## 6. 暗号学的ブロック要因と技術的結論

1. **Preloader および DA1 / DA2 の信頼の連鎖（Chain of Trust）：**
   `OPG06` は Secure Boot（`SBC: True`）および Download Agent Authentication（`DAA: True`）を有効にしていますが、実機 SoC に焼き付けられた OEM 公開鍵ハッシュは `CPH2735` の `DA_BR.bin` の署名鍵と一致しています。そのため、同一プロジェクト（`24313`）の Oplus 署名済み V6 ローダーであれば、DA ステージ2（`0x40000000`）の起動までは問題なく実行できます。
2. **メモリ破壊脆弱性の対策状況（Carbonara および HeapBait）：**
   * **Carbonara**（ステージ1 ハッシュ検証バイパス）および **HeapBait**（`CMD:SECURITY-SET-ALLINONE-SIGNATURE` のファイル名長超過によるヒープオーバーフロー）の双方について、`mtkclient` による自動検証の結果、2026年3月30日ビルドの `DA_BR.bin` バイナリではすでに対策（パッチ適用）済みであることが確認されました。
3. **最終的な暗号学的壁（DA XML SLA / RSA-2048）：**
   * DA ステージ2 が UFS ストレージを初期化した直後、`check_sla()` が `DA.SLA` プロパティを照会し、`Enabled` を受信します。
   * `mtkclient` は `mtkclient/Library/Auth/sla_keys.py` 内を検索し、`DA_BR.bin` ステージ2内部に埋め込まれた公開鍵（`key.n`）に対応する RSA 秘密鍵を探しますが、公開データベース上に Oplus / OPPO の秘密 SLA 鍵は存在しません（Oplus は `CMD:SECURITY-GET-DEV-FW-INFO` / `CMD:SECURITY-SET-FLASH-POLICY` の認証プロセスにおいて、正規サービスアカウントで認証された社内サーバー上でのみチャレンジ応答への署名を行うため）。
   * ゼロ埋めされたダミー署名（`b"\x00" * 0x100`）を送信すると DA2 側で署名検証エラーとなり、GPT テーブルの読み取り（`printgpt`）やパーティションダンプ（`Readback`）へ進む前に処理が停止します。
