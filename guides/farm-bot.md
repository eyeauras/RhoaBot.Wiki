---
title: Farm bot for Path of Exile 2 (PoE 2)
description: "How to make a character in PoE 2 clear zones and maps, pick up loot and put it in the stash by itself. What is free and what the game's rules say"
published: true
date: 2026-12-27T00:00:00.000Z
tags: rhoabot, farm, farm bot, maps, path of exile 2, poe 2, ai-translated
editor: markdown
dateCreated: 2026-12-27T00:00:00.000Z
---

# Farm bot for Path of Exile 2 (PoE 2)

A farm bot plays PoE 2 without you. It walks through an area, kills monsters, picks up loot, takes it to the stash and starts again.

This page shows how to set it up with [RhoaBot Farm](https://rhoa.bot/en/product/rhoabot-farm). Farming campaign zones is free, Atlas maps need a license.

> **This is against the game's rules.** Programs that play for you are forbidden, and an account can be terminated for using them. A farm bot is riskier than a helper: the character plays alone for hours. See the developer's [third-party policy](https://www.pathofexile.com/developer/docs). Decide for yourself whether you want to take that risk with your account.
{.is-warning}

## Zones or maps

| | **Zones** | **Maps** |
| --- | --- | --- |
| Where | One campaign zone, again and again | Atlas maps, one after another |
| What you need | A character that can handle the zone | Waystones and a license |
| Price | Free | Licensed |

Start with zones: they are a good way to check that the character survives and attacks with the right skill.

## Set up zone farming

1. Download RhoaBot from the [RhoaBot Follow](https://rhoa.bot/en/product/rhoabot-follow) page, unpack it and run it. It is the same app, Farm is already in it.
2. Start Path of Exile 2 and enter the game with your character.
3. In RhoaBot, click **Set up**, choose the **Farm** card and click **Next**, then **Start**.
4. Press **Insert** so that the bot waits while you set it up.
5. Open **Reflexes**, click the slot of your skill and choose **Main attack** in **Load preset…**. Flasks are already set up.
6. Open **Farm**. Leave **Farm mode** on **Zones** and choose a zone in **Farm area**, for example Act 3 · The Drowned City.
7. Press **Insert** again. The bot starts farming.

A zone is done when the bot has seen 90% of it. Then it opens a portal, goes back to the same zone, now a new one, and starts over.

Watch the first couple of rounds yourself. If the character dies often, choose an easier zone or add a [dodge roll](/guides/auto-flask).

## Set up map farming

1. On the **Farm** page, choose **Farm mode** → **Maps**.
2. In **Map profile**, click the pencil. The rules for maps open.
3. In **Waystone tier**, set the tiers your character can handle.
4. In **Waystone tab** and **Currency tab**, choose the stash tabs with your waystones and currency. At first the bot takes waystones only from the backpack.
5. In **What to do with a waystone**, decide what happens to each rarity: run as is, improve or skip.

![Waystone rules: tiers, stash tabs and an action for each rarity](/assets/callouts/batch1/en/farm-maps-waystones.webp)

After that the bot improves the waystone, opens the map, clears it and takes the next one. It skips maps with modifiers that are dangerous for your build if you add them to **Forbidden modifiers**.

The bot does not place Tablets yet.

## Loot and the stash

**Pickit** rules decide what to pick up. At first the bot takes everything and puts it in the stash. You can keep only what is worth it: for example, a rule "worth at least 0.5 Divine" checks prices on poe.ninja.

When the backpack is full, the bot opens a portal, unloads and comes back.

## How much it has earned

RhoaBot records every session: loot in Divine Orbs, income per hour, each map and each death.

![Character history: loot by day, income per hour and by map](https://rhoa.bot/uploads/products/2026/12/fef72b2128a64360987f73bd3e4b4eb7-w1280.webp)

## What it costs

Zone farming in the campaign acts is free, with no time limit. Map farming needs a license, one license covers one game window.

Licenses are not on sale yet. You can ask for a free test key in [Discord](https://discord.gg/zMukebEG8C).

## Questions

### The bot runs past monsters. What should I do?

Check that an attack skill is set up in **Reflexes** and that **Combat strategy** is set to **Aggressive**. A new Farm profile already uses **Aggressive**, but you have to choose the attack skill yourself.

### What happens if the character dies?

It comes back to life and goes on. The bot returns to a map while portals are left, and then opens the next one.

### Does it fight map bosses?

Yes. By default the bot goes to the boss once it has seen the arena. In the map rules you can make it start with the boss, leave the boss for last or not touch it.

### Can I use the computer meanwhile?

Yes. Farm can work in an inactive game window too.

### How is Farm different from Follow?

Farm plays alone. [Follow](/guides/follow-bot) leads a second character behind you. A Farm license includes Follow.

## What next

- [All zone farming settings](/farm/zones)
- [All map farming settings](/farm/maps)
- [Pickit loot rules](/farm/pickit)
- [More about RhoaBot Farm](https://rhoa.bot/en/product/rhoabot-farm)
