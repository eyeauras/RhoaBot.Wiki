---
title: Low-life flask
description: A script that uses the life and mana flasks when life or mana drops below a threshold
published: true
date: 2026-12-10T00:00:00.000Z
tags: rhoabot, rhoamate, scripting, flasks, recipe
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Low-life flask

This script drinks the life flask when life drops below 50% and the mana flask when mana drops
below 25%.

If that is all you need, [Reflexes](/rhoamate/reflexes) do it without code. Use the script when
you want your own conditions.

## Before you start

- The life flask is in belt slot 0 and the mana flask in slot 1. Slots 2 to 4 are charms.
- The flasks use the default game keys `1` and `2`. `World.Flasks.Use` presses the default belt
  keys and does not know about keys you rebound.
- Automation is on: rules run only while it is active.

## Script

```ts
// Life flask (slot 0) below 50% life, at most once per second.
OnTimer(100)
  .Cooldown(1000)
  .If(() => {
    const hp = World.Player?.GetComponent(EntityComponent.Life)?.HPPercentage;
    return hp != null && hp < 0.5 && World.Flasks.Item(0)?.CanBeUsed === true;
  })
  .Do(() => {
    if (World.Flasks.Use(0)) Info("Life flask used");
  });

// Mana flask (slot 1) below 25% mana, at most once per second.
OnTimer(100)
  .Cooldown(1000)
  .If(() => {
    const mana = World.Player?.GetComponent(EntityComponent.Life)?.ManaPercentage;
    return mana != null && mana < 0.25 && World.Flasks.Item(1)?.CanBeUsed === true;
  })
  .Do(() => {
    World.Flasks.Use(1);
  });
```

## What you will see

When life falls under half, the life flask is used and the script log shows "Life flask used".
The flask is not pressed again for at least a second. The mana flask works the same way at 25%.

## How it works

- Percentages in the `Life` component are fractions from 0 to 1, so 50% is `0.5`.
  `HPPercentage` can be `null`, which the `!= null` check handles.
- `CanBeUsed` is `true` when the slot has enough charges for one use. It does not check other
  conditions of the item.
- `Use(index)` returns `true` when the key press was queued. It does not confirm that you healed.
- `.Cooldown(1000)` stops the rule from pressing the flask on every check.
- Charms in slots 2 to 4 work the same way with `Item(i)` and `Use(i)`.

Waiting and timing are explained in [Script execution, waits and timers](/scripting/execution-and-waits).
