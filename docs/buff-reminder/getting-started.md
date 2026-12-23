---
title: "Getting started – Buff Reminder"
description: "Install Pardona's Buff Reminder, open the settings with /br, move the list and learn how left-click, right-click and the keybinding handle reminders."
---

# Getting started

## Install
Install **Pardona's Buff Reminder** with the CurseForge app or from Wago, or extract the download into `Interface\AddOns`. For beta versions, set the addon to "Beta" in the CurseForge app.

## First start
After login the reminder list appears in the middle of the screen. Missing buffs of your class are switched on by default; general buffs like food or flasks are off until you tick them.

Open the settings with `/br` or via **Options › AddOns › Pardona's Addons › Buff Reminder**.

Every setting is explained on [Settings](./settings).

<DocShot src="/shots/br/e01-settings-display.png" alt="Buff Reminder settings, Display tab" :width="821" :height="708" />

## Move the list
- Click **Move** in the **Display** tab (or type `/br move`), drag the list, then click **Lock** (or `/br lock`).
- Or right-click any reminder and choose **Move display**.
- Or left-click the Pardona minimap button and choose **Move display** / **Lock display**.

**New warnings appear** **below** or **above** decides in which direction the list grows.

## Clicking reminders
| Reminder | Left-click | Right-click |
|---|---|---|
| Missing or expiring buff | casts the buff | mute, or pick a variant (aura, seal, armor …) |
| Food, flask, elixir, scroll, weapon item | uses the best item from your bags | choose an item, mark favorites (★), mute |
| Tracking off | turns on all missing trackings | mute |
| Group buff | group version, or the single version if only a few players miss it (see [Group](./settings#group)); **Ctrl+Left-click**: always the single version | mute |
| Pet (Hunter) / Demon (Warlock) | call, revive, feed or summon | choose the spell or food, mute |
| Supplies low | outside of towns: **remind me in the next town**; at an open vendor: **restock** | mute |

<DocShot src="/shots/br/s02-mixed-list.png" alt="Reminder list with a missing buff, food, tracking, a group buff and a low supply" :width="362" :height="290" />

The small hint line under each reminder always tells you what a click does. Left-click needs **Left-click casts buff** to be on (default).

**Mute:** right-click → **5 min**, **15 min**, **60 min** or **Session**. `/br unmute` or **Unmute all** clears every mute. With **Mute all reminders** the menu also mutes all reminders at once – see [Features](./features#display).

In combat the list cannot change (WoW protects clickable buttons in combat). Reminders already shown can still be clicked; new ones appear after combat.

## One key for everything
Bind **Use top warning** under **Options › Keybindings › Pardona's Addons › Buff Reminder**. The key does the most urgent thing: first the topmost missing reminder, then the topmost buff that is about to expire. Supply warnings and the eating line are skipped. A reminder you just used is skipped for 1.5 seconds, so no item is used twice by accident. In combat, items work once per fight; spells as often as you like. Lines of the low spell rank warning are skipped too. With **Show when a spell cannot be cast right now** (beta) it also skips lines whose spell cannot be cast right now (out of combat).

Macro alternative: `/click PardonasBuffReminderKeyButton`

## Chat commands
| Command | What it does |
|---|---|
| `/br` | open the settings |
| `/br move` / `/br lock` | unlock / lock the list for moving |
| `/br test` | show a test reminder |
| `/br unmute` | clear all mutes |
| `/br mute <1-1440>` / `/br mute session` | mute all reminders for N minutes or the session (works even with the switch off) |
| `/br buff add <item link \| spell ID \| name>` | add one of **Your buffs** (shift-click the item into the chat line) |
| `/br buff list` / `/br buff remove <number>` | list / remove your buffs |
| `/br item add <item link \| item ID \| name>` | add one of **Your items** (Supplies) |
| `/br item list` / `/br item remove <number>` | list / remove your items |
| `/br profile` / `/br profile list` | show your profiles (beta) |
| `/br profile <name>` | switch to an existing profile – handy for macros (beta) |
| `/br minimap` | show or hide the shared Pardona minimap button |
| `/br auras` | list your active buffs with name and spell ID |
| `/br debug` | information for bug reports, including all Pardona addons |
| `/br reset` | reset the current profile and the settings of this character (other profiles stay) |
| `/pardona` | which Pardona addons and library version are loaded |
