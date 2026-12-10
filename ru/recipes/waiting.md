---
title: Рецепты ожидания
description: Скрипты с паузами - шаги по порядку, независимые правила, ожидание клавиши и удержание клавиши, пока лидер далеко
published: true
date: 2026-12-10T00:00:00.000Z
tags: rhoabot, rhoamate, scripting, sleep, wait, recipe, ai-translated
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Рецепты ожидания

Готовые скрипты, которые делают паузы, ждут условия или держат клавишу. Каждый пример — отдельный
скрипт. Правила, на которых они построены, описаны на странице
[Выполнение скриптов, ожидания и таймеры](/ru/scripting/execution-and-waits).

Для всех примеров автоматизация должна быть включена: правила работают только при ней.

## Шаги по порядку рядом с независимым правилом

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

Что вы увидите: в логе три элемента идут один за другим, а между ними несколько раз появляется
«Independent rule completed».

## Ожидание клавиши с таймаутом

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

Что вы увидите: «F1 pressed», если нажать F1 в течение пяти секунд, иначе «Timed out».

## Удержание клавиши, пока лидер группы далеко

Держит пробел около секунды, когда лидер группы дальше 50 клеток сетки, потом делает короткую
паузу. Вместо пробела подставьте клавишу, которая нужна вам.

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

- `World.Party.Leader?.Entity` равно `null`, когда лидера нет в вашей локации, и тогда правило
  ничего не делает.
- Правило не накладывается само на себя и не копит запуски во время двух пауз.
- Если выключить автоматизацию во время удержания, `finally` не выполнится, но клавишу отпустит
  приложение.

## То же самое через Promise и await

Обёртки над Promise по-прежнему работают. Для простых последовательностей `Sleep` проще.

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

`async`-действие возвращает Promise, и правило занято, пока не закончатся обе паузы. Один только
вызов `setTimeout` правило занятым не держит.

При обычном завершении или исключении клавишу отпускает `finally`. Если выключить автоматизацию,
приложение бросает последовательность без `finally` и отпускает клавишу само.
