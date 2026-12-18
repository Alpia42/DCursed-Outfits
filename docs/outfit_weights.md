---
layout: default
---

# Outfit weights

Devious Curses picks one event at random when it rolls. Each event owns a stretch of the bar equal to its weight. A higher weight means a larger stretch and a higher chance. The total of all weights decides the percentages.

DCursed Outfits ships 21 sets at weight 10 each: 18 generic sets and 3 scripted sets. With all 21 installed, Combine outfit sets off, and 215 total weight from other active Devious Curses events, the outfits account for about 49% of the roll. Your odds depend on which packs and other events you have enabled. The chart below uses an older 19-set example.

![Weight bars](images/Impact_of_weights.png)

## Where the weights are

Open the Devious Curses MCM and go to the External Events page to see the registered sets. The weights themselves are changed in the DCursed Outfits MCM.

- **Generic outfits** normally have a slider under **General → Set weights**. That includes Naughty Slave Harness, even though its Pump Plugs option has its own installer page.
- **Living Tentacles**, **HS2 Tentaclekini**, and **Snake Rogue** have their weight sliders on their own MCM pages. The Snake Rogue page has **Weight** for the regular set and **Weight (Special)** for the special set when those sets are installed.

A weight change is written to the set's JSON file. It takes effect on the next event roll. You do not need to reload the save.

## The combine toggle

Under **General → Set weights**, turn on **Combine outfit sets** to enable the **Combined outfit weight** slider (default 50, range 0–500).

With the toggle on, all generic sets share one event. Their individual weights still determine which outfit is picked when the combined event wins. Living Tentacles, HS2 Tentaclekini, and Snake Rogue (Special) keep their own events and weights.

In the chart’s fourth bar, 16 separate generic events at weight 10 become one event at weight 50. With the three scripted sets still at 10 each, the total drops from 405 to 295. The generic outfits’ share drops from 39.5% to 16.9%, and the standard event rises from 24.7% to 33.9%.

With the toggle off, each generic set keeps its own slider and its own registration. The combined weight slider is disabled.

## Special devices

The regular **Snake Rogue** set joins the combined event even though its slider is on the Snake Rogue page. Only **Snake Rogue (Special)** stays separate.

