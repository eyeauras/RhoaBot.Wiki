---
title: Auto farm and pickup
description: Run farming and loot pickup from the app, and use a script to stop automation on low life or a hotkey
published: true
date: 2026-12-23T00:00:00.000Z
tags: rhoabot, scripting, farm, automation, recipe
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Auto farm and pickup

Farming, loot pickup and stashing are built into RhoaBot Farm. You set them up in the app, not in
a script. A script adds your own safety rules on top: here, it stops automation when life gets
low and gives you an emergency-stop hotkey.

## Before you start

- RhoaBot with a license: scripts run in the game only with one. See [Licenses](/getting-started/licenses).
- Farming is set up: see [Zone farming](/farm/zones) or [Map farming](/farm/maps).
- Loot rules are set up: see [Pickit](/farm/pickit).

## Script

```ts
// Stop all automation when life drops below 20%.
OnTimer(250)
  .If(() => {
    const hp = World.Player?.GetComponent(EntityComponent.Life)?.HPPercentage;
    return hp != null && hp < 0.2;
  })
  .Do(() => {
    Warn("Life below 20%, stopping automation");
    World.Automation.SetEnabled(false);
  });

// F8 stops automation and releases held keys, from any window.
OnHotkey("F8", HotkeyScope.Global)
  .Panic()
  .Do(() => {
    World.Automation.SetEnabled(false);
    World.Input.ReleaseAll();
  });
```

## What you will see

Start farming as usual. If life falls under 20%, the script log shows the warning and automation
stops. Pressing F8 at any time stops automation, even when the game window is not active.

## How it works

- `World.Automation.SetEnabled(false)` stops all automation, including farming and pickup. Read
  `World.Automation.IsEnabled` to see the current state.
- `.Panic()` keeps the hotkey rule working while automation is off or the game is in the
  background. In that state only a few commands take effect: releasing keys, turning automation
  off, and drawing on or clearing the overlay.
- Keep your own rules light. Flask and overlay scripts can run next to farming: see
  [Low-life flask](/recipes/low-life-flask) and [HP overlay](/recipes/hp-overlay).

Older pages showed `SetAutoFarm`, `SetAutoPickup`, `SetAutoStash` and `SetAutoFollow`. These
functions are not in the current declarations. Turn individual features on and off in the app.
