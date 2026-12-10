---
title: HP overlay
description: A script that shows your life and energy shield percentages as text above the character
published: true
date: 2026-12-10T00:00:00.000Z
tags: rhoabot, rhoamate, scripting, overlay, recipe
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# HP overlay

This script shows your life and energy shield as text above your character, for example
`HP 87%  ES 100%`.

## Before you start

- Automation is on: rules run only while it is active.

## Script

```ts
OnTimer(0).Do(() => {
  const life = World.Player?.GetComponent(EntityComponent.Life);
  if (!life) return;

  const hp = ((life.HPPercentage ?? 0) * 100).toFixed(0);
  const es = (life.ESPercentage * 100).toFixed(0);
  World.Osd.AddFloatingTextAtPlayer(`HP ${hp}%  ES ${es}%`);
});
```

## What you will see

A line of text floats above your character and updates as your life and energy shield change.
It disappears when automation stops.

## How it works

- Overlay drawings last one frame. `OnTimer(0)` repeats the rule on every tick, so the text stays
  on screen and follows the character.
- `HPPercentage` and `ESPercentage` are fractions from 0 to 1, so the script multiplies them by
  100.
- To place the text somewhere else in the world, use
  `World.Osd.AddFloatingTextInWorld(pos, text)`. For example, `pos` can be the `Pos` of an
  entity.
- To show a message for a few seconds without repeating it, use `WithTtl`:
  `World.Osd.WithTtl(3000).AddFloatingTextAtPlayer("Done")`.
- All these methods take an optional `color`: an object with `R`, `G`, `B` and `A` fields.

> Not verified against the current declarations: the value range of the `R`, `G`, `B`, `A`
> fields (0 to 255 or 0 to 1). The declarations do not state it, so the example uses the default
> color.

More drawing methods are listed in [Getting started with scripts](/scripting/getting-started#overlay).
