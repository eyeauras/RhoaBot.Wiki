---
title: Script execution, waits and timers
description: Sequential actions, independent rules, Sleep, WaitUntil, timers, async code and what happens on stop
published: true
date: 2026-12-10T00:00:00.000Z
tags: rhoabot, rhoamate, scripting, sleep, wait, timer
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Script execution, waits and timers

Write actions in the order you want them to happen. `Sleep` pauses that sequence, and other rules
keep running meanwhile. You do not need `async` or `await` for it.

```ts
OnTimer(100).Do(() => {
  Info("Starting");
  Sleep(1000);
  Info("One second later");
});
```

## Choose the operation

| Operation | What it does |
| --- | --- |
| `OnTimer(ms).Do(action)` | Repeats a rule. The next run starts `ms` milliseconds after the previous run has finished. |
| `Sleep(ms)` or `Wait(ms)` | Pauses the current sequence. Returns nothing. `Wait` is an exact alias of `Sleep`. |
| `WaitUntil(condition, options?)` | Checks a condition until it is true or the timeout runs out. Returns `true` or `false`. |
| `setTimeout(callback, ms?, ...args)` | Schedules a separate one-time callback. Returns a number you can cancel with. |
| `clearTimeout(handle)` | Cancels a callback that has not started yet. |
| `setInterval(callback, ms?, ...args)` | Schedules a repeated callback. Cancel it with `clearInterval(handle)`. |
| `await promise` | Ordinary JavaScript waiting inside an `async` function. |

All times are in milliseconds. They must be real, finite numbers of zero or more; fractions are
fine. Strings, negative numbers, `NaN` and `Infinity` cause an error. `Sleep` needs its argument;
a missing `setTimeout` delay means zero. A delay is a minimum: the code continues on the next tick
after the deadline, never earlier.

## One sequence stays in order

`Sleep` pauses the whole current call chain: helpers, loops and ordinary `forEach` callbacks keep
their normal order.

```ts
function processItem(item: string) {
  Info(`Starting ${item}`);
  Sleep(1000);
  Info(`Finished ${item}`);
}

OnTimer(500).Do(() => {
  ["first", "second", "third"].forEach(processItem);
  Info("All items finished");
});
```

Each item finishes before the next one starts, and the last message comes after the third item.
`Sleep(0)` waits until at least the next tick.

Local variables keep their values across a wait. Other rules can change shared objects while
yours waits, and game objects you read before the wait can be out of date. Read the game state
again after waiting.

## Several rules

A rule never runs twice at the same time. While it is busy (its `.If`, its `.Do` and any Promise
that `.Do` returns), it does not start again and does not queue missed runs. Other rules are
independent.

```ts
OnTimer(100).Do(() => {
  Info("A started");
  Sleep(1000);
  Info("A finished");
});

OnTimer(100).Do(() => {
  Info("B started");
  Sleep(300);
  Info("B finished");
});
```

If both start at time zero, A finishes around 1000 ms and can start again around 1100 ms. B
finishes around 300 ms and starts again around 400 ms, so B runs several times while A waits.
Real times follow the ticks, so treat these numbers as approximate.

`OnTimer` counts its period from the end of the previous run, not from its start. Even
`OnTimer(0)` waits for the next tick. A hotkey pressed while its rule is busy does not start a
second run.

## Waiting in a condition

`Sleep` is allowed inside `.If(...)`. The action starts only if the condition then returns `true`.

```ts
OnTimer(100)
  .If(() => {
    Sleep(500);
    return World.Input.IsKeyDown(Key.F1);
  })
  .Do(() => Info("F1 is held after the pause"));
```

The key is checked after the 500 ms pause. The rule stays busy the whole time. If the condition
returns `false`, the run ends without `.Do` and the next period starts.

## WaitUntil

```ts
OnTimer(100).Do(() => {
  const pressed = WaitUntil(
    () => World.Input.IsKeyDown(Key.F1),
    { timeoutMs: 5000, pollIntervalMs: 50 },
  );
  Info(pressed ? "F1 pressed" : "Timed out");
});
```

| Option | What it does |
| --- | --- |
| `timeoutMs` | How long to keep checking. Omitted: wait until success or stop. `0`: check once. |
| `pollIntervalMs` | Pause between checks. Omitted: 50 ms. `0`: once per tick. |

`WaitUntil` checks the condition right away, then after each pause. A `true` result on the last
check still counts as success. The condition must return a boolean, not a Promise. If it throws,
the exception goes up to your code as usual.

The timeout is checked between condition calls. It does not interrupt a condition that sleeps or
runs for long, so keep conditions short and read the game state inside them.

## setTimeout and clearTimeout

```ts
OnTimer(1000).Do(() => {
  setTimeout((message) => {
    Info(String(message));
    Sleep(100);
    Info("Callback finished");
  }, 500, "Callback started");
  Info("Do finished; the callback runs separately");
});
```

`setTimeout` returns at once. The callback runs no earlier than its delay and the next tick. Extra
arguments are passed to it unchanged. Only functions are accepted, not strings of code.

The callback may use `Sleep` or return a Promise, but scheduling it does not keep the calling rule
busy. A rule that runs every 100 ms can pile up callbacks with 1000 ms delays. For one sequential
operation, put `Sleep` straight into the rule.

```ts
const handle = setTimeout(() => Info("This will be cancelled"), 1000);
clearTimeout(handle);
```

`clearTimeout` cancels a callback that has not started, even if its time has already come. It
cannot stop a callback that is already running. Unknown handles do nothing. Each handle is unique
within the running script.

`setInterval` schedules the next call without waiting for the current one to finish, so calls can
overlap. For repeated automation that must stay in order, use `OnTimer`.

## async and await

Normal JavaScript Promises work as usual:

```ts
function pause(ms: number) {
  return new Promise<void>(resolve => setTimeout(resolve, ms));
}

OnTimer(100).Do(async () => {
  Info("Started");
  await pause(1000);
  Sleep(500);
  Info("Finished");
});
```

At `await`, `.Do` returns a pending Promise. The rule stays busy until that Promise settles,
including the later `Sleep`. A rejected Promise is a script error. Returning a Promise directly
also keeps the rule busy: `OnTimer(100).Do(() => pause(1000));`.

A Promise you ignore is not waited for:

```ts
OnTimer(100).Do(() => {
  pause(1000);
  Info("Right after scheduling");
});
```

For everyday sequences, use `Sleep`. With `async` code the usual JavaScript rules apply:
`forEach(async item => { await pause(1000); })` does not wait for the callbacks, while
`forEach(item => { Sleep(1000); })` runs in order.

An `async` function runs normally until its first `await`. A `Sleep` before that point pauses the
caller too, so `Promise.all([work("A"), work("B")])` with `Sleep` inside `work` runs A first, then
B. Use separate rules when you want things to run side by side.

## Stop and cleanup

When automation stops, the app drops its running sequences, sleeping code, scheduled callbacks and
pending Promise continuations. Turning automation on again starts fresh runs; old ones never wake
up and send input.

- Stop does **not** run JavaScript `finally` blocks in dropped code. The app releases the keys the
  script was holding. Normal completion and ordinary exceptions still run `finally` as usual.
- `OnAutomationInactive(action)` runs each time automation goes from on to off. Its own waits can
  continue while automation is off, with restricted input.
- `OnUnload(action)` runs before the script reloads or unloads. Only the part before its first
  `Sleep` or pending `await` runs.
- `OnHotkey(...).Panic()` keeps an emergency-stop hotkey working while automation is off:

```ts
OnHotkey("F8", HotkeyScope.Global).Panic().Do(() => World.Input.ReleaseAll());
```

## Holding a key

```ts
OnTimer(100).Do(() => {
  World.Input.KeyDown(Key.Space);
  try {
    Sleep(1000);
  } finally {
    World.Input.KeyUp(Key.Space);
  }
  Sleep(100);
});
```

Space is held for at least one second, released, and then the rule waits another 100 ms. If you
stop automation during the hold, the app releases the key even though `finally` does not run.

For random pauses use `Random(min, max)`: it returns a whole number from `min` up to, but not
including, `max`. `Math.random()` works too.

Ready examples are in [Waiting recipes](/recipes/waiting).
