# oppo-a5-5g-blu-research

[日本語版はこちら (README_ja.md)](./README_ja.md)

> **⚠️ Verification Scope Notice**
> Physical hardware testing, low-level USB protocol verification, and Download Agent (DA) execution logs documented in this repository were conducted **exclusively on the Japanese carrier-locked variant: OPPO A5 5G (Model: OPG06 / au & UQ mobile)**.
> While service firmware artifacts from the Japanese SIM-free sibling variant (**CPH2735 / Region JP**) were analyzed and used for protocol/DA interoperability testing, **no physical testing has been performed on CPH2735 or any other global variants of the OPPO A5 5G**.

---

## 1. Project Overview & Technical Conclusion

This repository documents an end-to-end low-level USB communication and bootloader security investigation conducted on the **OPPO A5 5G (OPG06)**—a Japanese carrier variant powered by the **MediaTek Dimensity 6300 (`MT6835V/ZA`)** running **ColorOS 16 (Android 16)**—with the objective of evaluating bootloader unlock (BLU) feasibility and low-level flash memory readback (`Readback` / `printgpt`) mechanisms.

### Summary of Achievements & Final Technical Conclusion

1. **Preloader Interface Acquisition (`bootrom_off` Bypass via ADB):**
   * Standard hardware button combinations (`Vol Up`, `Vol Down`, or simultaneous presses from a powered-off state) either boot normally, enter Recovery Mode, or expose an unresponsive Preloader port that immediately times out.
   * Issuing `adb reboot edl` from an active Android session with USB Debugging enabled reliably triggers the Preloader USB CDC ACM interface (`VID: 0x22D9, PID: 0x0006`) with an extended connection window.
2. **Oplus-Signed V6 Download Agent (`DA_BR.bin`) Discovery:**
   * Generic MediaTek V6 loaders (`MTK_DA_V6.bin`) and unbranded `MTK_AllInOne_DA.bin` images are ignored by the `OPG06` Preloader (`[Errno 10060] Operation timed out`) because they lack Oplus OEM cryptographic signatures.
   * Extracting the service firmware package for the sibling Japanese SIM-free model (`CPH2735`, Project ID `24313`, Region JP) yielded an Oplus-signed V6 Download Agent (`DA_BR.bin`, built `2026-03-30`) and the full UFS partition layout (`MT6835_24313_Android_scatter.xml`).
3. **Custom Patching of `mtkclient` for Windows Serial V6 Communication:**
   * Using Windows VCOM serial port mode (`--serialport=COMx`) bypassed `UsbDk`/`libusb` backend permission conflicts (`Access denied` / `Errno 5`).
   * Patching two bugs in `mtkclient` (`Port.py` handshake PID handling for `0x0006` and `xml_lib.py` serial header read length `usbread(12)`) enabled full V6 XML protocol communication.
4. **Full DA Stage 1 & Stage 2 Execution on `OPG06`:**
   * Both **DA Stage 1** (`0x2000000`) and **DA Stage 2** (`0x40000000`) from `CPH2735`'s `DA_BR.bin` passed Preloader/DA1 signature verification and booted cleanly on the physical `OPG06` hardware, allowing extraction of hardware-unique identifiers (`ME_ID` and `SOC_ID`).
5. **Final Cryptographic Blockade (`DA XML SLA` & RSA-2048):**
   * Immediately upon booting Stage 2, `DA_BR.bin` enforces **DA XML SLA (Serial Link Authentication)** via Oplus custom commands (`CMD:SECURITY-GET-DEV-FW-INFO` and `CMD:SECURITY-SET-FLASH-POLICY`).
   * Binary inspection of `DA_BR.bin` confirmed that known V6 DA memory corruption exploits (**Carbonara** and **HeapBait**) are patched in this 2026-03-30 build, and Stage 2 is sealed with a trailing **256-byte RSA-2048 signature**.
   * **Final Verdict:** Without Oplus's server-side RSA private signing key (required to generate valid SLA challenge responses or sign a modified DA2), flash readback (`printgpt` / `Readback`) and bootloader unlocking via USB V6 DA are cryptographically blocked on `OPG06`.

---

## 2. Target Device & Validation Environment

### Target Hardware & Firmware Specifications

| Attribute | Specification / Observed Value |
| :--- | :--- |
| **Device Model** | OPPO A5 5G (Japanese Carrier Variant: **OPG06** / au & UQ mobile) |
| **SoC / Chipset** | MediaTek Dimensity 6300 (`MT6835V/ZA`, reported as MT6100+ family in `mtkclient`) |
| **Hardware Code / Subcode** | HW Code: `0x1209`, HW Subcode: `0x8a00`, HW Ver: `0xcb00`, SW Ver: `0x0` |
| **Oplus Project ID** | `24313` (`k6835v2_64` / `OP5EF7L1`) |
| **OS / Build Version** | Android 16 / ColorOS 16 (`OPG06_16.0.5.1301(EX01)`) |
| **Storage Architecture** | UFS (`UFS-LUA0`/`LUA1` for Preloader boot LUNs, `UFS-LUA2` for main GPT partitions) |
| **USB Low-Level Descriptor** | `VID: 0x22D9`, `PID: 0x0006` (`USB CDC ACM for preloader`, Interface 0: Comm, Interface 1: Data) |
| **Target Security Flags** | `SBC: True`, `SLA (BROM): False`, `DAA: True`, `SWJTAG: False`, `DA XML SLA: Enabled` |

### Host Environment & Tooling
* **Host OS:** Windows (x64)
* **USB Drivers:** UsbDk (`v1.0.x`), MediaTek USB VCOM Driver (`COM6`)
* **Analysis & Flashing Tools:**
  * [bkerler/mtkclient](https://github.com "bkerler mtkclient GitHub") (Locally patched; see [`patches/README.md`](./patches/README.md))
  * MediaTek SP Flash Tool V6 (`v6.2228.00` and `v6.2404.00`)
  * Android SDK Platform-Tools (`adb`)
* **Reference Firmware Package (Static & DA Reference Only — Not Tested on CPH2735 Hardware):**
  * `CPH2735export_11_16.0.5.701(EX01)_2026033123490000` (`Region JP`, Android 16 / ColorOS 16)
  * Key artifacts referenced: `DA_BR.bin`, `MTK_AllInOne_DA.bin`, `preloader_k6835v2_64_bootrom_off.bin`, `MT6835_24313_Android_scatter.xml`, `flash.xml`, `auth_sv5.auth`, `all-in-one-signature.bin`, `oplus24313.bin`

---

## 3. Research Timeline & Results Summary

| Phase | Test / Action | Outcome | Detailed Findings |
| :--- | :--- | :--- | :--- |
| **01. Button Combinations** | Powered-off USB connection with `Vol Up`, `Vol Down`, or `Vol Up + Vol Down` | **Partial** | `Vol Up` / `Vol Down` alone booted OS or Recovery (`选择语言`). `Vol Up + Vol Down` exposed `0x22D9:0x0006` briefly before timing out. |
| **02. ADB EDL Trigger** | Executed `adb reboot edl` with USB Debugging & OEM Unlock enabled | **Success** | Device entered an extended pre-boot window exposing `USB CDC ACM for preloader` (`VID: 0x22D9, PID: 0x0006` on `COM6`). |
| **03. Generic V6 DA Test** | Ran stock `mtkclient` with `MTK_DA_V6.bin` and `MTK_AllInOne_DA.bin` | **Failed** | `Port.py` sent an extra `0xA0` byte (`[Errno 5]`) and Preloader ignored non-Oplus loaders (`[Errno 10060] Operation timed out`). |
| **04. SP Flash Tool V6** | Tested `v6.2228.00` & `v6.2404.00` with `CPH2735` `flash.xml` (`DA_BR.bin`) | **Partial** | `v6.2228` achieved `conn_brom` & `enter DA mode` (`100%`), but aborted at `CMD:SECURITY-GET-DEV-FW-INFO` (`unexpected end of data`) due to `DA.SLA: Enabled`. `v6.2404` failed COM port scan (`error code: -1`). |
| **05. `mtkclient` Patching** | Added `0x6` to `brom_pids` in `Port.py` & changed `usbread()` to `usbread(12)` in `xml_lib.py` | **Success** | Eliminated serial handshake misalignment and fixed V6 XML header parsing over `--serialport=COM6`. |
| **06. DA Stage 1 & 2 Boot** | Executed patched `mtkclient` with `DA_BR.bin` over `COM6` | **Success** | Stage 1 (`0x2000000`) and Stage 2 (`0x5B620` bytes at `0x40000000`) booted cleanly; retrieved `ME_ID` and `SOC_ID`. |
| **07. Exploit & SLA Check** | Attempted `printgpt` after Stage 2 initialization | **Blocked** | `Carbonara` and `HeapBait` reported patched; blocked at `DA XML SLA is enabled` (`No valid sla key found`). |

---

## 4. Reference UFS Partition Layout (`UFS-LUA2`)

Extracted from `MT6835_24313_Android_scatter.xml` (Project `24313`, shared hardware layout with `OPG06`):

| Partition Name | Physical Start Address (Hex) | Partition Size (Hex) | Size (Decimal) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `pgpt` | `0x0` | `0x8000` | 32 KB | Primary GPT |
| `oplusreserve1` | `0x108000` | `0x800000` | 8 MB | Oplus reserved partition |
| `oplusreserve2` | `0x908000` | `0x10000000` | 256 MB | Oplus reserved / logs |
| `frp` | `0x1ca08000` | `0x100000` | 1 MB | Factory Reset Protection |
| `nvcfg` / `nvdata` | `0x1cb08000` / `0x1eb08000` | `0x2000000` / `0x5000000` | 32 MB / 80 MB | Calibration & NV data |
| `vbmeta_a` | `0x26b08000` | `0x800000` | 8 MB | Android Verified Boot metadata |
| `vbmeta_system_a` | `0x27308000` | `0x800000` | 8 MB | System AVB metadata |
| `vbmeta_vendor_a` | `0x27b08000` | `0x800000` | 8 MB | Vendor AVB metadata |
| `seccfg` | `0x2f000000` | `0x800000` | 8 MB | Bootloader lock state flag |
| `lk_a` | `0x4c900000` | `0x1000000` | 16 MB | Little Kernel bootloader |
| `boot_a` | `0x4d900000` | `0x4000000` | 64 MB | Kernel boot image |
| `vendor_boot_a` | `0x51900000` | `0x4000000` | 64 MB | Vendor boot ramdisk |
| `init_boot_a` | `0x55900000` | `0x800000` | 8 MB | Generic ramdisk (`init` / root target) |
| `dtbo_a` | `0x56100000` | `0x800000` | 8 MB | Device Tree Blob Overlay |
| `ocdt` | `0x5d700000` | `0x800000` | 8 MB | Oppo Custom Device Table (`TDCO`) |

---

## 5. Documentation & Repository Structure

* **Japanese Main README:** [`README_ja.md`](./README_ja.md)
* **Detailed Technical Analysis & Traces (English):** [`docs/analysis_log.md`](./docs/analysis_log.md)
* **Detailed Technical Analysis & Traces (Japanese):** [`docs/analysis_log_ja.md`](./docs/analysis_log_ja.md)
* **`mtkclient` Patch Guide:** [`patches/README.md`](./patches/README.md)

### Privacy & Sensitive Data Handling
* All hardware-unique identifiers (`ME_ID`, `SOC_ID`, Serial Number, IMEI) in public documentation and logs are masked as `0xXXXXXXXXXXXXXXXX`.
* Raw identifiers are stored locally in `private/device_identifiers.txt`, which is excluded from Git tracking via `.gitignore`.

---

## 6. Disclaimer

* All information, scripts, and analysis logs in this repository are provided strictly for **educational, security research, and technical documentation purposes**.
* Attempting to flash, dump, or modify partitions on carrier-locked devices can result in permanent hardware damage (hard-brick), loss of unique calibration/IMEI partitions (nvram, nvdata, ocdt), and voiding of manufacturer/carrier warranties.
* No copyrighted or proprietary binaries from OPPO/Oplus or MediaTek (DA_BR.bin, firmware .img files, .auth certificates) are hosted or redistributed in this repository.
