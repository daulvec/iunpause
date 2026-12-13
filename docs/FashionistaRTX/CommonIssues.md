---
layout: default
title: Common Issues
parent: Fashionista RTX
nav_order: 5
has_toc: true
---

# Contents
{: .no_toc}

1. TOC
{:toc}

# Common Issues

Here you find solutions to common RTX issues. Please read through this page and the main [Fashionista Common Issues](/Fashionista/CommonIssues.html) page before asking questions in Discord.

## AMD graphics cards

Fashionista RTX is built for Nvidia RTX cards and is untested on AMD cards. AMD is not officially supported: if you want to try it, testing it is on you, and I can't help with AMD specific problems.

## No RTX Remix message in the corner

When the game starts you should see a message at the top of the screen saying RTX Remix is running. If you don't:

- Make sure you launched with the **RTX Mod** executable from MO2.
- Make sure you did not install a separate Unofficial Patch, ReShade, ENB or dgVoodoo into the game folder. They replace the `d3d9.dll` Remix needs.
- Reinstall the list with Wabbajack.

## The RTX look doesn't show up

The first time you load an area, Remix compiles its shaders. Give it time. The RTX changes appear when the shaders are done.

The RTX mod is an alpha, so some areas are remade and others are not. That is expected.

## The game runs slowly

Press ``alt + x`` to open the Remix menu and lower the quality settings or the upscaler resolution. If you change something and break it, reinstall the list to get the default Remix settings back.

## Textures or models break after playing for a while

Save, close the game and start it again every 1 to 3 hours. This is a Bloodlines bug, and Remix makes it show up sooner. **Memory Limit Expansion** is in the list to help with it. It runs in split mode and can show a network message when the game starts; click **Cancel** and it still works.

## Could not find vampire.exe

See [Could not find vampire.exe](/Fashionista/CommonIssues.html#could-not-find-vampireexe) on the main page. For RTX, the **Managed Game** path should point to the `Stock Game` folder inside your Fashionista RTX install.

## Getting support

If you need help after checking this page, include the following with your report:

1. That you are on **Fashionista RTX**, and your graphics card (Nvidia or AMD, and the model).
2. Your character's clan and gender.
3. What happened, and what you expected to happen instead. Include the steps that led to the issue.
4. Screenshots of any error messages.
5. An affected save file, if you can provide one.
6. Every change you made to the list, including mods you installed or removed and mods you enabled or disabled.

If you added mods or enabled anything outside the documented [Optional Mods](/FashionistaRTX/OptionalMods.html), post in the **Modified** support category. Problems with the RTX mod itself go to me, not to the RTX mod author.
