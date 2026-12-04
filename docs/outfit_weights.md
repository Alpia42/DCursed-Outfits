---
layout: default
---

# Outfit weights

Devious Curses picks one event at random when it rolls. Each event owns a stretch of the bar equal to its weight. A higher weight means a larger stretch and a higher chance. The total of all weights decides the percentages.

The included outfit sets ship at weight 10. With the default Devious Curses events (total 215) and 19 outfit sets (190), the outfits together take about 47% of the bar. Standard drops from 46.5% to 24.7%.

![Weight bars](images/Impact_of_weights.png)

## Where the weights are

Open the Devious Curses MCM and go to the External Events page to see the registered sets. The weights themselves are changed in the DCursed Outfits MCM.

- **Generic outfits** are on the General page, under the Set weights header. Each loaded generic set has its own slider.
- **Special devices** have their own pages. Living Tentacles, Snake Rogue, and HS2 Tentaclekini each appear as a page when their plugin is loaded. The weight slider is at the top of that page. Snake Rogue has two: Weight for the normal set and Weight (Special) for the special set.

A weight change is written to the set's JSON file. It takes effect on the next event roll. You do not need to reload the save.

## The combine toggle

On the General page, under Set weights, there is a toggle named Combine outfit sets. When it is on, a second slider appears: Combined outfit weight (default 50, range 0–500).

With the toggle on, all generic outfit sets share one event. Their individual registrations are dropped, and one event is registered with the combined weight. The special devices are not affected. They keep their own weights on their own pages.

This is what the fourth bar shows. Instead of 16 separate weight-10 stretches, the generic outfits are one block. Lowering that block to 50 (and leaving the three specials at 10) brings the total from 405 to 295. Standard rises from 24.7% to 33.9%, and the combined outfits take 16.9% instead of 39.5%. One slider moves all 16 generic sets at once. The specials stay adjustable on their own pages.

With the toggle off, each generic set keeps its own slider and its own registration. The combined weight slider is disabled.

## Special devices

The special devices are Living Tentacles, HS2 Tentaclekini, Snake Rogue, and Snake Rogue (Special). They are excluded from the combine. Their weights are only on their own MCM pages. The fourth bar shows the three that are pure specials (Living, HS2, Snake Rogue Special) at weight 10. Snake Rogue itself is also special and has its own slider; it is not part of the combined outfits.

## Adjusting

- To make all generic outfits less common without editing each one, turn on Combine outfit sets and lower the Combined outfit weight.
- To keep one generic set common and the rest rare, leave the toggle off and raise that set's individual slider.
- To change a special device, open its page and use its weight slider. The combine toggle does not touch it.
- Setting a weight to 0 disables that set (or the combined event, if the combined weight is 0).
