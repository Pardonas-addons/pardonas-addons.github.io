---
title: "FAQ – Buff Reminder"
description: "Answers to common Buff Reminder questions: missing beta features, reminders after loading screens, clicks in combat, the keybinding, food, restock and a reset."
---

# FAQ

## A feature from the description is missing in my settings
It is probably marked **(beta)**: experimental, on in beta builds, off by default in releases. Tick it in the settings to try it.

## A buff shows up as missing right after login or a loading screen
The addon waits about a second before it shows a missing buff, so short gaps after a loading screen do not trigger a warning. If a reminder stays although the buff is active, please report it with `/br auras` (see below).

## Nothing happens when I click a reminder in combat
WoW does not let addons change clickable buttons in combat. Reminders already shown still work; new or changed ones appear after combat. Moving the list and changing settings is not possible in combat.

## The keybinding does nothing
It only acts on missing or expiring buffs, not on supply warnings or while you are eating. Right after using a reminder it skips that one for 1.5 seconds. Check the key under **Options › Keybindings › Pardona's Addons › Buff Reminder**. With **Show when a spell cannot be cast right now** (beta) it also skips lines whose spell cannot be cast right now.

## A supply warning disappeared
You probably left-clicked it outside of town: it comes back at the next inn, city, vendor or bank. Below its **Critical** amount it always comes back.

## The Restock window does not open
It opens only with **Restock at vendors** on, when a supply is below **Min.** (or below **Refill to** with **Also restock above the minimum**) and the vendor sells exactly that item for gold. If you closed it, it stays closed until your next visit – left-click the supply reminder to open it again.

## My food is not offered
Only food that gives Well Fed is offered (plain food and water are not). If a buff food is missing, report it with `/br debug` and the item name.

## Paladin blessings are not checked in my group
With Pally Power loaded the addon leaves blessings to Pally Power (**Off while Pally Power is loaded**).

## I get no reminders in inns or cities
**Quiet in rested areas (inns, cities)** (beta) is on: while you are resting, reminders, chat warnings and sounds stay off. Untick it on the **Display** tab. Also check whether all reminders are muted – the Pardona tooltip then shows **Muted**; `/br unmute` ends it.

## I use a lower spell rank on purpose
Right-click the line and pick **Accept Rank N of &lt;spell&gt;** or **Accept all ranks of &lt;spell&gt;**. Accepted ranks are listed on the **Ranks** tab, where the **x** removes them again. To turn the warning off completely, untick **Low spell rank warning** there.

## I can't drag items from my bags into the settings
The game's options window closes your bags while it is open. Type the item's name (or its ID) into the field and press Enter – it is looked up in your bags and equipped items. Or use `/br buff add` / `/br item add` and shift-click the item into the chat line.

## Why no food or tracking reminders in battlegrounds?
They are off there by default: food, elixirs and scrolls are lost on every death, and there is nothing to gather. Turn them back on under **Display › Battlegrounds & arenas**.

## I get no reagent warnings any more
You have probably learned the WoW Forever talent **Reagent Economy**: class abilities then need no vendor reagents, so the addon skips these warnings. The Supplies tab says so in a grey line.

## How do I use different settings on my alts?
With profiles (beta, 1.9.0-beta1): create one on the **Profiles** tab, e.g. "Alts", and choose it on each alt. Class buffs, supplies and your own buffs and items stay with each character anyway.

## Start over
`/br reset` resets the current profile and the settings of this character (other profiles stay).

## Troubleshooting

If something does not work as expected, type `/br debug` and `/pardona` in chat and include the output when you report the problem. See [Report a problem](/suite/report-a-problem).

For a wrong or missing buff, `/br auras` lists your active buffs with name and spell ID – please include this output and a screenshot.
