---
title: Автофарм и подбор лута
description: Фарм и подбор лута работают из приложения, а скрипт останавливает автоматизацию при низком здоровье или по горячей клавише
published: true
date: 2026-12-23T00:00:00.000Z
tags: rhoabot, scripting, farm, automation, recipe, ai-translated
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Автофарм и подбор лута

Фарм, подбор лута и сброс в тайник встроены в RhoaBot Farm. Их настраивают в приложении, а не в
скрипте. Скрипт добавляет поверх свои правила безопасности: здесь он выключает автоматизацию при
низком здоровье и даёт клавишу аварийной остановки.

## Что нужно заранее

- RhoaBot с лицензией: без неё скрипты в игре не запускаются. См. [Лицензии](/ru/getting-started/licenses).
- Настроен фарм: см. [Фарм зон](/ru/farm/zones) или [Фарм карт](/ru/farm/maps).
- Настроены правила лута: см. [Pickit](/ru/farm/pickit).

## Скрипт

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

## Что вы увидите

Запустите фарм как обычно. Если здоровье упадёт ниже 20%, в логе появится предупреждение и
автоматизация выключится. F8 выключает автоматизацию в любой момент, даже если окно игры не
активно.

## Как это работает

- `World.Automation.SetEnabled(false)` выключает всю автоматизацию, включая фарм и подбор.
  Текущее состояние показывает `World.Automation.IsEnabled`.
- `.Panic()` оставляет правило горячей клавиши рабочим, когда автоматизация выключена или игра в
  фоне. В этом состоянии действуют только некоторые команды: отпустить клавиши, выключить
  автоматизацию, нарисовать или очистить оверлей.
- Делайте свои правила лёгкими. Рядом с фармом могут работать скрипты флаконов и оверлея: см.
  [Флакон при низком здоровье](/ru/recipes/low-life-flask) и
  [Здоровье на экране](/ru/recipes/hp-overlay).

На старых страницах были `SetAutoFarm`, `SetAutoPickup`, `SetAutoStash` и `SetAutoFollow`. В
текущих объявлениях этих функций нет. Отдельные функции включайте и выключайте в приложении.
