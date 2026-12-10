---
title: RhoaBot Follow
description: A companion follows the party leader, keeps its place in formation and fights by Reflexes rules
published: true
date: 2026-12-10T00:00:00.000Z
tags: rhoabot, follow, formation, companion, ai-translated
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# RhoaBot Follow — a companion that follows the leader

RhoaBot Follow turns your extra characters into companions. Each companion follows the party leader, keeps its place in formation and fights by its [Reflexes](/rhoamate/reflexes) rules. You play one hero; the others come along.

Follow is a paid license. One license covers one game instance: three companions need three licenses. See [Licenses and sign-in](/getting-started/licenses). Everything from the free RhoaMate is included.

## A companion that follows the party leader

You need:

- a separate Path of Exile 2 instance for the companion, attached to the app (see [First launch](/getting-started/first-launch));
- the companion and your main character in one party, with the main character as party leader;
- an active RhoaBot Follow license;
- Reflexes rules for the companion: at least an attack with **Target** → **Nearest Monster** and a life flask.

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

![Formation editor: bot area, loot leash, distance to leader](/assets/callouts/batch1/en/follow-formation.webp)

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
| Loot leash | How far the bot can go from the leader for loot before following becomes more important. The dashed circle on the diagram. |
| Stop radius | The bot does not need to land exactly on its spot. This is how close is close enough. |
| Align with leader facing | The area turns when the leader turns. Turn it off to keep the area pointing the same way on the map — the diagram then says **Area keeps a fixed direction**. |
| Navigate around terrain | Go around walls and obstacles on the way to the spot instead of moving straight there. |

## Common questions

**The companion stands still in town.** That is the default. Tick **Follow even in safe zones**.

**The companion does not attack.** Attacks come from Reflexes. Check that a skill has a rule with **Target** and that **Automation** is on.

**Do I need a license for my main character?** A license is needed for every game instance that runs Follow. If you play your main hero yourself and use only Reflexes, the free RhoaMate is enough.

## What next

- [Reflexes](/rhoamate/reflexes) — attack and flask rules for the companion.
- [Zone farming](/farm/zones) — RhoaBot Farm, once it is on sale.
