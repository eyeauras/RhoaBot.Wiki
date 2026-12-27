---
title: Auto flask and auto skills in Path of Exile 2 (PoE 2)
description: "How to make flasks and skills press themselves in PoE 2: life and mana thresholds, attacks, dodge roll. And what the game's rules say about it"
published: true
date: 2026-12-27T00:00:00.000Z
tags: rhoamate, reflexes, auto flask, auto skills, path of exile 2, poe 2, ai-translated
editor: markdown
dateCreated: 2026-12-27T00:00:00.000Z
---

# Auto flask and auto skills in Path of Exile 2 (PoE 2)

An auto flask is a rule: "life is below 60%, drink the flask". A program watches your character and presses the key while you play as usual. Auto skills work the same way: the attack is pressed for you when there is a target nearby and the skill is ready.

PoE 2 itself has no such setting. This page shows how to do it with [RhoaMate](https://rhoa.bot/en/product/rhoamate), which is free and has no trial period.

> **This is against the game's rules.** The developers of Path of Exile 2 allow only macros that you start yourself, with one action per key press. Programs that interact with the game are forbidden, and an account can be terminated for using them. See their [third-party policy](https://www.pathofexile.com/developer/docs). Decide for yourself whether you want to take that risk with your account.
{.is-warning}

## Turn on the auto flask

1. Download RhoaMate, unpack the archive and run the app.
2. Start Path of Exile 2 and enter the game with your character. RhoaMate connects by itself.
3. Go and fight. The life flask is already set to 60% or below, the mana flask to 50% or below.

The **Insert** key turns all automation off and on again without leaving the game.

## Change the threshold

1. On the character page, click **Reflexes**.
2. Click the **HP** slot, which is the life flask. The mana flask is the **MP** slot.
3. In the **Health** row, choose **Less than** and enter your percentage.

![Life flask rule: slot, condition, reaction and cooldown](/assets/callouts/batch1/en/reflexes-life-flask.webp)

If the flask is used too late, raise the threshold. If you run out of charges before the fight ends, lower it. For an energy shield build, tick **Energy shield** instead of **Health**.

## Turn on an auto skill

1. In **Reflexes**, click a skill slot, for example **Q**.
2. In **Load preset…**, choose **Main attack**. It fills in ready settings for an attack.
3. For a skill that has to be held down, set **Reaction** to **Hold**.

A skill is not pressed while it is not ready or the character is busy. If several are ready, the one with the higher priority goes first.

Skills have other conditions too:

| Task | Condition |
| --- | --- |
| Use an area skill only when there are many monsters | **Nearby monsters** |
| Renew a buff when it is about to run out | **Buff** |
| Use a skill only up close | **Target distance** |
| Keep the last of your mana | **Mana** |

## Add a dodge roll

Click the **Dodge** slot, turn the rule on and set **Health** to less than 40%. Set **Cooldown** to 2000 ms so that dodges do not chain.

## How this differs from a macro and a bot

| | What it does |
| --- | --- |
| Macro | Presses keys when you start it. It does not see the state of your character. |
| RhoaMate | Presses flasks and skills by your rules. You walk and choose where to fight. |
| Bot | Plays without you: walks through zones and picks up loot. That is [RhoaBot Farm](https://rhoa.bot/en/product/rhoabot-farm). |

## Questions

### Why is the flask not used in town?

That is intended. By default rules work only in combat areas and while the character is alive.

### Can I turn on flasks only, without skills?

Yes. Every slot has its own rule. Flasks are on from the start, skills only where you set them up.

### Can I see what fired?

Yes. Above the flask and skill slots RhoaMate shows which rule is on and how long until the next press.

### Is it really free?

Yes, all of RhoaMate is free, including the radar.

## What next

- [All Reflexes settings](/rhoamate/reflexes)
- [Radar: exits, bosses and rewards on the map](/rhoamate/radar)
- [Download RhoaMate](https://rhoa.bot/en/product/rhoamate)
