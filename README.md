# PalPlay

**Your shows and music, always on top.** PalPlay is one small window for video and Spotify that stays in front while you game, work or chill. It runs on Windows 10 (version 2004 or later) and Windows 11, 64 bit.

![PalPlay artwork](img/palplay-art.jpg)

It opens your streaming services, shows 2, 3 or 4 things at once, plays your own music and videos, shows who's live on Twitch, finds gaming news, free games and deals, and comes in four skins with matching wallpapers. Discord opens inside it, and your voice call stays on while you use other pages.

## Download

Get it from the [PalPlay page](https://grizzlebox.github.io/PalPlay/). Updates and add-ons are posted there too.

1. Download the zip, right click it and choose **Extract All**.
2. Open **PalPlay.exe**. There's no installer.

## Why Windows may show a warning

The first time you open PalPlay, you may see a blue box that says **"Windows protected your PC"** and lists an unknown publisher.

**Why it shows up.** Windows shows this for apps it doesn't recognize. PalPlay is new, and it isn't signed. Signing means paying for a certificate that puts a verified name on the app. Without one, Windows can't tell you who made it.

**What it means.** The warning doesn't mean Windows found a virus. It doesn't prove the app is safe either. It means Windows doesn't know, so the choice is yours.

**What to do.** If you downloaded PalPlay from the [PalPlay page](https://grizzlebox.github.io/PalPlay/) or this repository's [Releases](https://github.com/Grizzlebox/PalPlay/releases) and want to run it, click **More info**, then **Run anyway**. If your copy came from anywhere else, delete it and get it from here.

Don't click past this warning for apps you don't trust.

**Check your copy.** The PalPlay page lists a code for the main download, under "How do I check my download is the real one?" In PowerShell, open the folder with the zip and run:

```powershell
Get-FileHash PalPlay-app.zip
```

If the two codes don't match, don't open the file.

## Good to know

- You need your own accounts for Netflix, Hulu, Disney+ and Crunchyroll. Some copy protected videos may not play.
- Signing in to Google and YouTube works, though Google may still refuse it for some people. If that happens, or you would rather not sign in inside an app, use your normal browser.
- Your history and sign ins stay on your PC. The gear menu can erase them.
- Read the [Terms of Use](https://grizzlebox.github.io/PalPlay/terms.html) and the [Privacy Policy](https://grizzlebox.github.io/PalPlay/privacy.html).

## Something not working?

Ask on [Discord](https://discord.gg/H53y3tXms6), or [open an issue](https://github.com/Grizzlebox/PalPlay/issues) and say what you did, what happened and which version you have. The gear menu shows the version. Issues are public, so leave out passwords and account details.

PalPlay is an independent project. It isn't made or endorsed by Netflix, Hulu, Disney, Crunchyroll, Google, Twitch, Kick, Discord, Spotify, PC Gamer, GamesRadar+, Game Informer, Wowhead or any other service or site named here. Their names belong to them.

## Copyright

© 2026 Grizzlebox. All rights reserved. Please don't copy or reuse the PalPlay app, artwork or page without permission. The fonts have [their own license](fonts/LICENSE.txt).
