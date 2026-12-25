# PC Component Inspector

**Check every part of a PC before you buy it, and prove its condition when you sell it.**

PC Component Inspector tests a whole Windows PC, or one used graphics card. It puts the parts under load, compares them with what
they claim to be, reads Windows' own crash history, and writes one report with a verdict, a score and every measured value.
A seller can sign and lock that report, and the buyer can check that nobody changed it.

### [⬇ Download for Windows](../../releases/latest)

Windows 10 / 11, 64-bit · free · portable, no install · no account · no telemetry

![The overview: a verdict, a score, what needs attention and every part](docs/images/overview.png)

*Example data.*

| I want to… | Go to |
|---|---|
| check a PC or a card before I buy it | [Buying](#5-buying) |
| check a seller's report **without a PC** | [The phone page](https://balaji1465.github.io/pc-component-inspector/) |
| sell with a report the buyer can verify | [Selling](#6-selling) |
| find out why my PC crashes | [Understanding the result](#7-understanding-the-result) |
| get the app to open | [If the app does not open](#if-the-app-does-not-open) |

### Why this app

- **It says what it does not know.** A part that was not tested is called *not tested*, never "OK". Every result names what it rests
  on and how sure it is.
- **It does not trust one stress test.** A graphics card is only called good after checked calculations, a video memory test and a real
  3D benchmark or game.
- **Reports cannot be edited unnoticed.** They are signed, and the app works the result out again from the raw measurements.
- **You do your part first, then walk away.** After a few checks only a person can do, the PC tests itself.

**New in 0.12.0:** Ask an AI · Troubleshooting · Compatibility · "Should I buy it?" · Quick, Standard and Full inspections · comparing two
reports · signing key backup. [All release notes](../../releases)

---

## Contents

1. [Download and start](#1-download-and-start)
2. [How an inspection runs](#2-how-an-inspection-runs)
3. [What it tests](#3-what-it-tests)
4. [Real 3D benchmarks and Download all](#4-real-3d-benchmarks-and-download-all)
5. [Buying](#5-buying)
6. [Selling](#6-selling)
7. [Understanding the result](#7-understanding-the-result)
8. [Warranty Watch](#8-warranty-watch)
9. [Updates](#9-updates)
10. [Safety and privacy](#10-safety-and-privacy)
11. [What a report cannot promise](#11-what-a-report-cannot-promise)
12. [Questions and problems](#12-questions-and-problems)
13. [Credits and licences](#13-credits-and-licences)

---

## 1. Download and start

1. Open **[Releases](../../releases/latest)** and download **`PC-Component-Inspector-Windows-x64.zip`** (about 95 MB).
2. Right-click it, choose **Extract All…**, and open the extracted folder.
3. Double-click **`PC-Component-Inspector.exe`** and click **Yes** for administrator permission. The app is not
   code-signed yet, so Windows may show "Windows protected your PC": click **More info → Run anyway**.
4. Choose whether you are buying or selling.
5. If test tools are missing, one window lists them with their size and licence, and one button downloads them all.

**What you see first.** A few seconds after the start, the overview and the component pages show the real hardware of the PC:
models, sizes, health values and live readings. No test is needed for that. Parts that have a test say **Not tested** until it has
run, unless the reading already shows a problem. These first readings never count toward a score, a report or a certificate.

The app itself is not installed into Windows: to remove it, delete its folder. Steam benchmarks are removed in Steam.

**Coming from a version before 0.10.0?** Download this one once by hand into a new folder, then copy `keys`, `reports` and
`settings.json` from the old folder to keep your data. After that, updates install themselves.

### If the app does not open

Find what you see on the screen. The same help is in the download: `IF-THE-APP-DOES-NOT-OPEN.txt`.

| What you see | What to do |
|---|---|
| **"Windows protected your PC"** (blue window) | Click **More info → Run anyway**, if you downloaded it from this page. |
| **"Smart App Control blocked an app that may be unsafe"** | There is no "Run anyway" here. See [below](#smart-app-control). |
| **"Do you want to allow this app…"**, unknown publisher | Click **Yes**. The app needs administrator rights to read temperatures, drive health and the Windows log. |
| **"Failed to load Python DLL"**, or a file is missing | Right-click the zip, choose **Extract All…**, and start the app in the extracted folder. Keep the `_internal` folder next to it. |
| **The antivirus removed it** | Leave the antivirus on. Run `Get-FileHash .\PC-Component-Inspector-Windows-x64.zip` in PowerShell and compare the result with the `sha256` beside the file under [Releases](../../releases/latest). Different: delete it and download again. The same: it is the original, and you can restore it from the antivirus history if you trust it. |
| **Nothing happens, or it closes at once** | Wait 30 seconds, look in the task bar, then restart the PC. If that does not help, extract the zip into a new short folder such as `C:\PC-Inspector`. |

#### Smart App Control

This protection of Windows 11 blocks apps it does not know that have no publisher signature, and this app has none yet.
Windows cannot allow one single app, and running it as administrator does not help. You can:

- **Leave it on and wait for a signed version.** This is the safest choice.
- **Turn it off, only on your own PC and if you accept the risk:** Start → **Windows Security → App & browser control → Smart App
  Control settings → Off**. This turns it off for *every* app on the PC. Turn it on again there when you have finished. Install all
  Windows updates first: without the recent ones, it can only be turned on again by resetting Windows.

Do not ask a seller or buyer to turn it off on their PC only for this app.
[What Microsoft says about it](https://support.microsoft.com/en-us/windows/smart-app-control-frequently-asked-questions-285ea03d-fa88-4d56-882e-6698afdb7003)

**Still not open?** Open an [issue](../../issues) with the exact words Windows shows, your Windows version (`winver`) and the last lines
of the newest file in the app's `logs` folder. Issues are public: remove names and serial numbers first.

## 2. How an inspection runs

![The inspection page: choose how deep to test, then do your checks](docs/images/inspection.png)

1. **Your part comes first.** Screen, keyboard, sound, USB ports, fans, cables and case, and starting 3DMark. You can skip
   any of them; the report then says "not tested".
2. **Then the PC tests itself.** You can walk away.
3. **You get one report** with a verdict, a score and a result for every part.

| Inspection | Automatic part | What you get |
|---|---|---|
| **Quick** | about 5 minutes | Every part for a minute or two at full load. No deep graphics card test, and the report says so |
| **Standard** | about 20 minutes | Adds the deep graphics card test and one 3D benchmark |
| **Full** | about 90 minutes | Long load, every memory test and every benchmark. **Use this before money changes hands** |

## 3. What it tests

| Part | What is tested |
|---|---|
| **Processor** | Calculations with known results on every core, together and one at a time; heat; whether it holds its speed; the known voltage fault of Intel's 13th / 14th generation |
| **Memory** | Eight patterns in the free memory, measured speed, modules, rated and running speed, single or dual channel |
| **Graphics card** | Real model against the claimed one, nine video memory patterns, calculations and 3D pictures compared bit by bit (also while hot), slot speed under load, temperatures, fans, real 3D benchmarks |
| **Drives** | Health values, wear, hours, cable errors and connection speed; whether damage has grown since an earlier check; places read all over the drive; write and read-back |
| **Power supply** | Processor and graphics card at full load, then quick jumps in load like in games; 12 V at the graphics card, where it is reported; sudden power-offs. The result is an estimate |
| **Cooling** | Temperatures at idle, under load and afterwards; throttling |
| **Stability** | Blue screens, sudden power-offs, hardware errors and graphics resets in the Windows log |
| **Motherboard** | Its USB, SATA, M.2, network and sound controllers, the M.2 connection, errors recorded while everything is under load, BIOS |
| **Also** | Monitor, network, sound, devices, drivers, Windows, security, battery |

Every result says what it rests on: *tested under load*, *watched under load*, or only *read from the PC*. If the PC goes down
in the middle of a test, the app remembers it and names the test in the next report. Windows settings, such as the firewall
or a nearly full drive, are listed as advice and never lower the score of the hardware.

The app also names a changed power limit or clock, because such a card was not tested as it left the factory.

### Which hardware works

The app is made for 64-bit Windows 10 and 11 PCs with NVIDIA, AMD or Intel parts. It does not run on macOS, Linux or Windows on ARM.
The tests are the same for every graphics brand. The sensors are not:

| Graphics | Sensors | Tried on real hardware |
|---|---|---|
| **NVIDIA** | The most complete; many cards also report the voltage at the power cable | Yes |
| **AMD** | Depends on the card and driver | Only sensor readings, on the graphics inside a Ryzen processor |
| **Intel** | Fewer | Not yet |

A sensor the hardware does not offer is shown as "not reported". It is never guessed and never counted as a fault.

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
3. At pickup, use **Compare with this PC**, and run a Standard inspection if you can.
4. **What this means** gives you the points to raise, the questions to ask and a checklist. For a single graphics card it answers seven
   questions about buying it.

![Checking a seller's certificate](docs/images/verify.png)

*Example data.*

### No PC? Check the report on your phone

Open **https://balaji1465.github.io/pc-component-inspector/** in your phone's browser.

1. The page makes a **buyer's code**. Send it to the seller before they test.
2. Save the seller's `.gpicert` file to your phone, choose it on the page and type in the share code.
3. You see whether the file was changed, whether your code is in it, every part with its result, what was not tested, what to
   ask, and the parts to compare when you meet.

The file is opened on your phone and not uploaded. The page checks the signature, and that the verdict and score fit the
judged parts. Judging the parts again from the raw measurements needs the app on a PC. No file can prove that a seller was
honest when making it, so watch your code being typed in on a video call, and look at the PC before you pay.

## 6. Selling

1. Clean out the dust, fix what you can, and type in the buyer's code if you got one.
2. Run a **Full** inspection.
3. Press **Share a sealed copy**. Send the file one way and the share code another way, for example by phone. **Copy a message
   for the buyer** explains how to check it on a phone.
4. **Copy a sales listing** writes your advert from the measured parts, with the known faults in it.
5. For a buyer without internet, **Save an offline bundle** puts the file and the page that checks it in one zip.

**Back up your signing key** in **Settings**. If you lose the key or its password, nobody can restore it, and you can no longer sign as the
same seller. Certificates you already gave out stay valid.

## 7. Understanding the result

- **Troubleshooting** explains every problem of the last test: likely causes, safe checks, and what is still unknown.
- **History → Compare** puts two results side by side: temperatures, drivers, changed parts, new and resolved warnings.
- **Compatibility** tells you whether a new part fits, from the values you enter from data sheets. It never guesses a missing one.
- **Ask an AI** opens ChatGPT or Claude with your report already in the chat.

![Ask an AI: the exact text is shown before anything opens](docs/images/ask-ai.png)

*Example data.* You see the exact text first. Names, serial numbers and codes are left out. Clicking an AI gives that text to its company, and
your browser keeps it in its history. Gemini and Copilot do not take text from a link, so it is copied: press **Ctrl+V**. **Save as a file…** has no length
limit, so you can drag the measurements into any AI chat. An AI can be wrong, and its answer is never part of the report or certificate.

## 8. Warranty Watch

Choose the parts and the last day of your warranty or return period. The app tests them on a schedule, compares every run
with the first one and tells you about new errors, crashes and slowdowns. **Save proof for a claim** puts the summary and all
dated reports in one zip.

## 9. Updates

From 0.10.0 on, updates install themselves; you can turn that off in **Settings → Updates**. Every update must carry the
publisher's signature, or it is refused, and older versions are never installed over newer ones. Your reports, keys and settings stay.

## 10. Safety and privacy

- The load tests are like a very demanding game. They stop when the graphics card or processor gets too hot, or
  when its temperature can no longer be read.
- No firmware is changed. The drive test writes a temporary file and deletes it. Fans go back to automatic.
- **Nothing is uploaded by itself.** Reports stay in the app's folder until you share them or click an AI in **Ask an AI**.
- The app goes online only to look for updates and to download tools you ask for.
- A faulty PC may crash during a test. Save your work first.

## 11. What a report cannot promise

- No software can be 100 % right about hardware. A fault that did not show during the test is not in the report.
- A signature proves that the file was not changed. It cannot prove that a dishonest seller tested the PC you are being
  sold: use a buyer's code and compare at pickup.
- Only free memory can be tested while Windows runs. Software cannot read the wattage or age of a power supply.

## 12. Questions and problems

**Asking somebody for help?** **Settings → Data → Diagnostic bundle** saves logs without your name, folders or serial numbers.
You see everything before it is saved, and the app never sends it.

**The PC switches off during a test.** Check the processor temperature first (cooler, pump, paste), then the power supply.

**A part says "Not tested".** Its test was skipped, or Windows does not report the value. It is never counted as a fault.

**The app does not open, or the antivirus warns.** See [If the app does not open](#if-the-app-does-not-open).

**Where are the reports?** In the `reports` folder next to the program. **Settings → Data** opens it.

## 13. Credits and licences

PC Component Inspector © Balaji. It uses these components under their own licences:

- **Unigine Superposition**, **3DMark**, **Black Myth: Wukong Benchmark Tool**, **FurMark 2** (Geeks3D), **TechPowerUp GPU-Z**,
  **PresentMon** (Intel, MIT) and **LibreHardwareMonitor** (MPL-2.0) are not in the download. They come from their makers.
- **Qt / PySide6** (LGPL-3.0), **wgpu-py** (BSD-2), **pyopencl** (MIT), **NumPy** (BSD), **pydantic** (MIT), **pyqtgraph** (MIT),
  **cryptography** (Apache-2.0 / BSD), **nvidia-ml-py** (BSD-3), **pythonnet** (MIT), **pywin32** (PSF), **Python** (PSF),
  **pci.ids** (BSD-3 / GPL-2.0+).

NVIDIA, GeForce, AMD, Radeon, Intel and other names are trademarks of their owners; the app is not affiliated with them.
Results describe the PC at the time of the test and are provided without warranty.
