---
layout: default
title: Running The Grinch (2000) on an Apple Silicon Mac
date: 2026-12-18
categories: [gaming]
permalink: /running-the-grinch-on-apple-silicon.html
---

# Running The Grinch (2000) on an Apple Silicon Mac

**December 18, 2026**

This guide gets Konami's 2000 PC game *The Grinch* running on an Apple Silicon Mac in a centered 1024 x 768 window, played with a PS5 controller. It uses three free tools: Whisky to run Windows programs, DxWnd to get past the game's 16-bit color check, and JoyToKey to turn controller buttons into keyboard keys.

> **Recommendation:** This guide will get you set up with the PC version, but if you want to enjoy playing the game, download a Dreamcast copy of the game because that version has analog controls.

## What you need

| Item | What it does | Where to get it |
|---|---|---|
| Apple Silicon Mac | Runs everything |  |
| The Grinch (2000) PC, ripped copy | The game itself | Abandonware site; scan the `.exe` files at VirusTotal first |
| Homebrew | Installs Whisky | [brew.sh](https://brew.sh/) |
| Whisky community fork | Runs Windows programs on the Mac (Wine) | [github.com/frankea/Whisky](https://github.com/frankea/Whisky) |
| DxWnd | Fakes a 16-bit desktop and runs the game in a window | SourceForge; search for “DxWnd” |
| JoyToKey | Turns controller buttons into keyboard keys | [joytokey.net](https://joytokey.net/) |
| The Unarchiver (optional) | Opens `.rar` and `.7z` downloads | Mac App Store |
| PS5 controller (optional) | Paired to the Mac by Bluetooth or USB |  |

## Step 1: Install Homebrew and Whisky

1. Open Terminal and install Homebrew:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

   - When it finishes, run the “Next steps” lines it prints.
   - The Xcode Command Line Tools download takes 5 to 15 minutes and shows no progress bar. Let it run.
   - If macOS shows “Possible malware, Paste blocked,” type the command by hand or click **Paste Anyway**. It comes from `brew.sh`.

2. Install Whisky:

```sh
brew install --cask frankea/whisky/whisky
```

Use this exact name. The plain `whisky` cask installs the old, archived version.

3. Open Whisky. If it asks to install Rosetta, click **Install**.

## Step 2: Set up the bottle and game files

1. In Whisky, click **+** and create a bottle named `The Grinch`. Leave the bottle path at the default.
2. Click **Open C: Drive** and copy the game's `The Grinch` folder into `Program Files (x86)`. Programs placed there show up in Whisky's **Programs** list.
3. Click **Run...** and open `The Grinch` → `RegSetup.exe`. It adds the game's Windows settings in about a second. If it is still under **Running Processes** after 10 seconds, select it and click **Kill**.
4. Set the Windows versions:
   - **Bottle Configuration → Windows Version:** Windows 10. JoyToKey will not open on older versions.
   - **Wine Configuration → Applications → Add application:** pick `TheGrinch.exe` and set it to Windows XP.

If Whisky asks for access to your Mac's files while you browse the `Z:` drive, click **Don't Allow**. Everything you need is on the C: drive.

## Step 3: Set up DxWnd

DxWnd gets past the game's “set your desktop bit depth to 16bit” error. Wine cannot switch the Mac to 16-bit color, so DxWnd fakes it.

1. Download DxWnd and extract it on the Mac. For a `.rar` file, use The Unarchiver. Drag the extracted folder into the bottle's `Program Files (x86)` folder.
2. In Whisky, run `dxwnd.exe`.
3. Click **Edit → Add** and enter these settings:

| Tab | Setting | Value |
|---|---|---|
| Main | Path | `C:\Program Files (x86)\The Grinch\bin\TheGrinch.exe` |
| Main | Run in Window | On |
| Main | Position | Desktop center |
| Main | Window size | 1024 x 768 |
| Main | Early hook | On |
| Video | Initial virtual color setting | 16 BPP |
| Video | Screen resolution (W x H) | 1024 x 768 |
| Video | Window size & position | Locked size |
| GDI | GDI emulation | Scaled GDI calls |
| Mouse | Correct mouse position | On (default) |

4. Click **OK**, then **File → Save**. When you finish playing, close DxWnd with **File → Exit** and click **Yes** to save. If Wine closes first, the Grinch entry is lost and has to be added again.

## Step 4: Set the in-game resolution

In the game's main menu, open **Configuration** and set the resolution to 1024 x 768, the same size as the DxWnd window.

The menus always run at 640 x 480 and are scaled up to fill the window. Gameplay runs at 1024 x 768. If the game's resolution and the DxWnd window size differ, gameplay sits in a corner with white around it.

In the menus, the mouse can land slightly off target. Use the arrow keys and Enter, or the D-pad and ✕, instead.

## Step 5: Set up the PS5 controller

The game only understands keyboard keys, so JoyToKey turns each controller button into a key.

1. Download JoyToKey and copy its folder into the bottle's `Program Files (x86)` folder.
2. In Whisky, run `JoyToKey.exe`. The bottle must be on Windows 10.
3. Press a controller button and its row lights up. Double-click the row, set the key, and click **OK**. JoyToKey saves each change automatically.
4. Keys like Tab and F1 cannot be typed into the box. Pick them under **Assign special key codes**, then click **Assign**.
5. Leave **Auto Repeat** off on every button.

| PS5 button | Key | Action |
|---|---|---|
| Left stick + D-pad | Arrow keys | Move and aim |
| ✕ | D | Jump; jump again in the air to pancake |
| ◻ | F | Bad breath |
| △ | S | Sneak |
| ○ | A | Use gadget |
| R1 | R | First-person view / Slime Shooter |
| L1 | E | Pick gadget |
| L2 | Q | Camera left |
| R2 | W | Camera right |
| Touchpad | Tab | Switch to Max |
| Options | F1 | Pause / Grinch Book |
| Share, right stick, L3, R3, PS | None | Cleared |

Share and the right stick stay cleared because the game also reads the controller directly, and they make the Grinch jump. The readme lists Esc for pause, but F1 is the key that works here. If the arrow keys don't register, assign the “for DirectInput” versions instead.

## Every time you play

1. Open Whisky and click the **The Grinch** bottle.
2. Run JoyToKey and leave it open.
3. Run `dxwnd.exe`, right-click **The Grinch**, and choose **Run**.
4. Click once inside the game window so it has focus.
5. When you're done, quit the game, then close DxWnd with **File → Exit**.

Always start the game from DxWnd. Launching `TheGrinch.exe` straight from Whisky brings back the 16-bit error.

## Troubleshooting

| Problem | Fix |
|---|---|
| “You must set your desktop bit depth to 16bit” | Start the game from DxWnd, verify **Video → Initial virtual color setting** is 16 BPP, and verify `TheGrinch.exe` is set to Windows XP. |
| Game in a corner, rest of the window white | Match the DxWnd window size to the in-game resolution and set GDI emulation to **Scaled GDI calls**. |
| Gameplay window drifts off to the side | Set **Video → Window size & position** to **Locked size** and **Main → Position** to **Desktop center**. |
| The Grinch entry is gone from DxWnd | Wine closed before DxWnd saved. Add it again, then choose **File → Save**. |
| JoyToKey: “doesn't support the version of Windows you're running” | Set **Wine Configuration → Applications → Default Settings** to Windows 10. |
| Mouse clicks miss in the menus | Use the arrow keys and Enter, or the D-pad and ✕. |
| Aiming is too twitchy | Tap the D-pad to aim. Optionally, set Auto Repeat to about 6 per second on the D-pad directions. |
| “Large Clipboard Content” pop-up | Click **Clear Clipboard**. A big copied image can freeze the game. |
| DxWnd says the clipboard is open | Click **OK** and carry on, or open DxWnd before JoyToKey. |

**Known issue:** cutscene voices can stop playing. The music slider appears to control voices too. Turn music back up and restart the game. This one isn't fully solved yet.
