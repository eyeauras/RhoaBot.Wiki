---
title: RhoaBot Follow
description: A companion follows the party leader, keeps its place in formation and fights by Reflexes rules
published: true
date: 2026-12-23T00:00:00.000Z
tags: rhoabot, follow, formation, companion, ai-translated
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# RhoaBot Follow — a companion that follows the leader

RhoaBot Follow turns your extra characters into companions. Each companion follows the party leader, keeps its place in formation and fights by its [Reflexes](/rhoamate/reflexes) rules. You play one hero; the others come along.

In the campaign acts Follow works for free. A license unlocks it everywhere; one license covers one game instance. See [Licenses and sign-in](/getting-started/licenses). Everything from the free RhoaMate is included.

## A companion that follows the party leader

You need:

- a separate Path of Exile 2 instance for the companion, attached to the app (see [First launch](/getting-started/first-launch));
- the companion and your main character in one party, with the main character as party leader;
- outside the campaign acts, an active RhoaBot Follow license;
- Reflexes rules for the companion: at least an attack with **Target** → **Combat target** and a life flask.

Steps:

1. On the companion's character page, click **Follow**.
2. Tick **Auto follow**.
3. Leave **Follow target · Strategy** on **PartyLeader** — the companion follows the party leader.
4. Expand **Formation** and drag the bot to where it should stay. See below.
5. Go back to the character page and turn **Automation** on (the **Insert** key by default).

![Follow: Auto follow, Strategy and Follow even in safe zones](/assets/screens/follow-settings.webp)

The companion follows the leader, walks around obstacles and follows them into other zones. It attacks monsters by its own Reflexes rules.

In towns and hideouts the companion stays put by default. To have it follow there too, tick **Follow even in safe zones**.

## Where the companion stays: the formation editor

You set the formation with the mouse on a diagram. The leader is in the middle; the arrow shows where they face. The rectangle is the area where the bot stays.

The frame is the bot's own screen in the game's perspective, so you see how close to the leader it stays. In a new profile the bot stands 200 units behind the leader.

![Formation editor: the bot's screen, the leader, the target area, the follow leash and the loot range](/assets/changelogs/621/follow-formation.en.webp)

- Drag the bot to move its area.
- Drag the corners to resize it. Hold **Shift** to change width and depth separately.
- The buttons under the diagram reset it, zoom out, fit the view and zoom in.

The top right corner shows the distance to the leader for the current area.

| Setting | What it does |
| --- | --- |
| Auto follow | Turns following on. |
| Follow target · Strategy | Whom to follow. **PartyLeader** follows the party leader. |
| Follow even in safe zones | Follow the leader in towns and hideouts too. Off by default. |
| Bot area (Target area) | Where the bot stays relative to the leader. Set by dragging on the diagram. |
| Follow leash | Beyond this distance from the leader the bot drops everything else and returns to formation. 0 turns the leash off. The dashed circle on the diagram. |
| Stop radius | The bot does not need to land exactly on its spot. This is how close is close enough. |
| Align with leader facing | The area turns when the leader turns. On by default. Turn it off to keep the area pointing the same way on the map. |
| Navigate around terrain | Go around walls and obstacles on the way to the spot instead of moving straight there. |

## Loot and the backpack

The companion picks up loot by [Pickit](/farm/pickit) rules. When the backpack is full, it opens a portal, unloads in town and comes back. If you do not want these trips, open the profile editor → **Items** → **Stash** and untick **Go to town when the backpack is full**.

![Stash section: Go to town when the backpack is full](/assets/changelogs/621/town-trip.en.webp)

## Common questions

**The companion stands still in town.** That is the default. Tick **Follow even in safe zones**.

**The companion does not attack.** Attacks come from Reflexes. Check that a skill has a rule with **Target** and that **Automation** is on.

**Do I need a license for my main character?** A license is needed for every game instance that runs Follow. If you play your main hero yourself and use only Reflexes, the free RhoaMate is enough.

## What next

- [Follow bot for PoE 2](/guides/follow-bot) — what you need and how to set up a companion from scratch.
- [Reflexes](/rhoamate/reflexes) — attack and flask rules for the companion.
- [Zone farming](/farm/zones) — RhoaBot Farm.
