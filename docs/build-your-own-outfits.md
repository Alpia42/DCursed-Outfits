---
layout: default
title: Build your own outfits
---

# Build your own outfits

DCursed Outfits reads plain JSON files. You can copy a shipped set and swap out a piece, or build a new set from scratch. Once the set is loaded, DCursed Outfits registers it with Devious Curses. You don't need to make a new ESP or write a script just to assemble a set from existing Devious Devices.

JSON tells the mod **which existing devices to use**. It doesn't turn regular armor into a Devious Device. Install and enable the plugins that supply the DD inventory items you want, along with any meshes, textures, or BodySlide output those devices need.

## Quick start

1. Save the example below as `Data/SKSE/Plugins/DCursedOutfits/MyOutfits.json`, or copy a shipped set into that folder. Give each set a unique lowercase ID and a weight above zero.
2. Enable the plugin named in `plugin`. Fill `forms` with local **inventory** FormIDs from the [Outfit Library](outfit_library.md) or xEdit. Use `"0x807|OtherPlugin.esp"` for a piece from a different plugin.
3. Load a save. Check **Devious Curses → External Events**. To test a single generic set, turn **Combine outfit sets** off if it's on, then select the set under **DCursed Outfits → Debug → Run an outfit event now** and close the menu.

Here's a complete starter file. It uses the black mittens, boots and collar from the Bind Pony DD pack:

```json
{
  "sets": {
    "my_bind_pony_black": {
      "name": "My Black Bind Pony Set",
      "weight": 10,
      "plugin": "AE_BIND_PONY - DD.esp",
      "forms": ["0x925", "0x926", "0x927"]
    }
  }
}
```

## 1. Make a file for your set

The base mod reads `Data/SKSE/Plugins/DCursedOutfits.json` and the `.json` files in `Data/SKSE/Plugins/DCursedOutfits/`. I'd put your own sets in a separate file such as:

```text
Data/SKSE/Plugins/DCursedOutfits/MyOutfits.json
```

If you use a mod manager, you can keep this file in a small separate mod with the same folder structure under its data root. That way, updating DCursed Outfits or reinstalling a pack won't overwrite your edits. If you're copying a shipped set, **give the copy a new ID**. Duplicate IDs don't override each other: the first definition read wins. If you want only your version to roll, disable the original separately.

- **`sets`** holds all the sets in this file. To add another one, put it next to `my_bind_pony_black`, inside `sets`.
- **`my_bind_pony_black`** is the event ID, not the name players see. Use lowercase letters, digits, underscores and hyphens, up to 64 characters. Devious Curses treats event IDs case-insensitively, so changing only the case doesn't make an ID unique. Avoid [Devious Curses' reserved IDs](https://github.com/Alpia42/dcurses-external-events/blob/main/docs/ExternalEvents.md), including `bondage` and `wicked`, and DCursed Outfits' combined event ID, `dcursed_outfits`.
- **`name`** is the display name. If omitted, the ID is shown instead. Keep it to 80 characters or fewer and don't use `~`, which separates fields in the event registration.
- **`weight`** is relative, not a percent. Set it to `0` to disable the outfit event without removing the devices. See [Outfit weights](outfit_weights.md) for how this works with the rest of the event pool.
- **`plugin`** is the exact filename, including the extension. It's where the mod looks up plain IDs in `forms`. The plugin must be enabled in your load order.
- **`forms`** is the list of inventory FormIDs, written as quoted hex strings. Keep the quotes even when an ID looks like a number.

## 2. Find the pieces you want

### In the Outfit Library

Open the [Outfit Library](outfit_library.md), find the pack, then look for the piece by its **Name**. Copy its **Local ID** into `forms` and use the pack's actual plugin filename in `plugin`. For example, the Bind Pony table lists **[DD] (BindPony) Collar Black** as `0x927`.

The **EDID** column is the EditorID. It's useful for finding the record in xEdit, but it doesn't go in `forms` or `match`. The **Slot conflict** column can help you avoid choosing two pieces whose meshes compete for the same slot.

### In xEdit, for a device not in the library

1. Load the plugin that adds the device in SSEEdit/xEdit. Find the item under **Armor (ARMO)** by name or EditorID.
2. Use the **inventory** record, the item you'd find in a chest or in your inventory. Look for the `zad_InventoryDevice` keyword. Don't use the paired rendered armor or an Armor Addon (ARMA).
3. Copy the **local** part of the FormID, not the full load-order ID. For a regular plugin, drop the first two hex digits: `08000807` becomes `"0x807"`. For a light plugin, drop `FE` and the three-digit light-plugin index: `FE001807` also becomes `"0x807"`. Leading zeros and the `0x` prefix are optional. Use the filename of the plugin that defines the record, not a later patch that only overrides it.

### Match by name instead

If you don't want to look up IDs, use `match` with the **in-game inventory name**, including the `[DD]` prefix if the item has one. For example, replace the `forms` line in the starter file with:

```json
"match": ["[DD] (BindPony) Mittens Black", "[DD] (BindPony) Boots Black"]
```

A single string works too. Without a star, the whole name must match. A star switches to a contains search: `"*Black*"` matches any inventory name containing `Black`, wherever it appears. It isn't a full wildcard or regex system. `match` only searches one plugin at a time and only checks local IDs `0x800` through `0xFFF`. Use explicit `forms` for IDs outside that range or when you want an exact mix of pieces from different plugins.

You can use `forms` and `match` together. The explicit pieces are tried first. Be careful with broad searches: if two hits are the same device type, the first one used wins. That's an easy way to get a black boot with a red collar when you meant to pick matching colours. See the variant notes below if you use both variants and name matches.

## 3. Mix pieces from more than one plugin

Keep a main `plugin`, then write any piece from a different plugin as one string: `"0xLOCALID|OtherPlugin.esp"`. Use the real local ID and exact filename, with no spaces around the `|`. This works with `.esp`, `.esm` and `.esl` filenames.

This example takes the same three Bind Pony pieces and adds the copper gag from the Trainer Devices DD plugin. Save it as a separate file if you want both sets, or replace the starter file if you only want the mix.

```json
{
  "sets": {
    "my_bind_pony_trainer_mix": {
      "name": "Bind Pony and Trainer Mix",
      "weight": 10,
      "plugin": "AE_BIND_PONY - DD.esp",
      "forms": [
        "0x925",
        "0x926",
        "0x927",
        "0x807|[Predator] Trainer Devices 2.0 - DD.esp"
      ]
    }
  }
}
```

The first three IDs still use `AE_BIND_PONY - DD.esp`. The last ID uses the plugin after the `|`. If the Trainer plugin isn't loaded, that piece is skipped and the other pieces can still run. If the **main** plugin isn't loaded, the whole set is skipped, even if every piece names another plugin. An ID-only set also needs at least one valid inventory device to register. The `plugin` override is for entries in `forms`, not for name matches, and also works inside a variant's `forms`.

## 4. Optional: add colour variants or other settings

Use `variants` if you want one event to pick from complete alternatives instead of registering each colour as a separate event. This is a complete example using the same Bind Pony plugin:

```json
{
  "sets": {
    "my_bind_pony_colours": {
      "name": "Bind Pony Colours",
      "weight": 10,
      "plugin": "AE_BIND_PONY - DD.esp",
      "variants": [
        {
          "name": "Black",
          "weight": 1,
          "forms": ["0x925", "0x926", "0x927"]
        },
        {
          "name": "Red",
          "weight": 1,
          "forms": ["0x929", "0x92A", "0x92B"]
        }
      ]
    }
  }
}
```

The set's weight controls how often the event is picked; variant weights control which variant is picked **after** the event wins. Equal variant weights give equal chances if both variants are usable. Set a variant's weight to `0` to disable it. Put pieces that belong in every variant in the set's own `forms`. The selected variant's IDs are tried before the shared IDs. A variant can specify its own `plugin` for its unqualified IDs. If a variant supplies `match`, it replaces the set's `match` for that run. Otherwise the set's `match` is reused, still against the selected variant's plugin. If a variant changes plugins, explicit IDs are easier to check than an inherited name match. If no variant is usable, the mod falls back to the set's own pieces and match.

Other optional settings:

- **`takeKeys`**: `true` lets Devious Curses apply its Key Loss Chance. It doesn't make key loss automatic. With **Combine outfit sets** on, the combined event opts in if any eligible generic set has `takeKeys` enabled. The roll happens before one of those sets is picked.
- **`message`**: custom text shown after the outfit event. A variant can supply its own text.
- **`special`**: leave it out for normal sets. It keeps a set as a separate event even when generic sets are combined. It does not turn a regular piece into a scripted device.

## 5. Load a save and test it

1. Save as plain `.json`, not `.json.txt`. JSON uses double quotes, with no comments or trailing commas. Back up files you edit in place.
2. Load a save. DCursed Outfits reads the files and registers the sets on load. Look in **Devious Curses → External Events** in the MCM. If **Combine outfit sets** is on, a generic set contributes to the single **DCursed Outfits** event instead of appearing as an individual event there. You can still adjust its share under **DCursed Outfits → General → Set weights**. Changes made there are written back to the set's JSON file.
3. On a test save, use **DCursed Outfits → Debug → Run an outfit event now** and close the menu. If you're testing a generic set, turn **Combine outfit sets** off first so that set has its own event listener. The Debug page can list a set that isn't registered individually, so seeing a Run button isn't proof that its event is listening. The test skips Devious Curses' normal key-loss roll.

**Nothing shows up?** Check the file path, JSON syntax, unique set ID, positive weight, and the exact filename of the enabled main plugin. For a set that uses only IDs, check that at least one listed ID (including any usable variant) resolves to a DD inventory item.

**The event runs but a piece is missing?** Check the plugin and local ID for that piece, then look for duplicate device types, types you already have equipped, or conflicting armor slots. A name match can also register but find nothing when the event runs. If a device locks but looks invisible or purple, check the original meshes, textures and any required BodySlide output before changing the JSON.
