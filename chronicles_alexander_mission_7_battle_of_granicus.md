# The first session of chronicles: Alexander mission 7 (Battle_of Granicus) was very laggy but the session and all other sessions were completely lagless (ran smoothly)

## Background

### PC

* **PSU:** GIGABYTE P550SS ICE
* **MB:** A620M-PLUS WIFI
* **CPU:** AMD AM5 RYZEN 5 7500F
* **GPU:** LONGWELL GEFORCE GTX 1660 SUPER
* **RAM:** APACER NOX DDR5-6000 CL38, model AH5U16G60C622MBAA-1
* **HD:** 512 GB SSD M.2 PCIe 4.0 HIKSEMI FUTURE LITE NVMe M.2 2280 | 6,320/s | 3,111/s
* **OS:** Windows 11 Home

### Graphical settings

* Ultra settings
* Vsync is On
* Enhanced Graphics Pack (EGP) is installed and enabled

---

## My problem

The game is lagging significantly only on Chronicles: Alexander, mission 7: The Battle of the Granicus that has massive amount of units (at least 1,000) on moderate difficulty and up.

## About this problem

This problem is unique to this scenario; it doesn't occurr in any other scenario; other scenarios of the game run completely smoonth without any noticable lagging, in any context (aside of the number of units).
This problem doesn't have anything to do with any same-system hardware which isn't the CPU, as any such hardware is far above the minimum requirements of the game.

## Diagnosis

Performance checks in task manager indicate that the only bottleneck is solely or primarily associated with the CPU.

## Cause

The CPU itself is not the cause at all, rather, the poor design of the Genie engine causing the game to be run only by 1/8 CPU cores at a time.
In initial look it may seem as if that the amount of CPU MB cache is insufficient, but it isn't; would the game span on all 8 CPU cores, this CPU MB cache would be more than enough for that game.

## Solution approaches

### Hardware

• Upgrade to an X3D CPU: Replace your 7500F with a 9800X3D (requires BIOS 2613+). Its 96 MB of 3D V-Cache should run the scenario without any lags at all.

This solution is expensive and while it may bring a broad improvement, it won't necessarily be a complete improvement and won't necessarily solve similar issues of larger quantities.

### Software

#### Unlock BIOS Boost AND RAM Speed

Enable Core Performance Boost (CPO) [at Advanced > AMD CBS] ---AND--- EXPO / AEMP [at Ai Tweaker].<br>
CPO boosts past the CPU clocked that is currently locked at 3.70 GHz base clock --- up to 5.0 GHz.<br>
EXPO boosts the above RAM bandwith of 4800 MT/s --- up to 6000 MT/s.

#### Compensate CPU lagging with GPU power (frame generation)

#### Disable Windows MPO

This is suggested based on a bug report in Steam over a possible clash between MPO and AOE2:DE.

Add OverlayTestMode = 5 in the Windows Registry if GPU utilization stays artificially capped.

Run Lossless Scaling (2x Frame Generation) on your underutilized GTX 1660 SUPER to double your visual framerate.

#### Use agentic coding

Use Grok Bot or Claude Code to try to invent a software solution that the developers may be aware of, but won't publicly and ofiicialy release due to compatibility reasons.
However, further theoretical reasoning about this approach is needed, as these AI agents won't have access to the source code of the game, which these obviously can't access.

### Alternative Approaches

## Reduce game speed in that scenario

Less game speed = smoother data processing by the CPU. And yet, reducing the game speed can be frustrating on large maps like this (I usually do it only when solving hard problems on Legendary).

## IT WON'T HELP BUT I DOCUMENT IT --- Cloud Gaming based on unlimited, 50 Mbps, internet connection

While 50 Mbps is enough bandwidth for 1080p/60fps streaming (services like GeForce NOW require ~25–35 Mbps), cloud servers use workstation CPUs with lower single-core and cache performance than a desktop X3D chip—meaning the exact 	same AoE2: DE engine lag will still happen on their server, plus added network input latency.

## Bitsum Process Lasso

Bitsum (bitsum.com) is an American software development company founded in 2002 by Jeremy Collake, developing the closed-source, proprietary Windows-oriented process automation and optimization software (PAOS), Process Lasso.

FOSS-gratis alternatives to Process Lasso:

Process Governor (large community, actively maintained)
NotCPUCores (gaming base)
ThreadPilot
ProcGovernor (experimental)

After further investigation, Bitsum Process Lasso is unlikely to make a breakthrough without unlocking the upper-tier of the CPU/RAM ecosystem in BIOS, but if this unlock would be "almost enough", then Process Lasso could probably be helpful.

## Interim notes

My Motherboard firmware version is form April 2024. A new version came out this month. The possibility of it to help is not high, but a deep technical assesment of the ability of it to help **at all** should take place based on broad computational analysis of the hardware, software, their interaction, Motherboard-CPU communication and compability, etc.


## My question

How to proceed? Very short answer.

## Answer

Various back and forths with ChatGPT which suggested to go to BIOS and enable CPO as well as RAM EXPO.

## Important update

In BIOS > Advanced Mode > AMD CBS > *CPO* is set to `Auto` by default. Hence, I already have CPO and had it all along (including when encountering the original problem).

2. In BIOS > Advanced Mode > `Ai Tweaker` > `Ai Overclock Tuner` > EXPO (there is no XMP), I can choose:

DOCP of **EXPO Ⅰ** or **EXPO ⅠⅠ** or **EXPO tweaked** without any posibliity to control `MT/s` clearly.

All three EXPO options have only one value, `DDR5-6000 38-48-48-95-1.35V-1.35V` which doesn't tell me much.

Note: I didn't chose any EXPO option eventually as I went back to find more information, but then, I got to the next, and quite surprising milestone.

## Milestone 1

On the second-ever launch of Chronicles: Alexander, Mission 7 – The Battle of the Granicus, the game ran completely smoothly, without a single noticeable lag, even during the heat of battle.

## CPO verification (at the heat of battle in the scenario)

It was confirmed with HWiNFO64 that the Ryzen 5 7500F reaches approximately 4,841.5 MHz, indicating that Core Performance Boost is working.
Core Effective Clocks: Readings peaked around 852.5 MHz. These account for idle periods and do not independently indicate a CPU problem.

### RAM verification (at the heat of battle in the scenario)

Task Manager reports 4800 MT/s.
CPU-Z reports approximately 2400 MHz.
Both confirm DDR5-4800 operation.
EXPO is therefore not enabled.

Explanations for the disappearance of lagging:

## Ruled out

* EXPO
* Adaptive reduction of Persian troop numbers: no evidence.

## Leading hypothesis

The original lagging resulted from first-run initialization or caching, potentially involving:

* Shader/pipeline caching (by the game).
* Asset/resource loading (by the game).
* The addition of scenario-specific internal data structures, such as navigation grids, spatial indexes and unit references.

## Milestone 2

The problem reoccurred.

---

# Reapproaching the issue after hardware upgrade

---

## 1. New PC configuration

- **PSU:** Corsair RM1000e Gold 1000 W
- **Motherboard:** GIGABYTE X870E AORUS ELITE X3D
- **CPU:** AMD Ryzen 9 9950X3D2
- **GPU:** ASUS Radeon RX 9060 8 GB
- **RAM:** APACER NOX DDR5-6000 CL38
- **Storage:** HIKSEMI FUTURE LITE NVMe PCIe 4.0
- **OS:** Windows 11 Home
- **BIOS:** American Megatrends F8, 21/05/2026
- **AMD chipset drivers:** Updated
- **AMD Adrenalin:** Updated

## 2. New description of the problem

**Scenario:** Alexander Mission 7 – Battle of Granicus.

The game normally ran between 60 and 120 FPS but frequently dropped to **59 FPS**, particularly during intense battles, accompanied by noticeable stuttering.

An important observation: FPS never dropped to 58 or below. The recurring problem was specifically the transition from 60 to 59 FPS.

## 3. Settings that were never changed in this iteration

The following requirements were maintained throughout troubleshooting:

- Ultra graphics settings.
- VSync enabled.
- Enhanced Graphics Pack (EGP) installed and enabled.
- No hardware replacements or upgrades.
- No CPU overclocking.

## 4. Failed troubleshooting attempts in this iteration

The following interventions produced no meaningful improvement:

1. Restarting the scenario.
1. Reloading earlier saves.
1. Changing Windows CPU priority to Above Normal.
1. Enabling **Process Lasso** Performance Mode for the game process.
1. Investigating CPU boost behaviour and considering PBO which was found to be redundant as CPU boosting was maximal by default (about 5,525 MHz at the heat of battle).

Neither CPU priority changes nor Process Lasso Performance Mode improved the situation.

## 5. Successful workaround

**Disable fullscreen optimizations.**

Procedure:

1. Locate `AoE2DE_s.exe` in the Steam installation directory.
2. Right-click the executable and select Properties.
3. Open the Compatibility tab.
4. Enable **Disable fullscreen optimizations**.
5. Click Apply.
6. Launch the game normally through Steam.

**Result:** The game now consistently maintains 60 FPS during gameplay, including the previously problematic Granicus battles, without the recurring 59 FPS drops and associated stuttering.

All original graphics requirements remain unchanged.

## 6. Technical interpretation

The most plausible explanation is an interaction between Windows Fullscreen Optimizations and the game's fullscreen frame-presentation mechanism.

Disabling fullscreen optimizations changes how Windows handles fullscreen presentation, potentially resolving frame-pacing or synchronization inconsistencies.

The exact underlying mechanism has not been independently verified.

### Why the 59 FPS observation matters

The fact that the game repeatedly dropped from 60 to 59 FPS, but never to 58 or below, is particularly interesting.

It suggests a very narrow performance or frame-presentation disturbance rather than a sustained rendering-performance collapse.

At a 60 Hz refresh rate:

- 60 FPS corresponds to approximately 16.67 ms per frame.
- 59 FPS corresponds to approximately 16.95 ms per frame.

A small timing deviation can therefore produce a reported 59 FPS reading.

This does not prove a VSync problem, but it makes frame pacing and presentation synchronization particularly relevant suspects.
