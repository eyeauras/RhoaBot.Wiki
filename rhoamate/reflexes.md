---
title: Reflexes
description: Reflexes drinks flasks, uses skills and dodges by your rules. How to set up a life flask, an attack and a dodge
published: true
date: 2026-12-23T16:00:00.000Z
tags: rhoamate, reflexes, flasks, skills, ai-translated
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Reflexes — flasks, skills and dodge by rule

Reflexes is the main feature of the free RhoaMate. Every flask and skill slot gets its own rule: "if health is below 70%, drink the flask". RhoaMate watches your character and presses the key for you while you play as usual.

Reflexes is also part of the paid RhoaBot Follow and RhoaBot Farm: companions and the farm bot fight by the same rules.

## Drink a life flask below 70% health

First start Path of Exile 2, enter the game with your character and wait until RhoaMate connects — see [First launch](/getting-started/first-launch). The flask must be on your belt.

New profiles already have the life flask at 60% or below and the mana flask at 50% or below. To change the threshold:

1. On the character page, click **Reflexes**.
2. At the top, click the first flask slot — **HP**. Its rule opens below.
3. Tick **Health**, choose **Less than** and enter **70 %**.
4. Make sure the rule switch to the left of the slot name is on.
5. Go back to the character page and check that **Automation** is on. You can switch it there or with the **Insert** key.

![Life flask rule: slot, condition, reaction and cooldown](/assets/callouts/batch1/en/reflexes-life-flask.webp)

The current value is shown to the right of the condition. While health is above the threshold, an empty circle is shown next to it. As soon as health drops below 70%, the condition passes and RhoaMate presses the flask key.

A mana flask works the same way: slot **MP**, condition **Mana** → **Less than**.

## Attack the nearest monster

1. In the slot bar on the right, click a skill slot, for example **Q**.
2. Tick **Target** and choose **Combat target** — the monster RhoaMate currently picks for combat.
3. In **Reaction**, choose **Hold** if the skill has to be held down, or **Tap** if a short press is enough.

![Skill rule: Target is Combat target with Require line of sight, and a Target distance of 700 units](/assets/changelogs/620/reflexes-distance.en.webp)

**Require line of sight** keeps the skill from firing at a monster your character cannot see directly. Usually you leave it on.

To use the skill only up close, tick **Target distance** and set the number. Hover over the icon next to it to see that distance on the game screen.

## Dodge at low health

Dodge is the **Dodge** slot (the **Space** key). For example, to dodge when health is below 40%:

1. Click the **Dodge** slot.
2. Turn the rule on with its switch.
3. Tick **Health**, choose **Less than** and enter 40.
4. Set **Cooldown** to a pause such as 2000 ms so dodges do not chain.

## When rules do not fire

By default rules work only in combat areas and only while the character is alive. In towns and hideouts RhoaMate presses nothing.

A skill is not pressed while it is not ready or while the character is busy with another action.

Where rules work is set with the gear button above the slots: **Settings** → **Area type**. By default only **Combat** is ticked. **Peaceful** includes both Town and Hideout. The setting applies to all slots.

![Area type with only Combat ticked](/assets/screens/reflexes-area-type.webp)

## Rule settings

| Setting | What it does |
| --- | --- |
| Rule switch | Turns this slot's rule on or off. |
| Load preset… | Fills the slot with ready settings: **Main attack** for skills, **Life flask** and **Mana flask** for flasks. **Empty slot** clears it. |
| Priority (**High**, **Medium**, **Low**) | Which slot wins when several are ready. **High** goes before **Medium** and **Low** within the skills or within the flasks. With equal priorities, ready slots take turns. |
| Health | Your remaining health. For example **Less than** 70 %. |
| Energy shield | Your remaining energy shield. |
| Mana | Your remaining mana. |
| Spirit | Available spirit as a percentage of total spirit. |
| Glory | Glory fill of the skill in this slot. Skill slots only. |
| Leader distance | How far away your party leader is. Useful for companions in [RhoaBot Follow](/follow/follow). |
| Buff | A buff is present, missing or about to expire. |
| Nearby monsters | How many monsters are around you, by distance and rarity. |
| Target distance | How far away the combat target is. |
| Area type | Limits this slot to the selected kinds of areas. |
| Target | What to aim at: **Combat target** or **Party Leader**. Skill and dodge slots. |
| Reaction | **Tap** is a short press, **Hold** holds the key down. |
| Cooldown | Pause in milliseconds before this slot can fire again. The button next to it picks a random pause between a minimum and a maximum. |
| Cooldown strategy | When the pause starts. **Track Keypress** starts it when the key press ends, **Track Action** when the character finishes the skill. **Auto** picks one of them by the reaction. |

## Overlay

Over the game, RhoaMate shows Reflexes rule status and cooldowns above the skill and flask slots. You can see what fired and why.

## What next

- [Auto flask and auto skills](/guides/auto-flask) — a short setup from scratch.
- [Reflexes with a gamepad](/guides/gamepad) — the driver and the controller to choose in the game.
- [Radar](/rhoamate/radar) — area layout and routes, also free.
- [A companion that follows the leader](/follow/follow) — RhoaBot Follow.
- [FAQ](/faq)
