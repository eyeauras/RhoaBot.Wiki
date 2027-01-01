---
title: Reflexes with a gamepad in Path of Exile 2 (PoE 2)
description: "How to play PoE 2 with a gamepad while the bot drinks flasks and presses skills: the driver, choosing the Xbox Controller in the game and what to do when buttons are not pressed"
published: true
date: 2027-01-01T18:20:00.000Z
tags: rhoabot, reflexes, gamepad, controller, path of exile 2, poe 2, ai-translated
editor: markdown
dateCreated: 2027-01-01T18:20:00.000Z
---

# Reflexes with a gamepad in Path of Exile 2 (PoE 2)

You play with your own gamepad while the bot drinks flasks and presses skills. It works in RhoaBot from version 0.2.685 on.

![Reflexes on gamepad buttons: two sets of skills, the flasks and the dodge](/assets/screens/gamepad/reflexes.webp)

## How it works

The game listens to one gamepad only. So RhoaBot adds a second, virtual one: it repeats everything you press on yours and adds the presses of the bot. This is the one to choose in the game. You keep playing with your own gamepad.

## Set it up

1. Connect your gamepad, start the game and RhoaBot.
2. In RhoaBot open **Settings → Input** and install the driver in the **Gamepad** row. Restart Windows if the program asks you to.
3. Look at the number the row shows, for example **Xbox Controller #1**.

![The Gamepad row in the settings: the driver is installed, choose Xbox Controller #1 in the game](/assets/screens/gamepad/settings.webp)

4. In the game open **Options → Input**. **Input Method** has to be **Controller**.
5. In **Controller Device** choose the **Xbox Controller** with the same number and press **Save**.

![The game's options: Xbox Controller #1 is chosen in Controller Device](/assets/screens/gamepad/controller-device.webp)

That is all. You set up the rules for the buttons on the [Reflexes](/rhoamate/reflexes) page, as for the keyboard. Gamepad and keyboard have rules of their own, the flasks and the dodge are shared.

## If you have an Xbox gamepad

The game lists two Xbox Controllers then: yours and the virtual one. Choose the one whose number RhoaBot shows. The number can change when you reconnect the gamepad or restart the computer.

## Check the choice after a restart

The virtual gamepad exists only while RhoaBot runs. When you close the program it is gone, and the game may switch to the first gamepad in the list by itself. That is usually your real one.

So if Reflexes stay silent after RhoaBot was restarted, choose the **Xbox Controller** with the right number in **Controller Device** again and press **Save**.

## Buttons are not pressed

| What you see | What to do |
| --- | --- |
| "The game listens to another gamepad" | Choose the Xbox Controller with the number in the message. |
| "Connect a gamepad and start the game" | The virtual gamepad appears only when yours is connected. |
| "Install the driver…" | Settings → Input → Gamepad. |
| No error, but the bot does not press | Go back to the game window: with a gamepad, Reflexes work only while it is in front. |
| You touched the mouse and the game changed its controls | Press any button on the gamepad. This is what **Auto Input Method Detection** does. |

Two more limits:

- **Follow and Farm do not walk with a gamepad.** Switch the game to mouse or WASD for them.
- **Close the game's windows before a fight.** With the inventory or the map open, the bot can press a button in that window.

## What next

- [Reflexes: all conditions and settings](/rhoamate/reflexes)
- [Auto flask and auto skills](/guides/auto-flask)
