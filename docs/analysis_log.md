Here is the complete, unabridged English technical analysis log (docs/analysis_log.md). Every verification step, terminal output, USB descriptor dump, SP Flash Tool V6 runtime trace, binary structure offset analysis, mtkclient source code debugging/patching step, and cryptographic blockade analysis is preserved in full detail, with all device-specific identifiers masked.

docs/analysis_log.md

markdown
# Technical Analysis Log: OPPO A5 5G (OPG06) Low-Level USB & V6 DA Investigation

[日本語版詳細解析ログはこちら (analysis_log_ja.md)](./analysis_log_ja.md)

> **Scope Note:** All physical device traces, USB descriptors, and Download Agent (DA) execution logs in this document were captured exclusively on the Japanese carrier variant **OPPO A5 5G (OPG06 / au & UQ mobile)** running `OPG06_16.0.5.1301(EX01)`. Service firmware artifacts from the Japanese SIM-free sibling variant (`CPH2735export_11_16.0.5.701(EX01)_2026033123490000`) were used solely for static structural analysis and DA interoperability testing.

---

## 1. Initial Low-Level Port Discovery & Hardware Key Testing

### 1.1 Environment Setup (`UsbDk` + `mtkclient`)
On Windows x64, MediaTek low-level ports (`BROM` / `Preloader`) enumerate for only a few seconds before timing out into normal charging or OS boot. To intercept the USB device before Windows assigns a standard driver or drops the connection, **UsbDk** (`UsbDk_x.x.xx_x64.msi`) was installed alongside `bkerler/mtkclient` (`pip install -r requirements.txt libusb-package`).

### 1.2 Physical Button Combinations from Powered-Off State
Testing `python3 mtk.py printgpt --debugmode` while connecting the USB cable from a powered-off state yielded the following hardware behaviors:
* **No buttons pressed:** Device ignored the host listener and booted normally into ColorOS 16 after a brief delay.
* **`Vol Down` only / `Vol Up` only:** Device booted into OS or entered the stock OPPO Recovery menu (`选择语言`) after ~10 seconds.
* **`Vol Up + Vol Down` (and `Power + Vol Up + Vol Down`):** Exposed a low-level USB CDC ACM interface briefly, but failed the handshake immediately.

#### USB Descriptor & Handshake Trace (`Vol Up + Vol Down`)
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
       bInterval        :    0x0
      ENDPOINT 0x81: Bulk IN ===============================
       bLength          :    0x7 (7 bytes)
       bDescriptorType  :    0x5 Endpoint
       bEndpointAddress :   0x81 IN
       bmAttributes     :    0x2 Bulk
       wMaxPacketSize   :  0x200 (512 bytes)
       bInterval        :    0x0
Port - [LIB]: Handshake attempt 1 failed: [Errno 10060] Operation timed out
Port - [LIB]: Handshake attempt 2 failed: [Errno 10060] Operation timed out
Port - [LIB]: Handshake attempt 3 failed: [Errno 10060] Operation timed out
Port - [LIB]: Handshake attempt 4 failed: [Errno 10060] Operation timed out
Port - [LIB]: Handshake attempt 5 failed: [Errno 10060] Operation timed out
Port - Handshake failed after retries
Preloader - [LIB]: Status: Handshake failed, retrying...
```

### 1.3 Reliable Entry via `adb reboot edl`
With USB Debugging (and subsequently OEM Unlocking) enabled in Developer Options, issuing `adb reboot edl` forced the kernel to set an emergency download reboot flag:

```cmd
C:\platform-tools>adb devices
List of devices attached
0xXXXXXXXXXXXXXXXX      device

C:\platform-tools>adb reboot edl
```

* **Observed Behavior:** The device remained in a powered-off / pre-boot listening state for a noticeably longer duration than hardware button combinations, exposing the same `USB CDC ACM for preloader` interface (`VID: 0x22D9, PID: 0x0006`) without requiring physical button presses.
* **Generic V6 Loader Test (`MTK_DA_V6.bin` & `MTK_AllInOne_DA.bin`):** Even when triggered via `adb reboot edl`, stock `mtkclient` failed with `Access denied with default backend, connected via fallback backend` followed by `[Errno 10060] Operation timed out` (or `[Errno 5] Input/Output Error` on the first attempt).

---

## 2. Reference Firmware Analysis (`CPH2735` / Project `24313`)

To obtain an Oplus-signed V6 Download Agent and the UFS partition map, the service package for the Japanese SIM-free sibling model (`CPH2735export_11_16.0.5.701(EX01)_2026033123490000`, `Region JP`, `MT6835`) was unpacked and inspected.

### 2.1 Extracted Service Artifacts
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

### 2.2 `flash.xml` Configuration
Inspecting `C:\mtk\cph2735\IMAGES\download_agent\flash.xml` revealed that this platform uses the V6 XML flash architecture and specifically designates `DA_BR.bin` rather than `MTK_AllInOne_DA.bin`:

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

### 2.3 Binary Header & Magic Inspection of Auxiliary Files
* **`all-in-one-signature.bin` (121,728 bytes):**
  ```text
  b'\x88\x16\x88X\xc0F\x17\x00aee\x00...'
  ```
  Starts with MediaTek image magic `0x58881688` (`aee`), containing the Oplus signed manifest payload transmitted via `CMD:SECURITY-SET-ALLINONE-SIGNATURE`.
* **`oplus24313.bin` (8,388,608 bytes / `0x800000`):**
  ```text
  b'TDCO\x01\x00\x00\x00\x10\x00\x00\x00\x16\x00\x00\x00\xf9^\x00\x00...'
  ```
  Starts with `TDCO` (`OCDT` in little-endian: Oppo Custom Device Table), matching the 8 MB `ocdt` partition at `0x5d700000`.

### 2.4 Full UFS Partition Map (`MT6835_24313_Android_scatter.xml` — `UFS-LUA2`)
Key physical offsets and sizes extracted from `MT6835_24313_Android_scatter.xml`:

| Partition Name | `physical_start_addr` | `partition_size` | Partition Name | `physical_start_addr` | `partition_size` |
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

## 3. SP Flash Tool V6 Readback Testing & Runtime Trace

Using **SP Flash Tool V6 (`v6.2228.00`)** with `flash.xml` (`DA_BR.bin`) and `auth_sv5.auth`, a Readback job targeting `init_boot_a` (Region: `UFS-LUA2`, Start Address: `0x55900000`, Length: `0x800000`) was initiated alongside `adb reboot edl`.

### 3.1 Observed Behavior
* **SP Flash Tool `v6.2228.00`:** Detected `vid_22d9&pid_0006` on `COM6`, transferred `DA_BR.bin` (`Download DA 100%, 365.53 KB`), and successfully entered DA mode, but aborted immediately with `error code[-1], error msg[<unspecified file>(1): unexpected end of data]`.
* **SP Flash Tool `v6.2404.00`:** Failed during COM port enumeration (`scan device com port failed, error code: -1`) until timeout.

### 3.2 `v6.2228.00` Runtime Trace Log (Critical Excerpt)
```text
12/29/2026 03:46:33.327 SPFlashToolV6[4860][5464][D]: Connection::connect(): scan device succeed, symbolic_link: COM://\\?\usb#vid_22d9&pid_0006#0xXXXXXXXXXXXXXXXX#{a5dcbf10-6530-11d2-901f-00c04fb951ed}@(COM6)
12/29/2026 03:46:33.327 SPFlashToolV6[4860][5464][D]: Connection::conn_brom(): connect brom START, connection options: , auth file: C:\mtk\cph2735\IMAGES\auth_sv5.auth, cert file: .
12/29/2026 03:46:33.575 SPFlashToolV6[4860][5464][D]: Connection::conn_brom(): connect brom successed.
12/29/2026 03:46:33.575 SPFlashToolV6[4860][5464][D]: Connection::conn_da(): enter DA mode START, flash DA mode: FLASH-MODE-DA, flash XML: C:\mtk\cph2735\IMAGES\download_agent\flash.xml
...
12/29/2026 03:46:34.682 SPFlashToolV6[4860][5464][D]: Connection::conn_da(): enter DA mode successed.
12/29/2026 03:46:34.682 SPFlashToolV6[4860][5464][D]: CmdExecutor::execute(): current command name: CMD:GET-SYS-PROPERTY@DA.SLA, command XML:
<?xml version="1.0" encoding="utf-8"?>
<da>
    <version>1.0</version>
    <command>CMD:GET-SYS-PROPERTY</command>
    <arg>
        <key>DA.SLA</key>
        <target_file>MEM://0xc0b7020:0x200000</target_file>
    </arg>
</da>
12/29/2026 03:46:34.690 SPFlashToolV6[4860][5464][D]: DASLACmdHandler::checkDASLAEnabled(): DA SLA enabled status: Enabled.
12/29/2026 03:46:34.692 SPFlashToolV6[4860][5464][D]: CmdExecutor::execute(): current command name: CMD:SECURITY-GET-DEV-FW-INFO, command XML:
<?xml version="1.0" encoding="utf-8"?>
<da>
    <version>1.0</version>
    <command>CMD:SECURITY-GET-DEV-FW-INFO</command>
    <arg>
        <target_file>MEM://0xc0b3020:0x200000</target_file>
    </arg>
</da>
12/29/2026 03:46:34.692 SPFlashToolV6[4860][5464][D]: CmdExecutor::execute(): CMD:SECURITY-GET-DEV-FW-INFO command execute failed, return error code: -1, error msg: <unspecified file>(1): unexpected end of data.
```

> **Root Cause Analysis of SP Flash Tool Failure:**
> `CPH2735`'s `DA_BR.bin` is accepted by the `OPG06` Preloader (`enter DA mode successed`), confirming cross-variant compatibility of the Oplus OEM signature. However, once active, `DA_BR.bin` reports `DA.SLA: Enabled`, prompting SP Flash Tool to issue `CMD:SECURITY-GET-DEV-FW-INFO`. Because public SP Flash Tool builds lack Oplus's proprietary SLA authentication plugin/server key, the response payload is empty (`unexpected end of data`).

---

## 4. Static Binary Analysis of `DA_BR.bin`

To determine whether `DA_BR.bin` could be patched locally to disable `DA.SLA`, its binary layout (total size: 810,712 bytes) was inspected using Python.

### 4.1 Container Header & Section Map (`0x00` – `0xFF`)
```text
0x00..0x1F : b'MTK_DOWNLOAD_AGENT\x00...'
0x20..0x5F : b'MTK_DA_v6_2026-03-30 22:16:58 DA_05 KEY_02\x00...'
0x6C..0x6F : 0x00001209 (Chip Family HW Code: MT6835)
```

Decoding the section table entries (`0x7C` – `0xB7`, little-endian 32-bit integers) revealed a two-stage XFlash layout:
* **Region 0 / 1 (DA Stage 1 — Verified by Preloader):**
  * File Offset: `0x000000bc` (byte 188)
  * Length: `0x0006a6fc` (435,964 bytes)
  * Load Address: `0x02000000` (SRAM)
  * Trailing Signature Length: `0x100` (256 bytes)
* **Region 2 (DA Stage 2 — Verified by DA Stage 1, Loaded to DRAM):**
  * File Offset: `0x0006a7b8` (byte 436,152)
  * Length: `0x0005b720` (374,560 bytes; `0x5b620` code/data + `0x100` signature)
  * Load Address: `0x40000000` (DRAM)
  * Total Verification: `436,152 + 374,560 = 810,712 bytes` (exact EOF match).

### 4.2 Embedded Oplus Security Strings & RSA-2048 Signature
* **Custom Oplus XML Commands (Offset `714,000` – `714,500`, inside DA Stage 2):**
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
* **Oplus Custom Function Strings (Offset `721,800` – `721,900`):**
  ```text
  get_sys_prop_dui_enabled\x00DISABLED\x00[oplus]%s:%d\n\x00cust_security_get_dev_fw_info\x00MT6835
  ```
* **Trailing RSA-2048 Signature on DA Stage 2 (`data[-320:].hex()`):**
  The final `0x100` (256) bytes of `DA_BR.bin` (immediately following `ffffffffffffffffffffffffffffffff00000002`) contain a valid 2048-bit RSA signature block (`5402ff57...03eb0cc1`). Consequently, any direct byte modification to DA Stage 2 invalidates the RSA signature checked by DA Stage 1, preventing Stage 2 from booting.

---

## 5. `mtkclient` Debugging, Patching & Full Execution Trace

Because SP Flash Tool V6 demonstrated that Windows VCOM serial communication (`COM6`) cleanly connects to `0x22d9:0x0006`, `mtkclient` was tested with `--serialport=COM6` and debugged step-by-step.

### 5.1 Root Cause & Patch 1: Handshake Sequence (`mtkclient/Library/Port.py`)
* **Symptom:** `Handshake attempt 1 failed: [Errno 5] Input/Output Error` when connecting to `0x22d9:0x0006`.
* **Cause:** In `Port.py` (`run_handshake`, lines 158–160), `mtkclient` checks `if self.cdc.pid not in brom_pids:` and transmits an extra leading `b"\xa0"` byte before sending the 4-byte sync sequence `b"\xa0\x0a\x50\x05"`. Because `0x0006` expects the exact 4-byte BROM sync sequence (`conn_brom` in SP Flash Tool), the extra byte desynchronized the protocol.
* **Fix:** Added `0x6` to `brom_pids = [0x3, 0x6, 0xF200, 0xD1E9, 0xD1E2, 0xD1EC, 0xD1DD]`.

### 5.2 Root Cause & Patch 2: Serial Buffer XML Header Read (`mtkclient/Library/DA/xmlflash/xml_lib.py`)
* **Symptom:** After jumping to Stage 1 (`0x2000000`), `OPG06` returned the XML `CMD:START` packet (`0x72` = 114 bytes total: 12-byte XFlash header `efeeeefe0100000066000000` + 102-byte XML payload), but `mtkclient` aborted with `DAXML - [LIB]: xread: Wrong length`.
* **Cause:** In `xml_lib.py` (`xread`, lines 114–115), `hdr = self.usbread()` was called without a byte count. Over `libusb` bulk transfers, one packet (12 bytes) is returned; over Windows `pyserial` (`--serialport=COM6`), the entire 114-byte buffered frame was read at once, failing `if len(hdr) not in [12, 16]:`.
* **Fix:** Changed line 114 to `hdr = self.usbread(12)`.

### 5.3 Execution Log with Patched `mtkclient` (DA Stage 1 & Stage 2 Boot)
Command executed:
```cmd
python3 mtk.py printgpt --serialport=COM6 --loader=C:\mtk\cph2735\IMAGES\download_agent\DA_BR.bin
```

Captured output (device-specific IDs masked):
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

## 6. Cryptographic Blockade & Technical Conclusions

1. **Preloader & DA1/DA2 Trust Chain:**
   Although `OPG06` enforces Secure Boot (`SBC: True`) and Download Agent Authentication (`DAA: True`), the OEM public key fused into `OPG06` matches the signing key used for `CPH2735`'s `DA_BR.bin`. Consequently, arbitrary Oplus-signed V6 loaders from sibling `24313` builds execute cleanly up through DA Stage 2 (`0x40000000`).
2. **Exploit Mitigation (`Carbonara` & `HeapBait`):**
   * **Carbonara** (Stage 1 hash bypass) and **HeapBait** (heap overflow via oversized filename in `CMD:SECURITY-SET-ALLINONE-SIGNATURE`) were both tested automatically by `mtkclient` and confirmed patched in the `2026-03-30` `DA_BR.bin` binary.
3. **Final Wall (`DA XML SLA` / RSA-2048):**
   * Once Stage 2 initializes UFS hardware, `check_sla()` queries `DA.SLA` and receives `Enabled`.
   * `mtkclient` scans `mtkclient/Library/Auth/sla_keys.py` for an RSA private key whose public modulus (`key.n`) matches the public key embedded inside `DA_BR.bin` Stage 2. No Oplus/OPPO private SLA key exists in public databases (as Oplus performs SLA challenge signing exclusively on authenticated internal servers during `CMD:SECURITY-GET-DEV-FW-INFO` / `CMD:SECURITY-SET-FLASH-POLICY`).
   * Sending a zero-filled dummy signature (`b"\x00" * 0x100`) is rejected by DA2, halting execution before GPT readback (`printgpt`) or partition dumping (`Readback`) can occur.
