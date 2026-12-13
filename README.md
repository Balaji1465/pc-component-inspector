# PC Component Inspector

**Check every part of a PC, or a used graphics card, before you buy it, and prove its condition when you sell it.**

PC Component Inspector tests a Windows PC the way a careful technician would: it reads every component, stresses the
processor, memory, graphics card and drives, watches temperatures and the 12 V power supply under load, and reads Windows'
own crash history. You get a health score, a plain-English report that says what is wrong and what to do, and, if you
sell, a signed certificate that shows if anyone edits it.

**[⬇ Download the latest version](../../releases/latest)** · Windows 10 / 11, 64-bit · free · portable (no install)

> This app was called *GPU Inspector* until version 0.5.0.

---

## Contents

1. [Download and start](#1-download-and-start)
2. [What it checks](#2-what-it-checks)
3. [The screens](#3-the-screens)
4. [Buying: the safe way](#4-buying-the-safe-way)
5. [Selling: prove the condition](#5-selling-prove-the-condition)
6. [Deep graphics card check](#6-deep-graphics-card-check)
7. [Warranty Watch](#7-warranty-watch)
8. [Updates](#8-updates)
9. [Safety and privacy](#9-safety-and-privacy)
10. [What software cannot check](#10-what-software-cannot-check)
11. [Questions and problems](#11-questions-and-problems)
12. [Credits and licences](#12-credits-and-licences)

---

## 1. Download and start

1. Open **[Releases](../../releases/latest)** and download **`PC-Component-Inspector-Windows-x64.zip`** (about 95 MB).
2. Right-click it, choose **Extract All…**, and open the extracted folder.
3. Double-click **`GPU-Inspector.exe`** (the program file of PC Component Inspector) and click **Yes** for administrator
   permission. If Windows shows "Windows protected your PC", click **More info → Run anyway**.
4. Choose **I'm buying** or **I'm selling**. You can change this in **Settings**.

Nothing is installed into Windows. To remove the app, delete its folder. Helper tools (GPU-Z, FurMark 2, a sensor library)
are downloaded from their official websites when first needed; after that it works offline.

## 2. What it checks

| Component | What is checked |
|---|---|
| **Processor** | Model, cores, clocks; a stress test on every thread where each calculation is verified; temperature |
| **Motherboard** | Board and BIOS version, Secure Boot, TPM |
| **Memory** | Modules, single or dual channel, rated vs running speed, pattern test of the free memory |
| **Graphics card** | Driver, PCIe width, load test; the [deep check](#6-deep-graphics-card-check) adds VRAM tests and more |
| **Power supply** | 12 V measured on the graphics card while processor and card are both at full load; shutdown history |
| **Cooling** | Processor and graphics temperatures at idle, under load and afterwards; fans; thermal throttling |
| **Drives** | Health, SMART details, temperature, wear, hours, free space, write and read-back speed with data verification |
| **Monitor, network, sound** | Model and refresh rate; adapters, router reply and name lookup; sound devices |
| **Devices, Windows, security** | Driver problems; version, updates and pending restarts; antivirus and firewall |
| **Stability** | Blue screens and their stop codes, sudden power-offs, hardware errors, graphics driver resets (last 30 days) |

**Manual tests** you do in a minute: a full-screen dead-pixel test, a keyboard tester, a left / right speaker test and a
USB port tester. Their results go into the report.

A **Quick check** takes about 6 minutes, a **Full check** about 30. Each component can also be tested on its own.

## 3. The screens

- **Overview:** the health score (0–100, grade A–D), every component with its status, and live processor load, memory,
  graphics temperature and power.
- **One tab per component:** what the hardware is, the key numbers, what to ask or do as a buyer or seller, every measured
  value with advice, and earlier checks so you can see changes.
- **History:** every saved check; pick two to compare them side by side.
- **Reports:** a web page, a **PDF**, and a ready-to-paste **sales listing** built from the measured values.
- **Settings:** buyer or seller mode, accent colour, animations, check defaults, your signing key, trusted sellers.

## 4. Buying: the safe way

1. Run a **Full check** on the PC while you are there, or ask the seller for their certificate.
2. Open **Verify certificate** and drop the seller's `.gpicert` file in. A changed file is rejected.
3. Compare the hardware listed in the certificate with the PC in front of you.
4. Check the seller's key fingerprint with them by phone before you trust it.
5. For the graphics card, run its **Full check** and compare with the listing.
6. Walk away from repeated blue screens, sudden power-offs, memory errors or drive failures.

## 5. Selling: prove the condition

1. Clean out the dust, fix what you can, then run a **Full check**.
2. Press **Create certificate for buyers** on the Overview. The first time, you create a signing key protected by a
   password. Send the `.gpicert` file to the buyer.
3. Use **Copy listing** for your sales post and **Save PDF** for buyers who want a document.
4. Before handing over: back up your files, sign out of your accounts and reinstall Windows.

Certificates contain the judged results and the hardware models, not serial numbers or your files.

## 6. Deep graphics card check

The **Graphics card** tab tests a card (NVIDIA, AMD or Intel) in depth: identity against what the card claims to be, two
VRAM tests, a full-power stress test, calculation checks, memory bandwidth and compute speed against what that model should
reach, fans, display outputs, a physical inspection checklist, and the card's own history where it keeps one (NVIDIA).
You can test at factory settings, use a **challenge code** to check a seller's test remotely, and run games and benchmarks.

## 7. Warranty Watch

Some faults appear slowly. **Warranty Watch** (under Graphics tools) tests the graphics card on a schedule you choose,
compares every run with the first, and warns you when temperatures rise, speed drops or errors appear, while the card is
still under warranty. It can pack the dated reports as evidence for a claim.

## 8. Updates

The app checks for a new version when it starts and shows it on the Overview. **Install update** downloads about 1 MB and
you restart. Every update is digitally signed; anything else is refused, and if an update fails to start, the app goes back
to the previous version by itself. Your reports, keys and settings are kept.

## 9. Safety and privacy

- The load tests are like a very demanding game. They stop if the graphics card or processor gets too hot.
- No firmware is changed. The disk test writes one temporary file on each drive and deletes it. Fans return to automatic.
- **Nothing is uploaded.** Reports stay in the app's folder until you share them.
- A faulty PC may crash during a test. That is exactly what you want to know before paying.

## 10. What software cannot check

The power supply's wattage and age, case fans and pump speed, physical damage, a burnt smell or coil noise, and anything
only visible inside the case. Only free memory can be tested while Windows is running (use Windows Memory Diagnostic for
all of it). Parts Windows cannot report are shown as **Not checked**, never as a fault.

## 11. Questions and problems

**The PC switches off during a test.** Check the processor temperature first (cooler, pump, paste), then the power supply
wattage against what the graphics card maker recommends.

**A part says "Not checked".** Run its test from its tab; a few details need administrator rights.

**Antivirus warns about the download.** New, unsigned programs are sometimes flagged. Download only from this page.

**Where are the reports?** In the `reports` folder next to the program; **Settings → Data** opens it.

## 12. Credits and licences

PC Component Inspector © Balaji. Its tests (processor, memory, disk, graphics load, VRAM, compute and render benchmarks)
are its own code. It uses these third-party components, under their licences:

- **FurMark 2** © Geeks3D: freeware, downloaded from Geeks3D when first used, never repackaged.
- **LibreHardwareMonitor** (MPL-2.0): used only for AMD / Intel sensors, downloaded when first used.
- **TechPowerUp GPU-Z:** downloaded from techpowerup.com (checked by hash and signature), never repackaged.
- **Qt / PySide6** (LGPL-3.0), **wgpu-py** (BSD-2), **NumPy** (BSD), **pydantic** (MIT), **pyqtgraph** (MIT),
  **cryptography** (Apache-2.0 / BSD), **nvidia-ml-py** (BSD-3), **pythonnet** (MIT), **pywin32** (PSF), **Python** (PSF),
  **pci.ids** (BSD-3 / GPL-2.0+).

NVIDIA, GeForce, AMD, Radeon, Intel, Arc and other names are trademarks of their owners; the app is not affiliated with
them. Results describe the PC at the time of the test and are provided without warranty.
