---
layout: default
title: Optional Mods
parent: Fashionista
nav_order: 4
---

# {{ page.title }}

{: .caution}
> The game is finicky when it comes to stacking overhauls. If you enable mods from other profiles, the game will break or not launch at all.
>
> The only extra mods you should enable on a profile are the ones in **Optional Mods**. Overhaul options are picked in game, see [Overhaul options](#overhaul-options).

I want the list to need as few choices as possible, so most options are now changed in game instead of by switching mods on and off in MO2. This page covers what is still optional and where each setting lives.

## Fashion

You no longer need to enable outfit mods to try them. Press **F7** in game to open the Wardrobe, where every outfit in the list can be worn. See [Fashion](Fashion.html#see-outfits-in-game-with-the-wardrobe) for how it works.

## Overhaul options

Overhauls that come with optional parts (the choices you would normally make in their installer) are now set in game with **Overhaul Options**, so you no longer enable them in MO2.

1. Launch the profile for the overhaul you want to play.
2. At the main menu, go to **Options** and click **Overhaul Options...** at the bottom.
3. Tick the checkboxes or pick from the drop-downs. Only the options for the overhaul this profile loads are shown.
4. Click **Done**. Options marked * need a game restart, and the dialog tells you when one is needed. Texture options change straight away. **Cancel** goes back without saving, and **Defaults** goes back to the list's defaults.

{: .text-center }
![The Overhaul Options button on the Options screen](/media/img/InGame/Options-OverhaulOptions-button.jpg)

{: .text-center }
![Overhaul Options for The Final Nights Reborn](/media/img/InGame/OverhaulOptions-dialog.jpg)

Some options follow your character instead, such as the Bloodlines Extreme Nosferatu and Hunter packs. They are used automatically for that clan or for hunters, and show greyed out because there is nothing to pick.

In MO2, each overhaul's options are in one **{Overhaul} - Overhaul Options** mod inside its own separator. Leave it enabled, along with the **Overhaul Options** mod. An overhaul separator is **pink** if that overhaul has options and **red** if it has none.

| Overhaul | Options (default) |
| -------- | ----------------- |
| [Bloodlines Extreme](/Fashionista/Profiles.html#bloodlines-extreme) | Taxi colour (BE yellow), Black Anaconda (off), Nosferatu pack (automatic), Hunter pack (automatic) |
| [Bloodlines Prelude I](/Fashionista/Profiles.html#bloodlines-prelude-i) and [II](/Fashionista/Profiles.html#bloodlines-prelude-ii) | Female hunter look (light-skinned HunterC), Improved male hunter (on) |
| [Companion Mod Core Edition](/Fashionista/Profiles.html#companion-mod-core-edition) | Requested companions (off), Updated character skins (on) |
| [Barabbah's Addon](/Fashionista/Profiles.html#barabbahs-addon) | Arsenal mod (on), Alternate clans (off) |
| [VTMB HD Overhaul](/Fashionista/Profiles.html#hd-overhaul) | Optional art and immersion (on), Brighter UI (on) |
| [Clan Quest Mod](/Fashionista/Profiles.html#clan-quest-mod) | Weapon sounds (on), Companion Mod features (on), Camarilla Edition lite (on) |
| [The Final Nights Reborn](/Fashionista/Profiles.html#the-final-nights-reborn) | Cheaper powerups and books (on), Stackable melee weapons (off) |
| [Antitribu](/Fashionista/Profiles.html#bloodlines-antitribu) | No Nazi symbols (on), Lasombra all black clothes (off) |

The other overhauls have no options. Each profile page has the details.

{: .tip}
> The `overhaul_options` console command lists every option and whether it is in use.

## Optional Mods separator

### CaineLight Family of Mods

These mods are by the same author and share one settings screen. Their settings files (`cainelight.ini`, `cainehud.ini`, `cainesub.ini`, `cainecam.ini` and so on) are in MO2 under **Overwrite > Root > Bin > loader**. Every setting is explained inside the file, and most are re-read while the game runs.

{: .tip}
> **In-game settings:** at the main menu, press **C**. Use the arrow keys, Enter, Page Up and Page Down, and press Esc to close. It has pages for CaineHud and CaineSub. With CainePad you can also open it with **LS + RS** on a controller.

#### CaineLight - Modern graphics effects and shaders (enabled)

This is the graphics mod for the list and replaces the ReShade and ENB options I used to include. It adds per-pixel lighting on characters and props, world reflections, softer shadows, ambient occlusion, anti-aliasing, bloom and anisotropic filtering, without changing any game files. Settings are in `cainelight.ini`.

The list ships my own CaineLight settings in a separate mod, **CaineLight - Fashionista Settings**, placed right below CaineLight so they stay when CaineLight updates. They use 4x anti-aliasing (MSAA 4), a 60 FPS cap and no FPS counter. You can still change everything with **C** at the main menu.

If you see faint marks on the edges of letters, set `MSAA=0` in the `[Display]` section of `cainelight.ini`.

#### CaineCam - Modern third person camera (enabled)

A modern third-person camera: it orbits the character, you move where the camera faces, and it adds lock-on and aiming. **Mouse 4** locks the camera on an enemy (press again to let go). The list turns off its shoulder swap key so Mouse 4 can be used for lock-on. It also has a first-person body view, which is off by default because it can be buggy. Settings are in `cainecam.ini`. Disable the mod to get the game's own camera back.

#### Gunplay - Firearms Combat Gameplay Rebalance (enabled)

Makes guns usable: a tighter reticle, faster recovery after each shot, and much smaller recoil. Your Firearms skill still matters, but a new character is no longer helpless. Fire rate, magazines, prices and sounds are not changed.

How hard gun fights are is set in `gunplay.ini`, in the **Gunplay** mod folder under `Root\Bin\loader\blse\mods\gunplay\`. The numbers are multipliers (1 = the mod's default, 0.5 = half, 1.5 = half as much again) for recoil, reticle size, recovery, damage, aiming and enemy accuracy. Disable the mod if you want the original gunplay.

#### Dead Weight - Jolt Physics ragdolls (enabled)

Replaces the game's stiff 2004 ragdolls and snapped flinches with real-time physics. Bodies fall, fly and slump onto stairs and cover more naturally, living NPCs rock back when they are shot or hit, and burning vampires collapse with their skeleton. Bodies also stay around: they no longer vanish behind your back after 10 seconds, and in interiors they stay for as long as you are inside.

- Hold **E** (Use) on a dead body to pick it up and drag it, let go to drop it. You can also push bodies by walking into them, or shoot and slash them.
- Sprinting into friendly NPCs (with Celerity) pushes past them.

The mod is in early development, so expect the odd visual glitch. Settings are in `jolt_ragdolls.ini`, in the **Dead Weight** mod folder under `Root\Bin\loader\blse\mods\jolt_ragdolls\`. Console commands: `jolt_status` shows what it is doing and `jolt_reload` reloads the ini without restarting.

#### Interactive Lockpicking (disabled)

Skyrim-style lockpicking. Instead of waiting while your character kneels at a door, a 3D lock fills the screen: move the pick with the mouse, turn the lock with **Move Left / Move Right**, and leave with **Esc**, the right mouse button or **Use**. Your Lockpicking skill decides how wide the sweet spot is, each dot of Security makes one more lock level easier, and forcing a lock can jam it for a while.

It is a big change to how the game plays, so it is off by default. Enable it if you want it. Settings are in `interactive_lockpicking.ini` in its mod folder; type `locks_reload` in the console after changing them. Locked containers and padlocks still use the game's own lockpicking.

#### CainePad - Native Controller Support (disabled)

Controller support for gameplay, menus, dialogue, the character sheet and computers. Enable it if you play with a controller. Click both sticks (**LS + RS**) to open its settings and change the buttons. A note in the lower right of the main menu names the controller it found.

#### Identity - Non-Binary Flavor Mod (disabled)

[Identity](https://www.nexusmods.com/vampirebloodlines/mods/457) lets you choose who your character is, how people address them, and their body, separately. Enable it before you make a new character.

- On the Character Sheet, the game's **Male / Female** switch now picks the body. Two new drop-downs under it pick the **Identity** (Man, Woman or Non-binary) and, for Non-binary, whether people address your character as a man or a woman.
- The questionnaire asks the identity questions first, and the sheet's drop-downs start with those answers.
- How you are addressed decides the dialogue lines and scenes you get, since the game only has two genders. The body only changes the look and follows your armor like the game's own models.
- Every history can be picked whatever the gender.

It works with the Wardrobe: while the Wardrobe has an outfit chosen, the Wardrobe decides how you look. Use **Reset clothes** in the Wardrobe to get your chosen body back. Console commands: `identity` shows your choices, `identity_set man|woman|nonbinary` and `identity_body male|female` change them.

### Gameplay Mods

These are BLSE mods by argalax, who also made Identity. None of them edit game files. Each one keeps its settings in its own mod folder under `Root\Bin\loader\blse\mods\`, and most have console commands to reload or check them.

#### Melee Combat Overhaul (enabled)

Faster, heavier melee in the style of Bloodlines 2. Swings chain into combos using the game's unused attack animations, attacks lunge you toward the enemy and can hit several enemies at once or knock them down, and poise stops groups from keeping you on the floor. It also adds hit-stop, camera jolts and a short slow-motion beat on melee kills.

- **Mouse 5** is a dodge: a quick dash in the direction you move, and melee blows pass through you for a moment. The mod's default is Alt, which I changed because it clashed with Alt+C and Alt+Tab.
- Settings are in `melee_overhaul.ini`, in the **Melee Combat Overhaul** mod folder under `Root\Bin\loader\blse\mods\melee_overhaul\`. Console commands: `melee_reload`, `melee_status` and `melee_moves`.

#### Gameplay Tweaks (enabled)

Set how hard the game is and how it plays: damage, bosses, ammo, Disciplines, healing, feeding, Humanity and Masquerade, prices, XP, movement and stealth. Open it with **Options > Gameplay > Gameplay Tweaks...**, at the main menu or in game (Esc > Options).

- Presets: Default (the game as it comes), Story (easier), Hard, Hunger (blood drains, hunt to live) and Hunter (every kill pays). You can save your own.
- Everything is also in `gameplay_tweaks.ini` under `Root\Bin\loader\blse\mods\gameplay_tweaks\`. Console commands: `tweaks_reload` and `tweaks_status`.

#### Gore and Impact (enabled)

Blood sprays, stains, wounds, head pops, severed limbs and bleeding corpses. It only changes visuals, so it cannot break quests. Every effect can be turned off in `gore_impact.ini` under `Root\Bin\loader\blse\mods\gore_impact\`. Console commands: `gore_reload` and `gore_status`.

#### Generation Mechanic - Be a Methuselah (enabled)

Pick your generation at character creation, from 10th to 4th. Lower generations raise the Attribute and Ability cap to 9, but each point costs more XP. The list includes the Blood Pool add-on, so a lower generation also holds more blood (15 at 10th up to 50 at 4th). Console commands: `generation_status` and `generation_set <4-13>`.

#### Bigger Inventory (enabled)

Carry up to 24 melee weapons and 24 guns instead of 7 each. The mouse wheel and pressing a weapon category again cycle through all of them. If you turn it off mid-playthrough, drop to 7 or fewer weapons in each category first, or your save shows weapons under the wrong categories.

#### Console Plus (enabled)

Adds 20 console commands: give whole sets of items, look up item names, heal, set Humanity and Masquerade, inspect what you are looking at, and slow the game down. Type `console_plus` in the console to list them.

#### Character Sheet Experience Cap Fix (enabled)

The character sheet stops showing and spending experience at 1,023, even though the game keeps counting. This raises the limit so the extra XP from Gameplay Tweaks and similar mods can be spent.

### Accessibility Mods

#### Passive Disciplines visual FX begone (1st person) (disabled)

Tones down the first-person screen effects of passive disciplines (Auspex, Blood Buff, Celerity, Fortitude, Presence and Protean). Enable it if those effects bother you or make the screen hard to read.

## Malkavian font

Malkavians get their own, very hard to read dialogue font. I like the effect, so the list keeps it by default. If you want normal fonts instead, change it in CaineSub.

**In game**

1. At the main menu press **C** and go to the CaineSub page.
2. Turn **Game Fonts** off. All dialogue, Malkavian answers included, then uses CaineSub's modern font.
3. Turn **Game Fonts** back on to get the game's own fonts, and the Malkavian font, again.

**Only the Malkavian font** (keeps the game's fonts for everything else)

Open `cainesub.ini` in **Overwrite > Root > Bin > loader** and, in the `[Dialogue]` section, set `MalkavianFont=` to a normal font:

```ini
MalkavianFont=Source Serif 4
```

The built-in fonts are **Source Serif 4**, **Noto Serif** (serif, gothic feel), **Source Sans 3** and **Noto Sans**, and you can also use any font installed in Windows. Set it back to `MalkavianFont=` (empty) to follow Game Fonts again. There are matching settings for the skill answers (`PersuasionFont`, `SeductionFont`, `IntimidateFont`, `DominateFont`, `DementationFont`).

## UI and HUD

### Clan UI Themes (automatic)

The list includes the clan-specific interfaces for **Nosferatu**, **Toreador** and **Ventrue**. You do not need to switch them yourself: **Clan UI Themes** uses the theme that matches the clan you play. Clans without a theme use the normal interface.

- The clan is picked up when you finish creating your character and whenever you load a save.
- When the clan changes, the theme switches in game (the game reloads its materials, which can take a moment). If it does not, it will be right the next time you start the game.
- Leave all the clan interface mods enabled. They do not overwrite the game's files, so they cannot conflict with each other.

### CaineHud styles

CaineHud can redraw the in-game HUD in several styles. Fashionista uses `Style=game`, which keeps the game's own HUD so the clan themes above show, and CaineHud only adds its interact prompt and stealth markers.

To change it, press **C** at the main menu and open the HUD page, or edit `Style=` in `cainehud.ini` (**Overwrite > Root > Bin > loader**):

{: .text-center }
![The HUD page of the Caine settings screen](/media/img/InGame/CaineSettings-HUD.jpg)

| Style | Looks like |
| ----- | ---------- |
| `game` | The game's own HUD, with the clan themes (Fashionista default) |
| `remastered` | Bloodlines' own HUD redrawn sharp |
| `diamonds` | After Bloodlines 2 |
| `shards` | After Dishonored |
| `arcs` | After Dishonored 2 |
| `angular` | After Deus Ex: Human Revolution |
| `medallions` | After BioShock Infinite |
| `gears` | After BioShock |
| `classic` | Bronze and glass, art nouveau |
| `minimal` | Labels, thin bars and numbers |

Any style other than `game` draws over the game's HUD, so the clan theme no longer shows on the HUD (menus keep it). The `[Parts]` section lets you mix them, for example a CaineHud style for health and blood but the game's own for money. Set `Style=game` again to go back.

### CaineSub - Modern dialog UI and subtitles (enabled)

CaineSub redraws the conversation screen and turns background speech into proper subtitles.

- **Dialogue:** the answers are shown as bars in the middle of the screen with their number key and the game's skill colours, and the person's line and name under them. With the mouse cursor showing you can click an answer.
- **Subtitles:** NPC barks, overheard talk, radio and TV show as subtitles at the bottom of the screen with the speaker's name, instead of the small lines in the top left.

Press **C** at the main menu to change it: the dialogue layout (a stack in the middle, a side column, a bottom panel, a controller-style cross, or **framed**, which uses the game's own dialogue frame), sizes, positions and fonts. Colours are only in `cainesub.ini`: `Colors=classic` (the game's own gold) or `white`, separately for dialogue and subtitles.

Subtitles need the game's own captions on (**Options > Audio > Captions**). In the ini, `Enabled=0` in `[Subtitles]` or `[Dialogue]` turns that part off, `Enabled=hide` hides spoken lines completely, and `Enabled=cinematic` hides street barks, radio and TV but keeps subtitles in cutscenes.

### VTMB Minimap (enabled)

A minimap radar with live NPC blips. **F8** turns it on and off. The style (Modern or Noir), size and position are in `minimap.ini` in the **VTMB Minimap** mod folder under `Root\Bin\Loader\`.

### VTMB Phone (enabled)

A phone for your character. Press **Up Arrow** to open it, use the arrow keys and Enter to move around, and **Backspace** to go back and close it.

- **Music:** plays your own `.mp3`, `.wav` or `.wma` files. Put them in `bin\loader\music` (in MO2, a new mod with them under `Root\Bin\loader\music\`).
- **Camera:** takes normal game screenshots, with a selfie mode.
- **Mail:** read your haven mail anywhere.
- **Maps (beta):** fast travel to other areas. Only travel to places your current hub connects to, and be careful: some maps take your weapons, and travelling to them can lose items or progress.

### VTMB Cheat Menu (enabled)

A trainer for unlocking havens and disciplines, giving items and playing animations. Open the console first, then press **F11** (without the console the cursor won't work). It is experimental, so save before using it.

### Wardrobe Menu Mod (enabled)

Press **F7** to change your outfit, and **F6** while it is open to hide the menu. See [Fashion](Fashion.html#see-outfits-in-game-with-the-wardrobe).

## Posters

The poster mods have been replaced by **Poster Picker**. Go to **Options > Posters...** in the game to choose each of the four haven posters (Damsel, Jeanette, Ming Xiao and VV) with a large preview. Every poster can come from a different set or stay the game's own. **Done** saves, **Cancel** keeps the old choice, and **Defaults** goes back to the list's default (Posters Modification). The posters change straight away in a running game.

{: .text-center }
![Poster Picker in the Options screen](/media/img/InGame/PosterPicker.jpg)

All the poster sets that used to be separate mods are included in the picker, so do not enable the old poster mods as well.

### Make your own poster set

Poster Picker's download includes **Poster Set Maker.html**, a small offline tool that turns your own pictures into a set:

1. Open `Poster Set Maker.html` in any current browser. It works offline and your pictures never leave your PC.
2. Type a name for the set. This is the name shown in game.
3. Choose a picture (PNG, JPG, WebP and so on) for each poster you want to change. Posters are twice as tall as they are wide, so choose **Fill the poster** to crop or **Show the whole picture** to add black bars.
4. Click **Make the set (.zip)**.
5. In MO2, install the zip as a new mod as it is, enable it, and restart the game. Your set then shows up in **Options > Posters...**.

## Audio

- **Asylum Playlist** (enabled): the Asylum club plays a playlist instead of one looping song. **Asylum Playlist extra music** adds the extra tracks.
- **Malkavian Whispers Reloaded** (enabled): adds Malkavian whispers across the game when you play a Malkavian, and handles uninterrupted background music for everyone else. It switches by itself, so the older **Malkavian Whispers UPgraded** and **Uninterrupted background music** mods are no longer needed. Leave them disabled.

## NPC options

**Fashion > NPC Options** has alternative looks for some NPCs (Heather, VV, Damsel, Jeanette and Therese, Beckett, Strauss, Isaac, Imalia, Pisha and others). They are disabled unless I prefer them over the default NPC overhauls. Only enable one mod for each character.

## ReShade and ENB

ReShade and ENB presets are no longer included. CaineLight already does lighting, anti-aliasing, bloom and colour, and stacking a ReShade on top doubles those effects. ReShade and ENB also install their own `d3d9.dll`, which replaces the DXVK file used by the HD Overhaul and Bloodlines Extreme profiles.

If you still want to add one yourself, install it as a new mod with its files in a `Root` folder (for example `Root\d3d9.dll`), place it under **Optional Mods**, and disable CaineLight while you use it. Only use one at a time, and do not use one on the HD Overhaul or Bloodlines Extreme profiles. Because it is a mod you added, include it in the [changes you report when asking for support](/Fashionista/CommonIssues.html#getting-support).
