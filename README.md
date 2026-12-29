# oppo-a5-5g-blu-research

[日本語版はこちら (README_ja.md)](./README_ja.md)

> **⚠️ Verification Scope Notice**
> Physical hardware testing and low-level protocol verification in this repository were conducted **exclusively on the Japanese carrier variant: OPPO A5 5G (Model: OPG06 / au & UQ mobile)**. While service firmware artifacts from the Japanese SIM-free sibling variant (**CPH2735 / Region JP**) were referenced for protocol and Download Agent (DA) analysis, **no physical testing has been performed on CPH2735 or any other global variants of the OPPO A5 5G**.

---

## 1. Overview & Conclusion

This repository documents low-level USB communication and bootloader security research conducted on the **OPPO A5 5G (OPG06)**—a Japanese carrier-locked device powered by the **MediaTek Dimensity 6300 (MT6835V/ZA)** running **ColorOS 16 (Android 16)**—with the goal of investigating bootloader unlock (BLU) feasibility and low-level flash readback mechanisms.

### Key Findings & Final Conclusion
* **What Succeeded:**
  * Bypassed hardware button BROM lockouts (`bootrom_off`) by triggering the Preloader CDC ACM interface (`VID: 0x22D9, PID: 0x0006`) via `adb reboot edl`.
  * Extracted and utilized the Oplus-signed MediaTek V6 Download Agent (`DA_BR.bin`) and XML scatter map (`MT6835_24313_Android_scatter.xml`) from the sibling `CPH2735` (Region JP) service package.
  * Patched two compatibility issues in `mtkclient` (`Port.py` handshake byte sequence and `xml_lib.py` serial buffer read length) to establish V6 XML communication over a Windows COM port (`--serialport`).
  * Successfully uploaded and booted both **DA Stage 1** (`0x2000000`) and **DA Stage 2** (`0x40000000`) on the physical `OPG06` device, extracting hardware identifiers (`ME_ID` and `SOC_ID`).
* **Where It Was Blocked:**
  * Once DA Stage 2 booted, the device enforced **DA XML SLA (Serial Link Authentication)** via Oplus custom security commands (`CMD:SECURITY-GET-DEV-FW-INFO` / `CMD:SECURITY-SET-FLASH-POLICY`).
  * Known V6 DA memory corruption exploits (**Carbonara** and **HeapBait**) are already patched in the 2026-03-30 build of `DA_BR.bin`, and Stage 2 is protected by an appended **RSA-2048 signature**.
  * **Conclusion:** Without Oplus's server-side RSA private signing key (or an unpatched/leaked engineering DA), flash readback (`printgpt` / `Readback`) and bootloader unlocking via USB V6 DA are cryptographically blocked on `OPG06`.

---

## 2. Target Device & Environment

### Target Hardware & Firmware

| Attribute | Details |
| :--- | :--- |
| **Device Model** | OPPO A5 5G (Japanese Carrier Variant: **OPG06** / au & UQ mobile) |
| **SoC / Hardware ID** | MediaTek Dimensity 6300 (`MT6835V/ZA`, HW Code: `0x1209`, Project ID: `24313`) |
| **OS / Build Number** | Android 16 / ColorOS 16 (`OPG06_16.0.5.1301(EX01)`) |
| **Storage Type** | UFS (`UFS-LUA2` for main GPT partitions) |
| **USB Low-Level ID** | `VID: 0x22D9`, `PID: 0x0006` (`USB CDC ACM for preloader`) |
| **Target Security State** | `SBC: True`, `SLA (BROM): False`, `DAA: True`, `DA XML SLA: Enabled` |

### Host Environment & Tools
* **Host OS:** Windows (x64)
* **Drivers:** UsbDk (`v1.0.x`), MediaTek USB VCOM Driver
* **Tools:**
  * [bkerler/mtkclient](https://github.com) (Custom patched locally; see [`patches/README.md`](./patches/README.md))
  * MediaTek SP Flash Tool V6 (`v6.2228.00` & `v6.2404.00`)
  * Android SDK Platform-Tools (`adb`)
* **Reference Firmware Package (Unverified on Hardware):**
  * `CPH2735export_11_16.0.5.701(EX01)_2026033123490000` (OPPO A5 5G SIM-free JP variant; used solely for `DA_BR.bin` and `MT6835_24313_Android_scatter.xml` reference)

---

## 3. Research Timeline & Results Summary

| Phase | Action / Method | Result | Technical Notes |
| :--- | :--- | :--- | :--- |
| **1. Hardware Key Entry** | Power off + `Vol Up` / `Vol Down` combinations | **Partial** | Only `Vol Up + Vol Down` exposed `0x22D9:0x0006`, but timed out immediately. Single keys booted normally or entered Recovery. |
| **2. ADB EDL Entry** | `adb reboot edl` with USB Debugging enabled | **Success** | Reliably triggered Preloader VCOM mode (`COM6` / `0x22D9:0x0006`) without physical button presses. |
| **3. Generic V6 DA Test** | `mtkclient` with generic `MTK_DA_V6.bin` | **Failed** | Preloader ignored handshake packets (`[Errno 10060] Operation timed out`) due to missing Oplus OEM signature. |
| **4. SP Flash Tool V6** | `v6.2228` with `CPH2735` `flash.xml` (`DA_BR.bin`) | **Partial** | `conn_brom` & `enter DA mode` succeeded (`100%`), but failed at `CMD:SECURITY-GET-DEV-FW-INFO` (`unexpected end of data`) due to `DA.SLA: Enabled`. |
| **5. `mtkclient` Patching** | Patched `Port.py` (`0x6` PID) & `xml_lib.py` (`usbread(12)`) | **Success** | Resolved `[Errno 5]` and `xread: Wrong length` over `--serialport=COM6`. |
| **6. DA Stage 1 & 2 Boot** | Executed patched `mtkclient` with `DA_BR.bin` | **Success** | Stage 1 (`0x2000000`) and Stage 2 (`0x40000000`) booted cleanly; extracted `ME_ID` & `SOC_ID`. |
| **7. SLA Auth & Readback** | Attempted `printgpt` after Stage 2 boot | **Blocked** | `Carbonara` & `HeapBait` patched; blocked by `DA XML SLA` (`No valid sla key found`). |

---

## 4. Repository Structure & Privacy Notice

* Detailed technical traces and binary structure analysis are documented in [`docs/analysis_log.md`](./docs/analysis_log.md).
* Local modifications to `mtkclient` are documented in [`patches/README.md`](./patches/README.md).
* **Sensitive Data Masking:** All device-specific identifiers (`ME_ID`, `SOC_ID`, Serial Number, IMEI) in public documentation are masked as `0xXXXXXXXXXXXXXXXX`. Raw device identifiers are stored locally in `private/device_identifiers.txt` and excluded from version control via `.gitignore`.

---

## 5. Disclaimer

* This repository is published strictly for **educational, security research, and interoperability analysis purposes**.
* Modifying firmware, attempting bootloader unlocks, or using low-level flashing tools carries a severe risk of **irreversible device damage (hard-bricking)**, loss of device-specific calibration data (`nvram`/`nvdata`/`ocdt`), and voiding manufacturer/carrier warranties.
* No proprietary OPPO/Oplus or MediaTek binaries (`DA_BR.bin`, firmware images, `.auth` files) are redistributed in this repository.
