---
layout: default
title: Installation
parent: Fashionista RTX
nav_order: 1
---

# {{ page.title }}

[Previous: Fashionista RTX](/FashionistaRTX/Fashion-RTX.html){: .btn .btn-purple }
[Next: Fashion](/FashionistaRTX/Fashion.html){: .btn .btn-purple }
{: .text-center }

Installing Fashionista RTX works the same way as the main Fashionista list, so this page follows the [Fashionista installation guide](/Fashionista/Installation.html) and only spells out what is different for RTX. The same support notes apply: check this site and the Discord before asking, and be patient.

## Requirements

### Hardware

|                 | GPU |
| --------------- | --- |
| **Recommended** | An Nvidia RTX graphics card |
| **AMD**         | Runs with ray tracing turned off, see [Common Issues](/FashionistaRTX/CommonIssues.html#the-game-crashes-on-an-amd-card) |

RTX Remix is far heavier than the original game. If your card struggles, lower the settings in the Remix menu (``alt + x``).

### Storage space

|              | Size    |
| ------------ | ------- |
| **Download** | 35.7GB  |
| **Install**  | 84.1GB  |

Leave about 130GB free if the downloads and the install are on the same drive. The install must be on an ***internal*** SSD or M.2 drive.

### You will need

- A clean copy of Vampire: The Masquerade - Bloodlines on **Steam**. GOG and retail versions are not supported.
- A Nexus Premium account if you do not want to click install 100 times
- The ability to read and follow instructions
- Patience

## Pre-installation

Do the same steps as for the main list: [install the Visual C++ Redistributable, set up your antivirus exclusions and disable the Steam overlay](/Fashionista/Installation/BeforeYouInstall.html#pre-installation). Add your Fashionista RTX folder to the antivirus exclusions too.

{: .caution}
> Install a clean Steam copy of Bloodlines. **Do not install a separate Unofficial Patch or the RTX mod yourself.** Wabbajack installs both for you.

## Install the list

1. Open Wabbajack and click **Get Started**.
2. Tick **Non-Featured** and set the game to ``Vampire the Masquerade - Bloodlines``.
3. Select **Fashionista - RTX Edition**. The regular Fashionista Steam and GOG lists are separate; make sure you pick the RTX one.
4. Click ``Download & Install``.
5. Set the **Installation location** to a folder on the root of a drive, something like ``C:\FashionistaRTX``, and keep the **Downloads location** outside of it. Do not use ``Program Files``, ``Documents`` or ``Desktop``, and do not use special characters like ``[ ]`` in the folder names.

The screenshots for each of these steps are on the [Fashionista install page](/Fashionista/Installation/InstallingTheList.html).

## Post-installation

1. When Wabbajack says the installation was successful, close it.
2. Open the folder you installed into and run `ModOrganizer.exe`.
3. The **RTX Mod** profile is the only profile and is already selected.
4. **AMD card?** Enable **RTX AMD Settings** in the left pane before you launch.

{: .caution}
> **DO NOT UNDER ANY CIRCUMSTANCES RUN LOOT.**
>
> The load order is exactly as intended out of the box and you do not need to change it.

## Launch the game

Make sure **RTX Mod** is selected next to **Run**, then click **Run**.

- You should see the Fashionista RTX main menu and a message in the top corner saying RTX Remix is running.
- The first time you load an area the shaders compile. Give it time; the RTX look appears when they are done.
- Press ``alt + x`` for the RTX Remix menu. If you break something in there, reinstall the list to get the default settings back.

{: .important}
> **Linux (Steam Deck, Bazzite):** before clicking **Run**, open **Tools** (the puzzle piece icon) > **Root Builder** and click **Build**. After the game closes, click **Clear** there. Root Builder does this on its own only on Windows. RTX Remix on Linux is untested.

### Things to know before you start

1. This game is buggy. You NEED to save, close the game and reopen it every hour or 2.
2. Your saves are stored in the profile's own folder. In MO2 you can find them in the right-hand panel, on the **Saves** tab.
3. You can make a desktop shortcut or launch through Steam the same way as the main list, see [Play and update](/Fashionista/Installation/PlayAndUpdate.html#creating-a-desktop-shortcut). Use `RTX Mod` as the executable name.

## Update the list

Before updating, read the [Changelog](/FashionistaRTX/Reference/Changelog.html) for any version-specific instructions.

1. In MO2, click the folder icon at the top of the window and choose **Open Profile folder**, or browse to `profiles\RTX Mod\` in your install folder.
2. Copy its `saves` folder somewhere outside your Fashionista RTX folder.
3. If you changed any settings in the mods under **Overrides**, copy those files somewhere safe too.
4. Close MO2 and run **Fashionista - RTX Edition** in Wabbajack again with your existing installation and downloads locations.

Wabbajack can remove files you added to the list, so back up any personal changes you want to keep before updating.

{: .caution}
> Updating from a version before 1.0? Version 1.0 is a rebuild of the list, so I suggest starting a new game.

[Previous: Fashionista RTX](/FashionistaRTX/Fashion-RTX.html){: .btn .btn-purple }
[Next: Fashion](/FashionistaRTX/Fashion.html){: .btn .btn-purple }
{: .text-center }
