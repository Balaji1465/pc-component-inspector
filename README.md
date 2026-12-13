# PC Component Inspector

**Check every part of a PC, and check a used graphics card before you buy it or sell it.**

> New in 0.5.0: this app was called *GPU Inspector*. It now also checks the whole computer - see [Full PC check](#full-pc-check).

PC Component Inspector tests a graphics card (NVIDIA, AMD or Intel) the way a careful technician would: it checks that the card is
genuine, tests its memory, loads it to the limit, watches the temperatures and fans, and measures its speed. At the end you
get a clear report that explains every result in plain words, even if you know nothing about graphics cards.

**[⬇ Download the latest version](../../releases/latest)** · Windows 10 / 11, 64-bit · free

---

## Contents

1. [Who is it for?](#1-who-is-it-for)
2. [What you need](#2-what-you-need)
3. [Download and start](#3-download-and-start)
4. [Your first test, step by step](#4-your-first-test-step-by-step)
5. [Which check should I choose?](#5-which-check-should-i-choose)
6. [What every test does (in plain words)](#6-what-every-test-does-in-plain-words)
7. [Reading the result](#7-reading-the-result)
8. [Buying a used card: the safe way](#8-buying-a-used-card-the-safe-way)
9. [Selling a card: prove its condition](#9-selling-a-card-prove-its-condition)
10. [Warranty Watch: test every day before the warranty ends](#10-warranty-watch-test-every-day-before-the-warranty-ends)
11. [Updates](#11-updates)
12. [Is it safe for my card and my PC?](#12-is-it-safe-for-my-card-and-my-pc)
13. [Frequently asked questions](#13-frequently-asked-questions)
14. [Troubleshooting](#14-troubleshooting)
15. [Glossary](#15-glossary)
16. [Credits and licences](#16-credits-and-licences)

---

## Full PC check

The app opens on the **Overview**: one tile for every part of the computer. Press **Quick check** (about 6 minutes) or
**Full check** (about 30 minutes); click a tile to see what was found and what to do about it. A report is saved in
`reports`.

| Part | What is checked |
|---|---|
| Stability | Blue screens and their stop codes, shutdowns without one, hardware errors, graphics driver resets (last 30 days) |
| Processor | Verified calculations on every thread, temperature |
| Memory | Modules, single / dual channel, rated vs running speed, pattern test of the free memory |
| Motherboard | BIOS age, Secure Boot, TPM |
| Graphics card | Driver, PCIe width, load test, your last deep GPU check |
| Power supply | The 12 V supply measured on the graphics card while processor and card are at full load |
| Cooling | Processor and graphics temperatures at idle, under load and afterwards, graphics fans, thermal throttling |
| Drives | Health, SMART details, temperature, wear, free space, write and read-back speed test |
| Also | Monitor, network, sound, device drivers, Windows updates, antivirus and firewall |

**What software cannot check:** the power supply's wattage, case fans and pump speed, USB ports, keyboard, dead pixels
and anything inside the case you can only see. The report lists these for you to check yourself. Only free memory can be
tested while Windows is running. The disk test writes one temporary file on each drive and deletes it. The load tests
make the fans loud for a few minutes; save your work first.

---

## 1. Who is it for?

| You are… | PC Component Inspector helps you… |
|---|---|
| **Buying a used card** | find out if it is genuine, healthy and as fast as it should be, *before* you pay. |
| **Selling a card** | show buyers a trustworthy report, so you sell faster and at a fair price. |
| **A shop or repairer** | test cards the same way every time and hand customers a professional report. |
| **Just curious** | see how hot your card runs, whether its memory is healthy, and how fast it really is. |

You do not need any technical knowledge. The app tells you what to do at every step.

## 2. What you need

- A PC with **Windows 10 (version 1803 or newer) or Windows 11, 64-bit**.
- The graphics card you want to test, **installed in that PC** with its graphics driver.
- **Administrator rights** (the app asks when it starts; it needs them to read the card's sensors).
- **Internet the first time**: the app downloads its helper tools (FurMark 2, GPU-Z and a sensor library) from their
  official websites by itself, in the background. After that, everything works offline.
- About **20–30 minutes** for a Quick check or **about an hour** for a Full check (see [section 5](#5-which-check-should-i-choose)).

## 3. Download and start

1. Open **[Releases](../../releases/latest)** and download **`GPU-Inspector-x.y.z-lite.zip`** (about 95 MB).
2. Right-click the zip → **Extract All…** → choose any folder (Desktop, a USB stick, anywhere).
3. Open the extracted folder and double-click **`GPU-Inspector.exe`**.
4. Click **Yes** when Windows asks for administrator permission.
5. The first time, the app asks whether you are a **buyer** or a **seller**. You can change this later in **Settings**.

> **Windows SmartScreen warning?** New apps that are not yet widely downloaded can show "Windows protected your PC".
> Click **More info → Run anyway**. The app only reads your card and runs tests; it never installs anything without asking.

Nothing is installed into Windows: the whole app lives in the folder you extracted. To remove it, just delete the folder.

## 4. Your first test, step by step

1. **Close other programs**, especially games, browsers playing video, and overclocking tools such as MSI Afterburner.
2. Open **GPU check** and check that the right card is shown at the top (if you have more than one, pick it from the list).
   You will see its live temperature, VRAM temperature, clock, load and power.
3. *(Optional)* Tick **Test at factory settings**. This removes overclocks / power-limit changes for the test and puts your
   own settings back afterwards, so the result shows the card as it left the factory.
4. *(Buyers testing remotely)* Type the **challenge code** you gave the seller (see [section 8](#8-buying-a-used-card-the-safe-way)).
5. Click **Start quick check** or **Start full check**.
6. **Do not use the PC during the automatic tests.** The card will get loud and warm; that is normal. The app watches the
   temperatures all the time and stops at once if anything gets too hot.
7. When the automatic part is done, the app **asks you a few questions**: does every fan spin, does every display port show
   a picture, do you see flickering or coloured dots, and a short physical inspection (stickers, connectors, screws).
   Answer them honestly — they matter for the result. You can skip any of them.
8. The **Results** page opens. Click **Open full report** for the detailed report.

## 5. Which check should I choose?

| Check | Takes | Best for |
|---|---|---|
| **Quick check** | ~15 min automatic + ~10 min of your answers | A first look, or a quick check at the seller's place. |
| **Full check** | ~50 min automatic + ~10 min of your answers | Buying or selling: longest memory and stress tests, the most confidence. |
| **Everything** | Full check, then your installed games and benchmarks | Seeing real frame rates in your own games as well. |

Options on the GPU check page:

- **FurMark 2 benchmark** (on by default) — the well-known FurMark score many buyers and sellers ask for.
- **Render benchmark** (on by default, about 30 s) — how fast the card renders a 3D scene with realistic lighting.
- **AI test** (on by default, about 25 s) — how fast the card does the matrix maths used by AI.
- **Test at factory settings** — see [section 4](#4-your-first-test-step-by-step).

## 6. What every test does (in plain words)

| Test | The question it answers | How |
|---|---|---|
| **Identity & originality** | *Is it the real card?* | Compares the chip, memory size, memory bus and maker IDs the card reports with what a genuine card of that model must report. Catches fake and re-labelled cards. |
| **Idle health** | *Is it healthy when doing nothing?* | Watches temperatures, fan speeds and power while idle. |
| **Fan test** | *Do the fans work?* | Spins the fans at different speeds and checks each one responds. Fans go back to automatic afterwards — always. |
| **Stress test** | *Does it stay stable at full power?* | Runs the card at its power limit (a heavy "fur" graphics scene at 4K) and watches for crashes, overheating and slowing down. |
| **Main VRAM test** | *Is the video memory healthy?* | Fills almost all free video memory, reads every bit back, flips it, and checks again — round after round. Faulty memory causes crashes and coloured dots in games. |
| **VRAM pattern test** | *A second opinion on the memory* | Different test patterns over the memory. |
| **Compute stability** | *Does it always calculate correctly?* | Repeats the same calculation many times; a healthy card gives the exact same answer every time. |
| **Memory bandwidth, FP32, FP16** | *Is it as fast as it should be?* | Measures memory speed and calculation speed and compares them with the card's specifications. |
| **Graphics benchmark** | *How fast does it draw 3D graphics?* | Frames per second at 1080p / 1440p / 4K. |
| **FurMark 2 benchmark** | *The score everyone knows* | The official FurMark 2 benchmark (points), shown for comparison with other cards. |
| **Render benchmark** | *How fast does it render realistic light?* | A small path tracer, the technique used by 3D animation software. |
| **AI test** | *How fast is it for AI?* | Large matrix multiplications, checked against the correct answer. |
| **Power connector check** | *Is the 16-pin / 8-pin connector safe?* | Watches the 12 V at the card's power connector from idle to full load. A connector that is not fully pushed in, a worn cable or a weak power supply shows up as the voltage sagging - the same problem that makes 16-pin connectors overheat and melt. (Cards with power-monitoring chips, most RTX 40 / 50 boards; read through GPU-Z.) |
| **Driver / error check** | *Did anything crash during the tests?* | Reads Windows' own error log for driver resets and hardware errors. |
| **Your answers** | *Fans, ports, picture, physical condition* | The things only a person can check. |

Temperatures watched: **GPU**, **VRAM (memory)** and **hotspot** (the hottest point of the chip), read from each card
generation's own sensors (RTX 20/30, RTX 40 and RTX 50 all lay them out differently). On RTX 50 cards NVIDIA hides the
hotspot; the app reads it through **GPU-Z**, which it installs automatically.

**Your PC's processor (CPU) temperature** is shown on the GPU check page and the test page too, read through GPU-Z. It is
the PC, not the graphics card, so it never changes the card's score - but a CPU that overheats can make the whole PC
switch itself off in the middle of a test:

- If the CPU sits at **90 °C or more while the PC is idle**, the app warns you once: the CPU cooler is unplugged, loose
  or failing (check the fan / pump cable on the motherboard's CPU_FAN header, the mounting and the paste).
- Under heavy load, modern CPUs run up to about 95 °C (AMD Ryzen 7000/9000) or 100 °C (Intel) **by design** - that is normal.
- The report shows a CPU temperature chart and says in plain words whether it stayed fine.

**12 V power connector:** on cards that report it, the GPU check page's Power tile shows the live connector voltage
(for example "16-pin 12.33 V") and the test page has its own **12 V connector** tile. What the numbers mean:

| 12 V at the connector under load | Meaning |
|---|---|
| Drops less than about 0.35 V from idle | Healthy: cable, connector and power supply deliver the load cleanly |
| Drops 0.35 - 0.8 V | More sag than ideal: push the cable fully home and re-test |
| Below **11.4 V** | Caution: reseat the cable, use the power supply's own cable (no adapters or extensions), check the power supply and look for browned or melted pins |
| Below **10.8 V** for 3 seconds | The test stops immediately to protect the card |

If the connector sags much more than the PCIe slot, the report says the cable or connector is the likely cause rather
than the power supply. Cards without this sensor simply skip the check; it never lowers their score or coverage.

Benchmarks that have no trustworthy reference score yet (graphics, render, FurMark, AI) are shown as **INFO** with their
measured result. They never count as "unavailable" and never lower the score or the coverage.

## 7. Reading the result

The app gives one clear **verdict**:

| Verdict | Meaning | What to do |
|---|---|---|
| ✅ **PASS** | Healthy card, and enough was checked to trust it. | Good to go. Keep the report. |
| 👍 **PASS WITH LIMITATIONS** | Every test that ran passed, but some checks were skipped or could not run. | Good news, not a full guarantee. The report lists what was *not* checked. |
| ⚠️ **CAUTION** | Works, but something is not right (for example high temperatures, a weak fan, a slow PCIe link). | Read the warnings and ask the seller about them. |
| ❌ **FAIL** | A real fault was found (memory errors, crashes, wrong hardware, a dead fan…). | Do not buy unless the fault is explained and the price reflects it. |
| ❓ **INCONCLUSIVE** | Too little could be tested to judge. | Run the check again, ideally the Full check. |

### The overall score and tier

Every card gets an **overall score (0–100) and a tier**, shown on the Results page, in History and at the top of every
report:

| Tier | Score | Meaning |
|---|---|---|
| **S** | 95–100 | Like new |
| **A** | 88–94 | Excellent |
| **B** | 78–87 | Good |
| **C** | 65–77 | Fair |
| **D** | 50–64 | Worn |
| **F** | below 50 | Faulty |

Passing a check is not enough to score well: the overall score **grades how good each measurement was**.

- **Condition (75% of the score)** — every measurement gets a grade from 0 to 100: how much headroom the GPU, VRAM and
  hotspot temperatures keep below their limits, the hotspot-to-core gap, any thermal throttling, where the memory and
  compute speed fall in the healthy range for that chip, and the hands-on checks. The weakest measurement counts extra,
  so one bad value cannot hide behind good averages.
- **Verified (25%)** — how much of the evidence was actually collected (tests, fans, ports, physical inspection).
- **The verdict always wins:** a CAUTION verdict caps the tier at C, FAIL means tier F, and an INCONCLUSIVE run is not rated.

Example: two healthy cards that both pass everything can score **93 (A, Excellent)** and **80 (B, Good)** — the second
one runs its hotspot 21 °C above the core, a sign of ageing thermal paste. Section 2 of the report shows every grade and
how the score was calculated.

### The other numbers

- **Health score (0–100)** — pass / fail points earned **in the checks that ran**. Skipped checks do not lower it; they lower the coverage.
- **% tested** (coverage) — how much of the full test plan was actually done. A check that was only partly done counts only
  for the part that was done.
- **Evidence** — how complete the proof is, including the hands-on checks.
- **Identification confidence** — how sure the app is that the card is the model it claims to be.

The **full report** starts with an **"In plain words"** summary: one sentence per area ("Is the memory healthy? — Good"),
what was not checked, and what you should do next. Below it is every measurement in detail, with charts, and a
**glossary** at the end. It works in light and dark mode and prints neatly (**Print / save as PDF**).

**Buying advice** on the Results page gives a condition grade:
**A** excellent · **B** good / buy after checking · **C** issues to check or not enough evidence · **D** faulty or not genuine.

## 8. Buying a used card: the safe way

**Best: test it yourself.** Bring a USB stick with PC Component Inspector, put the card in a PC (yours or the seller's), and run a
Quick or Full check before paying.

**Testing remotely?** Use a **challenge code** so a seller cannot send you an old report or one from another card:

1. Think of a short code, for example `K7Q2`, and send it to the seller **just before** they test.
2. The seller types it on the GPU check page and runs the check. The code is printed on the report.
3. Ask the seller for the report (or the sealed certificate) **and a short video** showing the code on screen and the card in the PC.
4. Open the report in PC Component Inspector → **Verify certificate**. Any change to it shows as **TAMPERED**.
5. At pickup, compare the card's serial number with the one in the report.

**Always check yourself:** the sticker on the back of the card and on the box (model and serial must match), the power
connector (no burnt or melted pins), screws (missing or scratched screws can mean the card was opened), and the warranty
on the maker's website.

## 9. Selling a card: prove its condition

1. In **Settings**, choose **Seller**.
2. Run a **Full check** (buyers trust it more). Answer the hands-on questions honestly.
3. Click **Seal certificate for buyers**. The first time, the app helps you create your personal signing key.
4. Click **Share (zip)** and send the zip to buyers over WhatsApp, e-mail or any chat app.
5. Buyers open it in PC Component Inspector → **Verify certificate**. If anything was changed, it shows as **TAMPERED**.

Tip: tell buyers your key's **fingerprint** (Settings → Signing key) so they can add you as a trusted signer.

## 10. Warranty Watch: test every day before the warranty ends

Some faults only show up over time: thermal paste drying out, memory starting to fail, a card getting hotter week by week.
**Warranty Watch** tests your card on a schedule and compares every run with the first one, so you notice a problem
**while the card is still under warranty** - with dated reports as proof.

**Set it up (about one minute):**

1. Open **Warranty Watch** in the sidebar.
2. Choose when it **starts**, and either a **number of days** (for example 30) or **"until the warranty ends on"** a date.
3. Choose **how often** (every day, every 2 days, …) and **what time** (for example 21:00, when you are not gaming).
4. Choose the weekday for the longer **Full check** (the other days run a Quick check), or Quick checks only.
5. Tick the extras you want (factory settings, FurMark 2, render benchmark, AI test) and, if you like, a custom stress-test length.
6. Optionally change the **alert limits** (defaults below), then click **Start the watch**.

With **"Run automatically"** ticked, Windows Task Scheduler runs the check at that time even when PC Component Inspector is closed
(the PC must be on and you signed in). You can also press **Run today's check now** at any time.

**You get an alert when, compared with the first run:**

| What changed | Default limit | What it can mean |
|---|---|---|
| Hotspot-to-core gap widens | +4 °C | Thermal paste ageing or pumping out |
| VRAM, core or hotspot peak rises | +5 °C | Thermal pads, cooler, dust or airflow getting worse |
| Memory bandwidth or compute speed drops | −5 % | Throttling or a weakening chip / memory |
| Overall score drops | −8 points | The card's condition is getting worse |
| 12 V power connector sags more than on day 1, or falls below 11.4 V | +0.25 V | The cable or connector is loosening or wearing |
| Any VRAM error, calculation error, driver crash, FAIL or CAUTION | always | A real fault - keep the reports |

A Full check is only ever compared with the first Full check, and a Quick check with the first Quick check, so the
comparisons are fair.

**What you see:** the day count, runs done and missed, every alert, and a table of every run (double-click to open its full
report). **Summary report** opens trend charts for each measurement; **Export evidence (zip)** packs the summary and every
dated report into one file you can send to the warranty service. **Edit plan** changes the settings, **Stop watch** removes
the schedule (your reports are kept).

## 11. Updates

PC Component Inspector updates itself:

- Every time it starts, it checks for a new version. When there is one, the **Overview shows a banner** with the version
  and what is new.
- Click **Install update** on the banner (or in **Settings → Updates**), then **Restart now**. Updates are usually about 1 MB.
- Every update is **digitally signed**. The app refuses anything that was not signed by the publisher, and if an update ever
  fails to start, the app automatically goes back to the version it had.
- Bigger updates (new libraries) come as a new package on the [Releases](../../releases/latest) page; the app tells you
  when that is needed. Copy your `reports`, `keys` and `settings.json` into the new folder to keep them.

## 12. Is it safe for my card and my PC?

- **The tests are the same kind of load as a demanding game.** A healthy card handles them easily.
- **Safety cut-off:** the app watches the GPU, VRAM and hotspot temperatures every second during the load tests and stops
  immediately if a limit is reached. On cards that report it, it also stops if the 12 V at the power connector
  collapses (below 10.8 V), and if the PC's CPU passes 103 °C, so a test ends cleanly instead of the PC losing power.
- **Fans always go back to automatic** after the fan test — also if you cancel, close the app, or it crashes.
- **Factory-settings option** changes only the power limit and clock offsets stored in the driver, never the card's
  firmware, and puts your settings back afterwards (also after a crash, or at the latest after a reboot).
- **Nothing is installed** into Windows, and nothing is sent anywhere: reports stay on your PC unless you share them.
- If a card is already faulty, a test can make the fault show (a crash or errors). That is exactly what you want to
  know *before* you buy.

## 13. Frequently asked questions

**Does it work with any graphics card?**
Yes: NVIDIA, AMD and Intel, desktop and laptop. NVIDIA cards give the most detail (temperatures, fans, card history).

**Can it detect a fake card?**
Yes. Fake and re-labelled cards report hardware that does not match the claimed model (wrong chip, memory size or memory
bus). The identity test catches these.

**Can it tell how many hours a card was used?**
Only if the card stores it. Some NVIDIA cards report powered-on hours; many (for example the RTX 40 series) do not.
The report says which.

**Why is the verdict "PASS WITH LIMITATIONS" when everything passed?**
Because something could not be checked — for example you skipped the fan or display-port questions, or a benchmark has
no reference score yet. It is honest: everything tested is fine, but not everything was tested.

**Why does every healthy card not get 100?**
Because the overall score grades *how good* each result is, not just whether it passed: a card that runs cooler, keeps
more headroom and was fully inspected scores higher than one that only just stays inside the limits. The plain health
score (pass / fail points) is still shown next to it.

**Why is the FurMark score not part of the verdict?**
FurMark scores depend heavily on the PC, driver and screen resolution, so there is no fair reference to judge them by.
They are shown so you can compare with what others report.

**Does a pass guarantee the card will last?**
No test can promise that. A pass means the card was healthy and stable for the length of the test.

**Is my data sent anywhere?**
No. The only internet use is the update check (a small file from GitHub) and the one-time download of the helper tools
(FurMark 2, GPU-Z, LibreHardwareMonitor) from their official websites.

## 14. Troubleshooting

| Problem | Try this |
|---|---|
| "No graphics card detected" | Install the card's driver from NVIDIA / AMD / Intel, restart, and open the app again. **Requirements** shows what is missing. |
| Some temperatures say "not reported" | Run the app as administrator and connect to the internet once so it can install its tools (Tools → Install all tools). Some cards simply do not have every sensor. |
| The PC switches itself off during a test (no blue screen) | Look at the **CPU temp** tile on the GPU check page. Above about 85 °C while idle means the CPU cooler is not working (fan / pump cable on CPU_FAN, mounting, paste) - fix that first. If the CPU is cool, the power supply may be too weak for the graphics card: compare its wattage with the card maker's recommendation. |
| A test was skipped or "unavailable" | Read the note next to it in the report. Usually a download needed internet, or the card does not support that test. |
| FurMark only ran at 1080p | FurMark can only benchmark up to your monitor's resolution. Connect a 1440p or 4K monitor for those scores. |
| The test stopped with "safety cut-off" | The card got too hot. Check the fans and airflow, clean the dust, and see the temperatures in the report. Repeated cut-offs mean the cooler or thermal paste needs attention. |
| Results are lower than expected | Close other programs, plug laptops into the charger, and tick **Test at factory settings**. |
| Windows says "Windows protected your PC" | Click **More info → Run anyway** (see [section 3](#3-download-and-start)). |

## 15. Glossary

| Word | Meaning |
|---|---|
| **GPU / graphics card** | The part of the computer that draws games and video. |
| **VRAM** | The card's own memory. Faulty VRAM causes crashes, freezes and coloured dots. |
| **Hotspot** | The hottest point on the GPU chip. |
| **Throttling** | The card slowing itself down to protect itself (too hot or at its power limit). |
| **Power limit** | The most electricity the card may use. Raising it is a form of overclocking. |
| **Overclock** | Running the card faster than the factory setting. |
| **PCIe link** | The connection between the card and the motherboard slot. |
| **VBIOS** | The card's built-in firmware. |
| **Coverage** | How much of the full test plan was actually done. |
| **Overall score / tier** | A grade of how good the card is (S like new to F faulty): measurements graded on headroom and speed, plus how much was verified. |
| **Challenge code** | A short code a buyer gives a seller so a report cannot be reused from another day or card. |
| **Sealed certificate** | A digitally signed copy of the report; any change shows as TAMPERED. |

## 16. Credits and licences

PC Component Inspector © Balaji. All its tests (stress test, VRAM tests, compute, graphics, render and AI benchmarks) are its own code.

It uses these third-party components, under their licences:

- **FurMark 2** © Geeks3D — freeware; downloaded from Geeks3D on first use, never repackaged.
- **LibreHardwareMonitor** — MPL-2.0; used only for AMD / Intel sensors, downloaded on first use.
- **TechPowerUp GPU-Z** — downloaded automatically from techpowerup.com (checked by SHA-256 and signature), never repackaged.
- **Qt / PySide6** (LGPL-3.0), **wgpu-py** (BSD-2), **NumPy** (BSD), **pydantic** (MIT), **pyqtgraph** (MIT),
  **cryptography** (Apache-2.0 / BSD), **nvidia-ml-py** (BSD-3), **pythonnet** (MIT), **pywin32** (PSF), **Python** (PSF),
  **pci.ids** (BSD-3 / GPL-2.0+).

NVIDIA, GeForce, AMD, Radeon, Intel, Arc and other names are trademarks of their owners. PC Component Inspector is not affiliated
with them. Results describe the tested card at the time of the test and are provided without warranty.
