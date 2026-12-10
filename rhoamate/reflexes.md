---
title: Reflexes
description: Reflexes drinks flasks, uses skills and dodges by your rules. How to set up a life flask, an attack and a dodge
published: true
date: 2026-12-10T00:00:00.000Z
tags: rhoamate, reflexes, flasks, skills, ai-translated
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Reflexes — flasks, skills and dodge by rule

Reflexes is the main feature of the free RhoaMate. Every flask and skill slot gets its own rule: "if health is below 70%, drink the flask". RhoaMate watches your character and presses the key for you while you play as usual.

Reflexes is also part of the paid RhoaBot Follow and RhoaBot Farm: companions and the farm bot fight by the same rules.

## Drink a life flask below 70% health

First start Path of Exile 2, enter the game with your character and attach the game to RhoaMate — see [First launch](/getting-started/first-launch). The flask must be on your belt.

1. On the character page, click **Reflexes**.
2. At the top, click the first flask slot — **HP**. Its rule opens below.
3. Click **Load preset…** and choose **Life flask**. The preset turns on the condition **Health** → **Less than** → **70 %**.
4. Make sure the rule switch to the left of the slot name is on.
5. Go back to the character page and turn **Automation** on — with the switch or the **Insert** key.

![Life flask rule: slot, condition, reaction and cooldown](/assets/callouts/batch1/en/reflexes-life-flask.webp)

The current value is shown to the right of the condition. While health is above the threshold, an empty circle is shown next to it. As soon as health drops below 70%, the condition passes and RhoaMate presses the flask key.

A mana flask works the same way: slot **MP**, preset **Mana flask**.

## Attack the nearest monster

1. In the slot bar on the right, click a skill slot, for example **Q**.
2. Click **Load preset…** → **Main attack**, or set it up by hand: tick **Target** and choose **Nearest Monster**.
3. In **Reaction**, choose **Hold** if the skill has to be held down, or **Tap** if a short press is enough.

![Lightning Spear skill slot: Target is Nearest Monster, Reaction is Hold](/assets/screens/reflexes-attack-skill.webp)

**Even if out of line of sight** lets the skill target a monster your character cannot see directly. Usually you leave it off.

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
| Load preset… | Loads a ready rule: **Empty slot**, **Life flask**, **Mana flask** for flasks, **Main attack** for skills. A preset replaces the slot's reaction, priority, conditions and cooldown. |
| Priority (**High**, **Medium**, **Low**) | Which slot wins when several are ready. **High** goes before **Medium** and **Low** within the skills or within the flasks. With equal priorities, slot order decides. |
| Health | Your remaining health. For example **Less than** 70 %. |
| Energy shield | Your remaining energy shield. |
| Mana | Your remaining mana. |
| Spirit | Available spirit as a percentage of total spirit. |
| Glory | Glory fill of the skill in this slot. Skill slots only. |
| Leader distance | How far away your party leader is. Useful for companions in [RhoaBot Follow](/follow/follow). |
| Buff | A buff is present, missing or about to expire. |
| Target | What to aim at, for example **Nearest Monster**. Skill and dodge slots. |
| Reaction | **Tap** is a short press, **Hold** holds the key down. |
| Cooldown | Pause in milliseconds before this slot can fire again. The button next to it picks a random pause between a minimum and a maximum. |
| Cooldown strategy | When the pause starts. **Track Keypress** starts it when the key press ends. The other option waits until the skill action in the game ends, including manual casts. Neither confirms that the skill actually went off. |

## Overlay

Over the game, RhoaMate shows Reflexes rule status and cooldowns above the skill and flask slots. You can see what fired and why.

## What next

- [Radar](/rhoamate/radar) — coming to RhoaMate, also free.
- [A companion that follows the leader](/follow/follow) — RhoaBot Follow.
- [FAQ](/faq)
