---
layout: default
title: Step 4 - Play and update
parent: Installation
grand_parent: Fashionista
nav_order: 4
redirect_from:
  - /Fashionista/Installation/Launch.html
  - /Fashionista/Installation/Updating.html
  - /Fashionista/Installation/Updating Fashionista.html
---

# {{ page.title }}

[Previous: Post-installation](/Fashionista/Installation/PostInstallation.html){: .btn .btn-purple }
[Next: Profiles](/Fashionista/Profiles.html){: .btn .btn-purple }
{: .text-center }

## Launch the game

How to launch the game:

1. In MO2, select the profile you want to play from the **Profile** menu in the top-left corner.
2. Make sure that profile's executable is selected next to **Run**, then click **Run**.

Windowed, fullscreen and borderless fullscreen are set in game on every profile, under **Options > Video > Display mode**, so there is only one executable per profile.

![Fashionista launch](/media/img/launch.png)

{: .important}
> **Linux (Steam Deck, Bazzite):** before clicking **Run**, open **Tools** (the puzzle piece icon) > **Root Builder** and click **Build**. After the game closes, click **Clear** there. Root Builder does this on its own only on Windows. See [Common Issues](/Fashionista/CommonIssues.html#linux-steam-deck-bazzite-and-other-linux-setups).

### Selecting an Alternate Profile

Select the other profile from the **Profile** menu, then click **Run**. Most options, such as outfits, posters, the HUD style and the Malkavian font, are now changed in game. See [Optional Mods](/Fashionista/OptionalMods.html) for what is still optional in MO2 and how to change the rest. Some options are specific to the main Fashionista profile, so check that page before enabling them.

### Things to know before you start

1. This game is buggy, You NEED to save and close the game and reopen it every hour or 2.
2. Use the executable shown for your selected profile so the correct overhaul launches.
3. Your saves are stored in each profile's own folder. In MO2 you can find them in the right-hand panel, on the **Saves** tab. See [Update the list](#update-the-list) for backup steps.

#### Creating a desktop shortcut

Select the profile and its executable first. Click **Shortcut**, then **Desktop** to create a shortcut for that choice.

![Desktop Shortcut Creation](/media/img/Shortcut.png)

#### Launch through Steam

For the **Steam** version of Fashionista, you can use Steam's Play button to start the MO2 executable for your selected profile. This may let Steam track play time and apply your Steam controller setup.

1. In MO2, choose your profile and its executable, then create a desktop shortcut using the steps above.
2. Check the shortcut's target for the executable name after `moshortcut://:`. Use that exact name in the Steam launch option.
3. In Steam, right-click **Vampire: The Masquerade - Bloodlines**, open **Properties > General**, and enter a launch option like this, replacing the MO2 path and executable name with yours:

   ```text
   "C:\Modding\Fashionista\ModOrganizer.exe" "moshortcut://:Fashionista" %command%
   ```

4. Start Bloodlines from Steam. If you change profiles, update the executable name in the launch option to match the new MO2 shortcut.

If Steam no longer launches the list correctly, remove the custom launch option and start the game from MO2.

## Update the list

Before updating, read the [Changelog](/Fashionista/Reference/Changelog.html) for any version-specific instructions.

### Back up your saves

Your saves are stored in each profile's own folder. In MO2 you can see them in the right-hand panel, on the **Saves** tab.

1. In MO2, open the profile folder: click the folder icon at the top of the window and choose **Open Profile folder**, or browse to `profiles\{profile name}\` inside your Fashionista installation folder.
2. Copy its `saves` folder to a location outside your Fashionista installation folder.
3. Repeat for each profile you have played.

### Back up your settings

The `{profile name} Override` mods under the `#Overrides - For the LOVE OF GOD DONT FUCKING TOUCH THIS` separator now only hold that profile's ini and cfg files. If you changed any of them, right-click the mod, select **Open in Explorer** and copy the files somewhere safe.

After backing up your saves and settings, close MO2 and rerun the matching Steam or GOG Fashionista list in Wabbajack using your existing installation and downloads locations. Wabbajack can remove files you added to the list, so back up any personal changes you want to keep before updating.

[Previous: Post-installation](/Fashionista/Installation/PostInstallation.html){: .btn .btn-purple }
[Next: Profiles](/Fashionista/Profiles.html){: .btn .btn-purple }
{: .text-center }
