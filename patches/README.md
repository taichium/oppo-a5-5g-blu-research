# Local `mtkclient` Patches for OPPO A5 5G (OPG06) V6 Serial Communication

[日本語版パッチ解説・適用手順はこちら (README_ja.md)](./README_ja.md)

## 1. Overview & Purpose

When communicating with the **OPPO A5 5G (OPG06)** Preloader interface (`VID: 0x22D9, PID: 0x0006`) on Windows x64, stock [bkerler/mtkclient](https://github.com/bkerler/mtkclient) encounters two protocol/buffering issues:

1. **Handshake Desynchronization (`Port.py`):** Stock `mtkclient` transmits an extra leading `0xA0` byte for any USB PID not explicitly listed in `brom_pids`, causing an immediate I/O or timeout error against `0x22D9:0x0006`.
2. **Serial Buffer Header Misread (`xml_lib.py`):** When using Windows VCOM serial mode (`--serialport=COMx`) to avoid `UsbDk`/`libusb` backend conflicts, `xread()` reads the entire buffered V6 XML frame (header + payload) in a single call instead of reading only the 12-byte XFlash header, triggering `xread: Wrong length`.

Applying the two patches below enables `mtkclient` to complete the Preloader handshake, upload Oplus-signed V6 Download Agents (`DA_BR.bin`), and boot both **DA Stage 1** (`0x2000000`) and **DA Stage 2** (`0x40000000`) over a Windows COM port.

---

## 2. Detailed Code Changes

### Patch 1: `mtkclient/Library/Port.py` (Line 158)

* **Root Cause:** Although `0x22d9:0x0006` enumerates with the descriptor `USB CDC ACM for preloader`, its initial synchronization state machine expects the standard 4-byte BROM handshake sequence (`0xA0 0x0A 0x50 0x05`) without a separate pre-sync `0xA0` byte. Because `0x6` (`0x0006`) was missing from `brom_pids`, `Port.py` executed `ep_out(b"\xa0")` on line 160, shifting the byte stream by 1 byte and causing `Handshake attempt 1 failed: [Errno 5] Input/Output Error` followed by `[Errno 10060] Operation timed out`.
* **Modification:** Add `0x6` to the `brom_pids` list.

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

### Patch 2: `mtkclient/Library/DA/xmlflash/xml_lib.py` (Line 114)

* **Root Cause:** After jumping to DA Stage 1 (`0x2000000`), the device sends an XFlash V6 `CMD:START` response consisting of a 12-byte header (`efeeeefe 01000000 66000000`) plus a 102-byte XML payload (`114` bytes / `0x72` bytes total). Over `libusb` bulk transfers, calling `self.usbread()` without arguments returns one USB packet (12 bytes). Over Windows `pyserial` (`--serialport=COMx`), all `114` buffered bytes are returned at once, failing `if len(hdr) not in [12, 16]:` and aborting with `DAXML - [LIB]: xread: Wrong length`.
* **Modification:** Explicitly pass `12` to `self.usbread(12)` so only the 12-byte XFlash header is consumed first, leaving the XML body in the serial buffer for the subsequent `self.usbread(length)` call.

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

## 3. Step-by-Step Application Guide (Windows)

### Step 1: Clone `mtkclient` & Install Dependencies
Open Command Prompt or PowerShell in a path without spaces (e.g., `C:\mtk`):

```cmd
git clone https://github.com/bkerler/mtkclient.git
cd mtkclient
pip install -r requirements.txt libusb-package
```

### Step 2: Backup Original Files & Apply Patches
Run the following commands inside `C:\mtk\mtkclient`:

```cmd
copy mtkclient\Library\Port.py mtkclient\Library\Port.py.bak
copy mtkclient\Library\DA\xmlflash\xml_lib.py mtkclient\Library\DA\xmlflash\xml_lib.py.bak

python3 -c "p=r'mtkclient\Library\Port.py'; s=open(p,encoding='utf-8').read().replace('brom_pids = [0x3,','brom_pids = [0x3, 0x6,'); open(p,'w',encoding='utf-8').write(s); print('Patched Port.py')"
python3 -c "p=r'mtkclient\Library\DA\xmlflash\xml_lib.py'; s=open(p,encoding='utf-8').read().replace('hdr = self.usbread()','hdr = self.usbread(12)'); open(p,'w',encoding='utf-8').write(s); print('Patched xml_lib.py')"
```

### Step 3: Execute with `--serialport` and Oplus-Signed `DA_BR.bin`
1. Verify the COM port number assigned to `USB CDC ACM for preloader` / MediaTek VCOM in Windows Device Manager (e.g., `COM6`).
2. Start `mtkclient` in listening mode (replace the `--loader` path with your locally extracted `DA_BR.bin`):
   ```cmd
   python3 mtk.py printgpt --serialport=COM6 --loader=C:\mtk\cph2735\IMAGES\download_agent\DA_BR.bin
   ```
3. In a second terminal window with ADB connected to the booted device, trigger EDL/Preloader mode:
   ```cmd
   adb reboot edl
   ```

---

## 4. Expected Result & Limitations

* **Success:** `mtkclient` will establish the handshake (`Device detected :)`), print target info (`MT6835V/ZA`, `HW code: 0x1209`, `ME_ID`, `SOC_ID`), upload and jump to DA Stage 1 (`0x2000000`), and upload/boot DA Stage 2 (`0x5B620` bytes at `0x40000000`).
* **Limitation:** Once Stage 2 initializes, `OPG06` enforces **DA XML SLA** (`DA XML SLA is enabled`). Because no Oplus RSA private SLA key is available in `sla_keys.py` (and `Carbonara`/`HeapBait` are patched in `2026-03-30` `DA_BR.bin`), execution will halt at `No valid sla key found, using dummy auth ....` prior to GPT/partition readback.
