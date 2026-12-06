---
layout: default
---

# Outfit library

Inventory devices from the DD versions of the outfits. Form ids are local (last six digits). Rendered devices are omitted.

## Keywords

**zad_BlockGeneric** (050429FB in Devious Devices - Integration.esm)

In DD NG this keyword keeps a device out of the generic device pool and the generic event handling. Other mods that pick a random belt, plug, or restraint will skip it. It also hides or restricts some of the generic device menu options. Devious Curses reads it for the same reason: so its own random device rolls and generic handling leave the device alone. The device can still be locked and unlocked by its own scripts, and struggling or cutting still works if the device script allows it.

**zad_QuestItem** (0505AEA8 in Devious Devices - Integration.esm)

In DD NG this keyword makes the device a quest item. `UnlockDevice` is refused, and if something else removes the device DD re-equips it. Only the device's own scripts can authorise a removal (through a removal token). Struggling, cutting, and the device's own Escape still work, because those paths are authorised by the device script. Devious Curses reads `zad_QuestItem` (and `zad_BlockGeneric`) only to keep the device out of its random pool and generic handling. To release a quest-item device, the device quest calls `DCO_Lib.RemoveSpecialDevice`, which uses `RemoveQuestDevice` with a token. A device without the keyword falls back to `UnlockDevice`.

"Set" is the DCursed Outfits JSON set that lists the id, if any. "Block generic" and "Quest item" are yes when the record has the matching keyword.

The items not part of any set are not part of it usually because they dont fit for one reason or another if you dont want them to be part of the Devious Curses standard pool which uses every devious device you can do the following from the Devious Curses page:
"Dynamic Devices.
Devices used by this mod are pulled from the Devious Devices NG database, so any mods that add devices will be compatible. Devices added by other mods will also be used in random events as long as they have standard device keys.
If you want to exclude a mod, add it to Data/SKSE/Plugins/DeviousCursesModExclusions.json"
I would recommend to think about which devices you want to be exclusively equipped by the outfit event set and which you want to be part of the standard event device pool.

This list should help you to edit outfit sets or exclude individual items.

Individual devices go in Data/SKSE/Plugins/DeviousCursesExclusions.json, one editor ID (EDID column) per entry. The FOMOD has an optional exclusion list that already covers the special devices, dyes and set-only pieces. Installing it overwrites an existing DeviousCursesExclusions.json, so if you already have one, merge the entries by hand instead.

Entries match any editor ID that contains them, ignoring case, so a short entry can exclude more than intended. `&` and `!` narrow a match, for example `Latex_Lover_Corset_Plus_Harness&!Gag` excludes the harness but not the harness gag. Armor editor IDs are only readable with powerofthree's Tweaks installed; without it the list matches nothing.

**Slot conflict**

The game allows only one armour on a given slot. If a second device of a different type is locked on and its rendered piece uses the same slot, that second rendered piece does not stay on. This cannot really be prevented without moving the nif to another slot, which I cant simply do on mods where I cant redistribute the assets.

The Slot conflict column lists that other regular Devious Devices type and its official slot when this item's mesh sits on it, for example `Belt (49)`. It is empty when the mesh only uses slots that belong to its own type, or slots that no regular DD type uses (the Trainer belts stay on their original slot 54, which no official type claims).

Official slots, taken from the rendered devices in Devious Devices Assets, Integration and Expansion (Contraptions does not add another worn type): Gag 44, Collar 45, Belt 49, Bra 56, Blindfold 55, Hood 31 and 42, Harness 58, Corset 58, Suit 32, Boots 37, Gloves 33, Arm cuffs 59, Leg cuffs 53, Armbinder / Yoke 46, Plug (anal) 48, Plug (vaginal) 57, Nipple piercings 51, Vaginal piercings 50.

## AE_BIND_PONY - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] (BindPony) Mittens Black | AE_Bind_Pony_Hand01 | 0x925 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Boots Black | AE_Bind_Pony_Feet01 | 0x926 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Collar Black | AE_Bind_Pony_Neck01 | 0x927 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Leotard Black | AE_Bind_Pony_Leotard01 | 0x928 | Bind Pony Mittens |  |  | Belt (49) |
| [DD] (BindPony) Mittens Red | AE_Bind_Pony_Hand02 | 0x929 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Boots Red | AE_Bind_Pony_Feet02 | 0x92a | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Collar Red | AE_Bind_Pony_Neck02 | 0x92b | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Leotard Red | AE_Bind_Pony_Leotard02 | 0x92c | Bind Pony Mittens |  |  | Belt (49) |
| [DD] (BindPony) Mittens Pink | AE_Bind_Pony_Hand03 | 0x92d | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Boots Pink | AE_Bind_Pony_Feet03 | 0x92e | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Collar Pink | AE_Bind_Pony_Neck03 | 0x92f | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Leotard Pink | AE_Bind_Pony_Leotard03 | 0x930 | Bind Pony Mittens |  |  | Belt (49) |
| [DD] (BindPony) Mittens White | AE_Bind_Pony_Hand04 | 0x931 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Boots White | AE_Bind_Pony_Feet04 | 0x932 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Collar White | AE_Bind_Pony_Neck04 | 0x933 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Leotard White | AE_Bind_Pony_Leotard04 | 0x934 | Bind Pony Mittens |  |  | Belt (49) |
| [DD] (BindPony) Hood Black Nord | AE_Bind_Pony_Hood01_Nord | 0x93d | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Hood Hair Black Nord | AE_Bind_Pony_Hood_Hair01_Nord | 0x93e |  |  |  |  |
| [DD] (BindPony) Hood Red Nord | AE_Bind_Pony_Hood02_Nord | 0x93f | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Hood Hair Red Nord | AE_Bind_Pony_Hood_Hair02_Nord | 0x940 |  |  |  |  |
| [DD] (BindPony) Hood Pink Nord | AE_Bind_Pony_Hood03_Nord | 0x941 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Hood Hair Pink Nord | AE_Bind_Pony_Hood_Hair03_Nord | 0x942 |  |  |  |  |
| [DD] (BindPony) Hood White Nord | AE_Bind_Pony_Hood04_Nord | 0x943 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Hood Hair White Nord | AE_Bind_Pony_Hood_Hair04_Nord | 0x944 |  |  |  |  |
| [DD] (BindPony) Stockings Black | AE_Bind_Pony_St01 | 0x96f | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Stockings Red | AE_Bind_Pony_St02 | 0x970 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Stockings Pink | AE_Bind_Pony_St03 | 0x971 | Bind Pony Mittens |  |  |  |
| [DD] (BindPony) Stockings White | AE_Bind_Pony_St04 | 0x972 | Bind Pony Mittens |  |  |  |

_28 inventory devices._

## Aradia Living Armour JE - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Living Tentacles | _AradiaLivingArmourJE | 0x803 | Living Tentacles | yes | yes |  |
| [DD] Living Tentacles (Red) | _AradiaLivingArmourJE_Red | 0x80d | Living Tentacles | yes | yes |  |

_2 inventory devices._

## Aradia Snake Rogue - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Aradia Snake Rogue Glove | AradiaSnakeRogueGloves | 0x80c | Aradia Snake Rogue |  |  |  |
| [DD] Aradia Snake Rogue Boots | AradiaSnakeRogueBoots | 0x80d | Aradia Snake Rogue |  |  |  |
| [DD] Aradia Snake Rogue Belt | AradiaSnakeRoguebelt | 0x80e | Aradia Snake Rogue |  |  |  |
| [DD] Aradia Snake Rogue thigh | AradiaSnakeRoguethigh | 0x80f | Aradia Snake Rogue |  |  | Leg cuffs (53) |
| [DD] Aradia Snake Rogue shoulder | AradiaSnakeRogueshoulder | 0x810 | Aradia Snake Rogue |  |  | Plug (vaginal) (57) |
| [DD] Aradia Snake Rogue Armor Black | AradiaSnakeRogueArmourBlack | 0x811 | Aradia Snake Rogue |  |  | Suit (32) |
| [DD] Aradia Snake Rogue Belt Black | AradiaSnakeRoguebeltBlack | 0x812 | Aradia Snake Rogue |  |  |  |
| [DD] Aradia Snake Rogue Boots Black | AradiaSnakeRogueBootsBlack | 0x813 | Aradia Snake Rogue |  |  |  |
| [DD] Aradia Snake Rogue Glove Black | AradiaSnakeRogueGlovesBlack | 0x814 | Aradia Snake Rogue |  |  |  |
| [DD] Aradia Snake Rogue shoulder Black | AradiaSnakeRogueshoulderBlack | 0x815 | Aradia Snake Rogue |  |  | Plug (vaginal) (57) |
| [DD] Aradia Snake Rogue thigh Black | AradiaSnakeRoguethighBlack | 0x816 | Aradia Snake Rogue |  |  | Leg cuffs (53) |
| [DD] Aradia Snake Rogue Armor | AradiaSnakeRogueArmour | 0x817 | Aradia Snake Rogue |  |  | Suit (32) |
| Thief-Bound Boots | AradiaSnakeRogueBootsSpecial | 0x82d | Aradia Snake Rogue (Special) | yes | yes |  |
| Thief-Bound Shoulder Harness | AradiaSnakeRogueshoulderSpecial | 0x82e | Aradia Snake Rogue (Special) | yes | yes | Plug (vaginal) (57) |
| Thief-Bound Armour | AradiaSnakeRogueArmourSpecial | 0x82f | Aradia Snake Rogue (Special) | yes | yes | Suit (32) |
| Thief-Bound Belt | AradiaSnakeRoguebeltSpecial | 0x830 | Aradia Snake Rogue (Special) | yes | yes |  |
| Thief-Bound Gloves | AradiaSnakeRogueGlovesSpecial | 0x831 | Aradia Snake Rogue (Special) | yes | yes |  |
| Thief-Bound Thigh Piece | AradiaSnakeRoguethighSpecial | 0x832 | Aradia Snake Rogue (Special) | yes | yes | Leg cuffs (53) |
| Darkened Thief-Bound Boots | AradiaSnakeRogueBootsBlackSpecial | 0x839 |  | yes | yes |  |
| Darkened Thief-Bound Shoulder Harness | AradiaSnakeRogueshoulderBlackSpecial | 0x83a |  | yes | yes | Plug (vaginal) (57) |
| Darkened Thief-Bound Armour | AradiaSnakeRogueArmourBlackSpecial | 0x83b |  | yes | yes | Suit (32) |
| Darkened Thief-Bound Belt | AradiaSnakeRoguebeltBlackSpecial | 0x83c |  | yes | yes |  |
| Darkened Thief-Bound Gloves | AradiaSnakeRogueGlovesBlackSpecial | 0x83d |  | yes | yes |  |
| Darkened Thief-Bound Thigh Piece | AradiaSnakeRoguethighBlackSpecial | 0x83e |  | yes | yes | Leg cuffs (53) |

_24 inventory devices._

## CorsetMaid - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Latex Corset Maid - Sleeve Frills | CorsetMaid_FrillArm | 0x800 | Latex Corset Maid |  |  |  |
| [DD] Latex Corset Maid - Thigh Band | CorsetMaid_FrillLeg | 0x802 | Latex Corset Maid |  |  |  |
| Latex Corset Maid - Headband | CorsetMaid_Headband | 0x808 |  |  |  | Hood (42) |
| [DD] Latex Corset Maid - Corset | CorsetMaid_Corset_DD | 0x806 | Latex Corset Maid |  |  |  |
| [DD] Latex Corset Maid - Bodysuit (Normal, Opaque) | CorsetMaid_LatexBody_DD | 0x80a | Latex Corset Maid |  |  |  |
| [DD] Latex Corset Maid - Bodysuit (High-leg, Opaque) | CorsetMaid_LatexBodyHighleg_DD | 0x80c | Latex Corset Maid |  |  |  |
| [DD] Latex Corset Maid - Bodysuit (High-leg, Semi-transparent) | CorsetMaid_LatexBodyHighleg_HalfTransparent_DD | 0x80e | Latex Corset Maid |  |  |  |
| [DD] Latex Corset Maid - Bodysuit (High-leg, Transparent) | CorsetMaid_LatexBodyHighleg_Trasparent_DD | 0x810 | Latex Corset Maid |  |  |  |
| [DD] Latex Corset Maid - Bodysuit (Normal, Semi-transparent) | CorsetMaid_LatexBody_HalfTransparent_DD | 0x812 | Latex Corset Maid |  |  |  |
| [DD] Latex Corset Maid - Bodysuit (Normal, Transparent) | CorsetMaid_LatexBody_Trasparent_DD | 0x814 | Latex Corset Maid |  |  |  |

_10 inventory devices._

## HS2 Tentaclekini - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] HS2 Tentaclekini | HS2tentaclekiniH | 0x802 | HS2 Tentaclekini | yes | yes |  |
| [DD] HS2 Tentaclekini | HS2tentaclekini | 0x805 |  | yes | yes |  |

_2 inventory devices._

## Latex Lover Corset Plus - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| Latex Lover - Skirt | Latex_Lover_Corset_Plus_Dress | 0x928 |  |  |  |  |
| [DD] Latex Lover - Arm Restraint | Latex_Lover_Corset_Plus_Binding_Gloves | 0x929 |  |  |  |  |
| [DD] Latex Lover - Gloves | Latex_Lover_Corset_Plus_Gloves | 0x92c | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Bodysuit | Latex_Lover_Corset_Plus_Body | 0x930 | Latex Lover |  |  |  |
| [DD] Latex Lover - Arm Cuffs | Latex_Lover_Corset_Plus_Arm_Manacles | 0x932 |  |  |  |  |
| [DD] Latex Lover - Boots | Latex_Lover_Corset_Plus_Boots | 0x935 | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Leg Irons (Boots) | Latex_Lover_Corset_Plus_Leg_Manacles | 0x938 | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Corset | Latex_Lover_Corset_Plus_LatexCorset | 0x93b | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Collar | Latex_Lover_Corset_Plus_Neck_Manacles | 0x93e | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Vaginal Plug (Inflatable) | Latex_Lover_Corset_Plus_Inflatable_penis | 0x941 | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Anal Plug (Inflatable) | Latex_Lover_Corset_Plus_Inflatable_anal_plug | 0x944 | Latex Lover, Latex Lover No Suit |  |  |  |
| Latex Lover - Panties A | Latex_Lover_Corset_Plus_PantiesA | 0x948 |  |  |  |  |
| Latex Lover - Panties B | Latex_Lover_Corset_Plus_PantiesB | 0x94a |  |  |  |  |
| Latex Lover - Panties C | Latex_Lover_Corset_Plus_PantiesC | 0x94e |  |  |  |  |
| [DD] Latex Lover - Socks | Latex_Lover_Corset_Plus_Socks | 0x953 |  |  |  |  |
| [DD] Latex Lover - Corset (No Panties) | Latex_Lover_Corset_Plus_LatexCorsetN | 0x956 |  |  |  |  |
| [DD] Latex Lover - Leg Irons (Socks) | Latex_Lover_Corset_Plus_Leg_ManaclesS | 0x960 |  |  |  |  |
| [DD] Latex Lover - Harness Gag (Inflatable) | Latex_Lover_Corset_Plus_Harness_Gag | 0x962 |  |  |  |  |
| [DD] Latex Lover - Harness Gag (Ring) | Latex_Lover_Corset_Plus_Mouth_Shackles | 0x965 |  |  |  |  |
| [DD] Latex Lover - Harness Gag (Ball) | Latex_Lover_Corset_Plus_Mouth_Ball | 0x968 | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Hood | Latex_Lover_Corset_Plus_Hood | 0x96c | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Nipple Rings | Latex_Lover_Corset_Plus_NippleRing | 0x96f |  |  |  |  |
| [DD] Latex Lover - Face Corset | Latex_Lover_Corset_Plus_Head_Corset | 0x973 |  |  |  |  |
| [DD] Latex Lover - Eye Mask (Special) | Latex_Lover_Corset_Plus_Eye_Mask | 0x975 |  |  |  |  |
| [DD] Latex Lover - Mask | Latex_Lover_Corset_Plus_Mask | 0x978 |  |  |  |  |
| [DD] Latex Lover - Eye Patch | Latex_Lover_Corset_Plus_Head_Corset_Patch | 0x97d |  |  |  |  |
| [DD] Latex Lover - Hood (Full Wrap) | Latex_Lover_Corset_Plus_Hood_Full | 0x980 | Latex Lover, Latex Lover No Suit |  |  |  |
| Latex Lover - Harness | Latex_Lover_Corset_Plus_Harness | 0x986 |  |  |  |  |
| [DD] Latex Lover - Hood (Open Eyes) | Latex_Lover_Corset_Plus_HoodA | 0x991 | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Hood (Open Eyes, Full Wrap) | Latex_Lover_Corset_Plus_HoodA_Full | 0x993 | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Hood (Open Mouth) | Latex_Lover_Corset_Plus_HoodB | 0x995 | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Hood (Open Mouth, Full Wrap) | Latex_Lover_Corset_Plus_HoodB_Full | 0x997 | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Hood (Open Mouth 2) | Latex_Lover_Corset_Plus_HoodC | 0x999 | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Hood (Open Mouth 2, Full Wrap) | Latex_Lover_Corset_Plus_HoodC_Full | 0x99b | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Hood (Mesh) | Latex_Lover_Corset_Plus_Hood_Trans | 0x99d | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Hood (Mesh, Full Wrap) | Latex_Lover_Corset_Plus_Hood_Trans_Full | 0x99f | Latex Lover, Latex Lover No Suit |  |  |  |
| [DD] Latex Lover - Bodysuit 2 | Latex_Lover_Corset_Plus_Body2 | 0x9f9 |  |  |  |  |
| [DD] Latex Lover - Bodysuit 3 | Latex_Lover_Corset_Plus_Body3 | 0x9fb |  |  |  |  |
| [DD] Latex Lover - Face Corset (Tied) | Latex_Lover_Corset_Plus_Head_Corset_Tie | 0xa02 |  |  |  |  |

_39 inventory devices._

## Latex ballet BDSM Suit - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Latex ballet Boot | Latex_ballet_Boot | 0x921 | Latex Ballet |  |  |  |
| [DD] Latex ballet Boot_TP | Latex_ballet_Boot_TP | 0x922 | Latex Ballet Transparent |  |  |  |
| [DD] Latex ballet Boot_Black | Latex_ballet_Boot_Black | 0x923 | Latex Ballet |  |  |  |
| [DD] Latex ballet Boot_Black_TP | Latex_ballet_Boot_Black_TP | 0x924 | Latex Ballet Transparent |  |  |  |
| [DD] Latex ballet Glove | Latex_ballet_Glove | 0x925 | Latex Ballet |  |  |  |
| [DD] Latex ballet Glove_TP | Latex_ballet_Glove_TP | 0x926 | Latex Ballet Transparent |  |  |  |
| [DD] Latex ballet Glove_Black | Latex_ballet_Glove_Black | 0x927 | Latex Ballet |  |  |  |
| [DD] Latex ballet Glove_Black_TP | Latex_ballet_Glove_Black_TP | 0x928 | Latex Ballet Transparent |  |  |  |
| [DD] Latex ballet Corset | Latex_ballet_Corset | 0x929 |  | yes |  | Armbinder / Yoke (46) |
| [DD] Latex ballet Corset_Black | Latex_ballet_Corset_Black | 0x92a |  | yes |  | Armbinder / Yoke (46) |
| [DD] Latex ballet Hood | Latex_ballet_Hood | 0x92b | Latex Ballet, Latex Ballet Transparent |  |  |  |
| [DD] Latex ballet Hood_Black | Latex_ballet_Hood_Black | 0x92c | Latex Ballet, Latex Ballet Transparent |  |  |  |
| [DD] Latex ballet Collar | Latex_ballet_Collar | 0x92d | Latex Ballet, Latex Ballet Transparent |  |  |  |
| [DD] Latex ballet Collar_Black | Latex_ballet_Collar_Black | 0x92e | Latex Ballet, Latex Ballet Transparent |  |  |  |
| [DD] Latex ballet Cat Suit | Latex_ballet_CatSuit | 0x92f | Latex Ballet |  |  |  |
| [DD] Latex ballet Cat Suit_TP | Latex_ballet_CatSuit_TP | 0x930 | Latex Ballet Transparent |  |  |  |
| [DD] Latex ballet Cat Suit_Black | Latex_ballet_CatSuit_Black | 0x931 | Latex Ballet |  |  |  |
| [DD] Latex ballet Cat Suit_Black_TP | Latex_ballet_CatSuit_Black_TP | 0x932 | Latex Ballet Transparent |  |  |  |

_18 inventory devices._

## Metal ballet BDSM Suit - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Metal ballet Top | Metal_ballet_Top | 0x920 | Metal Ballet Top |  |  |  |
| [DD] Metal ballet Full Body | Metal_ballet_FullBody | 0x921 | Metal Ballet Full |  |  |  |
| [DD] Metal ballet Boot | Metal_ballet_Boot | 0x922 | Metal Ballet Top |  |  |  |
| [DD] Metal ballet Arm | Metal_ballet_Arm | 0x923 | Metal Ballet Top |  |  |  |
| [DD] Metal ballet Belt | Metal_ballet_Belt | 0x924 | Metal Ballet Full, Metal Ballet Top |  |  |  |
| [DD] Metal ballet Cuff Arm | Metal_ballet_Cuff_Arm | 0x925 | Metal Ballet Full, Metal Ballet Top |  |  |  |
| [DD] Metal ballet Cuff Boot | Metal_ballet_Cuff_Boot | 0x926 | Metal Ballet Full, Metal Ballet Top |  |  | Gag (44) |
| [DD] Metal ballet Cuff Neck | Metal_ballet_Cuff_Neck | 0x927 | Metal Ballet Full, Metal Ballet Top |  |  |  |

_8 inventory devices._

## NyesLatexPackAiO - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Latex High Heels Auburn | DDC_NyesLatexPackLatexHighHeels_Auburn_Inventory | 0x804 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Auburn | DDC_NyesLatexPackLatexCorset_Auburn_Inventory | 0x80c |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Auburn | DDC_NyesLatexPackLatexGloves_Auburn_Inventory | 0x810 |  |  |  |  |
| [DD] Latex High Heels Black | DDC_NyesLatexPackLatexHighHeels_Black_Inventory | 0x81d | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Black | DDC_NyesLatexPackLatexCorset_Black_Inventory | 0x825 |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Black | DDC_NyesLatexPackLatexGloves_Black_Inventory | 0x829 |  |  |  |  |
| [DD] Latex High Heels Blue | DDC_NyesLatexPackLatexHighHeels_Blue_Inventory | 0x836 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Blue | DDC_NyesLatexPackLatexCorset_Blue_Inventory | 0x83e |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Blue | DDC_NyesLatexPackLatexGloves_Blue_Inventory | 0x842 |  |  |  |  |
| [DD] Latex High Heels Brown | DDC_NyesLatexPackLatexHighHeels_Brown_Inventory | 0x84f | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Brown | DDC_NyesLatexPackLatexCorset_Brown_Inventory | 0x857 |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Brown | DDC_NyesLatexPackLatexGloves_Brown_Inventory | 0x85b |  |  |  |  |
| [DD] Latex High Heels Dark Gray | DDC_NyesLatexPackLatexHighHeels_Dark_Gray_Inventory | 0x868 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Dark Gray | DDC_NyesLatexPackLatexCorset_Dark_Gray_Inventory | 0x870 |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Dark Gray | DDC_NyesLatexPackLatexGloves_Dark_Gray_Inventory | 0x874 |  |  |  |  |
| [DD] Latex High Heels Green | DDC_NyesLatexPackLatexHighHeels_Green_Inventory | 0x881 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Green | DDC_NyesLatexPackLatexCorset_Green_Inventory | 0x889 |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Green | DDC_NyesLatexPackLatexGloves_Green_Inventory | 0x88d |  |  |  |  |
| [DD] Latex High Heels Light Gray | DDC_NyesLatexPackLatexHighHeels_Light_Gray_Inventory | 0x89a | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Light Gray | DDC_NyesLatexPackLatexCorset_Light_Gray_Inventory | 0x8a2 |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Light Gray | DDC_NyesLatexPackLatexGloves_Light_Gray_Inventory | 0x8a6 |  |  |  |  |
| [DD] Latex High Heels Orange | DDC_NyesLatexPackLatexHighHeels_Orange_Inventory | 0x8b3 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Orange | DDC_NyesLatexPackLatexCorset_Orange_Inventory | 0x8bb |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Orange | DDC_NyesLatexPackLatexGloves_Orange_Inventory | 0x8bf |  |  |  |  |
| [DD] Latex High Heels Pink | DDC_NyesLatexPackLatexHighHeels_Pink_Inventory | 0x8cc | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Pink | DDC_NyesLatexPackLatexCorset_Pink_Inventory | 0x8d4 |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Pink | DDC_NyesLatexPackLatexGloves_Pink_Inventory | 0x8d8 |  |  |  |  |
| [DD] Latex High Heels Purple | DDC_NyesLatexPackLatexHighHeels_Purple_Inventory | 0x8e5 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Purple | DDC_NyesLatexPackLatexCorset_Purple_Inventory | 0x8ed |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Purple | DDC_NyesLatexPackLatexGloves_Purple_Inventory | 0x8f1 |  |  |  |  |
| [DD] Latex High Heels Red | DDC_NyesLatexPackLatexHighHeels_Red_Inventory | 0x8fe | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Red | DDC_NyesLatexPackLatexCorset_Red_Inventory | 0x906 |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Red | DDC_NyesLatexPackLatexGloves_Red_Inventory | 0x90a |  |  |  |  |
| [DD] Latex Bodysuit Auburn | DDC_NyesLatexPackLatexBodysuit_Auburn_Inventory | 0x916 | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex Bodysuit Black | DDC_NyesLatexPackLatexBodysuit_Black_Inventory | 0x91a | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex Bodysuit Blue | DDC_NyesLatexPackLatexBodysuit_Blue_Inventory | 0x91e | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex Bodysuit Brown | DDC_NyesLatexPackLatexBodysuit_Brown_Inventory | 0x922 | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex Bodysuit Dark Gray | DDC_NyesLatexPackLatexBodysuit_Dark_Gray_Inventory | 0x926 | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex Bodysuit Green | DDC_NyesLatexPackLatexBodysuit_Green_Inventory | 0x92a | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex Bodysuit Light Gray | DDC_NyesLatexPackLatexBodysuit_Light_Gray_Inventory | 0x92e | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex Bodysuit Orange | DDC_NyesLatexPackLatexBodysuit_Orange_Inventory | 0x932 | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex Bodysuit Pink | DDC_NyesLatexPackLatexBodysuit_Pink_Inventory | 0x936 | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex Bodysuit Purple | DDC_NyesLatexPackLatexBodysuit_Purple_Inventory | 0x93a | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex Bodysuit Red | DDC_NyesLatexPackLatexBodysuit_Red_Inventory | 0x93e | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex High Heels Light Blue | DDC_NyesLatexPackLatexHighHeels_Light_Blue_Inventory | 0x943 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Light Blue | DDC_NyesLatexPackLatexCorset_Light_Blue_Inventory | 0x94b |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Light Blue | DDC_NyesLatexPackLatexGloves_Light_Blue_Inventory | 0x94f |  |  |  |  |
| [DD] Latex Bodysuit Light Blue | DDC_NyesLatexPackLatexBodysuit_Light_Blue_Inventory | 0x95b | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex High Heels Lime | DDC_NyesLatexPackLatexHighHeels_Lime_Inventory | 0x960 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Lime | DDC_NyesLatexPackLatexCorset_Lime_Inventory | 0x968 |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Lime | DDC_NyesLatexPackLatexGloves_Lime_Inventory | 0x96c |  |  |  |  |
| [DD] Latex Bodysuit Lime | DDC_NyesLatexPackLatexBodysuit_Lime_Inventory | 0x978 | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex High Heels Gold | DDC_NyesLatexPackLatexHighHeels_Gold_Inventory | 0x97d | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Gold | DDC_NyesLatexPackLatexCorset_Gold_Inventory | 0x985 |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Gold | DDC_NyesLatexPackLatexGloves_Gold_Inventory | 0x989 |  |  |  |  |
| [DD] Latex Bodysuit Gold | DDC_NyesLatexPackLatexBodysuit_Gold_Inventory | 0x995 | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex High Heels Hot Magenta | DDC_NyesLatexPackLatexHighHeels_Hot_Magenta_Inventory | 0x99a | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Hot Magenta | DDC_NyesLatexPackLatexCorset_Hot_Magenta_Inventory | 0x9a2 |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Hot Magenta | DDC_NyesLatexPackLatexGloves_Hot_Magenta_Inventory | 0x9a6 |  |  |  |  |
| [DD] Latex Bodysuit Hot Magenta | DDC_NyesLatexPackLatexBodysuit_Hot_Magenta_Inventory | 0x9b2 | Nyes Latex Bodysuit |  |  |  |
| [DD] Latex High Heels Nude | DDC_NyesLatexPackLatexHighHeels_Nude_Inventory | 0x9b7 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Latex Corset Nude | DDC_NyesLatexPackLatexCorset_Nude_Inventory | 0x9bf |  | yes |  | Arm cuffs (59) |
| [DD] Latex Gloves Nude | DDC_NyesLatexPackLatexGloves_Nude_Inventory | 0x9c3 |  |  |  |  |
| [DD] Latex Bodysuit Nude | DDC_NyesLatexPackLatexBodysuit_Nude_Inventory | 0x9cf | Nyes Latex Bodysuit |  |  |  |
| [DD] Sleeved Latex Leotard Auburn | DDC_NyesLatexPack2CatsuitSleevedLeotard_Auburn_Inventory | 0x9e0 |  |  |  |  |
| [DD] Short Latex Gloves Auburn | DDC_NyesLatexPack2ShortLatexGloves_Auburn_Inventory | 0x9e4 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Black | DDC_NyesLatexPack2CatsuitSleevedLeotard_Black_Inventory | 0x9ec |  |  |  |  |
| [DD] Short Latex Gloves Black | DDC_NyesLatexPack2ShortLatexGloves_Black_Inventory | 0x9f0 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Blue | DDC_NyesLatexPack2CatsuitSleevedLeotard_Blue_Inventory | 0x9f8 |  |  |  |  |
| [DD] Short Latex Gloves Blue | DDC_NyesLatexPack2ShortLatexGloves_Blue_Inventory | 0x9fc | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Brown | DDC_NyesLatexPack2CatsuitSleevedLeotard_Brown_Inventory | 0xa04 |  |  |  |  |
| [DD] Short Latex Gloves Brown | DDC_NyesLatexPack2ShortLatexGloves_Brown_Inventory | 0xa08 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Dark Gray | DDC_NyesLatexPack2CatsuitSleevedLeotard_Dark_Gray_Inventory | 0xa10 |  |  |  |  |
| [DD] Short Latex Gloves Dark Gray | DDC_NyesLatexPack2ShortLatexGloves_Dark_Gray_Inventory | 0xa14 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Gold | DDC_NyesLatexPack2CatsuitSleevedLeotard_Gold_Inventory | 0xa1c |  |  |  |  |
| [DD] Short Latex Gloves Gold | DDC_NyesLatexPack2ShortLatexGloves_Gold_Inventory | 0xa20 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Green | DDC_NyesLatexPack2CatsuitSleevedLeotard_Green_Inventory | 0xa28 |  |  |  |  |
| [DD] Short Latex Gloves Green | DDC_NyesLatexPack2ShortLatexGloves_Green_Inventory | 0xa2c | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Hot Magenta | DDC_NyesLatexPack2CatsuitSleevedLeotard_Hot_Magenta_Inventory | 0xa34 |  |  |  |  |
| [DD] Short Latex Gloves Hot Magenta | DDC_NyesLatexPack2ShortLatexGloves_Hot_Magenta_Inventory | 0xa38 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Light Blue | DDC_NyesLatexPack2CatsuitSleevedLeotard_Light_Blue_Inventory | 0xa40 |  |  |  |  |
| [DD] Short Latex Gloves Light Blue | DDC_NyesLatexPack2ShortLatexGloves_Light_Blue_Inventory | 0xa44 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Light Gray | DDC_NyesLatexPack2CatsuitSleevedLeotard_Light_Gray_Inventory | 0xa4c |  |  |  |  |
| [DD] Short Latex Gloves Light Gray | DDC_NyesLatexPack2ShortLatexGloves_Light_Gray_Inventory | 0xa50 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Lime | DDC_NyesLatexPack2CatsuitSleevedLeotard_Lime_Inventory | 0xa58 |  |  |  |  |
| [DD] Short Latex Gloves Lime | DDC_NyesLatexPack2ShortLatexGloves_Lime_Inventory | 0xa5c | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Nude | DDC_NyesLatexPack2CatsuitSleevedLeotard_Nude_Inventory | 0xa64 |  |  |  |  |
| [DD] Short Latex Gloves Nude | DDC_NyesLatexPack2ShortLatexGloves_Nude_Inventory | 0xa68 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Orange | DDC_NyesLatexPack2CatsuitSleevedLeotard_Orange_Inventory | 0xa70 |  |  |  |  |
| [DD] Short Latex Gloves Orange | DDC_NyesLatexPack2ShortLatexGloves_Orange_Inventory | 0xa74 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Pink | DDC_NyesLatexPack2CatsuitSleevedLeotard_Pink_Inventory | 0xa7c |  |  |  |  |
| [DD] Short Latex Gloves Pink | DDC_NyesLatexPack2ShortLatexGloves_Pink_Inventory | 0xa80 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Purple | DDC_NyesLatexPack2CatsuitSleevedLeotard_Purple_Inventory | 0xa88 |  |  |  |  |
| [DD] Short Latex Gloves Purple | DDC_NyesLatexPack2ShortLatexGloves_Purple_Inventory | 0xa8c | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Sleeved Latex Leotard Red | DDC_NyesLatexPack2CatsuitSleevedLeotard_Red_Inventory | 0xa94 |  |  |  |  |
| [DD] Short Latex Gloves Red | DDC_NyesLatexPack2ShortLatexGloves_Red_Inventory | 0xa98 | Nyes Latex Bodysuit, Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Auburn | DDC_NyesLatexPack2TransparentSleevedLeotard_Auburn_Inventory | 0xb11 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Black | DDC_NyesLatexPack2TransparentSleevedLeotard_Black_Inventory | 0xb15 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Blue | DDC_NyesLatexPack2TransparentSleevedLeotard_Blue_Inventory | 0xb19 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Brown | DDC_NyesLatexPack2TransparentSleevedLeotard_Brown_Inventory | 0xb1d |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Dark Gray | DDC_NyesLatexPack2TransparentSleevedLeotard_Dark_Gray_Inventory | 0xb21 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Gold | DDC_NyesLatexPack2TransparentSleevedLeotard_Gold_Inventory | 0xb25 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Green | DDC_NyesLatexPack2TransparentSleevedLeotard_Green_Inventory | 0xb29 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Hot Magenta | DDC_NyesLatexPack2TransparentSleevedLeotard_Hot_Magenta_Inventory | 0xb2d |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Light Blue | DDC_NyesLatexPack2TransparentSleevedLeotard_Light_Blue_Inventory | 0xb31 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Light Gray | DDC_NyesLatexPack2TransparentSleevedLeotard_Light_Gray_Inventory | 0xb35 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Lime | DDC_NyesLatexPack2TransparentSleevedLeotard_Lime_Inventory | 0xb39 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Nude | DDC_NyesLatexPack2TransparentSleevedLeotard_Nude_Inventory | 0xb3d |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Orange | DDC_NyesLatexPack2TransparentSleevedLeotard_Orange_Inventory | 0xb41 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Pink | DDC_NyesLatexPack2TransparentSleevedLeotard_Pink_Inventory | 0xb45 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Purple | DDC_NyesLatexPack2TransparentSleevedLeotard_Purple_Inventory | 0xb49 |  |  |  |  |
| [DD] Transparent Sleeved Latex Leotard Red | DDC_NyesLatexPack2TransparentSleevedLeotard_Red_Inventory | 0xb4d |  |  |  |  |
| [DD] Transparent Latex Bodysuit Auburn | DDC_NyesLatexPackTransparentLatexBodysuit_Auburn_Inventory | 0xb51 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Black | DDC_NyesLatexPackTransparentLatexBodysuit_Black_Inventory | 0xb55 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Blue | DDC_NyesLatexPackTransparentLatexBodysuit_Blue_Inventory | 0xb59 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Brown | DDC_NyesLatexPackTransparentLatexBodysuit_Brown_Inventory | 0xb5d | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Dark Gray | DDC_NyesLatexPackTransparentLatexBodysuit_Dark_Gray_Inventory | 0xb61 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Green | DDC_NyesLatexPackTransparentLatexBodysuit_Green_Inventory | 0xb65 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Light Gray | DDC_NyesLatexPackTransparentLatexBodysuit_Light_Gray_Inventory | 0xb69 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Orange | DDC_NyesLatexPackTransparentLatexBodysuit_Orange_Inventory | 0xb6d | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Pink | DDC_NyesLatexPackTransparentLatexBodysuit_Pink_Inventory | 0xb71 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Purple | DDC_NyesLatexPackTransparentLatexBodysuit_Purple_Inventory | 0xb75 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Red | DDC_NyesLatexPackTransparentLatexBodysuit_Red_Inventory | 0xb79 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Light Blue | DDC_NyesLatexPackTransparentLatexBodysuit_Light_Blue_Inventory | 0xb7d | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Lime | DDC_NyesLatexPackTransparentLatexBodysuit_Lime_Inventory | 0xb81 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Gold | DDC_NyesLatexPackTransparentLatexBodysuit_Gold_Inventory | 0xb85 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Hot Magenta | DDC_NyesLatexPackTransparentLatexBodysuit_Hot_Magenta_Inventory | 0xb89 | Nyes Latex Bodysuit Transparent |  |  |  |
| [DD] Transparent Latex Bodysuit Nude | DDC_NyesLatexPackTransparentLatexBodysuit_Nude_Inventory | 0xb8d | Nyes Latex Bodysuit Transparent |  |  |  |

_128 inventory devices._

## SB_Skin Suit - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Skin Suit | Skinsuit | 0x802 | SB Skin Suit |  |  |  |

_1 inventory devices._

## Stellar Blade EVE07 Skin Suit - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Stellar Blade EVE-07 SkinSuit | SB_EVE07_Skinsuit | 0x801 |  |  |  |  |

_1 inventory devices._

## [Predator] Naughty Slave Harness - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Naughty Slave Harness Latex Black | NS__Harness_LATEX_Black | 0x806 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Latex Blue | NS__Harness_LATEX_Blue | 0x80c |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Latex Brown | NS__Harness_LATEX_Brown | 0x812 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Latex Pink | NS__Harness_LATEX_Pink | 0x818 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Latex Purple | NS__Harness_LATEX_Purple | 0x81e |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Latex Red | NS__Harness_LATEX_Red | 0x824 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Latex White | NS__Harness_LATEX_White | 0x82a |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness New Leather Black | NS__Harness_New_Leather_Black | 0x831 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness New Leather Brown | NS__Harness_New_Leather_Brown | 0x837 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness New Leather Pink | NS__Harness_New_Leather_Pink | 0x83d |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness New Leather Purple | NS__Harness_New_Leather_Purple | 0x843 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness New Leather Red | NS__Harness_New_Leather_Red | 0x849 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness New Leather White | NS__Harness_New_Leather_White | 0x84f |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Old Leather Black | NS__Harness_Old_Leather_Black | 0x852 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Old Leather Brown | NS__Harness_Old_Leather_Brown | 0x858 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Old Leather Pink | NS__Harness_Old_Leather_Pink | 0x85e |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Old Leather Purple | NS__Harness_Old_Leather_Purple | 0x864 |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Old Leather Red | NS__Harness_Old_Leather_Red | 0x86a |  |  |  | Suit (32) |
| [DD] Naughty Slave Harness Old Leather White | NS__Harness_Old_Leather_White | 0x870 |  |  |  | Suit (32) |
| [DD] Dildo Pink | NS__Harness_Dildo_Pink | 0x873 |  | yes |  | Leg cuffs (53) |
| [DD] Dildo Black | NS__Harness_Dildo_Black | 0x877 |  | yes |  | Leg cuffs (53) |
| [DD] Dildo Brown | NS__Harness_Dildo_Brown | 0x87b |  | yes |  | Leg cuffs (53) |
| [DD] Dildo Purple | NS__Harness_Dildo_Purple | 0x87f |  | yes |  | Leg cuffs (53) |
| [DD] Dildo Red | NS__Harness_Dildo_Red | 0x883 |  | yes |  | Leg cuffs (53) |

_24 inventory devices._

## [Predator] Naughty Slave Harness 2 - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Heels Leather Black | NSH2__Heels_Black | 0x820 | Naughty Slave Harness 2 |  |  |  |
| [DD] Collar Leather Black | NSH2__Collar_Black | 0x821 | Naughty Slave Harness 2 |  |  |  |
| [DD]  Bondage Luxury Cuffs Set | NSH2__Cuffs_Wine | 0x822 | Naughty Slave Harness 2 |  |  |  |
| [DD] Egg Vibrators Set | NSH2__EGG | 0x823 | Naughty Slave Harness 2 |  |  |  |
| [DD] Luxury Mouth Gag Red in Leather Black | NSH2__Gag_Black | 0x824 | Naughty Slave Harness 2 |  |  |  |
| [DD] Collar Leather Brown | NSH2__Collar_Brown | 0x826 | Naughty Slave Harness 2 |  |  |  |
| [DD] Luxury Mouth Gag Red in Leather Brown | NSH2__Gag_Brown | 0x827 | Naughty Slave Harness 2 |  |  |  |
| [DD] Harness (Dakota) in Leather Brown | NSH2__Harness_Brown | 0x828 | Naughty Slave Harness 2 |  |  | Suit (32) |
| [DD] Heels Leather Brown | NSH2__Heels_Brown | 0x829 | Naughty Slave Harness 2 |  |  |  |
| [DD] Collar Leather Pink | NSH2__Collar_Pink | 0x82b | Naughty Slave Harness 2 |  |  |  |
| [DD] Luxury Mouth Gag Red in Leather Pink | NSH2__Gag_Pink | 0x82c | Naughty Slave Harness 2 |  |  |  |
| [DD] Harness (Dakota) in Leather Pink | NSH2__Harness_Pink | 0x82d | Naughty Slave Harness 2 |  |  | Suit (32) |
| [DD] Heels Leather Pink | NSH2__Heels_Pink | 0x82e | Naughty Slave Harness 2 |  |  |  |
| [DD] Collar Leather Purple | NSH2__Collar_Purple | 0x830 | Naughty Slave Harness 2 |  |  |  |
| [DD] Luxury Mouth Gag Red in Leather Purple | NSH2__Gag_Purple | 0x831 | Naughty Slave Harness 2 |  |  |  |
| [DD] Harness (Dakota) in Leather Purple | NSH2__Harness_Purple | 0x832 | Naughty Slave Harness 2 |  |  | Suit (32) |
| [DD] Heels Leather Purple | NSH2__Heels_Purple | 0x833 | Naughty Slave Harness 2 |  |  |  |
| [DD] Collar Leather Red | NSH2__Collar_Red | 0x835 | Naughty Slave Harness 2 |  |  |  |
| [DD] Luxury Mouth Gag Red in Leather Red | NSH2__Gag_Red | 0x836 | Naughty Slave Harness 2 |  |  |  |
| [DD] Harness (Dakota) in Leather Red | NSH2__Harness_Red | 0x837 | Naughty Slave Harness 2 |  |  | Suit (32) |
| [DD] Heels Leather Red | NSH2__Heels_Red | 0x838 | Naughty Slave Harness 2 |  |  |  |
| [DD] Collar Leather White | NSH2__Collar_White | 0x83a | Naughty Slave Harness 2 |  |  |  |
| [DD] Luxury Mouth Gag Red in Leather White | NSH2__Gag_White | 0x83b | Naughty Slave Harness 2 |  |  |  |
| [DD] Harness (Dakota) in Leather White | NSH2__Harness_White | 0x83c | Naughty Slave Harness 2 |  |  | Suit (32) |
| [DD] Heels Leather White | NSH2__Heels_White | 0x83d | Naughty Slave Harness 2 |  |  |  |
| [DD] Harness (Dakota) in Leather Black | NSH2__Harness_Black | 0x83f | Naughty Slave Harness 2 |  |  | Suit (32) |

_26 inventory devices._

## [Predator] Naughty Slave Harness 3 - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Naughty Harness 3 Red Gold | NSH__Harness_Red | 0x802 | Naughty Slave Harness 3 |  |  | Suit (32) |
| [DD] Naughty Harness 3 Laced Up Heels Red Gold | NSH__Heels_Red | 0x805 | Naughty Slave Harness 3 |  |  |  |
| [DD] Naughty Harness 3 Dye | NSH__Harness_Dye | 0x818 |  | yes |  | Suit (32) |
| [DD] Naughty Harness 3 Laced Up Heels Dye | NSH__Heels_Dye | 0x81c |  | yes |  |  |

_4 inventory devices._

## [Predator] Penitent Warrior - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Penitent Warrior (Dye) | PW__Warrior_Dye | 0x802 |  |  |  | Gloves (33), Boots (37) |
| [DD] Penitent Warrior | PW__Warrior_Base | 0x803 |  |  |  | Gloves (33), Boots (37) |

_2 inventory devices._

## [Predator] Pony Girl - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] PonyGirl Boots Leather BlackRed | PonyGirl_Boots_Play_LeatherBlackRed_Inventory | 0x800 | Pony Girl |  |  |  |
| [DD] PonyGirl Mittens Hoofs Leather BlackRed | PonyGirl_Mitten_Hoofs_Leather_BlackRed_Inventory | 0x805 | Pony Girl |  |  |  |
| [DD] PonyGirl Hood Latex BlackRed | PonyGirl_Hood_Latex_BlackRed_Inventory | 0x809 | Pony Girl |  |  |  |
| [DD] PonyGirl Harness Leather BlackRed | PonyGirl_Harness_Leather_BlackRed_Inventory | 0x80b | Pony Girl |  |  | Suit (32) |
| [DD] PonyGirl Bridle Gag Leather BlackRed | PonyGirl_Bridle_Leather_BlackRed_Inventory | 0x80e | Pony Girl |  |  |  |
| [DD] PonyGirl Boots Leather BrownCopper | PonyGirl_Boots_Play_LeatherBrownCopper_Inventory | 0x839 | Pony Girl |  |  |  |
| [DD] PonyGirl Bridle Gag Leather BrownCopper | PonyGirl_Bridle_Leather_BrownCopper_Inventory | 0x83a | Pony Girl |  |  |  |
| [DD] PonyGirl Harness Leather BrownCopper | PonyGirl_Harness_Leather_BrownCopper_Inventory | 0x83c | Pony Girl |  |  | Suit (32) |
| [DD] PonyGirl Hood Latex BrownCopper | PonyGirl_Hood_Latex_BrownCopper_Inventory | 0x83e | Pony Girl |  |  |  |
| [DD] PonyGirl Mittens Hoofs Leather BrownCopper | PonyGirl_Mitten_Hoofs_Leather_BrownCopper_Inventory | 0x840 | Pony Girl |  |  |  |
| [DD] PonyGirl Boots Leather PurplePink | PonyGirl_Boots_Play_LeatherPurplePink_Inventory | 0x843 | Pony Girl |  |  |  |
| [DD] PonyGirl Bridle Gag Leather PurplePink | PonyGirl_Bridle_Leather_PurplePink_Inventory | 0x844 | Pony Girl |  |  |  |
| [DD] PonyGirl Harness Leather PurplePink | PonyGirl_Harness_Leather_PurplePink_Inventory | 0x846 | Pony Girl |  |  | Suit (32) |
| [DD] PonyGirl Hood Latex PurplePink | PonyGirl_Hood_Latex_PurplePink_Inventory | 0x848 | Pony Girl |  |  |  |
| [DD] PonyGirl Mittens Hoofs Leather PurplePink | PonyGirl_Mitten_Hoofs_Leather_PurplePink_Inventory | 0x84a | Pony Girl |  |  |  |
| [DD] PonyGirl Boots Leather RedBlack | PonyGirl_Boots_Play_LeatherRedBlack_Inventory | 0x84c | Pony Girl |  |  |  |
| [DD] PonyGirl Bridle Gag Leather RedBlack | PonyGirl_Bridle_Leather_RedBlack_Inventory | 0x84e | Pony Girl |  |  |  |
| [DD] PonyGirl Harness Leather RedBlack | PonyGirl_Harness_Leather_RedBlack_Inventory | 0x850 | Pony Girl |  |  | Suit (32) |
| [DD] PonyGirl Hood Latex RedBlack | PonyGirl_Hood_Latex_RedBlack_Inventory | 0x852 | Pony Girl |  |  |  |
| [DD] PonyGirl Mittens Hoofs Leather RedBlack | PonyGirl_Mitten_Hoofs_Leather_RedBlack_Inventory | 0x854 | Pony Girl |  |  |  |
| [DD] PonyGirl Boots Leather WhiteBlack | PonyGirl_Boots_Play_LeatherWhiteBlack_Inventory | 0x856 | Pony Girl |  |  |  |
| [DD] PonyGirl Bridle Gag Leather WhiteBlack | PonyGirl_Bridle_Leather_WhiteBlack_Inventory | 0x858 | Pony Girl |  |  |  |
| [DD] PonyGirl Harness Leather WhiteBlack | PonyGirl_Harness_Leather_WhiteBlack_Inventory | 0x85a | Pony Girl |  |  | Suit (32) |
| [DD] PonyGirl Hood Latex WhiteBlack | PonyGirl_Hood_Latex_WhiteBlack_Inventory | 0x85c | Pony Girl |  |  |  |
| [DD] PonyGirl Mittens Hoofs Leather WhiteBlack | PonyGirl_Mitten_Hoofs_Leather_WhiteBlack_Inventory | 0x85e | Pony Girl |  |  |  |

_25 inventory devices._

## [Predator] Slave Harness 4 - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Slave Harness 4 Latex Black | SH__Harness4_Latex_Black | 0x802 | Slave Harness 4 |  |  | Suit (32) |
| [DD] Slave Harness 4 Bottom Latex Black | SH__Harness4Bottom_Latex_Black | 0x805 | Slave Harness 4 | yes |  |  |
| [DD] Slave Harness 4 Leather Black | SH__Harness4_Leather_Black | 0x809 | Slave Harness 4 |  |  | Suit (32) |
| [DD] Slave Harness 4 Bottom Leather Black | SH__Harness4Bottom_Leather_Black | 0x80d | Slave Harness 4 | yes |  |  |
| [DD] Slave Harness 4 Leather Goth Black | SH__Harness4_LeatherGoth_Black | 0x811 | Slave Harness 4 |  |  | Suit (32) |
| [DD] Slave Harness 4 Bottom Leather Goth Black | SH__Harness4Bottom_LeatherGoth_Black | 0x815 | Slave Harness 4 | yes |  |  |
| [DD] Slave Harness 4 Latex Dye | SH__Harness4_Latex_Dye | 0x819 |  | yes |  | Suit (32) |
| [DD] Slave Harness 4 Bottom Latex Dye | SH__Harness4Bottom_Latex_Dye | 0x81d |  | yes |  |  |
| [DD] Slave Harness 4 Leather Dye | SH__Harness4_Leather_Dye | 0x821 |  | yes |  | Suit (32) |
| [DD] Slave Harness 4 Bottom Leather Dye | SH__Harness4Bottom_Leather_Dye | 0x825 |  | yes |  |  |
| [DD] Slave Harness 4 Leather Goth Dye | SH__Harness4_LeatherGoth_Dye | 0x829 |  | yes |  | Suit (32) |
| [DD] Slave Harness 4 Bottom Leather Goth Dye | SH__Harness4Bottom_LeatherGoth_Dye | 0x82d |  | yes |  |  |
| [DD] Slave Harness 4 Bottom Anal Hook | SH__Harness4Bottom_Hook | 0x830 | Slave Harness 4 | yes |  |  |

_13 inventory devices._

## [Predator] Slave Harness Chastity - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Slave Harness Chastity Dibella (Silver) | DD_INV_Slave_Harness_Chastity_Dibella01 | 0x801 |  |  |  | Suit (32) |
| [DD] Slave Harness Chastity Chromed (Golden) | DD_INV_Slave_Harness_Chastity_Base01 | 0x805 |  |  |  | Suit (32) |
| [DD] Slave Harness Chastity Chromed (Silver) | DD_INV_Slave_Harness_Chastity_Base02 | 0x813 |  |  |  | Suit (32) |
| [DD] Slave Harness Chastity Chromed (Gold Plated) | DD_INV_Slave_Harness_Chastity_Base03 | 0x814 |  |  |  | Suit (32) |
| [DD] Slave Harness Chastity Chromed (Copper Plated) | DD_INV_Slave_Harness_Chastity_Base04 | 0x815 |  |  |  | Suit (32) |
| [DD] Slave Harness Chastity Dibella (Gold) | DD_INV_Slave_Harness_Chastity_Dibella02 | 0x819 |  |  |  | Suit (32) |
| [DD] Slave Harness Chastity Dibella (Copper) | DD_INV_Slave_Harness_Chastity_Dibella03 | 0x81a |  |  |  | Suit (32) |
| [DD] Slave Harness Chastity Dibella (Sacrificial Vessel) | DD_INV_Slave_Harness_Chastity_Dibella04 | 0x81b |  |  |  | Suit (32) |

_8 inventory devices._

## [Predator] Trainer Devices 2.0 - DD

| Name | EDID | Local ID | Set | Block generic | Quest item | Slot conflict |
|------|------|----------|-----|---------------|------------|---------------|
| [DD] Trainer Gag Gold | TR__Gag_Gold | 0x806 |  |  |  |  |
| [DD] Trainer Gag Copper | TR__Gag_Copper | 0x807 |  |  |  |  |
| [DD] Trainer Chastity Gold | TR__Chastity_Gold | 0x808 |  |  |  |  |
| [DD] Trainer Chastity Copper | TR__Chastity_Copper | 0x809 |  |  |  |  |
| [DD] Trainer Chastity Chrome | TR__Chastity_Chrome | 0x80a |  |  |  |  |
| [DD] Trainer Gag Chrome | TR__Gag_Chrome | 0x80b |  |  |  |  |

_6 inventory devices._
