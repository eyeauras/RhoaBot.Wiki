---
title: Pickit
description: Pickit rules decide what the bot picks up and what happens to every item
published: true
date: 2026-12-10T00:00:00.000Z
tags: rhoabot, farm, pickit, loot, ai-translated
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

> Pickit is part of RhoaBot Farm, which is not on sale yet: it is in closed testing. This page describes how Pickit works now.
{.is-warning}

# Pickit — what to pick up and where it goes

Pickit is a list of loot rules. Each rule has conditions ("currency", "rare rings", "worth at least 0.5 Divine") and a decision: put it in the stash, keep it in the inventory, leave it on the ground and so on. Rules are checked from top to bottom. When a condition fails, the next rule is checked.

Inventory rules also apply to items you put into the backpack yourself.

Which Pickit rule set a character uses, and whether it loots at all, is set in the profile editor → **Items** → **Pickup**: **Pickit** and **Auto loot**.

## Pick up everything worth at least 0.5 Divine

1. On the character page, click **Pickit**.
2. In **Loot rules**, click **+** to add a rule.
3. On the right, click the pencil next to **Rule** and name the rule, for example "Worth at least 0.5 Divine".
4. In **Common conditions**, tick **Market value** and set the minimum to 0.5 Divine Orb.
5. In the rule editor, choose the decision **Stash**. The rule list then shows it as "… → Stash".
6. Drag the rule by its handle on the left to the right place in the list.

![Pickit: the rule list on the left, the selected rule's conditions on the right](/assets/screens/pickit-rules.webp)

Prices come from poe.ninja for the current league and refresh about hourly. Currency-like items and unique items are priced. Other equipment never matches this condition.

## Conditions

All enabled conditions of a rule must match. They apply on the ground and in the inventory.

| Condition | What it checks |
| --- | --- |
| Ground label | Whether the item's label on the ground is visible. With this condition the rule applies only to items on the ground. It does not read the game's item filter. |
| Item name | The item's base name. A name chosen from the list matches exactly; typed text matches any name that contains it. Case does not matter. The **.\*** button switches to a regular expression. |
| Item type | Item class, **Rarity** and **Quest status**. |
| Stats | Item modifiers, such as total elemental resistance or maximum life. |
| Market value | The item is worth at least the given number of Divine Orbs. |
| Waystone tier | Waystone tier from 1 to 16. Items that are not waystones do not match. |
| Requirements | Not available yet — marked **Later**. |

**After identification (optional)** holds conditions checked after the item is identified. If a rule needs properties hidden until identification, the bot may pick the item up and identify it before deciding what to do with it — even when the rule's decision is to leave it.

## Decision

What to do with an item that matches the rule:

- put it in the stash;
- keep it in the inventory;
- salvage it at the bench;
- sell it;
- disenchant it;
- ignore it — the item stays on the ground.

Reforge and Drop will come later.

## The rule list

| Element | What it does |
| --- | --- |
| Selector at the top | The Pickit rule set. The pencil next to it renames it. |
| Search rules… | Search the rules. |
| + | Add a rule. |
| Handle on the left | Drag the rule. Order matters: higher goes first. |
| Checkbox | Turns the rule on or off. |
| Bin | Deletes the rule. |

## What next

- [Zone farming](/farm/zones)
- [Map farming](/farm/maps)
