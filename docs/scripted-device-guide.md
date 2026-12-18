---
layout: default
title: Scripted Device Guide
---

# Scripted Device Guide

> **Spoiler warning:** This page explains how the scripted devices work, how to get them off, and what can happen along the way. If you'd rather find out in game, stop here.

- [Aradia Snake Rogue](#aradia-snake-rogue)
- [Aradia Living Armour](#aradia-living-armour)
- [HS2 Tentaclekini](#hs2-tentaclekini)
- [Pump Plugs](#pump-plugs)

## Before you start

Install **DCursed Outfits**, **Devious Devices NG**, and **DCurses External Events**, along with their listed requirements, including SexLab and its arousal dependency. Pick the packs you want in the DCursed Outfits installer. The conversions use the original outfits' meshes and textures, which aren't included. You can leave the original armor plugins disabled; keep the DCursed Outfits conversion plugins enabled. Build the matching BodySlide output where the pack calls for it.

**Fill Her Up** is optional. It enables natural feeding for Living Armour and HS2. Without it, each has its own craftable fallback salve. **Fuz Ro D-oh** is useful if unvoiced dialogue goes by too quickly.

Use the **DCursed Outfits** MCM to tune the devices and **Devious Curses → External Events** to see registered outfit events. Setting an outfit's weight to **0** stops that event from rolling; it doesn't take off anything you're already wearing. For set editing, see [Build your own outfits](build-your-own-outfits.md). For event chances, see [Outfit weights](outfit_weights.md).

## Aradia Snake Rogue

**Install:** Choose the **special device** option on the Aradia Snake Rogue installer page and install the original Aradia Snake Rogue meshes and textures. The generic version uses normal DD locks and has no theft mechanic. You can install either event set or both.

**What it does:** While you wear any special piece, looking at eligible loot can trigger a theft urge. If your hand starts reaching, press the on-screen prompt key to stop it. Miss the prompt and the item is taken as a normal Skyrim theft, so witnesses and bounty still matter. The value of eligible stolen items turns the pieces black one by one. Theft by hand also counts by default. The default target is **200 gold worth of eligible loot per piece**; one theft can only turn one piece black.

### Guards and rumours

Your crosshair can trigger more than a theft urge. Looking at a nearby guard while a special piece is on has a **15% chance** to make the armour tense up and briefly interrupt you. It shares the theft-urge cooldown, so it won't happen every time you look at a guard. The glance itself doesn't add bounty. Being seen stealing still can.

Ordinary passers-by can comment on the outfit or have an optional conversation about it. Those encounters don't open the locks. A blacksmith can inspect the markings and point you toward thieves; a guard can have a separate conversation about an existing local bounty. For the actual lockpick, you're still looking for a fence or a Khajiit caravan leader.

If you do what is natural and struggle against the device a few times you have a chance to get a note the unfortunate soul locked in this device before hid somewhere in it.

### How to get it off

1. **Turn the first piece black.** The order is **boots → gloves → shoulder → belt → armour → thigh**. **Examine** on the device shows its place in the order and whether it has turned black.
2. **Get a Black-Tipped Lockpick.** Talk to a fence or a Khajiit caravan leader. The offer asks for valuables, so bring gems and jewellery. Pay attention to the dialogue: the preferred reply can change when **Random preferred reply** is on. The blacksmith can point you toward thieves but can't open these locks. The dialogue with the fence or Khajiit may also result in a simple vibration event causing you to climax or in simple slavery if installed.

   **Who to ask for a Black-Tipped Lockpick**

   Talk to one of these NPCs while wearing a special Snake Rogue piece and the lockpick offer is available. The dialogue checks for these specific NPCs, not whether you’ve unlocked them as fences.

   | NPC | Where to look | Base Form ID |
   | --- | --- | --- |
   | Gulum-Ei | Solitude, near the East Empire Company | `00013284` |
   | Endon | Markarth | `00013395` |
   | Ma’dran | Khajiit caravan between Solitude and Windhelm | `0001B1D1` |
   | Ahkari | Khajiit caravan between Dawnstar and Riften | `0001B1D6` |
   | Ri’saad | Khajiit caravan between Whiterun and Markarth | `0001B1DB` |
   | Delvin Mallory | The Ragged Flagon, Riften | `0001CB78` |
   | Niruin | Thieves Guild, Riften | `0001CD91` |
   | Mallus Maccius | Honningbrew Meadery, near Whiterun | `0002BA8E` |
   | Tonilia | The Ragged Flagon, Riften | `000B8827` |

3. **Use Pick Lock on the next black piece.** It only works if every earlier piece is already off. Win the lock minigame to remove it. The matching generic piece goes into your inventory; it isn't equipped. Repeat in order until the set is off. Ordinary keys, cutting and struggling won't open a special piece, though a failed attempt may turn up a note.

**Useful settings:** On **DCursed Outfits → Snake Rogue**, look for **Hand thefts count**, **Stolen value per piece**, **Lockpick break chance**, and **Re-lock after jail strip**. The last is on by default, so a jail strip may take the gear off only for it to come back after you leave. The prompt key is on the General page.

## Aradia Living Armour

The MCM calls this **Living Tentacles**. The outfit comes in purple and red.

**Install:** Choose Living Armour and install the original **Aradia Living Armour (Jellyfish Edition)** assets. Build the required BodySlide meshes for your body, including the red variant if you leave both colours in the event pool. RaceMenu is needed for the mucus look to switch on and off, not for the basic device.

### What happens while you wear it

- **Feed checks:** The default **Feed interval** is **65 game minutes**, with each wait randomized from half to one and a half times the slider value. With Fill Her Up installed, a check can also follow a SexLab scene. If there's enough fill, the armour tries to feed. A successful feed adds a point of satiation and clears hunger. It can leave you alone afterward or trigger a short reaction, such as a stumble.
- **Hunger:** A few missed meals are more than a delay. Unfed hours also chip away at satiation. At **1–2 hours**, expect warning text. At **3–5**, hunger effects can drain stamina and raise arousal. At **6+**, the armour can crash your stamina, knock you down, or start a solo scene. A timed prompt before a hunger-triggered scene gives you a chance to resist; winning skips the scene, not the armour.
- **What to adjust:** The **Living Tentacles** MCM page shows satiation, hours unfed, and fill versus the feeding threshold. **Hunger effects** and **Desperate solo scene chance per hour** are separate settings. Set the scene chance to **0** if you don't want those desperate-hunger scenes.

### How to get it off

- **With Fill Her Up:** Reach **Feeds until they let go** (default **8** successful feeds). At the default settings, the armour usually releases normally. If **Slip inside chance** triggers, the worn armour comes off but the creature stays inside and starts a cure errand. Set that chance to **0** if you want normal release every time you satisfy it.
- **If it slips inside:** The armour coming off isn't the end. See [The cure errand](#the-cure-errand).
- **Without Fill Her Up:** In **DCursed Outfits → Living Tentacles**, choose **Give the salve recipe note**. At a cooking pot, craft **Anti-Parasite Salve** from **1 Troll Fat, 1 Void Salts, and 1 Spriggan Sap**, then use it while wearing the armour. This isn't the Purging Salve from the cure errand.
- **Struggle as a last resort:** A successful struggle can tear it off, but the default first chance is only **5%** and the chance halves after each failure. Failed attempts can drain health. Cutting always fails, and there is no working key or lockpick.

### The cure errand

Open **Something Inside** in your journal. Ask an **alchemist**, **court wizard**, or **temple priest** for help. The right kind of specialist is picked for each errand; if you try the wrong one, they'll point you to the right one. Ordinary townsfolk can also share rumours or react to what's happening, but they don't provide the treatment.

Talk to the specialist, gather what the journal lists, and return with **About the remedy**. The lists vary, so use your journal rather than shopping for a fixed recipe.

| Specialist | What to bring and what happens |
| --- | --- |
| Alchemist | Gather the reagents and drink the **Trial Draught** the alchemist gives you. Tell them how it went when you return. They make a **Purging Salve** that you use from your inventory. |
| Court wizard | Bring the arcane reagents and the requested **empty** soul gem. A filled one won't do. The wizard performs the purge on the spot. |
| Temple priest | Bring the requested gold and offerings. The priest performs a transfer ritual. If the scene can't start, you can return later and the offering isn't taken. |

If your journal asks for a **creature sample**, carry the **Empty Sample Vial** and use the fill prompt after an eligible SL scene with the listed creature type. The vial doesn't tell you what you collected and is not supposed to. You can turn off **Creature samples** under **DCursed Outfits → General → Cure errands**; with samples disabled or creature scenes turned off, the errand can ask for an extra ingredient instead.

A **wrong sample** coming from the wrong creature type can cause a backlash and send you back to get the right one. A **correct treatment** can also fizzle: it weakens the affliction and sends you to another specialist rather than asking you to repeat the same remedy. Follow the new journal objective in either case. The **Cure salve fail chance** setting controls the fizzle chance for all three treatments, despite the name.


#### Optional cure effects: SLIF NG and SGO4IF

Neither integration is required to finish **Something Inside**. Both are off by default. If you have the matching mod installed, go to **DCursed Outfits → Integrations** and turn on **Use SLIF NG** or **Use SGO4IF**. The options are unavailable when their mod isn't detected.

| Cure route | Optional effect |
| --- | --- |
| **Alchemist: Trial Draught** | With **SexLab Inflation Framework NG**, drinking the draught during the errand can start **Trial Swelling** (a unfortunate side effect swells your tits), before you get the Purging Salve. **Trial Draught breasts** controls the size; set it to **0** to skip this swelling. |
| **Temple priest: successful transfer** | With **SLIF NG**, a successful ritual has a **30% chance** to cause **Lingering Fertility** (the healers fertility is overspilling into your body for a while during the transfer... making your body look more "fertile". Tune **Healer breasts**, **Healer belly**, **Healer butt**, and **Healer body fullness** separately. A size of **0** leaves that part out. Body fullness uses the slider names under **Body fullness morphs**; you can add or remove sliders (probably even need to for BHUNP), but those names must match your BodySlide setup. |
| **Court wizard: successful purge** | With **Soulgem Oven 4 Integration Fork (SGO4IF)**, a successful purge has a **30% chance** to start a gem pregnancy if your character isn't already carrying gems. The wizard mentions it if it takes. The parasite is still cured; SGO4IF handles the pregnancy from then on. Older SGO4 builds aren't supported. |

**Trial Swelling** and **Lingering Fertility** grow over **24 game hours** and recede over the next **8**. Check **Current swelling** on the Integrations page. The two effects don't stack, and turning **Use SLIF NG** off ends an active cure swelling. A gem pregnancy is different: turning off **Use SGO4IF** prevents new ones from this errand, but it doesn't end one that's already started. Neither does **Reset mod state**.

## HS2 Tentaclekini

**Install:** Choose **HS2 Tentaclekini** and install the Tentaclekini meshes and textures from **Honey Select 2 Costume Pack Vol. 1**. Keep the DD conversion enabled. The original costume plugin isn't needed for the conversion.

### What happens while you wear it

- **Event checks:** The default **Event interval** is **65 game minutes**, with each wait randomized from half to one and a half times the slider value. When Fill Her Up fill is above or at the threshold, the scheduled event is a feed attempt. **Feed fails** (default **15%**) is the chance it fails outright without adding satiation. Successful feeds work toward release and can be followed by a short reaction.
- **Hungry events:** If there's not enough fill, or Fill Her Up isn't installed, the suit can roll a health, stamina or magicka drain, a stumble, a tease, a vibration, or a solo scene. The mix changes as hunger rises. Turning **Hunger effects** off stops those hungry events, but doesn't stop feeding when fill is available.
- **Look and resistance:** The suit swaps between idle and covering looks. It can cover up when there's enough fill, or during certain events. If a timed resist prompt appears before a solo scene, winning the minigame skips that scene but doesn't take the suit off. The **HS2 Tentaclekini** MCM page shows the current look, fill, hunger and satiation.

### How to get it off

- **With Fill Her Up:** Reach **Feeds until they let go** (default **8** successful feeds). At the default settings, the suit usually releases normally. If **Choke chance** triggers, winning the struggle leads to normal release. Losing leads to a [blackout](#if-you-black-out) that removes the suit. Set **Choke chance** to **0** for a normal sated release.
- **Without Fill Her Up:** In **DCursed Outfits → HS2 Tentaclekini**, choose **Give the salve recipe note**. At a cooking pot, craft **Tentacle Salve** from **1 Troll Fat, 1 Void Salts, and 1 Spriggan Sap**. Use it while wearing the suit. This is a separate recipe from Living Armour's salve, even though the ingredients are the same.
- **Struggle as a last resort:** Success removes the suit, but the default first chance is **5%** and halves after each failed struggle or cut. Cutting can't succeed; keys won't unlock it.

### If you black out

The Tentaclekini comes off during the blackout. The game picks from the outcomes that are available:

| Outcome | What happens |
| --- | --- |
| Wake where you fell | A few game hours pass and you wake in the same place. This outcome is always available. |
| Wake at an inn | You wake at an inn if an eligible innkeeper is available (The dialogue you get, if available, uses Dynamic Dialogue Replacer to lead into Helping Hand or what I may add in the future. |
| Something is still inside | If Living Armour is installed and no conflicting state or cure errand is active, you can wake where you fell with [the cure errand](#the-cure-errand) started. |
| Simple Slavery | If the optional mod is installed, the blackout can hand you off to its auction. If the handoff doesn't go through, you wake where you fell. |

## Pump Plugs

**Install:** On the **Naughty Slave Harness - Pump Plugs** installer page, select **[Predator] Naughty Slave Harness**. You need the original pack's meshes and textures, but not its plugin. Look for pieces named **(Pump)**. The plugs come with the outfit set, not as a separate curse event. You can find their inventory IDs in the [Outfit Library](outfit_library.md).

With the conversion installed, the pump settings appear under **General → Pump Plugs** and the optional belly slider under **Integrations**. Each plug starts empty and has its own count, up to 30. The device menu's **Check** option gives you a description; **DCursed Outfits → General → Pump Plugs** shows the actual counts. With **Pump plug bumps** on, running, sprinting, and occasional nearby NPC interactions can add air without you opening the menu.
The NPC's may also comment on depending on the state.

### Inflate or deflate

1. In the pump plug's device menu, select **Squeeze** or **Deflate**, then close the menu. Both open the same minigame. The choice just changes the opening instructions.
2. Hold **Forward** to inflate (**W** by default, **LT** on gamepad), or **Back** to deflate (**S** by default, **RT** on gamepad). Release when the camera shakes, roughly **2 seconds** in. The release window is **2–4 seconds**. Let go too soon or hold too long and that attempt misses.
3. A good squeeze adds one pump when inflating, or tries to let one out when deflating. At higher tiers, good timing doesn't guarantee the valve opens. To end the session, stop pressing the controls or open a menu.

### Inflation tiers and debuffs

The **fullest worn plug** sets your current tier; the two counts aren't added for debuffs. The deflate chance is for a correctly timed squeeze on the plug you're trying to deflate. The speed penalty applies only when running or sprinting, not when walking.

| Tier | Pumps in one plug | Self-deflate chance | Gameplay effects |
| --- | ---: | ---: | --- |
| Empty | 0–4 | 100% | No movement or attribute penalty. You can remove it. |
| Snug | 5–9 | 100% | Stamina regenerates more slowly. |
| Full | 10–14 | 60% | Slower stamina regeneration, extra stamina drain when running or sprinting, and a 10% speed penalty at those speeds. |
| Tight | 15–19 | 25% | Heavier stamina penalties and 25% slower running or sprinting. |
| Painful | 20–24 | 5% | 40% slower running or sprinting, stamina penalties, health drain, and possible stumbles or interruptions. |
| Critical | 25–30 | 0% | 50% slower running or sprinting, stronger health drain, and no self-deflation. See a blacksmith. |

**Painful** and **Critical** debuffs can linger for **five real minutes** after you lower the pressure below those tiers or remove the plugs. Check **Active Effects** for the lingering effect and its timer. That lingering tier can still affect health and stamina even if both plugs are off.

### How to get them out

- **At 4 pumps or fewer:** Use the normal DD removal option. The device releases the remaining air as it comes out.
- **Above 4 pumps:** Use the minigame to deflate it first. Heavy restraints can stop you from reaching the bulb.
- **At Painful or Critical:** You are stuck, not easy to relax in a situation like that. A **blacksmith** offers help for the price set in the MCM. Use the same **Back** timing in the smith's minigame; good timing lets air out of both worn plugs. The smith can finish without your input if you wait. If you want the plugs to stay off, **decline the follow-up pillory offer**. Accepting puts them back in and puts you into a DDNG contraption.

### Optional: SLIF NG belly inflation

With **SexLab Inflation Framework NG** installed, go to **DCursed Outfits → Integrations**, turn on **Use SLIF NG**, and adjust **Pump plug belly per plug** under **Pump Plugs**. It's off by default.

Unlike the debuff tier, the belly effect adds the contribution of **both** plugs. A plug at 15 of 30 pumps contributes half the slider value; two full plugs contribute twice the slider value so be careful it can look silly quickly. The effect shrinks as you deflate. Taking the plugs out or turning SLIF NG off clears this mod's contribution, not inflation from other mods. The slider changes the visual effect only, not the number of pumps or the debuffs.

## If something seems stuck

- **Known issue:** Rarely, Living Armour comes off but its unlocked inventory item still shows as equipped. Clicking the item once clears the marker.
- Check the device's MCM status before assuming an unlock failed. With Living Armour, **Tentacles inside** means the next step is the cure errand, not another attempt to remove the worn armour.
- If the salve recipe button says **not needed**, the mod detected **Fill Her Up**. Use that device's feeding route instead. If the device page or event is missing, check that its DD plugin and the relevant installer option are enabled, then load a save to refresh registration.
- **Show debug options** is what it suggests... debug... my personal little buttons to test something quick not a regular intended safe way out. The scripted devices have their own tests; **Reset mod state** isn't a universal unlock button either, it resets all devices that I didnt forget to its default values e.g. clears out hunger of the living armor and similar. After that you could use the debug options to remove the items, but following their intended mechanisms is always preferable, not to make it hard or annoying, but to ensure its cleared cleanly.
