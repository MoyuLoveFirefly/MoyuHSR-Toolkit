<div align="center">

# Moyu HSR Toolkit

**Honkai: Star Rail CN · Free Game Enhancement Toolkit**

⚠️ **Works ONLY with the Chinese Mainland (CN) server client · Global / KR / JP / any other server will NOT work** ⚠️

**This tool is 100% FREE! If you paid for it, you got scammed — please report it immediately on [Issues](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/issues) or contact the author**

[![Version](https://img.shields.io/badge/Version-v1.0-blue)](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases)
[![Game](https://img.shields.io/badge/Game-4.7.0%20CN%20only-red)](#-important-cn-server-only)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-informational)](#-installation)
[![Price](https://img.shields.io/badge/Price-FREE-success)](#-disclaimer)
[![Status](https://img.shields.io/badge/Status-Actively%20maintained-orange)](#-updates)

中文 | [English](README_EN.md)

</div>

---

## 🚨 Important: CN Server Only (Read This First)

- This tool **only supports the Chinese Mainland (CN) server, game version 4.7.0**
- **Global, KR, JP, TW/HK/MO and every other server will NOT work.** It simply won't do anything — don't try it, and please don't open an Issue asking for international server support
- **Why CN only?** The author has limited time — reverse engineering the client plus keeping up with every game patch is a huge workload. Focusing on the CN server is the only way to keep quality and update speed. Thanks for understanding
- After a game update, the old build stops working. Updates are published exclusively on the [Releases](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases) page

## 📅 Updates

- **Barring surprises, this project will be maintained long-term** — new game versions will be supported as soon as reasonably possible
- Porting to a new game version takes time (re-locating game internals + regression testing). Please be patient right after a game patch instead of spamming for updates
- Updates are ONLY published on this repo's Releases. **Any "updated version" from any other channel has nothing to do with the author — it is most likely a scam or bundled with malware.** Always use the [official Releases page](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases)

## 📖 Introduction

Moyu HSR Toolkit is a ready-to-use enhancement toolkit for Honkai: Star Rail. Double-click the launcher and it injects automatically; press `INSERT` in game to open the floating two-column menu. Core features: **treasure chest ESP / categorized ESP, chest & coordinate teleport, spirit-mode free flight, NPC crowd-blast & train gameplay, local UID display spoofing, game speed control** and more.

Everything is operated through the in-game menu. **No network access, no telemetry, no upload of any kind.**

## 📸 Demo

| In-game panel (press INSERT) | Chest ESP & NPC train |
|:---:|:---:|
| ![In-game panel](panel_esp.jpg) | ![Chest ESP & train](chest_train.jpg) |

![Spirit mode aerial view](flight_view.png)

## 🐛 Known Issues

- **Spirit mode**: when holding W to move forward, the view occasionally tilts upward out of nowhere — known bug, will be fixed in a future update. Other features are unaffected; toggling the camera or re-entering spirit mode alleviates it

## ✨ Features

### ESP
- **Chest ESP**: golden box + chest name + live distance, visible through walls even at long range; floors re-match automatically after map change, no restart needed
- **Opened filter**: once within 15 m (treated as looted), the box disappears automatically and stops cluttering your view
- **Category toggles**: chests / monsters / NPCs / other entities / unnamed entities / props — each independently switchable
- **Range slider**: 10–500 m, entities beyond range are hidden
- **Antenna**: draws a vertical antenna line at each entity for easy long-range spotting
- **Clear records**: wipe the "already opened" memory in one click (equivalent to deleting `opened_pos.cfg`)

### Teleport
- **Coordinate teleport**: type into the X / Y / Z rows — Enter to confirm, Tab for next field, ↑/↓ for ±1, Esc to cancel; or paste `x y z` into the "input coordinates" row for a one-shot teleport
- **Continuous teleport**: hold ↑↓←→ to glide smoothly, PgUp / PgDn for vertical movement, speed adjustable on the panel
- **Chest teleport**: jump straight to the nearest chest (left click = teleport, right click = cycle target)
- **Safety**: teleports issued during map loading are queued until the scene is ready; everything re-locks automatically after map / character change

### Spirit Mode
- WASD free flight, Space up, Ctrl down, Shift sprint
- Mouse look with adjustable sensitivity from the panel (no hotkeys to memorize)
- In combat the game cursor is handled automatically — no steering conflicts

### Scene Gameplay
- **Model scale**: resize your own character model with a slider (0.2x–4.0x, default 1.00x) — shrink or grow for fun
- **Crowd blast**: pull nearby NPCs into one pile, then "detonate" it and watch them scatter
- **Train**: NPCs line up and follow behind your character like a train
- Note: on some maps NPC data isn't loaded yet and nothing happens — that's expected (see FAQ)

### UID Spoof
- Type digits into the "Fake UID" row on the panel and **press Enter** — the UID on your profile changes instantly
- **Changes the local in-memory display only**, restored on game restart; never touches server data
- The first change per session needs a full-memory scan (a few seconds); every change afterwards within the same session is instant

### World / View
- **Global speed**: change the game's overall speed — walking, combat and animation pacing all faster or slower
  - `↑` / `↓` adjust live (hold to repeat), settings are remembered automatically across sessions
  - Drag the slider in the WORLD panel section, numpad `1` cycles speed presets, numpad `2` reloads `speed.txt`
- **Freeze enemies**: enemies in the scene stop acting
- Anti-blur (on by default), hide UI, unlock FPS, FOV adjustment

## 📥 Installation

1. **Fully close the game** (check the tray too)
2. Download `Moyu_HSR_v1.zip` from the [Releases](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases) page and extract it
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

Injector-based tools are **false-positived** by Windows Defender and others (signature = HackTool) — true for every tool of this kind. Add the tool folder to your AV whitelist or disable real-time protection temporarily. This tool does not access the network or upload anything; if that bothers you, don't use it.
</details>

<details>
<summary><b>Chests show no boxes?</b></summary>

Walk around the floor a bit so the tool can collect scene info. When the game log `hsr_log.txt` shows `floor locked`, matching succeeded.
</details>

<details>
<summary><b>UID spoof doesn't respond / is slow?</b></summary>

The **first** change per session scans all memory in the background (a few seconds) — it's not failing; wait a moment and re-open the UID screen. Any further change within the same session is instant. Reminder: it only changes the **local display**, restored on restart.
</details>

<details>
<summary><b>Crowd blast / train does nothing?</b></summary>

On some maps NPC data isn't loaded yet or entity recognition hasn't converged. Change maps, walk a few steps, then try again.
</details>

<details>
<summary><b>Teleport / ESP locks onto the wrong character?</b></summary>

Just walk a few steps. Character recognition uses "exact name match + movement verification" — if the panel locked the wrong one, walking corrects it automatically; you'll never teleport onto an NPC.
</details>

<details>
<summary><b>Menu won't open / panel missing?</b></summary>

Press `INSERT` again (there's a built-in rescue). If it still fails: try fullscreen / borderless windowed, and attach `hsr_log.txt` + `toolkit_trace.txt` to an Issue.
</details>

<details>
<summary><b>Does it work on Global / other servers?</b></summary>

No. **CN server 4.7.0 only.** The author maintains CN support only; international servers are not planned.
</details>

<details>
<summary><b>Broken after a game update?</b></summary>

Expected. Porting takes re-location and testing — usually updated within days. Watch the Release page.
</details>

<details>
<summary><b>Can I get banned?</b></summary>

Tools like this always carry account risk — nobody can promise 100% safety. Decide for yourself, and never expose the tool UI on stream / in recordings.
</details>

<details>
<summary><b>How do I report a bug?</b></summary>

Open an [Issue](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/issues) with the two log files from the game folder (`hsr_log.txt` and `toolkit_trace.txt`) attached, plus: what you did, what you expected, what actually happened.
</details>

## 🛠️ Troubleshooting Quick Reference

| Symptom | First check |
|---|---|
| Double-click does nothing | Did your AV quarantine the exe? Check the quarantine |
| Game doesn't start | Run the launcher again and re-pick StarRail.exe |
| Injection failed | Make sure the game is fully closed, then run the launcher again |
| Everything dead | Did the game update? Confirm it's 4.7.0 CN |
| Panel looks broken | Press INSERT again; if persists, open an Issue with logs |

## ⚠️ Disclaimer

- **This tool is completely FREE. Reselling it in any form is strictly prohibited!** If you paid for it, you got scammed — report it on [Issues](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/issues) or contact the author immediately.
- Provided for learning, exchange and research purposes only. You bear all consequences of using it.
- Not affiliated with miHoYo / HoYoverse in any way. Not an official product.
- **CN server client only** — Global and all other servers are unsupported.
- Account risk applies; never expose the tool UI on stream / in recordings.
- Redistribution must credit the author: **漠郁 / Moyu ([MoyuLoveFirefly](https://github.com/MoyuLoveFirefly))**.

---

<div align="center">

中文版：[README.md](README.md)

**漠郁 · MoyuLoveFirefly · [github.com/MoyuLoveFirefly](https://github.com/MoyuLoveFirefly)**

</div>
