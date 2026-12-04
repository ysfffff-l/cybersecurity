# AMAN · Last Access

A first-person cybersecurity investigation game that runs in the browser.

An abandoned research office. The lead security engineer, Y. Mansour, is missing, records have been altered, and you have temporary access. Search the room, read what was left behind and work through the evidence at the terminal.

> *"Someone entered the system using credentials that should never have existed. The evidence is still here. Find it before the last access disappears."*

## Features

- **3D exploration** of Lab 214, with documents, locks, drawers and hidden objects
- **In-game terminal** with a simulated, read-only file system and fill-in-the-blank tasks
- **Four missions** covering real investigation techniques
- **A second era, 2006**, with an archive hall, technology display holders and a quiz-locked vault door
- **Disc archive** hidden in the evidence boxes
- **Notebook, inventory and step-by-step hints**
- **Automatic saving** in your browser

## Missions

| # | Mission | You practise |
|---|---|---|
| 1 | Digital Forensics | Filtering logs, recovering files, verifying SHA-256 hashes |
| 2 | Cryptography | Base64, Caesar cipher, passphrases |
| 3 | Network Analysis | Reading captures, spotting data exfiltration |
| 4 | The Lost Year | Fixing monitoring scripts, then investigating the 2006 archive |

## How to play

1. Download `AMAN_Last_Access_v23.html`.
2. Open it in a desktop browser such as Chrome or Firefox.
3. Click **Begin**.

There is nothing to install or build. You need an internet connection, because the game loads [Three.js](https://threejs.org/) r128 from cdnjs and its font from Google Fonts.

## Controls

| Action | Input |
|---|---|
| Look around | Mouse |
| Walk | `W` `A` `S` `D` (`Z` `Q` `S` `D` on AZERTY) |
| Walk forward and back / turn | `↑` `↓` / `←` `→` |
| Inspect or use | Click or `E` |
| Select an inventory item | `1` to `5` |
| Free the mouse or close a screen | `Esc` |

The buttons at the top right open the notebook, give a hint, toggle fullscreen and sound, and pause the game.

**Stuck?** Press **?** again for a closer hint.

## Built with

- HTML, CSS and JavaScript in a single file
- Three.js for the 3D scene
- Canvas-drawn textures and synthesised sound

## Safety note

The terminal is a simulation. It only accepts a fixed set of commands, never runs real code and never touches your computer or network. All people, accounts, addresses and incidents are fictional.

## Status

In development. Game logic has been checked in a headless browser with a stand-in for the 3D engine. The 3D scene of the latest version still needs a visual playtest.
