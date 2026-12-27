---
title: Map farming
description: RhoaBot Farm runs Atlas maps with waystones and improves the waystones with currency by your rules
published: true
date: 2026-12-23T00:00:00.000Z
tags: rhoabot, farm, maps, waystones, ai-translated
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

> RhoaBot Farm is in development. Map farming needs a license, and licenses are not on sale yet: ask for a free test key in [Discord](https://discord.gg/zMukebEG8C).
{.is-warning}

# Map farming

In **Maps** mode RhoaBot Farm runs Atlas maps with waystones. A map profile decides which waystones to take, how to improve them and when to leave a map.

## Tier 5 to 12 maps

Example: upgrade normal waystones with an Orb of Transmutation, turn magic ones rare, run the rest as they are.

1. On the character page, click **Farm**, tick **Auto farm** and choose **Farm mode** → **Maps**.
2. In **Map profile**, click **+** and create a profile, for example "Tier 5 to 12 maps".
3. In the **Waystones** section, set **Waystone tier** from 5 to 12.
4. In **Waystone tab** and **Currency tab**, choose the stash tabs with waystones and currency. **Backpack only** takes them from the backpack only.
5. In **What to do with a waystone**, choose an action per rarity: **Normal** → **Make magic — Transmutation**, **Magic** → **Make rare — Augmentation, then Regal**.
6. Turn **Automation** on on the character page.

![Waystones section: tiers, tabs, action per rarity, Vaal Orb and failures](/assets/callouts/batch1/en/farm-maps-waystones.webp)

Under the profile selector the app sums the profile up: which waystones run, what is skipped, how much currency a waystone costs and when a map counts as done.

![Maps mode and the map profile summary](/assets/screens/farm-maps-profile.webp)

The highest tier goes first; on a tie, the backpack's waystone. Currency is taken from the backpack first, then from the tab.

## Waystones

| Setting | What it does |
| --- | --- |
| Waystone tier | Tier range from 1 to 16, both bounds included. |
| Waystone tab | Where to take waystones from. |
| Currency tab | Where to take currency from. |
| Normal, Magic, Rare, Unique | The action for a waystone of this rarity: **Skip**, **Run as is**, or improve and run it: **Make magic — Transmutation**, **Make rare — Alchemy**, **Make rare — Augmentation, then Regal**, **Add a second modifier — Augmentation**, **Add modifiers — Exalted**. |
| Already corrupted | What to do with an already corrupted waystone, for example **Run as is, by the rule of its rarity**. |
| Unidentified | **Run unidentified waystones as they are**: judge unidentified waystones only by base tier, rarity and corruption. No Scroll of Wisdom is used and forbidden modifiers are not checked. When off, each waystone is identified first. |
| Vaal Orb | **Corrupt rare waystones before running**, from the given tier. The tier is checked when a waystone is chosen: if Vaal raised it above the range, the waystone still runs. |
| Missing currency | What to do when currency runs out, for example **Stop and report**. |
| Out of waystones | What to do when waystones run out: **Stop and report the reason**. |

## Forbidden modifiers

In **Forbidden modifiers**, add modifiers with **Add a modifier** — search by text or stat. A waystone with any of them is not run. The bot checks the prepared waystone, after Vaal too.

## When a map is done

![Map completion section: rule, Map explored and Monsters left](/assets/screens/farm-maps-completion.webp)

| Setting | What it does |
| --- | --- |
| Completion rule | When to leave a map. **After the game counts the map**: once the game counts the map, the bot leaves as soon as any enabled condition below holds. If none is enabled, it leaves at once. |
| Map explored | Leave when this share of the map's reachable floor is explored. |
| Monsters left | Leave when this many monsters or fewer remain. |
| Boss of the map | When to go to the boss of the map. **On the way** by default. |

Whether or not the game counts it, a map is done once it is explored to 90% with no monster within reach, and the next map is opened. Maps use only these values: the completion conditions on the Farm page apply to zones.

### When to go to the boss

| Boss of the map | What the bot does |
| --- | --- |
| Boss first | Goes to the boss at once. When the boss is dead and its loot has dropped, the bot leaves, even if the game has not counted the map. |
| On the way | Goes to the boss once it has seen the arena, or when the other conditions hold. The map is done when they hold and the boss is dead. |
| Boss last | Goes to the boss when the other conditions hold, then leaves. |
| Leave the boss alone | Does not go to the boss. The game counts most maps only after their boss is dead. |

The bot goes to a boss only when **Pursue targets** is on in the combat settings. After the fight it waits for the loot to drop.

### If the character dies

The bot returns to the map through an open portal. When no portals are left, it opens the next map.

## Not available yet

These settings are already in the profile but do nothing in this version. The saved choices are kept and not applied.

![Tablets and Atlas nodes sections with the not-available note](/assets/screens/farm-maps-not-available.webp)

- **Tablets** — the bot does not take or place tablets.
- **Atlas nodes**: **Nodes with a boss**, **Corrupted Nexus** and **Preference** — the bot does not read node contents yet. **Never choose** works: enter the area's technical id as the game names it (for example MapPrecursorTower); it must match exactly.
- **Collect Ritual rewards**.

## What next

- [Farm bot for PoE 2](/guides/farm-bot) — a short setup from scratch.
- [Pickit — what to pick up and where it goes](/farm/pickit)
- [Zone farming](/farm/zones)
