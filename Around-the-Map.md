Drag the tracker, clock, dice tray or party frames to move them. Alt+double-click puts them back.

## Initiative tracker

![The initiative tracker](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/tracker-plates.png)

Whoever acts now comes first, then everyone after them. A dashed line marks the next round. You see the reactions of creatures you run, and an hourglass on those that have something ending this round.

### Point at a creature

A card shows its hit points, its reaction, and its conditions and effects with the time they have left. What ends soonest is on top. This needs version 1.20.0 or newer.

![Valeros's card in the tracker, pointing at Heroism](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/tracker-hover.png)

Move onto the card and point at a row with an info icon to read its rules text. Click the creature for its full [creature card](#creature-card).

On creatures they can't open, players see a word for the health, and only the effects its token shows. They never see an unidentified effect, not even on their own character.

### Looks

Each player picks the tracker's look for their own screen with **Initiative ribbon: look**:

| Look | What it is like |
| --- | --- |
| **Portrait plates** (the default) | The picture fills each card, with the initiative in its corner and the name, hit points and a health bar at its foot. The one acting now stands taller in a gold frame |
| **Strip** | Round portraits in a panel |
| **Refined strip** | The strip, with the one acting now laid out wide, and turns in a row by one side on a shared tint |
| **Track** | Portraits threaded on a line, gold for the rest of this round |
| **Banners** | Banners hang from a rod, longer the sooner they act |
| **Spotlight** | A card for the one acting now, the rest small beside it |
| **Carousel** | Framed portraits with their initiative and a name label. A long name ends in … and shows whole on hover |

When the turn changes, the cards glide to their new places, unless your system asks for less motion. PF2e Combater's action glyphs stay clickable in every look.

Other settings: token images or portraits (plates look best with portraits), a see-through background (at 0 the names get a shadow to read on the map), whose turn it is highlighted, larger or both, and, for the GM, the turn buttons in a row or a column. See [[Settings]].

Players read exact hit points only where they are allowed to. For others, a hurt creature shows a word: Scratched, Hurt, Bloodied or Near death. The GM can change these words: see [[For GMs|For-GMs]].

## Creature card

![A creature's card](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/7-creature-card.png)

Click a creature on the map, in the tracker or in the party frames, or your target on the dock. Its card shows its distance, its cover, its conditions and its defenses. Players see **?** for what their character hasn't learned.

Or point at a creature on the map, in the tracker or in the party frames and press **Alt+C**. Press it again to close the card. With nothing pointed at, it opens for the creature on your dock.

A GM's click on a token selects it instead of opening its card. Use Alt+C there (version 1.19.2 or newer).

### Conditions and effects

The card lists the creature's conditions, and its effects: spells, stances, auras and afflictions, with the time they have left. Point at one with an info icon to read its rules text. This needs version 1.19.0 or newer.

![Pointing at Sickened on a creature's card](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/creature-effects.png)

On a creature they can't open, players see only the effects its token shows, never an unidentified one, and without the rules text of effects.

### What you can do

From the card you can target the creature, use Recall Knowledge or ping it. For someone dying, it shows when they die and the recovery DC, with First Aid one click away.

### Off-guard and flanking

When the creature is off-guard to you, the card says why: the ally you flank it with, or the condition. This needs version 1.17.0 or newer.

![Off-guard, flanked with Valeros, as the GM sees it](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/creature-off-guard.png)

When it isn't, the card says how far the nearest flanking place is.

![Flank with Valeros, 20 feet away](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/creature-flank.png)

**Show where** marks that place on the map.

![The flanking place, marked on the map](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/flank-where.png)

### Target with a click

The GM can turn on **Players target with a click**. A player who clicks a token they don't own on the map then targets it, and its card opens as usual.

- Click it again and the card closes, but the target stays.
- Shift+click adds a token to your targets, or takes it off. It doesn't open the card.
- To read a card without changing your targets, open it from the tracker or the party frames.

It is off by default, because each click replaces the player's targets. The GM's clicks always select, as before.

## Hover tag

Point at a token for a small tag with its distance, its health and one thing that helps, such as a condition or the roll that hits it.

![The tag above a token](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hover-tag.png)

## Party frames

![The party frames](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/8-party-frames.png)

Everyone's health, with their distance in a fight or their exploration activity outside one. By default the frames hide during encounters, because the tracker already shows the party. Turn off **Party frames: hide during encounters** to keep them.

On one line, a row shows up to three conditions, or two and how many more: point at the number for their names. A distance or activity with no room beside the conditions is in the row's tooltip.

To move the frames, drag them from anywhere: a row, a button on the GM's strip, or the gaps between them. Only the DC box doesn't move them. A click that slips a few pixels is still a click, so it won't drag them away.

The small round lock on the frames' top-left corner keeps them where they are. It shows when you point at the frames. Click it and it turns gold, stays on show, and the frames don't move until you click it again. Each browser keeps its own lock.

Frames moved to the lower half of the screen grow upward, with the first member at the bottom.

**Party frames: beside the dock** pins them to the dock's left edge, at the dock's size. When the dock is in the bottom-left corner, they go to its right, or on top of it if there's no room before the sidebar. They can't be dragged while pinned, so the lock is hidden.

Click your own creature in the frames to put it in the dock, even when it has no token on this scene. It stays there until you select a token. Clicking your familiar or companion selects its token even when a vision or hiding module hides that token from you. Tokens the GM hid are left alone.

A creature whose token is a video (`.webm`) or a wildcard image shows its portrait in the frames, the tracker and the GM's dock.

For the GM, the frames step aside while the empty dock shows the party: see [[For GMs|For-GMs]].

## Control groups

As in strategy games, save the tokens you have selected as a group and select them again with one key.

- **Ctrl+Shift+1 to 0:** save the selection as that group.
- **Alt+Shift+1 to 0:** select that group. Press it twice quickly to go to it on the map as well.

While no token is selected, the groups show as chips above the dock: their number, a name such as "Wolf ×3", and a line for how hurt they are. Click a chip to select its group. Right-click it to rename it, save the selection into it, or delete it.

Each user has their own groups on each scene. Players can only group their own tokens. Change the keys in **Configure Controls**.

## Clock

The world's date and time. Outside encounters it also shows when someone's wounds can be treated again. The GM can change the time and start downtime from it: see [[For GMs|For-GMs]].

With Calendaria on, the clock shows Calendaria's date, sunrise and sunset, and a daylight bar. Tags show the weather and temperature, the season, the moon phase and today's festival. Up to three of today's notes are listed: click one to open it. Click the clock to open Calendaria's calendar. With Calendaria's **sync clock with pause** on, a green edge means time is running and an amber edge means it is paused.

![The clock, as the GM sees it](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/clock.png)

To pin it to the top of the chat log, drag it onto the chat. A dashed outline shows where it goes. Drag it off to unpin it. **Clock: where it is** in the [[Settings]] does the same. While the sidebar is folded away, it goes back over the map.

![The clock at the top of the chat log](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/clock-chat.png)

## Dice tray

Click a die to roll it. Shift+click adds it to a pool, and **Roll** rolls the pool.

![The dice tray with a pool of dice](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/dice-tray.png)
