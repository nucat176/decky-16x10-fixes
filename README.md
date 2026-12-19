# 16:10 Fixes

`16:10 Fixes` is a Decky Loader plugin for SteamOS.

GitHub repo:

- [https://github.com/nucat176/decky-16x10-fixes](https://github.com/nucat176/decky-16x10-fixes)

Latest release downloads:

- [https://github.com/nucat176/decky-16x10-fixes/releases](https://github.com/nucat176/decky-16x10-fixes/releases)

Its job is simple:

- scan your installed Steam games
- look for games that have a known 16:10 fix
- install that fix from inside Game Mode
- apply a safe preset so you do not need to move files around by hand

This release is intentionally curated and cautious.

Right now it supports:

- `Dragon Quest VII Reimagined`
- `Final Fantasy VII Remake Intergrade`
- `Final Fantasy XVI`
- `Monster Hunter Stories 3: Twisted Reflection`
- `Onimusha: Way of the Sword`
- `Octopath Traveler`
- `Octopath Traveler II`
- `Persona 3 Reload`
- `Scarlet Nexus`
- `Soul Hackers 2`
- `Tales of Arise`
- `Yakuza: Like a Dragon`

The long-term goal is still a broader library scanner, but every supported title should have a real, tested install flow.

An experimental `Final Fantasy Resonance` profile is also available for Legion Go 2 testing at
`1920x1200`. Its SteamOS gameplay, HUD and cutscene behavior still need on-device verification.

## What This Plugin Does

When you install a supported game from the plugin, it will:

1. Find the game install folder in your Steam library.
2. Download the matching fix from its upstream project.
3. Copy the fix files into the game folder.
4. Patch the fix configuration with a safe preset.
5. Try to add the required Proton launch option automatically.

Current launch options by game:

```text
Final Fantasy Resonance (Experimental)
WINEDLLOVERRIDES="winmm=n,b" %command%

Dragon Quest VII Reimagined
WINEDLLOVERRIDES="dsound=n,b" %command%

Final Fantasy VII Remake Intergrade
WINEDLLOVERRIDES="dsound=n,b" %command%

Monster Hunter Stories 3: Twisted Reflection
WINEDLLOVERRIDES="dinput8.dll=n,b" %command%

Onimusha: Way of the Sword
WINEDLLOVERRIDES="dinput8.dll=n,b" %command%

Octopath Traveler
WINEDLLOVERRIDES="d3d11.dll=n,b" %command%

Octopath Traveler II
WINEDLLOVERRIDES="dsound=n,b" %command%

Final Fantasy XVI
WINEDLLOVERRIDES="dinput8=n,b" %command%

Persona 3 Reload
WINEDLLOVERRIDES="dsound=n,b" %command%

Scarlet Nexus
WINEDLLOVERRIDES="dxgi=n,b" %command%

Soul Hackers 2
WINEDLLOVERRIDES="winhttp=n,b" %command%

Tales of Arise
WINEDLLOVERRIDES="winmm=n,b" %command%

Yakuza: Like a Dragon
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

## Important Caveats

This is not a universal "force any game to 16:10" tool yet.

Please keep these expectations in mind:

- Some games only fix gameplay and still have odd cutscenes or overlays.
- Final Fantasy Resonance pins the full-game fix v0.3.0 and disables HUD constraining to avoid its reported battle-transition crash. The test profile does not force a render resolution or mark HUD/movie behavior as verified.
- Dragon Quest VII Reimagined can disable in-engine cutscene letterboxing, but this plugin does not mark pre-rendered movie playback as fixed.
- FF7 is much better with the fix installed, but some transitions can still look wrong.
- FF16 is demanding, so higher internal resolutions can cost a lot of performance on handhelds.
- Monster Hunter Stories 3 support uses REFramework's base aspect-ratio fix and does not install separate UI Lua mods.
- Onimusha support pins a specific REFramework nightly; HUD, menu, prompt, and cutscene correction remain explicitly unverified.
- The two Octopath fixes keep the HUD centered to 16:9 by design.
- Persona 3 Reload can still have screen fades and transitions that do not span the full screen.
- Scarlet Nexus offers `1280x800` and `1920x1200` presets. The dimmed background behind pop-up messages still covers the center 16:9 area.
- Soul Hackers 2 uses BepInEx, so its first launch after install can take longer than the ASI-based fixes.
- Tales of Arise sets a 16:10 gameplay aspect ratio. Select a 16:10 resolution in Steam or in the game, such as 1280x800 or 1920x1200. HUD and cutscene behavior still need on-device verification.
- Yakuza: Like a Dragon support uses DragonTweak to remove cutscene/dialog pillarboxing and letterboxing, but this plugin does not mark HUD or movie playback as fixed.
- This plugin only manages games that are explicitly in its curated catalog.
- The first release is meant for single-player use cases like FF7, not competitive anti-cheat games.

## Super Simple Install For Normal Users

This is the path a normal Steam Deck owner should use once you package a release zip.

### Step 1: Install Decky Loader

If Decky Loader is not already installed on your Steam Deck, install it first:

- Decky Loader project: [https://github.com/SteamDeckHomebrew/decky-loader](https://github.com/SteamDeckHomebrew/decky-loader)

### Step 2: Download The Plugin Zip

Download the release zip for this plugin to your SteamOS handheld.

The easiest place to get it is the GitHub Releases page:

- [https://github.com/nucat176/decky-16x10-fixes/releases](https://github.com/nucat176/decky-16x10-fixes/releases)

The file should be something like:

```text
16x10-fixes.zip
```

### Step 3: Turn On Decky Developer Mode

On your Steam Deck in Game Mode:

1. Open the `...` quick menu.
2. Open the `Decky` tab.
3. Open the small settings/cog icon in Decky.
4. Turn on `Developer Mode`.

### Step 4: Install The Zip In Decky

Still in Game Mode:

1. Open the Decky tab again.
2. Open the `Developer` section.
3. Choose `Install Plugin from ZIP`.
4. Pick the `16x10-fixes.zip` file you downloaded.

After that, the plugin should appear in your Decky plugin list as `16:10 Fixes`.

## Super Simple Use Instructions

Once the plugin is installed:

1. Make sure one of the supported games is already installed through Steam.
2. Open the `16:10 Fixes` plugin from Decky.
3. Press `Rescan`.
4. Select the game you want to fix.
5. Press `Install Fix` to use the current display resolution.
6. If the game offers fixed resolution profiles, choose one instead when you want that exact render size.
7. Wait for the install to finish.
8. Launch the game normally from Steam.

That is it.

The plugin will handle the file install, apply the curated preset, and try to add the required Proton launch option for you.
If SteamOS refuses the automatic launch-option update, use the `Copy Launch Option`
button in the game's `Technical Details` panel and paste it into Steam `Properties` → `Launch Options`.

## Testing Final Fantasy Resonance on Legion Go 2

1. Close the game, install this plugin ZIP through Decky, and press `Rescan`.
2. Select `Final Fantasy Resonance (Experimental)` and press `Install Fix`.
3. Select `1920x1200` in Steam/game display settings. This profile uses the selected resolution;
   it does not add a custom resolution to the game's settings.
4. Confirm the launch option is `WINEDLLOVERRIDES="winmm=n,b" %command%`. If it was not applied,
   copy it from `Advanced` into the game's Steam launch options.
5. Check exploration, multiple battle transitions, HUD edges, menus and cutscenes. Pre-rendered
   movies intentionally retain the upstream 16:9 correction and may have black bars.

The profile explicitly sets `[hud] enable = false` in
`FFRS/Binaries/Win64/scripts/final_fantasy_resonance_fix.toml`. Reinstalling reapplies that setting.
Use `Uninstall fix` to remove the managed files and restore files backed up during installation.

## Debug Mode

If install still fails:

1. Turn on `Debug Mode` in the plugin.
2. Try `Install Automatically` again.
3. The plugin will show a traceback on screen in a `Last Debug Report` section.
4. Take a photo of that screen and send it over.

## If Something Goes Wrong

Try these steps in order:

1. Open the plugin and run the scan again.
2. Reinstall the same profile once.
3. If the plugin says the install needs repair, run the install again.
4. If you still have trouble, use `Uninstall Managed Fix` and then install the profile again.

## Build From Source

If you are testing this repo before a packaged release exists, use these steps.

### Requirements

- `pnpm`
- `Node.js`
- a Steam Deck with Decky Loader installed

### Build

From the project folder:

```bash
pnpm install
pnpm build
```

If you want a Decky-ready zip from this repo, run:

```bash
pnpm package
```

That creates:

```text
release/16x10-fixes.zip
```

### Copy To Your Steam Deck Plugin Folder

Copy this project folder to your Decky plugins directory on the Steam Deck:

```text
~/homebrew/plugins/16x10-fixes
```

The folder should contain at least:

- `dist/`
- `main.py`
- `plugin.json`
- `package.json`
- `defaults/catalog.json`

Then restart Decky Loader or reboot the Steam Deck.

## Files The Plugin Currently Manages

For `Final Fantasy Resonance (Experimental)`:

- `FFRS/Binaries/Win64/winmm.dll`
- `FFRS/Binaries/Win64/scripts/final_fantasy_resonance_fix.asi`
- `FFRS/Binaries/Win64/scripts/final_fantasy_resonance_fix.toml`
- `FFRS/Binaries/Win64/LICENSES`

For `Dragon Quest VII Reimagined`:

- `DQ7R/Binaries/Win64/dsound.dll`
- `DQ7R/Binaries/Win64/DQ7RFix.asi`
- `DQ7R/Binaries/Win64/DQ7RFix.ini`

For `Final Fantasy VII Remake Intergrade`:

- `End/Binaries/Win64/dsound.dll`
- `End/Binaries/Win64/FF7RemakeFix.asi`
- `End/Binaries/Win64/FF7RemakeFix.ini`
- `End/Binaries/Win64/UltimateASILoader_LICENSE.md`

For `Octopath Traveler`:

- `Octopath_Traveler/Binaries/Win64/d3d11.dll`
- `Octopath_Traveler/Binaries/Win64/OctopathFix.asi`
- `Octopath_Traveler/Binaries/Win64/OctopathFix.ini`

For `Octopath Traveler II`:

- `Octopath_Traveler2/Binaries/Win64/dsound.dll`
- `Octopath_Traveler2/Binaries/Win64/Octopath2Fix.asi`
- `Octopath_Traveler2/Binaries/Win64/Octopath2Fix.ini`
- `Octopath_Traveler2/Binaries/Win64/UltimateASILoader_LICENSE.md`

For `Final Fantasy XVI`:

- `dinput8.dll`
- `FFXVIFix.asi`
- `FFXVIFix.ini`

Final Fantasy XVI also offers fixed `1280x800` and `1440x900` profiles. These profiles add the
chosen size to the game's windowed resolution list; select that resolution in the game's display
settings after installing the profile.

For `Monster Hunter Stories 3: Twisted Reflection`:

- `dinput8.dll`
- `re2_fw_config.txt`

For `Onimusha: Way of the Sword`:

- `dinput8.dll`
- `re2_fw_config.txt`

For `Soul Hackers 2`:

- `winhttp.dll`
- `doorstop_config.ini`
- `BepInEx/`
- `dotnet/`
- `BepInEx/config/SoulHackers2Fix.cfg`

For `Persona 3 Reload`:

- `P3R/Binaries/Win64/dsound.dll`
- `P3R/Binaries/Win64/P3RFix.asi`
- `P3R/Binaries/Win64/P3RFix.ini`

For `Scarlet Nexus`:

- `ScarletNexus/Binaries/Win64/dxgi.dll`
- `ScarletNexus/Binaries/Win64/ScarletNexus_ARFix.asi`
- `ScarletNexus/Binaries/Win64/ScarletNexus_ARFix.ini`
- `ScarletNexus/Binaries/Win64/LICENSE-Ultimate-ASI-Loader.txt`

For `Tales of Arise`:

- `Arise/Binaries/Win64/winmm.dll`
- `Arise/Binaries/Win64/ToA_ARFix_TLin.asi`
- `Arise/Binaries/Win64/ToA_ARFix.ini`
- `Arise/Binaries/Win64/LICENSE-Ultimate-ASI-Loader.txt`

For `Yakuza: Like a Dragon`:

- `runtime/media/dinput8.dll`
- `runtime/media/DragonTweak.asi`
- `runtime/media/DragonTweak.ini`

## Current Scope

This first version is intentionally narrow:

- one curated catalog file
- twelve supported titles
- one experimental Final Fantasy Resonance test profile
- scan, install, reinstall, and uninstall support
- beginner-friendly workflow in Game Mode

That is on purpose.

The product only gets more useful if users can trust that "supported" really means supported.

## Credits

- Decky Loader: [https://github.com/SteamDeckHomebrew/decky-loader](https://github.com/SteamDeckHomebrew/decky-loader)
- DragonTweak by Lyall: [https://codeberg.org/Lyall/DragonTweak](https://codeberg.org/Lyall/DragonTweak)
- DQ7RFix by Lyall: [https://codeberg.org/Lyall/DQ7RFix](https://codeberg.org/Lyall/DQ7RFix)
- FF7RemakeFix by Lyall: [https://github.com/Lyall/FF7RemakeFix](https://github.com/Lyall/FF7RemakeFix)
- FFXVIFix by Lyall: [https://codeberg.org/Lyall/FFXVIFix](https://codeberg.org/Lyall/FFXVIFix)
- Final Fantasy Resonance Fix by PolarWizard: [https://github.com/PolarWizard/final-fantasy-resonance-fix](https://github.com/PolarWizard/final-fantasy-resonance-fix)
- OctopathFix by Lyall: [https://github.com/Lyall/OctopathFix](https://github.com/Lyall/OctopathFix)
- Octopath2Fix by Lyall: [https://github.com/Lyall/Octopath2Fix](https://github.com/Lyall/Octopath2Fix)
- P3RFix by Lyall: [https://codeberg.org/Lyall/P3RFix](https://codeberg.org/Lyall/P3RFix)
- REFramework by praydog: [https://github.com/praydog/REFramework](https://github.com/praydog/REFramework)
- [Scarlet Nexus Any Aspect Ratio by TLin-Y](https://github.com/TLin-Y/SteamAnyAspectRatioMods/tree/c624d671b696e5a4269b1dbca8fd96a83fdace2f/SCARLET%20NEXUS)
- SoulHackers2Fix by Lyall: [https://codeberg.org/Lyall/SoulHackers2Fix](https://codeberg.org/Lyall/SoulHackers2Fix)
- [Tales of Arise Any Aspect Ratio by TLin-Y](https://github.com/TLin-Y/SteamAnyAspectRatioMods/tree/d7c2660180e429a37244fdd3d866e2daf8bc2bb1/Tales%20of%20Arise)
