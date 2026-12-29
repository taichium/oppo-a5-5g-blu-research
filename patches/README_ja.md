# OPPO A5 5G (OPG06) V6 シリアル通信向け `mtkclient` ローカルパッチ解説

[English Patch Guide is available here (README.md)](./README.md)

## 1. 概要と目的

Windows（x64）環境で **OPPO A5 5G（OPG06）** の Preloader インターフェース（`VID: 0x22D9, PID: 0x0006`）と通信する際、未改変の [bkerler/mtkclient](https://github.com/bkerler/mtkclient "bkerler mtkclient GitHub") では以下の 2 つのプロトコル・バッファ処理上の不具合が発生します。

1. **ハンドシェイク同期バイトのズレ（`Port.py`）：** 未改変の `mtkclient` は、`brom_pids` リストに登録されていない USB PID に対して最初の 4 バイト同期シーケンスの前に余分な `0xA0`（1 バイト）を先送りする仕様になっており、`0x22D9:0x0006` との通信で即座に I/O エラーやタイムアウトを引き起こします。
2. **シリアル受信時の XML ヘッダ長誤判定（`xml_lib.py`）：** `UsbDk`/`libusb` バックエンドの権限競合（`Access denied`）を回避するために Windows 標準の VCOM シリアルポート経由（`--serialport=COMx`）で接続すると、`xread()` 関数が 12 バイトの XFlash ヘッダだけでなく受信バッファ内の XML 本文まで一括で読み込んでしまい、`xread: Wrong length` エラーで停止します。

以下の 2 箇所のパッチを適用することで、`mtkclient` を用いて Windows の COM ポート経由で Preloader ハンドシェイクを通過し、Oplus 電子署名済みの V6 Download Agent（`DA_BR.bin`）を転送して **DA ステージ1**（`0x2000000`）および **DA ステージ2**（`0x40000000`）を完全起動させることが可能になります。

---

## 2. 具体的なコード修正内容

### パッチ 1：`mtkclient/Library/Port.py`（158行目）

* **発生原因：** `0x22d9:0x0006` は USB ディスクリプタ上は `USB CDC ACM for preloader` と名乗っていますが、通信開始時のステートマシンは標準的な BROM（`0x0003`）と同じ 4 バイト同期シーケンス（`0xA0 0x0A 0x50 0x05`）を期待しています。`brom_pids` に `0x6`（`0x0006`）が含まれていなかったため、160行目の `ep_out(b"\xa0")` が実行されて計 5 バイトが送信され、1バイトずれによって `Handshake attempt 1 failed: [Errno 5] Input/Output Error` および後続の `[Errno 10060] Operation timed out` が発生していました。
* **修正内容：** `brom_pids` リストに `0x6` を追加します。

```diff
--- a/mtkclient/Library/Port.py
+++ b/mtkclient/Library/Port.py
@@ -155,7 +155,7 @@
         startcmd = b"\xa0\x0a\x50\x05"
         expected_echo = bytes(~b & 0xFF for b in startcmd)  # Precompute: b'\x5f\xf5\xaf\xfa'
 
-        brom_pids = [0x3, 0xF200, 0xD1E9, 0xD1E2, 0xD1EC, 0xD1DD]
+        brom_pids = [0x3, 0x6, 0xF200, 0xD1E9, 0xD1E2, 0xD1EC, 0xD1DD]
         if self.cdc.pid not in brom_pids:
             ep_out(b"\xa0")  # Send first byte separately if needed
```

---

### パッチ 2：`mtkclient/Library/DA/xmlflash/xml_lib.py`（114行目）

* **発生原因：** DA ステージ1（`0x2000000`）へのジャンプ後、実機から XFlash V6 の `CMD:START` 応答（12 バイトのヘッダ `efeeeefe 01000000 66000000` + 102 バイトの XML 本文 ＝ 合計 `114` バイト / `0x72` バイト）が返却されます。`libusb` の Bulk 転送では引数なしの `self.usbread()` で 1 パケット（12 バイト）のみが読まれますが、Windows の `pyserial`（`--serialport=COMx`）経由ではシリアル受信バッファ内の `114` バイト全体が一括で返されるため、115行目の `if len(hdr) not in [12, 16]:` に合致せず `DAXML - [LIB]: xread: Wrong length` で異常終了していました。
* **修正内容：** `self.usbread(12)` と明示的に 12 バイトを指定することで、先頭の XFlash ヘッダ 12 バイトのみを切り出し、後続の XML 本文をバッファに残して次の `self.usbread(length)` で正しく読み込めるようにします。

```diff
--- a/mtkclient/Library/DA/xmlflash/xml_lib.py
+++ b/mtkclient/Library/DA/xmlflash/xml_lib.py
@@ -111,7 +111,7 @@
 
     def xread(self) -> Tuple[int,int]:
         while True:
-            hdr = self.usbread()
+            hdr = self.usbread(12)
             if len(hdr) not in:
                 self.error("xread: Wrong length")
                 return -1, -1
```

---

## 3. 適用手順（Windows 環境）

### ステップ 1：`mtkclient` のクローンと依存パッケージの導入
パスに日本語やスペースを含まないディレクトリ（例：`C:\mtk`）でコマンドプロンプトまたは PowerShell を開き、以下を実行します。

```cmd
git clone https://github.com/bkerler/mtkclient.git
cd mtkclient
pip install -r requirements.txt libusb-package
```

### ステップ 2：元ファイルのバックアップとパッチ適用
`C:\mtk\mtkclient` 内で以下のコマンドを実行し、バックアップ作成後にパッチを適用します。

```cmd
copy mtkclient\Library\Port.py mtkclient\Library\Port.py.bak
copy mtkclient\Library\DA\xmlflash\xml_lib.py mtkclient\Library\DA\xmlflash\xml_lib.py.bak

python3 -c "p=r'mtkclient\Library\Port.py'; s=open(p,encoding='utf-8').read().replace('brom_pids = [0x3,','brom_pids = [0x3, 0x6,'); open(p,'w',encoding='utf-8').write(s); print('Patched Port.py')"
python3 -c "p=r'mtkclient\Library\DA\xmlflash\xml_lib.py'; s=open(p,encoding='utf-8').read().replace('hdr = self.usbread()','hdr = self.usbread(12)'); open(p,'w',encoding='utf-8').write(s); print('Patched xml_lib.py')"
```

### ステップ 3：`--serialport` と Oplus 署名済み `DA_BR.bin` を使った実行
1. Windows のデバイスマネージャーで、`USB CDC ACM for preloader`（MediaTek VCOM）に割り当てられている COM ポート番号（例：`COM6`）を確認します。
2. コマンドプロンプト（ウィンドウ①）で `mtkclient` を待機状態にします（`--loader` のパスはローカルに展開した `DA_BR.bin` の場所に置き換えてください）。
   ```cmd
   python3 mtk.py printgpt --serialport=COM6 --loader=C:\mtk\cph2735\IMAGES\download_agent\DA_BR.bin
   ```
3. USB デバッグを有効化した状態で起動している端末に対し、別のコマンドプロンプト（ウィンドウ②）から `adb reboot edl` を実行します。
   ```cmd
   adb reboot edl
   ```

---

## 4. 期待される動作結果と現在の制限事項

* **成功するプロセス：** `mtkclient` がハンドシェイクを確立し（`Device detected :)`）、ターゲット情報（`MT6835V/ZA`、`HW code: 0x1209`、`ME_ID`、`SOC_ID`）を出力したあと、DA ステージ1（`0x2000000`）へのジャンプおよび DA ステージ2（`0x40000000`、`0x5B620` バイト）の転送・起動まで完了します。
* **制限事項：** DA ステージ2の初期化直後、`OPG06` は **DA XML SLA**（`DA XML SLA is enabled`）による認証を要求します。`sla_keys.py` 内に Oplus 認証サーバー側の RSA 秘密鍵が存在せず、かつ `2026-03-30` ビルドの `DA_BR.bin` では `Carbonara` と `HeapBait` が対策済みであるため、GPT テーブルやパーティションの読み出し（`printgpt` / `Readback`）の手前（`No valid sla key found, using dummy auth ....`）で処理が停止します。
