<div align="center">

# Moyu HSR Toolkit

**Honkai: Star Rail CN · Free Game Enhancement Toolkit**

⚠️ **Currently supports the Chinese Mainland (CN) server client only · Global / KR / JP / other servers are not available for now — thanks for understanding** ⚠️

⚠️ **This tool is 100% FREE, FOREVER. Reselling, paid redistribution or repackaging is strictly prohibited! If you paid for it anywhere else, you've been scammed — request a refund and report the seller right away. The only official source is this repository and its [Releases](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases) page** ⚠️

[![Version](https://img.shields.io/badge/Version-v2.0-blue)](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases)
[![Game](https://img.shields.io/badge/Game-4.8.0%20CN%20only-red)](#-important-cn-server-only)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-informational)](#-installation)
[![Price](https://img.shields.io/badge/Price-FREE-success)](#-disclaimer)
[![Status](https://img.shields.io/badge/Status-Actively%20maintained-orange)](#-updates)

中文 | [English](README_EN.md)

</div>

---

## 🆕 What's new in v2.0 (for game 4.8)

- **Support for 4.8 CN**: re-aligned memory layout and function addresses for the 4.8 client, plus extra protection during loading so entering the world is more stable
- **Expanded chest data**: rebuilt built-in chest database to **125 floors / 1773 chests**, now covering newer maps such as Amphoreus, Stargazer City and Planarcadia
- **Better floor locking**: chest floor lock now re-scores every refresh and self-corrects, reducing wrong / missed floors
- **NPC gameplay fixed**: NPC Parade / Disco / Crowd Blast / NPC Train now work properly, and you can keep moving freely while NPCs are doing their thing
- **Map-change cleanup**: after switching maps, leftover ESP boxes from the previous map are cleared automatically
- **Higher slider limits**: model scale 0.2x–**100x**, NPC gameplay radius 5–**200 m**, global speed 0.1x–**50x**, ESP range 10–**2000 m**, FOV 1–**179°**, glide speed 1–**500**, spirit speed 0.2x–**50x**, look sensitivity 0.0008–**0.05**
- The known "spirit mode view drifts up while holding W" issue from v1.0 is still being worked on; toggling the camera or re-entering spirit mode eases it in the meantime

## 🚨 Important: CN Server Only (Read This First)

- This tool **currently only supports the Chinese Mainland (CN) server, game version 4.8.0**
- **Global, KR, JP, TW/HK/MO and every other server are not available for now**, so please double-check your server before use. Supporting international servers is simply beyond the author's current capacity — thanks a lot for your understanding and patience
- **Why CN only?** The author has limited time — reverse engineering the client and keeping up with every game patch is a lot of work. For now the focus is on keeping CN support solid and timely; maintaining multiple server versions at the same time simply isn't feasible yet. Thanks for understanding
- After a game update, the old build may stop working. Updates are published only on the [Releases](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases) page

## 📅 Updates

- **Barring surprises, this project will be maintained long-term** — new game versions will be supported as soon as reasonably possible
- Porting to a new game version takes some time (re-locating game internals + regression testing). Please allow a few days after a game patch — thank you for your patience
- Updates are ONLY published on this repo's Releases. For your own safety, please get updates from the [official Releases page](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases) only, and be cautious with builds from other channels

### 🔭 Roadmap (What's next)

- **ESP will keep getting better**: wider coverage of chests and entities, more accurate classification, and filling in missed maps/chests over time. This will keep being worked on, but it needs careful tuning map by map and patch by patch — **please understand that updates can't be guaranteed to be fast**
- Support for new game versions, stability and general polish will also continue as planned
- Ideas, or chests you noticed are missing? Feel free to leave a note on [Issues](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/issues) — it all helps shape what comes next

## 📖 Introduction

Moyu HSR Toolkit is a ready-to-use enhancement toolkit for Honkai: Star Rail. Double-click the launcher and it injects automatically; press `INSERT` in game to open the floating two-column menu. Core features: **treasure chest ESP / categorized ESP, chest & coordinate teleport, spirit-mode free flight, NPC Parade / Disco / Crowd Blast / Train, local UID display spoofing, game speed control** and more.

Everything is operated through the in-game menu. **No network access, no telemetry, no upload of any kind.**

## 📸 Demo

| In-game panel (press INSERT) | Chest ESP & NPC train |
|:---:|:---:|
| ![In-game panel](panel_esp.jpg) | ![Chest ESP & train](chest_train.jpg) |

![Spirit mode aerial view](flight_view.png)

## 🐛 Known Issues

- **Spirit mode**: when holding W to move forward, the view occasionally tilts upward out of nowhere — a small known issue we'll keep working on. Other features are unaffected; toggling the camera or re-entering spirit mode eases it. Sorry for the inconvenience

## ✨ Features

### ESP
- **Chest ESP**: golden box + chest name + live distance, visible through walls even at long range; floor lock re-scores every refresh; floors re-match automatically after map change, no restart needed
- **Chest data**: built-in 125 floors / 1773 chests, covering newer maps such as Amphoreus, Stargazer City and Planarcadia
- **Opened filter**: once within 15 m (treated as looted), the box disappears automatically and stops cluttering your view
- **Category toggles**: chests / monsters / NPCs / other entities / unnamed entities / props — each independently switchable
- **Range slider**: 10–2000 m, entities beyond range are hidden
- **Antenna**: draws a vertical antenna line at each entity for easy long-range spotting
- **Clear records**: wipe the "already opened" memory in one click (equivalent to deleting `opened_pos.cfg`)
- **Map-change cleanup**: old records and boxes from the previous map are cleared automatically after switching maps

### Teleport
- **Coordinate teleport**: type into the X / Y / Z rows — Enter to confirm, Tab for next field, ↑/↓ for ±1, Esc to cancel; or paste `x y z` into the "input coordinates" row for a one-shot teleport
- **Continuous teleport**: hold ↑↓←→ to glide smoothly, PgUp / PgDn for vertical movement, speed adjustable on the panel (glide speed 1–500)
- **Chest teleport**: jump straight to the nearest chest (left click = teleport, right click = cycle target)
- **Safety**: teleports issued during map loading are queued until the scene is ready; everything re-locks automatically after map / character change

### Spirit Mode
- WASD free flight, Space up, Ctrl down, Shift sprint; speed 0.2x–50x adjustable
- Mouse look with adjustable sensitivity from the panel (0.0008–0.05, no hotkeys to memorize)
- In combat the game cursor is handled automatically — no steering conflicts

### Scene Gameplay
- **Model scale**: resize your own character model with a slider (0.2x–100x, default 1.00x) — shrink or grow as you like
- **NPC Parade**: nearby NPCs walk toward you (radius 5–200 m)
- **Disco**: NPCs around you circle and dance (radius 5–200 m)
- **Crowd Blast**: pull nearby NPCs into one pile, then "detonate" it and watch them scatter
- **NPC Train**: NPCs line up and follow behind your character like a train
- Tip: on some maps NPC data isn't loaded yet and nothing happens — just change maps and walk a few steps so recognition converges. While NPCs are playing, you can still move around freely
- Note: on some maps NPC data isn't loaded yet and nothing happens — that's expected (see FAQ)

### UID Spoof
- Type digits into the "Fake UID" row on the panel and **press Enter** — the UID on your profile changes instantly
- **Changes the local in-memory display only**, restored on game restart; never touches server data
- The first change per session needs a full-memory scan (a few seconds); every change afterwards within the same session is instant

### World / View
- **Global speed**: change the game's overall speed — walking, combat and animation pacing all faster or slower
  - Panel slider 0.1x–50x; `↑` / `↓` adjust live (hold to repeat), settings are remembered automatically across sessions
  - Numpad `1` cycles speed presets, numpad `2` reloads `speed.txt`
- **Freeze enemies**: enemies in the scene stop acting
- Anti-blur (on by default), hide UI, unlock FPS, FOV adjustment (1–179°)

## 📥 Installation

1. **Fully close the game** (check the tray too)
2. Download `Moyu_HSR_v2.0.zip` from the [Releases](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases) page and extract it
3. Put `HSR工具箱.exe` anywhere (desktop is fine)
4. Run it → a file dialog appears → pick `StarRail.exe` in your game folder
   (e.g. `D:\miHoYo Launcher\games\Star Rail Game\StarRail.exe`)
5. The launcher extracts everything it needs into the game folder and remembers the path — **from now on just double-click it**

**Startup flow**: double-click the launcher → game starts → auto injection → press `INSERT` in game to toggle the menu (hidden by default, doesn't block your mouse).

> Menu: INSERT / Home to toggle · click to switch · drag sliders · click a section name to collapse

## ⌨️ Hotkeys (numpad, NumLock on)

| Key | Action | Key | Action |
|---|---|---|---|
| `1` | Speed presets | `6` | Turn everything off |
| `2` | Reload speed.txt | `7` | Hide UI |
| `3` | Anti-blur | `8` | Unlock FPS |
| `4` | Freeze enemies | `9` | Mark nearest chest |
| `5` | FOV | `*` | Hide nearest box |
| `F7` | Return to safe point | `-` | Props filter |
| `F9` | Unstuck (drop to nearest object) | `↑` / `↓` | Global speed (hold to repeat) |

## ❓ FAQ

<details>
<summary><b>Antivirus flags it / deletes the file?</b></summary>

Injector-based tools tend to be **false-positived** by Windows Defender and others (signature = HackTool) — that's common for every tool of this kind. Rest assured this tool does not access the network or upload anything. Add the tool folder to your AV whitelist or temporarily disable real-time protection. If you're still not comfortable with it, it's totally fine not to use it.
</details>

<details>
<summary><b>Chests show no boxes?</b></summary>

Walk around the current floor a bit so the tool can collect scene info. When the game log `hsr_log.txt` shows `floor locked`, matching succeeded.
</details>

<details>
<summary><b>UID spoof doesn't respond / is slow?</b></summary>

The **first** change per session scans all memory in the background (a few seconds) — it's not failing; just wait a moment and re-open the UID screen. Any further change within the same session is instant. Reminder: it only changes the **local display**, restored on restart.
</details>

<details>
<summary><b>NPC Parade / Disco / Crowd Blast / Train does nothing?</b></summary>

On some maps NPC data isn't loaded yet or entity recognition hasn't converged. Change maps, walk a few steps, then try again. If NPCs move but you get stuck too, please update to the latest v2.0.
</details>

<details>
<summary><b>Teleport / ESP locks onto the wrong character?</b></summary>

Just walk a few steps. Character recognition uses "exact name match + movement verification" — if the panel locked the wrong one, walking corrects it automatically; you'll never teleport onto an NPC.
</details>

<details>
<summary><b>Menu won't open / panel missing?</b></summary>

Press `INSERT` again (there's a built-in rescue). If it still fails: try fullscreen / borderless windowed, and attach `hsr_log.txt` + `toolkit_trace.txt` to an Issue — we'll take a look when we can.
</details>

<details>
<summary><b>Does it work on Global / other servers?</b></summary>

Sorry, not for now. **CN server 4.8.0 only.** The author has limited time and can currently only take care of CN support; international server support just isn't feasible right now — thank you for understanding.
</details>

<details>
<summary><b>Broken after a game update?</b></summary>

That's expected. Porting takes re-location and testing — usually updated within a few days. Keep an eye on the Releases page.
</details>

<details>
<summary><b>Can I get banned?</b></summary>

Tools like this always carry some account risk — nobody can promise 100% safety, so please decide for yourself after understanding the risks. Also, we recommend not showing the tool UI on stream / in recordings.
</details>

<details>
<summary><b>How do I report a bug?</b></summary>

Feel free to open an [Issue](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/issues) with the two log files from the game folder (`hsr_log.txt` and `toolkit_trace.txt`) attached, plus a short note of: what you did, what you expected, what actually happened. The more details, the easier it is to pin down — thank you!
</details>

## 🛠️ Troubleshooting Quick Reference

| Symptom | First check |
|---|---|
| Double-click does nothing | Did your AV quarantine the exe? Check the quarantine |
| Game doesn't start | Run the launcher again and re-pick StarRail.exe |
| Injection failed | Make sure the game is fully closed, then run the launcher again |
| Everything dead | Did the game update? Confirm it's 4.8.0 CN, and get the latest v2.0 |
| Panel looks broken | Press INSERT again; if it persists, open an Issue with logs |

## ⚠️ Disclaimer

- **This tool is 100% FREE, FOREVER. Reselling, paid redistribution or repackaging in any form is strictly prohibited!** If you paid for it through another channel, you've been scammed — **request a refund and report the seller right away**, and feel free to let us know on [Issues](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/issues). The only official source is this repository and its [Releases page](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases).
- Provided for learning, exchange and research purposes only. You bear all consequences of using it.
- Not affiliated with miHoYo / HoYoverse in any way. Not an official product.
- **CN server client only for now** — Global and other servers are not available at the moment; thanks for understanding.
- Account risk applies; please understand the risks before deciding to use it, and avoid showing the tool UI on stream / in recordings.
- Redistribution must credit the author: **漠郁 / Moyu ([MoyuLoveFirefly](https://github.com/MoyuLoveFirefly))**.

---

<div align="center">

中文版：[README.md](README.md)

**漠郁 · MoyuLoveFirefly · [github.com/MoyuLoveFirefly](https://github.com/MoyuLoveFirefly)**

</div>
