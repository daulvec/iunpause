---
layout: default
title: Common Issues
parent: Fashionista
nav_order: 7
has_toc: true
redirect_from:
  - /Fashionista/Misc/CommonIssues.html
---

# Contents
{: .no_toc}

1. TOC
{:toc}

# Common Issues

Here you find solution to common game issues.  
Please read through this file before asking questions in discord.

## Could not find vampire.exe
... at the path configured in ModOrganizer.ini

If you encounter the error depicted here
![Image](/media/img/CommonIssues/vampire-exe-not-found.png)
...click on "Settings" in the top navigation menu.
Navigate to the "Paths" tab and make sure the path in the "Managed Game" field points to your actual install folder and to the correct path for vampire.exe, like depicted below.
![Image](/media/img/CommonIssues/vampire-exe-game-path.png)

## Windowed or fullscreen mode

{: .tip}
> Windowed, fullscreen and borderless fullscreen are now changed in game, on every profile: **Options > Video > Display mode**. There is one executable per profile, and you do not need to edit `Bloodlines.ini`.

{: .text-center }
![The Display mode drop-down in Options > Video](/media/img/InGame/Options-Video-DisplayMode.png)

## Files or settings from another profile show up

Some mods, such as the script extender (BLSE), its plugins and the Caine mods, have to sit in the real game folder (`StockGame`) instead of MO2's virtual folder. The **Root Builder** plugin in MO2 handles this for you. When you click **Run**, it puts the active profile's files in `StockGame`. When the game closes, it removes them again and saves anything new the game made to MO2's `overwrite\Root` folder.

If that cleanup does not happen, the next profile you launch can pick up the last profile's files. This happens when:

- The game or MO2 crashes, or MO2 is closed while the game is still running.
- The game is started outside MO2, for example straight from Steam without the launch option on the [Play and update](/Fashionista/Installation/PlayAndUpdate.html#launch-through-steam) page.
- **Build** was clicked by hand in Root Builder without a **Clear** afterwards.

Signs of a leftover build: a mod or overhaul behaves as if a different profile is loaded, an option you changed comes back, or a mod you disabled still runs.

### Fix it

1. Close the game and make sure it is not running in the background.
2. In MO2, open **Tools** (the puzzle piece icon) > **Root Builder** and click **Clear**.
3. Launch the profile again from MO2.

{: .important}
> Always start the game from MO2 (or the Steam launch option for MO2), and let the game close fully before you switch profiles. Do not click **Build** in Root Builder: launching from MO2 does the build and clear for you.

### Still broken after a Clear

Files the game makes in `StockGame` are kept in MO2's `overwrite\Root` folder, and that folder is shared by every profile. Clearing it resets them:

1. Close the game. In Root Builder, click **Clear**.
2. In MO2's left panel, scroll to the bottom, right-click **Overwrite** and choose **Open in Explorer**.
3. Delete the `Root` folder there.

This resets the Caine mods' settings (CaineCam, CaineHud, CaineLight, CaineSub and CaineWorld, set with **C** in game) to the list's defaults on the next launch. Logs and crash reports in that folder are deleted too, so copy them first if you need them for a bug report.

{: .tip}
> Posters, clan UI themes and overhaul options picked in game are saved per profile in that profile's `Override` mod (`cfg\*_state.ini`), so they never carry over to other profiles. Delete those files to go back to the defaults.

### Game files were changed or the game was updated

If Steam or GOG updated or verified the game, or Root Builder keeps copying game files into `overwrite`:

1. In Root Builder, click **Clear**.
2. On the **Actions** tab, delete **Backup** and **Cache**.
3. Launch the game from MO2. Root Builder makes a new Backup and Cache from your game folder on that launch, so it takes a little longer.

## Getting support

If you need help after checking this page, include the following with your report:

1. The MO2 profile you are using.
2. Your character's clan and gender.
3. What happened, and what you expected to happen instead. Include the steps that led to the issue.
4. A screenshot of MO2 showing the selected profile and executable.
5. Screenshots of any error messages.
6. An affected save file, if you can provide one.
7. Every change you made to the list, including mods you installed or removed and mods you enabled or disabled.

If you added mods or enabled anything outside the documented [Optional Mods](/Fashionista/OptionalMods.html), post in the **Modified** support category. Reports without the information needed to reproduce the issue may go unanswered.
