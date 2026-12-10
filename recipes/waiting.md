---
title: Waiting recipes
description: Scripts with pauses - sequential steps, independent rules, waiting for a key and holding a key while the leader is far
published: true
date: 2026-12-10T00:00:00.000Z
tags: rhoabot, rhoamate, scripting, sleep, wait, recipe
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Waiting recipes

Ready scripts that pause, wait for a condition or hold a key. Each example is a separate script.
The rules behind them are in [Script execution, waits and timers](/scripting/execution-and-waits).

All examples need automation to be on: rules run only while it is active.

## Steps in order, next to an independent rule

```ts
// Helpers and forEach stay in order; no async or await needed.
function showItem(item: string) {
  Info(`Starting ${item}`);
  Sleep(1000);
  Info(`Finished ${item}`);
}

OnTimer(500).Do(() => {
  ["first", "second", "third"].forEach(showItem);
  Info("All finished; the next run starts 500 ms later");
});

// This rule keeps running while the first one sleeps.
OnTimer(100).Do(() => {
  Wait(300);
  Info("Independent rule completed");
});
```

What you will see: the log shows the three items one after another, while "Independent rule
completed" appears several times in between.

## Wait for a key with a timeout

```ts
OnTimer(100)
  .If(() => {
    Sleep(50);
    return !World.Input.IsKeyDown(Key.F1);
  })
  .Do(() => {
    const pressed = WaitUntil(
      () => World.Input.IsKeyDown(Key.F1),
      { timeoutMs: 5000, pollIntervalMs: 50 },
    );
    Info(pressed ? "F1 pressed" : "Timed out");
  });
```

What you will see: "F1 pressed" when you press F1 within five seconds, otherwise "Timed out".

## Hold a key while the party leader is far

Holds Space for about a second whenever the party leader is more than 50 grid cells away, then
pauses briefly. Space stands for whatever key your setup needs.

```ts
OnTimer(100)
  .If(() => (World.Party.Leader?.Entity?.DistancePlayer ?? 0) > 50)
  .Do(() => {
    World.Input.KeyDown(Key.Space);
    try {
      Sleep(Random(1000, 1201));   // 1000 to 1200 ms
    } finally {
      World.Input.KeyUp(Key.Space);
    }
    Sleep(Random(50, 101));        // 50 to 100 ms
  });
```

- `World.Party.Leader?.Entity` is `null` when the leader is not in your area, so the rule does
  nothing then.
- The rule never overlaps itself and does not queue runs during the two pauses.
- If automation stops during the hold, `finally` does not run, but the app releases the key.

## The same with a Promise and await

Promise wrappers still work. For simple sequences `Sleep` is easier.

```ts
function waitMs(milliseconds: number) {
  return new Promise<void>(resolve => setTimeout(resolve, milliseconds));
}

OnTimer(100)
  .If(() => (World.Party.Leader?.Entity?.DistancePlayer ?? 0) > 50)
  .Do(async () => {
    World.Input.KeyDown(Key.Space);
    try {
      await waitMs(Random(1000, 1201));
    } finally {
      World.Input.KeyUp(Key.Space);
    }
    await waitMs(Random(50, 101));
  });
```

The `async` action returns a Promise, and the rule stays busy until both waits are over. Calling
`setTimeout` on its own would not keep the rule busy.

On normal completion or an exception, `finally` releases the key. If automation stops, the app
drops the sequence without running `finally` and releases the key itself.
