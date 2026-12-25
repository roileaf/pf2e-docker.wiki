## Running an encounter

The initiative tracker has what you need to run it: roll initiative for NPCs or everyone, begin, go to the next or previous turn and round, and end. It also shows how hard the encounter is and its XP.

![The tracker with the GM's controls and menu](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/gm-tracker.png)

From a creature's card you can hide it from players in the tracker, mark it defeated, or show its name. Hiding it there leaves its token as it is.

A crossed-out signature on a portrait in the tracker, and beside the name on the card, marks a creature whose name the players can't see.

## The party on your dock

With no token selected, your dock shows the party. Each member has the portrait from their character sheet (their token image when the sheet only has a stand-in), their first name and their hit points. A member whose hit points aren't shown gets an edge in their health's colour instead. Click one to select their token and pan to it. Right-click one for their card, the same one as clicking them in the tracker; right-click again to close it. That works for members with no token on the scene too. A member who isn't on this scene is dimmed: click them to show them on the dock until you select a token.

Point at a portrait for what isn't written under it: the saves, the exploration activity and the conditions by name.

![Pointing at Seoni's portrait](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/party-hover.png)

While your dock shows the party, the party frames step aside. They come back when you select a token.

## Several creatures at once

Select two or more of your creatures, and the dock shows all of them with their hit points. What you do here counts for everyone selected.

![Four creatures selected](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/gm-group.png)

- **Damage** and **Heal**, with a damage type if you want one.
- **+** adds a condition to everyone, or gives it for a set time. A small count shows when only some have it.
- **Roll initiative** for those who haven't, adding them to the encounter if needed.
- **Roll for each:** a check or save, with a DC or a DC by level if you like. All results are on one card, and yours are secret.
- The eye hides or shows them, the skull marks them dead, the fist changes their side, and the lines beside it make them weak, normal or elite.

Click a face for that creature's own dock, and **selected** to go back to the group. Right-click a face for its creature card, or Shift+click to let it go.

Players who own several creatures get the same view, without the GM's buttons. To see only one creature, as before, turn off **Dock: several creatures at once**.

## An NPC on your dock

![An NPC on the GM's dock, with the buttons beside its name](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/gm-intel-brain.png)

The buttons beside its name are yours alone:

- **Its side:** Enemy, Neutral or Ally. Click for the next one, Shift+click to go back. Its tokens follow.
- **Its adjustment:** Normal, Elite or Weak, the same way.
- **The brain**, with PF2e Combater: what the party knows about it. See [Intel from the dock](Other-Modules#intel-from-the-dock).

## A hazard on your dock

Select a trap or haunt to see its defenses, routine and checks, and ask players to notice or disable it. See [[Hazards]].

## Saves for a whole group

When a spell asks several creatures for a save, a card above your dock shows who has rolled. It rolls for all the NPCs with one click, and then gives each the right damage. See [Cards above the dock](Cards-above-the-Dock#what-the-gm-sees).

## Loot after a fight

When an encounter ends, a card lists what the defeated carried. Pick what the party finds, and the players take it from their own card. See [Loot](Cards-above-the-Dock#loot).

## Journals

The **Journals** tab sits beside **Macros** on your dock, with or without a token selected. It is yours alone: players don't have it.

![The Journals tab](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/journals-tab.png)

- **This scene** has the journal linked to the scene on screen, and its page when one is set. **Link a journal** (or **Change**) opens a search to pick another, or **Unlink** it.
- **Pinned** keeps the journals you reach for. Drag a journal or a page here from the sidebar. Drop one onto a pin to put it before that one.
- **Recent** fills itself with the journals you opened lately.
- Click a card to open it. A page opens its journal at that page. Shift+click pins it.
- Right-click a card to open it, show it to the players, pin or unpin it, link it to this scene, or forget it (recent ones).

Each GM has their own pins and recent list.

### Finding a journal

Type in the box at the top to search every journal and page in the world. Each result shows its journal (for a page) or its folders. Every word you type must be found, in the name, its journal or its folders, so `keep b` finds the B pages of the Sunken Keep. Up and Down move, Enter opens, Shift+Enter pins, Esc clears.

![Searching every journal and page](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/journals-search.png)

![Linking a journal to the scene from the dock](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/journals-link.png)

### The scene's journal in its settings

In a scene's settings, the **Journal** field replaces Foundry's two menus. Click it and type to find a journal, or one page of it, among all of them. Beside it, **Open** opens what is linked and the cross unlinks it. Under it is the page, so you can see you picked the right one. Saving works as before.

![The scene's journal with a preview of the page](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/scene-journal.png)

![Searching for the scene's journal](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/scene-journal-search.png)

## The party strip

Under **Select a token, or pick** is the party strip. With a token selected, the strip is on the party frames instead.

The eye at its start decides where the checks go. Click it to switch:

- **Crossed out:** secret checks. Everyone rolls at once and only GMs see the results.
- **Open:** a prompt in the chat. Everyone sees it, and each player rolls from its button, against the DC when one is filled in.

PF2e Docker remembers your choice.

| Button | What it does |
| --- | --- |
| Eye | Secret checks (crossed out) or a prompt in the chat (open) |
| **Perception**, **Stealth** | That check for everyone at once |
| **Fortitude**, **Reflex**, **Will** | That saving throw for everyone at once |
| **⋯** | Any other check: a save, a skill or a lore |
| **DC** | Type a DC to see each degree of success |
| **Lvl** | Picks a DC by level, with the party's level marked. Harder steps take PF2e's rarity colours: uncommon for hard (+2), rare for very hard (+5), unique for incredibly hard (+10) |
| Hand | Opens the hero points popup. See [Hero points](#hero-points) |
| Bed | Rest for the Night for the whole party. PF2e asks first |
| **XP** | Opens the XP award. With milestones it says **Level up** |
| Sack | Hands out loot from the selected chest or bodies. See [Loot](Cards-above-the-Dock#loot) |
| Compass | Lists what everyone does while exploring. See [Exploring](#exploring) |
| Tent | Calls a 10-minute break: everyone picks Treat Wounds, Repair, Identify, Refocus or something else, and the time passes once. See [10-minute break](Cards-above-the-Dock#10-minute-break) |

![The party strip, with the compass at the end of its first row](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/explore-strip.png)

The results of a secret party check go to you alone. Each character has a row with their modifier, the d20 they rolled and their total. The total is filled green for a natural 20 and red for a natural 1.

With a DC filled in, each row's edge and total take the colour of its degree of success: green for a critical success, blue for a success, amber for a failure and red for a critical failure. Criticals are filled. Point at a total to read its degree.

### Exploring

Click the compass to see each character's exploration activity. This needs version 1.20.0 or newer.

![What each character does while exploring](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/explore-list.png)

Click a character to change theirs, then pick one. It is the same activity as on their character sheet. Click anywhere else to close the list.

![The activities to pick from](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/explore-activities.png)

It counts when a fight starts: someone avoiding notice rolls Stealth for initiative, and a scout gives the party a bonus. See [Roll initiative](Cards-above-the-Dock#roll-initiative).

### Reroll with a hero point

Each row ends with a small hero button. Click it to spend one of that character's hero points and reroll their check in secret. A mythic character spends a mythic point instead. As the rules say, the new roll stands, even if it is worse.

The card changes in place: the new result, a hero mark, and the old total crossed out. Each character can reroll once per check. Someone with no hero points left gets a warning, and nothing is spent.

Only cards from 1.3.23 on have the button.

### The prompt in the chat

With the eye open, the check goes to the chat as one wide button. Each player clicks it to roll, against the DC when one is filled in. The speech bubble at its end posts the check again.

![The party strip with the eye open, a row of saves and DC 18 filled in](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/gm-strip-prompt.png)

![Secret checks above the party frames, with the list of DCs by level](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/gm-dc-by-level.png)

### Roll an inline check for the whole party

Hold **Alt** and click the post-to-chat icon of an inline check, such as `@Check[perception|dc:22]` in a journal, a sheet or the chat. Every party member rolls it at once, as a secret party check against the link's DC, with the hero point rerolls. A plain click still posts it to the chat.

## Hero points

The hand on the party strip opens the hero points popup.

- Each member's points are pips. Click a pip to set how many they have.
- A row at the top gives everyone a point, or takes one back from everyone.
- Before anything is given, pips being added are ringed, pips being taken back turn red, and each row shows the change, such as 1 → 2.
- **Give** writes the changes and posts a card in the chat with what each member had and has now.

Mythic characters' mythic points work the same way.

## Awarding XP

**XP** on the party strip opens the award.

- **Presets:** PF2e's own amounts, in two rows. Encounters: Trivial 40, Low 60, Moderate 80, Severe 120, Extreme 160. Accomplishments: Minor 10, Moderate 30, Major 80.
- **Everyone:** one amount for the whole party. Each member also has their own box, to give someone more or nothing.
- Each row shows the member's new total. Someone who reaches a level gets a green **Level** tag.
- **Award** gives it out. Enter does the same, and Esc closes the award.

Once you award XP, a card in the chat shows everyone who got how much, and who is ready to level up. Milestone level-ups get a card with the new levels.

![The XP card in the chat](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/xp-chat.png)

With **Party: levelling** set to milestones, the button says **Level up**. Tick who goes up and click **Level up**. Nobody goes past level 20.

To have the award open by itself when a fight ends, turn on **Party: award XP when a fight ends**. It opens filled with what the encounter was worth.

## Show the players a button

When someone can't find a button, point at it on your dock and press **Alt+L**. It glows on every player's dock. If it's in another tab there, or a filter hides it, what leads there glows first, so they learn the way.

Anything on the dock can be shown: a strike, spell, item, skill or action, the tabs, the mode tabs and pages, the side panel's rows, the action glyphs, hero points and the skill filters. Point at a slot on your bar and players are led to where that thing lives in their own drawer, since their bar holds different things. What belongs to one creature alone, such as a monster's own strikes and spells, can't be shown.

![A player's dock: only Talk is showing, so the group that has Trip glows](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/gm-show-button.png)

Press Alt+L on the same button to stop. The button needs to be on your dock too, so select a character who has it. Players can turn the glow off with **Glow when the GM shows you a button**. Assistant GMs can show buttons as well.

## Show an image to the players

Select a creature, right-click its portrait on the dock and choose **Portrait** or **Token image**. Its name goes with it only if the players may know it.

![The menu on the portrait](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/gm-show-image.png)

## The clock

Outside encounters, the clock has buttons that pass 10 minutes, 1 hour, 8 hours or 1 day. Right-click one to go back. To let everyone do something with 10 minutes, call a [10-minute break](Cards-above-the-Dock#10-minute-break) instead.

Click the time to set it. Type a time such as `14:30` or `2:30 pm` and press Enter. It goes forward to the next such time.

### Downtime

Click the mug tag on the clock to start downtime, and again to end it. The tag is green while it's on. During downtime, everyone's dock shows its downtime bar.

## What players can see

- Health is a word, such as Bloodied, on creatures whose numbers they may not read.
- Defenses they haven't learned show as **?**.
- Names follow the PF2e system's own name visibility setting.
- The roll needed against a target is yours alone, unless you turn on **Dock: share the roll needed with players**.

## When a player counters a spell

When a player uses [Counterspell](The-Dock#counterspell) from their dock, a small window asks you what is being countered. You can keep using the map while it is open.

- Pick one of the spells cast lately. Its rank and the caster's spell DC are filled in, and you can change both.
- Pick **Another spell** when it isn't listed, and type the rank and DC yourself. The player can then spend any slot.
- **Allow any slot** lets the player spend slots that couldn't cast the same spell. The window tells you when they have a feat for that, such as Clever Counterspell.
- **Allow** passes it on to the player, who picks what to spend and rolls. **Decline** costs them nothing.

The player sees which spell it is, but not its DC.

## When a player makes a counteract check

For [other counteract checks](The-Dock#counteract-checks), a window asks you about the effect the player picked.

- **Rank and DC** are filled in where the dock can work them out: from the spell and its caster, or from the level of the effect or of the creature it came from. Check them, and change them if needed. Without a rank, use half its level, rounded up.
- If the player picked something else, or can't tell where a condition comes from, the window helps you fill in the rest. The player isn't told the hidden source.
- When several things are counteracted at once, you are asked about each. Those you decline are left out.
- **Decline** ends it, and the player spends nothing.

When it works, the card has a button for GMs that removes the effect from the creature. Suppressing an effect, or making a magic item mundane, is up to you.

When something has to counteract a player's protection, the window asks for that effect's rank and modifier instead, and you roll. Without a modifier, use its DC − 10.

## Secret rolls

Pick checks that only you see the result of. Open **Choose secret rolls** in the module's settings and tick saves, Perception, skills or single actions. A skill covers its actions.

This counts for what players roll from PF2e Docker, not from the character sheet. Checks the rules call secret are ticked already. To let players see those, turn on PF2e's own setting **Show Secret Checks**.

## Health states

Choose the words players see instead of hit points, and the percentage each one starts at. Open **Edit health states** in the module's settings.

![The window for health states](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/health-states.png)

- **Add a state** and the bin change how many there are.
- A creature with hit points left never shows the state for 0 hit points.
- **Use the defaults** brings the usual words and colours back.

### Colours

Each state has a colour, shown on the ring around a portrait and on the state's word. By default, full health is deep green, the 1% state deep red and the state for 0 hit points near-black. The states in between follow the ring: green, amber or red.

Click a state's swatch to change its colour. Pick one of six presets, choose any colour with the colour picker, or type a hex code such as `#8f1d1d`. **Usual** puts back that state's usual colour. Words in a dark colour are drawn a shade lighter, so they stay readable.

## Turning parts off

Every part has a setting that turns it off for the whole world. See [[Settings]].
