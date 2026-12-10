---
title: Script best practices
description: Rules that keep scripts correct, cheap and safe to stop
published: true
date: 2026-12-10T00:00:00.000Z
tags: rhoabot, rhoamate, scripting, best practices
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Script best practices

These rules keep a script correct, light on the game and safe to stop. The API itself is
described in [Getting started with scripts](/scripting/getting-started).

## Do

- **Look up names in the declarations.** `poebane.d.ts` is generated from the app's script
  bindings and is the source of truth. Check the exact name and signature there instead of
  guessing.
- **Check for null.** `World.Player` is `Entity | null`, and many fields return `null` while the
  game is loading or the data is not available. Use `?.` and check values before you act on them.
- **Read the game state where you use it.** Read it inside `.If(...)`, inside the `WaitUntil`
  condition and again after every `Sleep`. Values you read earlier do not update themselves.
- **Keep rule bodies short.** Read the few fields you need, decide, act, finish. Leave the
  pauses to `Sleep` and `WaitUntil`.
- **Limit how often an action repeats.** Use `.Cooldown(ms)` or a longer `OnTimer` period so a
  rule does not press the same key on every tick.
- **Use the accessors.** Read entities, flasks and UI through `World`. They read the live game
  correctly.
- **Leave built-in automation to the app.** Follow, farming, loot pickup and stashing are set up
  in the app. A script can switch automation as a whole with `World.Automation.SetEnabled(...)`.
- **Add an emergency stop.** A global hotkey with `.Panic()` keeps working while automation is
  off: `OnHotkey("F8", HotkeyScope.Global).Panic().Do(() => World.Input.ReleaseAll())`.
- **Log at the right level.** `Trace` and `Debug` for details, `Info` for normal events, `Warn`
  and `LogError` for problems.

## Don't

- **Don't serialize the whole world.** `World` is a live view of game memory. Reading one field
  is cheap. Turning large parts of it into JSON on every tick creates a lot of work for nothing.
- **Don't busy-wait.** A loop that keeps checking without `Sleep` wastes time and blocks other
  rules. Use `WaitUntil` or `Sleep` instead.
- **Don't count on `finally` when automation stops.** Stop drops running code without running
  `finally`. The app releases held keys, but other cleanup belongs in `OnAutomationInactive` or
  `OnUnload`.
- **Don't hardcode addresses or offsets.** Use the accessors and fields such as `Entity.Path` and
  `Entity.Metadata`. Addresses change every run.
- **Don't invent APIs.** If a global, method or field is not in `poebane.d.ts`, it does not exist.
  The `apiHash` at the top of that file must equal `POEBANE_SCRIPT_API_HASH` in the running app.
  A different value means your copy of the declarations is from another build.
