<div align="center">

# PIXEMIO GpuAlive

**Lightweight Windows tray utility that prevents headless GPUs from entering sleep mode.**

![Version](https://img.shields.io/badge/version-0.1.2.0-orange?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(x64)-orange?style=flat-square)
![GPU](https://img.shields.io/badge/GPU-Intel%20%7C%20AMD%20%7C%20NVIDIA-orange?style=flat-square)
![License](https://img.shields.io/badge/license-Freeware-orange?style=flat-square)
![VirusTotal](https://img.shields.io/badge/VirusTotal-Clean-brightgreen?style=flat-square)

<br>

![PIXEMIO GpuAlive Screenshot](screenshot.png)

</div>

---

## 🎯 Why I Built This (The Problem)

On Windows, system puts secondary **headless GPUs** (graphics cards without a connected monitor) to sleep after just **1 minute of inactivity**.

While running local AI models on **Intel Arc Pro B60** GPUs, I ran into a frustrating bottleneck: after the AI finished generating a response, if I took more than a minute to read it and type my next prompt, Windows would put the headless GPU to sleep and unload the model from VRAM. Every single follow-up message forced me to wait for the model to reload back into VRAM.

I tried changing Windows power plans, PCIe Link State Power Management, driver settings, and BIOS options - nothing prevented system from suspending an idle headless GPU. 

So I made my own app. **PIXEMIO GpuAlive** solves this completely. It keeps headless GPUs awake in the background so your AI models stay 100% loaded in VRAM at all times - whether you're actively prompting or taking a coffee break.

---

## ✨ How It Works & Key Features

* **Automatic GPU Detection:** Scans your system and lists all hardware graphics adapters.
* **Headless-Only Targeting:** Identifies which GPUs have no display attached (`[keeping awake]`) and leaves GPUs with active physical or virtual monitors untouched (`[active]`).
* **Zero VRAM Overhead:** Does **not** create a virtual desktop or dummy display (which typically wastes 1–2 GB of VRAM).
* **Near-Zero GPU Load:** Keeps GPUs awake without stressing the GPU core.
* **Universal Hardware Support:** Built on standard system APIs - designed to work on **Windows 10 and Windows 11** across **Intel, NVIDIA, and AMD** GPUs (both consumer and workstation models).
* **System Tray Integration:** Runs quietly in the background with a clean flyout menu and a **Start with Windows** option.

---

## ℹ️ Good to Know & Community Testing

* **Testing Status:** Currently in early testing phase. Verified and tested daily on **Windows 11** with **Intel Arc Pro B60** GPUs.
* **Call for Feedback:** Because it uses standard APIs, it should work with any GPU vendor on Windows 10/11. **Community feedback is welcome!** Please open an Issue to let me know what GPU and Windows version you tested it on.
* **Integrated GPUs (iGPU):** If your CPU has an integrated GPU (e.g., Intel UHD/Iris or AMD Radeon Graphics) with no monitor plugged into the motherboard, GpuAlive will detect it as headless and keep it awake as well, but the method it uses to achieve this is completely safe and does not cause any issues.
* **Hardware Safety:** The utility performs standard, read-only queries and light operations to maintain the state of the GPUs. It does not overclock, modify voltages, or alter driver files - it cannot damage your hardware.

---

## 🛡️ Windows SmartScreen & VirusTotal Verification

Because this is an independent freeware tool and is not signed with an expensive commercial EV code-signing certificate:
1. **Windows SmartScreen** may show a *"Windows protected your PC"* warning on first launch. Click **More info** $\rightarrow$ **Run anyway**.
2. Your **Antivirus** may briefly scan the executable upon first run - let it finish scanning; the file contains no malicious code.

You can verify the exact binary integrity using the official VirusTotal scan below:

* **SHA-256 (`GpuAlive.exe`):** `7bc0c2665cd6875dbdbf6de9b5429ccb13fc64cdbd19935335b3ef16c1cd9a78`
* **VirusTotal Report:** [View Full Scan Results](https://www.virustotal.com/gui/file/7bc0c2665cd6875dbdbf6de9b5429ccb13fc64cdbd19935335b3ef16c1cd9a78)

---

## 📋 Changelog

### `0.1.2.0`
* Added single-instance lock (prevents multiple tray icons if launched more than once).

### `0.1.1.0`
* Changed internal keep-alive invocation method.
* Improved COM object release and memory cleanup.
* Added **Start with Windows** toggle in the tray flyout.

### `0.1.0.0`
* Initial working release.

---

## 📥 Download & Usage

1. Download the latest `GpuAlive` ZIP package from the [**Releases**](https://github.com/pixemio/GpuAlive/releases) page (it contains both the `.exe` and `LICENSE.txt` files) and extract it.
2. Run `GpuAlive.exe` (no installation required).
3. Click the **GA** icon in your Windows System Tray to check the status of your GPUs or enable **Start with Windows**.
4. **License:** Free for both personal and commercial use, with redistribution for a fee or modification prohibited — see [LICENSE.txt](LICENSE.txt) for full details.
