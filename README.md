# MouseGestureL — Personal Configuration

My personal configuration files for [MouseGestureL.ahk](http://pyonkichi.g1.xrea.com/mglahk.html), a mouse gesture script for Windows that runs on AutoHotkey.

This repository contains **only my settings** — not MouseGestureL itself. It serves as a backup of my setup and a way to restore the same gestures on a new PC.

## Files

| File | Description |
| --- | --- |
| `MG_Config.ahk` | Generated AutoHotkey configuration: global settings, target definitions, and the gesture actions MouseGestureL actually executes. |
| `MouseGestureL.ini` | Settings file used by the MouseGestureL configuration dialog (`IniFileVersion=1.41`). Editing settings in the dialog and pressing OK regenerates `MG_Config.ahk` from this file. |

## Requirements

- Windows
- MouseGestureL.ahk 1.41
- AutoHotkey (Unicode version, v1) — or run `Setup.vbs` bundled with MouseGestureL if AutoHotkey is not installed

## Setup

1. Download and extract MouseGestureL.ahk from the [official site](http://pyonkichi.g1.xrea.com/mglahk.html).
2. Copy `MG_Config.ahk` and `MouseGestureL.ini` from this repository into the MouseGestureL folder, replacing the existing files. Back up the originals first if you have your own settings.
3. Launch `MouseGestureL.ahk` (or `MouseGestureL.exe` once it has been generated).
4. Press `F1` while MouseGestureL is running to check the gesture list, or `Esc` to cancel a gesture in progress.

## How the gestures work

Hold the **right mouse button (RB)** and move the mouse; the gesture fires when you release the button. The wheel and middle button can also be used as sub-triggers while holding RB.

- 4-direction gestures only (`8Dir=0`), maximum gesture length: 6 strokes, recognition threshold: 30 px (`Threshold=30`)
- Context menu is suppressed while gesturing (`PrvntCtxtMenu=1`)
- Gesture navigation hints are enabled; the gesture trail and logs are disabled

### Targets

Gestures apply by default everywhere, with these target groups defined:

- **ブラウザー (Browser)** — Internet Explorer, Microsoft Edge, Chrome, Firefox
- **エクスプローラー (Explorer)** — Explorer windows and the desktop (`CabinetWClass`, `ExploreWClass`, `Progman`, `WorkerW`)
- **アイコン (Icon)** — the Explorer icon / tree-list area, where gestures are cancelled instead of executed

## Gesture list

All gestures below start with the right button (RB). Directions are the mouse movement while holding it.

| Gesture | Action | Shortcut sent |
| --- | --- | --- |
| RB (no movement) | Activate window under the pointer | — |
| RB ← | Previous tab | `Ctrl+Shift+Tab` |
| RB → | Next tab | `Ctrl+Tab` |
| RB ↑ | Top of page | `Ctrl+Home` |
| RB ↓ | Bottom of page | `Ctrl+End` |
| RB ←↑ | Zoom in | `Ctrl+Shift++` |
| RB ←↓ | Zoom out | `Ctrl+-` |
| RB →↑ | Task View | `Win+Tab` |
| RB →↓ | Reload | `Ctrl+R` |
| RB ↑← | New tab | `Ctrl+T` |
| RB ↑→ | Restore closed tab | `Ctrl+Shift+T` |
| RB ↓← | Copy | `Ctrl+C` |
| RB ↓→ | Paste | `Ctrl+V` |
| RB →← | Back | `Alt+Left` |
| RB ↓↑ | Search on page | `Ctrl+F` |
| RB ↑↓ | Close tab / window | `Ctrl+W` |
| RB ←→ | Forward | `Alt+Right` |
| RB + Wheel Up | Previous tab | `Ctrl+Shift+G` |
| RB + Wheel Down | Next tab | `Ctrl+G` |
| RB + Middle Button | Enter | `Enter` |

Over the Explorer icon area, a plain RB gesture is cancelled instead of activating the window.

## Notes

- This is a personal backup. The gestures are tuned for browser-style tab navigation, so several actions (tab switching, zoom, Back/Forward) only make sense in apps that support those shortcuts.
- MouseGestureL.ahk itself is © lukewarm and Pyonkichi and is distributed under the GPL. This repository only contains my own configuration values.
