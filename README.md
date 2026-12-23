# PC Component Inspector

**Check every part of a PC before you buy it, and prove its condition when you sell it.**

PC Component Inspector tests a whole Windows PC, or one used part. It puts the parts under load, compares them with what
they claim to be, reads Windows' own crash history, and writes one report with a verdict, a score and every measured value.
A seller can sign and lock that report, and the buyer can check that nobody changed it.

**[⬇ Download the latest version](../../releases/latest)** · Windows 10 / 11, 64-bit · free · portable (no install)

---

## Contents

1. [Download and start](#1-download-and-start)
2. [How an inspection runs](#2-how-an-inspection-runs)
3. [What it tests](#3-what-it-tests)
4. [Real 3D benchmarks and Download all](#4-real-3d-benchmarks-and-download-all)
5. [Buying](#5-buying)
6. [Selling](#6-selling)
7. [Warranty Watch](#7-warranty-watch)
8. [Updates](#8-updates)
9. [Safety and privacy](#9-safety-and-privacy)
10. [What a report cannot promise](#10-what-a-report-cannot-promise)
11. [Questions and problems](#11-questions-and-problems)
12. [Credits and licences](#12-credits-and-licences)

---

## 1. Download and start

1. Open **[Releases](../../releases/latest)** and download **`PC-Component-Inspector-Windows-x64.zip`** (about 95 MB).
2. Right-click it, choose **Extract All…**, and open the extracted folder.
3. Double-click **`PC-Component-Inspector.exe`** and click **Yes** for administrator permission. The app is not
   code-signed yet, so Windows may show "Windows protected your PC": click **More info → Run anyway**.
4. Choose whether you are buying or selling.
5. If test tools are missing, one window lists them with their size and licence, and one button downloads them all.

The app itself is not installed into Windows: to remove it, delete its folder. Steam benchmarks are removed in Steam.

**Coming from a version before 0.10.0?** Download this one once by hand into a new folder, then copy `keys`, `reports` and
`settings.json` from the old folder to keep your data. After that, updates install themselves.

## 2. How an inspection runs

1. **Your part comes first.** Screen, keyboard, sound, USB ports, fans, cables and case, and starting 3DMark. You can skip
   any of them; the report then says "not tested".
2. **Then the PC tests itself.** You can walk away. **Quick** takes about 20 minutes, **Full** about 90. Use Full before
   money changes hands.
3. **You get one report** with a verdict, a score and a result for every part.

## 3. What it tests

| Part | What is tested |
|---|---|
| **Processor** | Calculations with known results on every thread, temperature, clock |
| **Memory** | Pattern test of the free memory, modules, rated and running speed, single or dual channel |
| **Graphics card** | Real model against the claimed one, video memory, calculations and 3D pictures compared bit by bit, load, temperatures, fans, real 3D benchmarks |
| **Drives** | Health values, wear, hours, cable errors, write and read-back, speed |
| **Power supply** | 12 V at the graphics card and sudden power-offs while processor and graphics card run at full load |
| **Cooling** | Temperatures at idle, under load and afterwards; throttling |
| **Stability** | Blue screens, sudden power-offs, hardware errors and graphics resets in the Windows log |
| **Also** | Motherboard, BIOS, monitor, network, sound, devices, drivers, Windows, security, battery |

The app also names a changed power limit or clock, because such a card was not tested as it left the factory.

## 4. Real 3D benchmarks and Download all

FurMark alone does not pass a card here. It puts a steady, simple load on the card, and cards with unstable clocks or weak
memory can pass it and still crash in games. A graphics card is only called good after a real 3D benchmark or game has run
without a crash or driver reset. Without one, the verdict is **Not fully tested**.

You do not need to own a game. **Setup → Test tools → Download all** gets everything:

| Tool | Where it comes from | How it runs |
|---|---|---|
| Unigine Superposition | unigine.com, 1.3 GB | By itself |
| Unreal Engine 5: Black Myth: Wukong Benchmark Tool | Free on Steam, about 9 GB | By itself; the first time you accept its agreement |
| 3DMark demo (Steel Nomad, Time Spy) | Free on Steam | You press start once, the app watches |
| FurMark 2, PresentMon, LibreHardwareMonitor, GPU-Z | Their makers | By themselves |

Nothing is downloaded without your click. Steam tools need Steam and a free account on the tested PC. The free editions of
Superposition and 3DMark are for private use; a business needs their professional editions.

## 5. Buying

1. Open **Verify certificate**, get a **buyer's code** and give it to the seller before they test. If the code is in the
   report, the report was made after you asked for it.
2. Drop the seller's `.gpicert` file on the same page and type in the share code. The app checks the signature and works the
   result out again from the measurements. A changed file is refused.
3. At pickup, use **Compare with this PC**, and run a Quick inspection if you can.
4. **What this means** gives you the points to raise, the questions to ask and a checklist.

## 6. Selling

1. Clean out the dust, fix what you can, and type in the buyer's code if you got one.
2. Run a **Full** inspection.
3. Press **Share a sealed copy**. Send the file one way and the share code another way, for example by phone.
4. **Copy a sales listing** writes your advert from the measured parts, with the known faults in it.

## 7. Warranty Watch

Choose the parts and the last day of your warranty or return period. The app tests them on a schedule, compares every run
with the first one and tells you about new errors, crashes and slowdowns. **Save proof for a claim** puts the summary and all
dated reports in one zip.

## 8. Updates

From 0.10.0 on, updates install themselves; you can turn that off in **Settings → Updates**. Every update must carry the
publisher's signature, or it is refused. Your reports, keys and settings stay.

## 9. Safety and privacy

- The load tests are like a very demanding game. They stop when the graphics card or processor gets too hot.
- No firmware is changed. The drive test writes a temporary file and deletes it. Fans go back to automatic.
- **Nothing is uploaded.** Reports stay in the app's folder until you share them.
- A faulty PC may crash during a test. Save your work first.

## 10. What a report cannot promise

- No software can be 100 % right about hardware. A fault that did not show during the test is not in the report.
- A signature proves that the file was not changed. It cannot prove that a dishonest seller tested the PC you are being
  sold: use a buyer's code and compare at pickup.
- Only free memory can be tested while Windows runs. Software cannot read the wattage or age of a power supply.

## 11. Questions and problems

**The PC switches off during a test.** Check the processor temperature first (cooler, pump, paste), then the power supply.

**A part says "Not tested".** Its test was skipped, or Windows does not report the value. It is never counted as a fault.

**Antivirus warns about the download.** New, unsigned programs are sometimes flagged. Download only from this page.

**Where are the reports?** In the `reports` folder next to the program. **Settings → Data** opens it.

## 12. Credits and licences

PC Component Inspector © Balaji. It uses these components under their own licences:

- **Unigine Superposition**, **3DMark**, **Black Myth: Wukong Benchmark Tool**, **FurMark 2** (Geeks3D), **TechPowerUp GPU-Z**,
  **PresentMon** (Intel, MIT) and **LibreHardwareMonitor** (MPL-2.0) are not in the download. They come from their makers.
- **Qt / PySide6** (LGPL-3.0), **wgpu-py** (BSD-2), **pyopencl** (MIT), **NumPy** (BSD), **pydantic** (MIT), **pyqtgraph** (MIT),
  **cryptography** (Apache-2.0 / BSD), **nvidia-ml-py** (BSD-3), **pythonnet** (MIT), **pywin32** (PSF), **Python** (PSF),
  **pci.ids** (BSD-3 / GPL-2.0+).

NVIDIA, GeForce, AMD, Radeon, Intel and other names are trademarks of their owners; the app is not affiliated with them.
Results describe the PC at the time of the test and are provided without warranty.
