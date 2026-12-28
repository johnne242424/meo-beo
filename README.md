# Cat Cursor

Your mouse pointer, replaced by a little cat that runs after your mouse. Or a fox. Or a bunny.

![Characters running and talking](docs/demo.gif)

**[Download for Windows](https://github.com/johnne242424/meo-beo/releases/latest/download/Cat-Cursor-Windows.zip)** · Windows 10 or 11 (zip)

**[Download for Windows](https://github.com/johnne242424/meo-beo/releases/download/v1.1.0/Cat.Cursor.exe)** •Windows 10 or 11 (exe)(Download this; there’s no need to extract any files—just click to download and install.)
## Install on Windows

1. Download the zip, right-click it and choose **Extract All**.
2. Open **Cat Cursor.exe**. Windows may show a SmartScreen warning because the executable is unsigned. Click **More info > Run anyway**.

There is nothing else to install. The cat's icon sits next to the clock, and Control-Alt-Shift-C turns it on or off. To remove the app, quit it from that icon and delete the file.

or **Click this** to start the automatic download.

## Install on a Mac

1. Run `./build.sh` to build the app, zip it, and install it in `~/Applications` (requires Xcode Command Line Tools).
2. Open it. If macOS blocks it the first time, go to **System Settings > Privacy & Security**, scroll down, and click **Open Anyway**.

## Turning it off

The app asks for no permissions and never goes online. On Windows, press Control-Alt-Shift-C or use the tray icon. On a Mac, press Control-Option-Command-C or use its menu bar icon. Quitting brings your normal arrow back.

## What it does

![Every reaction](docs/reactions.png)

Clicks, scrolling, purring and dizzy falls have soft sound effects, and each animal has its own voice. Open the **Sound** button at the top of the window to toggle **Sound effects**, turn off **Click sounds** on their own, or adjust the volume. The same switches are in the tray menu and the **Cursor** tab.

![Sound settings menu](docs/sound-settings.png)

It also has a ball of yarn you can throw around the screen from the tray menu.

## Toys

![Batting yarn, stalking a wind-up mouse, swatting a feather, hugging a plush fish](docs/toys.png)

Leave the mouse alone for a few seconds and your cat starts to play. Pick its toy in the **Cursor** tab: a ball of yarn, a wind-up mouse, a feather, a plush fish, a surprise, or nothing.

## 12 characters

![The built-in characters](docs/characters.png)

## 6 superheroes (Mac only for now)

![Voltpaw, Emberfox, Frostbun, Bouldor, Duskclaw and Novahound](docs/heroes.png)

Move fast or click to see their powers: lightning, fire, ice, earthquakes, shadow smoke and stars. They're at the end of the **Styles** row. You can also give a cape, a hero suit or a power to your own characters.

## Your language

English, Tiếng Việt, 简体中文, Français, 日本語 and Español. The app follows your computer, and the speech bubble at the top of its window changes it.

Yours isn't there? Click the speech bubble, then **Create a language…**. You get a small text file to translate, and **Add a language…** puts it in the app right away. To share it with everyone, see [how to translate](Languages/README.md).

## Make your own

Change the colours, pattern, eyes, ears, tail and accessories, use any emoji or your own picture, or press **Surprise me**.

The settings come in two designs, soft green yarn and golden cat parts. Switch between them at the top of the window.

![The settings in both designs](docs/make-your-own.png)

## Build it yourself

The Windows version is in `windows/` (C#, no extra packages). `dotnet build windows` makes it on a Windows PC, and GitHub Actions builds and tests every change.

On a Mac, `./build.sh` builds the app. Your own styles are saved in `~/Library/Application Support/Cat Cursor/styles.json`. `CATCURSOR_DIR=$(mktemp -d) "build/Cat Cursor.app/Contents/MacOS/CatCursor" --logictest` runs the checks without moving your pointer.

| File | What's in it |
|---|---|
| `Pose.swift` | The moves |
| `Rig.swift` | The bones |
| `Renderer.swift` | The GPU drawing |
| `Follower.swift` | Reactions to the mouse |
| `Style.swift` | The built-in characters |
| `Powers.swift` | The superheroes' powers |
| `Toys.swift` | The toys, and how they are played with |
| `Play.swift` | The two designs of the settings, and the Mac menu |
| `Lang.swift` | Languages, with one file each in `Languages/` |
