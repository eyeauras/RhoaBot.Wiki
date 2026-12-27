---
title: Follow bot for Path of Exile 2 (PoE 2)
description: "How to make a second character in PoE 2 follow you, fight and pick up loot by itself. What you need, what is free and what the game's rules say"
published: true
date: 2026-12-27T00:00:00.000Z
tags: rhoabot, follow, follow bot, multibox, path of exile 2, poe 2, ai-translated
editor: markdown
dateCreated: 2026-12-27T00:00:00.000Z
---

# Follow bot for Path of Exile 2 (PoE 2)

A follow bot leads your second PoE 2 character after the first one. You play your main hero, and the companion walks behind, fights, picks up loot and follows you into other areas.

This page shows how to set up such a companion with [RhoaBot Follow](https://rhoa.bot/en/product/rhoabot-follow). In the campaign acts it works for free.

> **This is against the game's rules.** Programs that play for you are forbidden, and an account can be terminated for using them. You risk both the companion's account and your main one. See the developer's [third-party policy](https://www.pathofexile.com/developer/docs). Decide for yourself whether you want to take that risk.
{.is-warning}

## What you need

- **A second Path of Exile 2 account.** Two characters cannot play at the same time on one account.
- **A second game window** on the same computer or on another one.
- **RhoaBot** on the computer where the companion runs. Your main character does not need it.

## Set up the companion

1. Download RhoaBot, unpack the archive and run the app.
2. Start a second Path of Exile 2 window and enter the game with the companion.
3. In RhoaBot, click **Set up**, choose the **Follow** card and click **Next**, then **Start**.
4. In the game, invite the companion to your party. Your main character has to be the leader.
5. Leave town. The companion follows you.

In towns and hideouts it stands still. To have it follow there too, open **Follow** on the companion's page and tick **Follow even in safe zones**.

## Teach it to fight

The companion drinks flasks right away, but you need to choose its attack:

1. On the companion's page, click **Reflexes**.
2. Click a skill slot, for example **Q**.
3. In **Load preset…**, choose **Main attack**.

Then decide how boldly it fights. This is the **Combat strategy** setting:

| Value | What the companion does |
| --- | --- |
| **Passive** | Does not fight, only follows you. Good for a character with auras. |
| **Defensive** | Hits what it can reach from where it stands. Goes after monsters only when hurt. This is the default. |
| **Aggressive** | Goes to nearby monsters by itself. |

## Choose its place next to you

Open **Follow** and expand **Formation**. Drag the bot on the diagram to where it should stay: behind you, at your side or in front. By default it walks a little behind.

![Formation diagram: the leader, the companion and the area where it stays](/assets/changelogs/621/follow-formation.en.webp)

**Follow leash** is how far it may stray. Within it the companion has time to pick up loot and fight. If you go further, it drops everything and catches up.

## What else it does by itself

- Picks up loot by your rules and takes it to the stash when the backpack is full.
- Follows you into boss arenas.
- Comes back to life after death.
- Accepts party invites, if you turn on **Auto party** and add the leader's name to **Party whitelist**.

## What it costs

In the campaign acts, their towns and hideouts Follow is free, with no time limit. Atlas maps need a license, one for each companion.

Licenses are not on sale yet. You can ask for a free test key in [Discord](https://discord.gg/zMukebEG8C).

## Questions

### How many companions can I run?

RhoaBot does not limit their number. The game does: a GGG staff member [wrote on the forum](https://www.pathofexile.com/forum/view-thread/3488257) that one computer may run no more than two game windows. More companions need separate computers. RhoaBot shows all characters in one window, even if they are on different PCs.

### Can I play on the same computer myself?

Yes. Follow can work in an inactive game window too.

### Why does the companion stand still?

Check that you are not in town, that your main character is the party leader and that **Automation** is on. On Atlas maps the companion does not follow without a license.

### Why does it not attack?

It has no rule for an attack, or it is set to **Passive**. Choose a skill in **Reflexes** as shown above.

### How is Follow different from Farm?

Follow walks behind you. [RhoaBot Farm](https://rhoa.bot/en/product/rhoabot-farm) plays without you: it goes through zones and maps by itself.

## What next

- [All Follow settings](/follow/follow)
- [What loot to pick up: Pickit rules](/farm/pickit)
- [Auto flask and auto skills](/guides/auto-flask)
- [Download RhoaBot Follow](https://rhoa.bot/en/product/rhoabot-follow)
