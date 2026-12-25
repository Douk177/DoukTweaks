# DoukTweaks

![DoukTweaks logo](logo.png)

Changes Windows settings that are hard to find: power plan, game settings, visual effects, ads, tracking, taskbar, File Explorer, startup programs, DNS. For 64-bit Windows 10 and 11.

![DoukTweaks, Performance page](screenshot.png)

[Download the newest version](https://github.com/Douk177/douktweaks/releases/latest)

| File | For |
|---|---|
| `DoukTweaks-setup.exe` | Most people. Installs, and uninstalls from Windows Settings. |
| `DoukTweaks-portable.exe` | Running it without installing. |
| `DoukTweaks-small.zip` | A small download, if you already have the .NET 10 Desktop Runtime. |

## Pro

All tweaks, Laptop Mode, Sens Finder, cleanup, startup, network and undo are free. A Pro key also unlocks:

- **Profiles**: Gaming, Laptop, Balanced and Privacy with one click, and save your own
- **Game Booster**: one click, or automatic when a game starts
- **Live Monitor**: graphs and the busiest programs
- **App Installer**: install and update popular programs together

Pro is not for sale. Keys are only given away: [join the Discord](https://discord.gg/5nke7jFHm2) and watch the giveaways channel.

Already have a key? Open Settings > DoukTweaks Pro in the app. The key is checked on your PC and nothing is sent.

## Sens Finder

Finds your mouse sensitivity for Fortnite, CS2, VALORANT and Rainbow Six Siege. You hit targets for about 3 minutes while the mouse speed changes, and it learns from your shots which speed suits you. It does not touch the games, and it runs only on your PC.

## What to know before you run it

- **It asks for administrator rights.** The settings it changes belong to the whole PC.
- **Windows may show "Windows protected your PC".** The program is not signed, because a certificate costs money every year. You can compare the SHA-256 of your download with the one in `update.json` next to the release.
- **You see every change first.** "Details" under each option lists the exact registry values, services or power settings.
- **You can undo.** The old value is saved before each change; History puts it back. Deleted files and removed apps are the exception.
- **It does not touch Defender or Windows Update.** One option, memory integrity, does weaken protection. It is marked High risk and needs an extra confirmation.
- **It does not collect data.** It goes online to look for updates here on GitHub (you can turn that off), and when you use the ping test, the DNS test or the app installer.

## What it will not do

It cannot make an old PC new. Most options remove background work, animations or ads. Expect a tidier Windows and maybe slightly steadier games, not double the frame rate.

## Something is wrong?

Undo the change in History, then [open an issue](https://github.com/Douk177/douktweaks/issues). Attach the log from Settings > Open log folder.
