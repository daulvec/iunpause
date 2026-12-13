---
layout: default
title: Optional Mods
parent: Fashionista RTX
nav_order: 3
---

# {{ page.title }}

[Previous: Fashion](/FashionistaRTX/Fashion.html){: .btn .btn-purple }
[Next: Controls](/FashionistaRTX/Controls.html){: .btn .btn-purple }
{: .text-center }

{: .caution}
> The only extra mods you should enable are the ones under **Optional Mods** in MO2, and **RTX AMD Settings** if you have an AMD card. Don't add CaineLight, ReShade or an ENB: they fight with RTX Remix over `d3d9.dll`.

Like the main list, most options are changed in game instead of by switching mods on and off in MO2. This page covers what is still optional in the RTX list and where each setting lives.

## RTX AMD Settings (disabled)

Ray tracing crashes the game on AMD cards. **RTX AMD Settings** swaps in a Remix `user.conf` with ray tracing turned off and a lower preset, so the game runs on AMD. Enable it if you have an AMD card, and leave it off on Nvidia. See [Common Issues](/FashionistaRTX/CommonIssues.html#the-game-crashes-on-an-amd-card).

## Companion Mod - BLSE

### Fashionista Companions (disabled)

The Companion Mod Core Edition companion system, ported to run on top of the Unofficial Patch through BLSE. It is companions only, with no Companion Quest content, and it does not replace any Unofficial Patch files.

- 17 recruitable companions
- Send companions to your haven, dismiss them, and pose them there
- Press **Y** to call your party back to you

Enable **both** mods to use it: **Fashionista Companions - BLSE** and **Fashionista Companions - CM Files**.

{: .important}
> Fashionista Companions needs a **new game**. The companions are only added to maps the game has not loaded yet, so an existing save will not have them.

## Gameplay

### CainePad - Native Controller Support (disabled)

Controller support for gameplay, menus, dialogue, the character sheet and computers. Enable it if you play with a controller. Click both sticks (**LS + RS**) to open its settings and change the buttons. A note in the lower right of the main menu names the controller it found. The buttons are on the [Controls](/FashionistaRTX/Controls.html#controller-cainepad) page.

### Interactive Lockpicking (disabled)

Skyrim-style lockpicking with a 3D lock. It is a big change to how the game plays, so it is off by default. See [the Fashionista page](/Fashionista/OptionalMods.html#interactive-lockpicking-disabled) for how it works.

### Identity - Non-Binary Flavor Mod (disabled)

More options for your character at character creation. It is off because of compatibility and bug issues, but the game should work with it if you want to use it.

### Melee Combat Overhaul (enabled)

Faster, punchier melee in the spirit of Bloodlines 2. Your swings are 30% faster and chain into combos, enemies no longer stunlock you, swings pull you toward your target and hit the enemies around it, and kills get a short slow-motion beat. Press **Alt** to dodge in the direction you are moving.

Settings are in `melee_overhaul.ini`, in the **Melee Combat Overhaul** mod folder under `Root\Bin\loader\blse\mods\melee_overhaul\`. Type `melee_reload` in the console after changing it.

### Gunplay - Firearms Combat Gameplay Rebalance (enabled)

Makes guns usable: a tighter reticle, faster recovery after each shot, and much smaller recoil. Your Firearms skill still matters. Settings are in `gunplay.ini` in the **Gunplay** mod folder under `Root\Bin\loader\blse\mods\gunplay\`.

### CaineCam - Modern third person camera (enabled)

A modern third-person camera that orbits the character, with lock-on and aiming. **Mouse 4** swaps the camera between shoulders. Disable the mod to get the game's own camera back.

## User provided options

**Sleepo Preset** (enabled) adds Sleepo's Libby face and body presets to **Advanced Character Creation**.

## UI and HUD

These work the same as in the main list. The [Fashionista Optional Mods page](/Fashionista/OptionalMods.html#ui-and-hud) has the details.

- **Caine settings:** press **C** at the main menu for the CaineHud, CaineSub and CaineCam settings.
- **Clan UI Themes** (automatic): the Nosferatu, Toreador and Ventrue interfaces switch with the clan you play.
- **CaineHud** keeps the game's own HUD (`Style=game`) and adds the interact prompt and stealth markers.
- **CaineSub** redraws the conversation screen and turns background speech into subtitles. The [Malkavian font](/Fashionista/OptionalMods.html#malkavian-font) can be changed here.
- **VTMB Minimap** (**F8**), **VTMB Phone** (**Up Arrow**) and **VTMB Cheat Menu** (console, then **F11**).
- **Wardrobe** (**F7**), see [Fashion](/FashionistaRTX/Fashion.html).

## Audio

- **Asylum Playlist** (enabled): the Asylum club plays a playlist instead of one looping song.
- **Malkavian Whispers Reloaded** (enabled): Malkavian whispers when you play a Malkavian, and uninterrupted background music for everyone else.
- **HQ Music Tracks**, **Bloodlines Voices Remastered** and **Auspex Audio** (enabled).

## Not in the RTX list

- **CaineLight** and the ReShade or ENB presets: RTX Remix does the lighting.
- **CaineWorld** is in MO2 but off.
- **Dead Weight**, **Poster Picker** and the overhaul profiles from the main list.

[Previous: Fashion](/FashionistaRTX/Fashion.html){: .btn .btn-purple }
[Next: Controls](/FashionistaRTX/Controls.html){: .btn .btn-purple }
{: .text-center }
