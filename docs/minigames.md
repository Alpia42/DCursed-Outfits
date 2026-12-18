---
layout: default
title: Minigames
---

# Minigames

> **Spoiler warning:** This page explains the controls and what winning or losing can do. If you'd rather learn in game, stop here.

## Quick start

I make "heavy" use of DDNG's widgets so you'll be familiar with the games/assets.

- **Lock / struggle:** Guess the order of the four movement keys. **Hold** one key at a time and release it on the cue. (Basically like DDNG Contraption minigame, but with a upper window for holding to long and almost full randomness for the combinations)
- **Pin bars:** **Tap** the displayed keys to fill their bars. Keep every bar in its green window for one second similar to how you'd lock a pin in place. (can be quite rough without visual feedback from the bars)
- **AEL Struggle QTE:** Press the prompts in the order they appear, before they expire. This game only appears if you install the optional QTE mod.

For your first try, turn on **Show timing bar** and **Show pin bars** under **DCursed Outfits → Minigames** in the MCM. For device-specific outcomes or the pump plugs' separate minigame, see the [Scripted Device Guide](scripted-device-guide.md).

## Lock / struggle

You are familiar with this from DDNG Contraptions. Difficulty is also based on your mcm setting for it. The same timing game is used for picking a special **Aradia Snake Rogue** lock and for some attempts to resist the living armours. Lockpicking has vanilla lock sounds instead of the usual moans.

1. Try one of your movement keys: forward, left, back or right (**W**, **A**, **S**, **D** by default; **LT**, **LB**, **RT**, **RB** on a controller).
2. If it's the right key, hold it until the release window opens. With **Show timing bar** on, the bar changes colour and the text says **Let go**. With the bar off, listen for a grunt or, when picking a lock, for the pick to move.
3. Release during the window, then find the next key. A green flash marks a correct step before the last one. Repeat until you've entered the full order.

A wrong key or a release that's too early or too late sends you back to the start of the order. A critical mistake can change the order and make it longer. A fresh attempt starts with a new order. The sequence length and hold times normally follow your **Devious Devices NG** struggle settings.

Winning opens the lock or beats the current struggle. It doesn't automatically remove an armour you're resisting. Opening a menu stops the attempt (esc or console as inventory is locked in a scene); if you started it to resist an event, that can count as a loss.

## Pin bars

Each displayed key controls a different bar. You get two to four at random by default; **Pin bars count** can also fix the number from one to four (would recommend two or maybe I'm just too retarded to handle tapping 4 keys at once with different speeds and holding them in a window)

1. Tap a displayed key to fill its bar. Each tap adds 10 percentage points, and each bar drains on its own. Holding the key down won't keep filling it.
2. Tap until the bar turns green, then move to another key. Go back and tap earlier keys as their bars drain. If a bar goes too high, let it drain back into the green window. Each bar has its own window, so filling them all to the top won't work.
3. Get every bar into its window **at the same time** and keep them there for **one second**. If one slips out, the one-second count starts over when they're all back in.

With **Show pin bars** off, only the coloured key icons or labels are shown. A tap that lands in the window flashes a matching ring on your character: **green** for forward, **blue** for left, **gold** for back and **white** for right. If the prompts are in the way, a lower **Pin game layout height** moves them up. Its not all that helpful, but if you want to make it hard on yourself the lack of feedback is the way to go.

## AEL Struggle QTE

Install [Flash Games - Struggling QTE](https://www.nexusmods.com/skyrimspecialedition/mods/121909?tab=description) to make this game available. Follow the keys shown on screen in the order they appear. Mistakes take some health; correct inputs give some back. To change the available keys, use the QTE mod's own `Data/Interface/AELStruggling/Settings.json`, not the DCursed Outfits movement keys (although default is the same WASD).

## Choosing and practising games

- **Lock minigame** is the master switch for the games on this page, despite its name. Turn it off and a **33% chance to win** replaces the game. Your Snake Rogue lockpicking is still playable if only the separate **Struggle minigame** toggle is off.
- The **HS2 Tentaclekini** choke event picks evenly among the enabled **Struggle minigame**, **Pin bars minigame** and **AEL Struggle QTE** (if installed). If none are available or enabled, it uses the same 33% roll. Losing the game or the roll leads to the [blackout](scripted-device-guide.md#if-you-black-out).
- To practise a specific game, enable **Show debug options** on the MCM's **Minigames** page, leave just that game enabled, and select **Test minigame**. It starts when you close the menu. **Test pin ring colors** and **Test pin prompt position** let you check the pin cues and layout separately. The test pool includes the no-lock struggle, not the Snake Rogue lock itself.
- I'd recommend to disable the help text once you know the controls its just a "wall of text" explaining the controls whenever a game starts.
