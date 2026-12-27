---
title: Zone farming
description: RhoaBot Farm clears a chosen zone, renews it and starts again
published: true
date: 2026-12-23T00:00:00.000Z
tags: rhoabot, farm, zones, ai-translated
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

> RhoaBot Farm is in development. Zone farming in the campaign acts works for free, without a license.
{.is-warning}

# Zone farming

In **Zones** mode RhoaBot Farm clears a chosen zone by itself: it looks for monsters, walks up to them and leaves the fighting to your [Reflexes](/rhoamate/reflexes) rules. When the zone is done, the bot renews it and starts again. Farm includes everything from RhoaBot Follow and RhoaMate.

## Farm one zone in a loop

For example, Act 3 · The Drowned City. The character must be able to fight on its own: set up an attack with **Target** → **Combat target** and a life flask in Reflexes.

1. On the character page, click **Farm**.
2. Tick **Auto farm**.
3. In **Farm mode**, choose **Zones**.
4. In **Farm area**, choose the zone: the current zone or any zone from Acts 1–3. The button next to it refreshes the list.
5. Tick **Renew completed area** so the bot creates the zone again after finishing it.
6. In the profile editor, open **Threats/Evade** → **Threats** and set **Combat strategy** to **Aggressive**. With the default **Defensive** the bot attacks from where it stands and walks to monsters only after it takes damage.
7. Turn **Automation** on on the character page.

The bot clears the zone until it has seen 90% of its floor, opens a portal, comes back to the same zone through the town exit and starts over.

## Settings

| Setting | What it does |
| --- | --- |
| Auto farm | Turns farming on. |
| Seen part of the screen | The floor inside this central part of the screen counts as seen. A smaller value makes the bot walk closer to every corner; a larger one explores faster but can miss monsters near the screen edges. |
| Portal hotkey | Your town portal key in the game. Leave it empty and the bot clicks the portal button on the game panel. |
| Farm mode | **Zones** farms the chosen zone. **Maps** runs [Atlas maps](/farm/maps). |
| Farm area | Which zone to farm. |
| Area explored | The zone is done when this share of its reachable floor has been seen. |
| Monsters left | Finish the zone earlier, as soon as the game's counter of remaining monsters drops to this number. |
| Renew completed area | After finishing, open a town portal, take the town exit back to the same zone and create a new instance of it. |
| Clear radius before leaving | Before opening a portal the bot finishes the fight within this distance of the place it decided to leave, and opens the portal only when that place is quiet. Monsters its combat strategy would not attack do not hold it up. |

Combat and unloading are set in the same profile editor and also apply outside farming:

| Setting | What it does |
| --- | --- |
| Combat · Combat strategy | Applies while Farm or Follow is on. **Passive** stays out of fights. **Defensive** attacks from where it stands and pursues only after losing 5% of life and energy shield within 3 seconds. **Aggressive** goes after nearby monsters. |
| Combat · Pursue targets | Walk into attack range when the skill cannot reach the monster. |
| Combat · Monster search radius | How far from the character the bot picks targets. |
| Items · Stash · Go to town when the backpack is full | Open a town portal, unload the loot to the stash and return. On by default. |

What to pick up from the ground is decided by [Pickit rules](/farm/pickit).

## What next

- [Farm bot for PoE 2](/guides/farm-bot) — a short setup from scratch.
- [Map farming](/farm/maps)
- [Pickit — loot rules](/farm/pickit)
