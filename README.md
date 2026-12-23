# Beneath the Hollow

A free first-person psychological horror game, made in Unreal Engine 5. **Chapters I–V.**

Evelyn Carter goes looking for her father's last research and follows it down: his abandoned lab in Paris, the
Catacombs, a sealed burial passage, a flooded 19th-century water works, and finally a research station that was
never meant to exist. Something down there listens. And it has learned voices.

> Headphones recommended. Contains darkness, a creature that hunts by sound, and themes of grief and loss.

## Download (free, no account needed)

| Platform | Download |
|---|---|
| **macOS** (Apple Silicon: M1, M2, M3, M4…; macOS 14 Sonoma or later) | [**BeneathTheHollow-0.5.2-mac.zip**](https://github.com/Alexwatson-de/beneath-the-hollow/releases/latest/download/BeneathTheHollow-0.5.2-mac.zip) |
| Windows | Not available yet (see below) |

All releases: <https://github.com/Alexwatson-de/beneath-the-hollow/releases> · also on itch.io: <https://dhruvbansal.itch.io/beneath-the-hollow>

## How to play on a Mac

1. Download the zip above and double-click it to unzip. You get a folder with **BeneathTheHollow.app** and a short
   *How to open on a Mac* note.
2. Drag **BeneathTheHollow.app** into your **Applications** folder.
3. Double-click it. The first time, macOS says it can't check the app for malicious software and won't open it,
   because the game is not signed through Apple's paid developer programme. Click **Done**, then:
   * open **System Settings → Privacy & Security**, scroll down to the message about *BeneathTheHollow*, and click
     **Open Anyway**. Confirm with your password or Touch ID;
   * double-click the app again and click **Open**. From then on it opens normally.

   *Alternative (Terminal):* `xattr -dr com.apple.quarantine /Applications/BeneathTheHollow.app`, then open it.

**Requirements:** a Mac with Apple Silicon, macOS 14 or later, 8 GB of memory, about 3 GB of free disk space. Intel
Macs are not supported.

## Windows

There is no Windows version yet. Unreal Engine can only build Windows games on a Windows PC, and this release was
made on a Mac. A Windows build is planned.

## Controls

Rebindable in **Settings → Controls**. Gamepads work too.

| Action | Keyboard / mouse | Gamepad |
|---|---|---|
| Move / look | WASD / mouse | Left / right stick |
| Interact | E | A / Cross |
| Flashlight | F | Y / Triangle |
| Reload battery | R | RB |
| Sprint | Left Shift | L3 |
| Crouch | Left Ctrl or C | B / Circle |
| Walk toggle | Left Alt | – |
| Journal | J | View / Share |
| Inventory | Tab or I | X / Square |
| Pause / back | Esc or P | Menu / Options |
| Skip dialogue (tap = next line, hold = whole conversation) | Space | LB |

The game saves at checkpoints. **Continue** in the main menu resumes from the last one; **Chapters** lets you replay
any chapter you have reached.

## Chapters

1. **The Last Research:** Daniel Carter's abandoned lab in Paris, then the night street.
2. **Beneath Paris:** the Catacombs, Luc Moreau and the ring gate.
3. **The Gate of Witnesses:** the sealed burial passage and the Listener.
4. **The Drowned Choir:** the flooded water works and the drowned chambers below.
5. **The Silent Archive:** SEUIL, the Foundation's abandoned research station, and the gate beneath it.

The story continues in Chapter 6 (in development).

## Known issues in 0.5.2

* Some large spaces in Chapter 5 (the observation chamber, the gate hall) are darker than intended; keep the torch on.
* Most Chapter 5 voice lines are temporary placeholder voices.
* Story photographs are placeholder images.

Please report problems in [Issues](https://github.com/Alexwatson-de/beneath-the-hollow/issues).

## Credits and licences

The game is free to play and share. Please don't sell it. Third-party assets are used under their licences; the full
list, with the CC BY 4.0 credit for every scanned model, is in [CREDITS.md](CREDITS.md) and in the game (Main menu →
Credits).

**AI-generated content:** the story photographs and the menu background are AI-generated placeholder images; most voice
lines are AI-generated (ElevenLabs, elevenlabs.io; Kokoro placeholders in Chapter 5).

Made with Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of
America and elsewhere.
