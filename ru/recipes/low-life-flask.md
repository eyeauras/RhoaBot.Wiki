---
title: Флакон при низком здоровье
description: Скрипт, который пьёт флаконы жизни и маны, когда здоровье или мана падают ниже порога
published: true
date: 2026-12-10T00:00:00.000Z
tags: rhoabot, rhoamate, scripting, flasks, recipe, ai-translated
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Флакон при низком здоровье

Этот скрипт пьёт флакон жизни, когда здоровье падает ниже 50%, и флакон маны, когда мана падает
ниже 25%.

Если больше ничего не нужно, то же самое без кода делают [Рефлексы](/ru/rhoamate/reflexes).
Скрипт пригодится, когда нужны свои условия.

## Что нужно заранее

- Флакон жизни стоит в слоте пояса 0, флакон маны — в слоте 1. Слоты 2–4 — талисманы.
- На флаконах стандартные клавиши игры `1` и `2`. `World.Flasks.Use` жмёт стандартные клавиши
  пояса и не знает о переназначенных.
- Автоматизация включена: правила работают только при ней.

## Скрипт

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

## Что вы увидите

Когда здоровье опускается ниже половины, скрипт пьёт флакон жизни, а в логе появляется
«Life flask used». Повторно флакон нажимается не раньше чем через секунду. Флакон маны работает
так же, но на 25%.

## Как это работает

- Проценты в компоненте `Life` — доли от 0 до 1, то есть 50% — это `0.5`. `HPPercentage` может
  быть `null`, это ловит проверка `!= null`.
- `CanBeUsed` равно `true`, когда в слоте хватает зарядов на одно использование. Другие условия
  предмета оно не проверяет.
- `Use(index)` возвращает `true`, если нажатие поставлено в очередь. Что вы вылечились, оно не
  подтверждает.
- `.Cooldown(1000)` не даёт правилу жать флакон при каждой проверке.
- Талисманы в слотах 2–4 работают так же через `Item(i)` и `Use(i)`.

Про ожидания и время — на странице [Выполнение скриптов, ожидания и таймеры](/ru/scripting/execution-and-waits).
