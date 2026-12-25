![The dock with the Strikes tab open](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/1-dock-strikes.png)

## Hit points and defenses

The left side has the portrait, hit points, AC, saves, Perception and speed. Click a save or Perception to roll it.

If you have more than one creature on the scene, such as a familiar, an animal companion or a summon, their faces sit in a row of their own above the dock's tabs, with their hit points. Click a face to switch to that creature. Other players' characters aren't in the row, even if you own them too, unless you have one on the dock.

Click the hit points to change them. Type what you would say:

| Type | What happens |
| --- | --- |
| `12` | 12 damage |
| `+12` | Heals 12 |
| `=40` | Sets hit points to 40 |

Pick a damage type to count weaknesses, resistances and immunities. While you are dying, the dock has your recovery check, and in an encounter a [card](Cards-above-the-Dock#dying) asks for it on your turn.

![The box that opens when you click the hit points](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hit-points.png)

## Actions and the attack penalty

![The dock on your turn](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/your-turn.png)

In an encounter, the dock counts your actions and your reaction:

- Using something from the dock spends its cost. On someone else's turn it takes your reaction.
- Click an action glyph to spend one yourself. Right-click to get one back.
- Slowed, stunned and quickened change how many you have.
- Spending more than you have shows a warning, but never stops you.
- The bonus for your next attack is highlighted, with the multiple attack penalty counted. Spell attacks and attack actions such as Trip count too.
- Actions that make Strikes or Strides as part of themselves pay for them. After Sudden Charge, the two Strides and the Strike that follow take no more actions. Twin Takedown, Flurry of Blows and Double Slice work the same way. Those Strikes still count toward the multiple attack penalty. Using anything else first ends what the action had left.
- A thaumaturge with the shield implement Raises a Shield for free with Exploit Vulnerability, from 5th level, as the shield implement's initiate benefit says. The shield goes up when you use Exploit Vulnerability from the dock, if it's in your hand and not already raised. PF2e's **Use Exploit Vulnerability** button in the chat doesn't raise it.

An eidolon shares its summoner's actions, reaction and attack penalty. Animal companions, summoned creatures and familiars have two actions of their own in their master's turn.

## The bar

Ten slots hold strikes, spells, actions, items, macros and almost anything else. A slot shows its picture, its cost, and its bonus or the roll needed. Point at it for the name.

- **Fill it:** drag something onto a slot. See [what can be a shortcut](#what-can-be-a-shortcut).
- **Use it:** click the slot, or press its number, 1 to 0.
- **Weapons:** a click rolls your next attack. Right-click to pick another attack.
- **Skill actions:** a click rolls with the slot's own skill. Right-click to roll it once with another of its skills.
- **Clear it:** right-click a slot and choose **Remove from the bar**, or drag it off.

![Right-click a weapon to pick another attack](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/attack-menu.png)

A slot you can't use now says why, such as "No focus points" or "Draw first".

A strike's slot has a small mark for what it is: a sword for melee, a bow for ranged, a throwing mark for thrown. A count shows the ammunition or thrown weapons left. An ability with limited uses shows the uses left in its corner. Long names break at a syllable.

### A bar for each mode

Exploring, combat and downtime each have their own bar, with five pages each. The tabs on the dock's top edge, a compass, crossed swords and a mug, show which one is on screen. Click a tab to see or arrange that mode's bar ahead of time.

The rest of the dock follows the bar on screen. With the combat or downtime bar up while you explore, the panel beside the bar shows your reactions instead of **Exploring as**, and the Exploration tab is hidden. The compass brings both back.

By default the bar follows the moment: a fight brings up the combat bar, and its end the exploring one. Downtime comes up while the GM has it on. To change bars only by hand, turn off **Dock: bar follows the mode**. In a fight the bar is always the combat one: the other tabs are greyed out until it ends.

When it is time to roll initiative, the panel beside the bar offers Perception, Stealth and **Other skill…** for the rest. If your sheet rolls initiative with another skill, that one comes first.

A mode you have never changed starts as a copy of the exploring bar. Once you change the exploring bar, the other modes keep what they showed, so something you add while exploring doesn't turn up in a fight.

### Pages

The bar has up to five pages of ten slots. The page button beside it shows the page you're on, with arrows above and below.

![The second page of the bar, with conditions, effects, dock buttons and a journal](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/bar-pages.png)

- **Change the page:** click the page button for the next page, right-click it for the one before, or use the arrows. The mouse wheel over the bar and Alt+1 to Alt+5 work too. From the last page it goes round to the first.
- **Start a page:** click the **+** under the arrows, or drop something on it.
- **Put something on another page:** while dragging, rest on the page button to turn the page, then drop it on a slot.

### What can be a shortcut

| Drag this | What a click does |
| --- | --- |
| A strike, spell, skill, action or item | Uses it |
| Any other dock button, such as **End turn**, Rest or your target's card | The same as the button |
| A condition | Adds or raises it. One without a value goes on and off |
| An effect | Goes on and off |
| A checkbox from the sheet, such as a stance or a damage option | Goes on and off |
| A macro | Runs it |
| A roll table | Rolls on it |
| A scene | Shows it |
| A playlist or sound | Plays or stops it |
| A journal or anything else from a sheet, the sidebar or a compendium | Opens it |

### The roll needed

With a target, the roll needed is coloured by its odds: green for 11 or lower, amber for 12 to 16, red for 17 and up. The GM always sees it. Players see it only if the GM turns on **Dock: share the roll needed with players**.

## Your target

The creature you target is beside **End turn**. Click its name to open its [[creature card|Around-the-Map]], with its distance, its defenses and what you can do with it. Click again to close it. Players also have a brain beside it: Recall Knowledge about that creature.

![The target's card, opened from the dock](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/target-card.png)

## The info card

Point at a strike, spell, action or item to read it without opening a sheet. The card opens beside the dock, so the map stays in view. Move the pointer onto the card to scroll it or use its links.

A weapon's card shows its reach, or its range for a ranged weapon, and how many actions it takes to reload. With a target, a line on the card checks the range against it, such as "Range 60/360 ft · −2", or says it is out of range.

![The info card beside the dock](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/4-info-card.png)

## Tabs

A tab closes once you use something from it. You can turn that off in [[Settings]].

| Tab | What is in it |
| --- | --- |
| Strikes | Attacks, damage and critical damage, range, and drawing, gripping and reloading. In Starfinder, area weapons with Area Fire and automatic weapons with Auto-Fire |
| Actions | Your own actions, then the basic ones. For NPCs and familiars it is called Abilities, and also lists their passive abilities |
| Spells | Spells with the slots, focus points or uses left, rituals, and the spells in your scrolls and wands |
| Inventory | Everything you carry, by where it is, and Quick Alchemy |
| Skills | What you can do with your skills, sorted by purpose, and the skills themselves |
| Exploration | Exploration activities, outside encounters |
| Macros | Your macro bar, all pages |

Spells shows only for characters who cast, and Inventory only for creatures that carry something.

### Actions

Your reactions aren't in this tab during a fight. They are always in view in the panel beside the bar, with the uses you have left. A creature without any has no such panel.

![The Actions tab](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/actions.png)

An NPC's passive abilities are listed too, and auras are tinted, with their radius. An NPC strike or ability that has only the system's stock picture takes the art of the same weapon, feat or monster ability from the system's compendiums.

**Recall Knowledge** asks which creature it is about when you haven't targeted exactly one. **Something else** is for a symbol or a place, for example: one secret roll that only the GM sees, unless PF2e's setting **Show Secret Checks** is on.

![The list of creatures for Recall Knowledge](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/recall-list.png)

With one creature targeted, the Recall Knowledge card in the chat marks each skill and Lore result against that creature's DCs: the usual DC, and the ones for broad and specific Lore. Pick a later attempt on the card to see how the same roll does against its higher DC, without rolling again. The GM also gets notes for Dubious Knowledge and Unmistakable Lore. Players see the DCs and the results only if the GM turns on **Dock: share the roll needed with players**. With several targets, a player character or no target, the card lists the totals.

**Recall Knowledge card** in the [[Settings]] picks how the card looks to you. **Detailed** has a table each for skills and Lore. **Compact** puts the best result on top, with one short table. Results take PF2e's own colours for each degree of success.

With PF2e Toolbelt's Hero Actions on, a character's hero actions have a group of their own here. See [Other Modules](Other-Modules#pf2e-toolbelt).

#### Counterspell

Click Counterspell in the dock when someone casts a spell you want to stop. A GM has to be online.

1. The GM says which spell is being countered. Until they answer, you see that the dock is waiting.
2. Pick what to spend. Only the slots and prepared spells that qualify are listed.
3. Roll. The card in the chat says whether the spell is countered, and why.

The slot and your reaction are spent when you roll. Closing a window, or the GM declining, costs nothing. Only GMs see the DC. A reroll with a Hero Point updates the result on the card.

With the Mythic Counterspell feat and a Mythic Point left, the same window has a **Mythic Counterspell** button. It rolls with mythic proficiency and spends the point. The slot then has to be at least the spell's own rank.

This works from the dock, not from the character sheet. If you linked a macro to the feat with PF2e Toolbelt's Actionable, that macro runs instead.

#### Counteract checks

The dock walks you through any other counteract check too. A GM has to be online.

1. Pick what to counteract, and on whom. Only what fits the spell, feat or item is listed, on you, your allies and anyone you target. For anything else, such as a magic item or an area of darkness, pick **Something else**.
2. The GM confirms its rank and DC.
3. The check is rolled. The card in the chat says whether it worked, and why. Only GMs see the DC.

Closing a window, or the GM declining, costs nothing: when the window opens before the spell or feat is used, it is used only once the GM has answered.

There are three ways to start:

- **From the dock:** cast Dispel Magic, Cleanse Affliction, Clear Mind, Sound Body or Sure Footing, or use Break Curse or Cursebreaker.
- **From the chat:** click **Counteract** on the card of a spell, feat or item that has such a check, such as Sever Magic, Mercy or Contagion Metabolizer.
- **From the search:** press Ctrl+K and look for **Counteract check**. Use this for anything else, with your own rank and modifier.

Good to know:

- Your rank and modifier are filled in from the text of the feat or item. Where there is more than one way to roll, pick one, or enter **Another number**. The dock reads English text only; with translated compendiums, use the search.
- Some feats and items counteract several things at once, such as Venom Purge. You roll one check for each, and can click one to leave it out.
- For feats like Consume Magic, pick **What was just cast or used**, and the GM says which spell it was.
- Clear Mind, Sound Body and Sure Footing suppress an effect they only just fail to counteract. The card says so.
- At rank 2, Cleanse Affliction only lowers the affliction's stage, so it is cast without a check.
- Other results, such as a lowered stage or a spell turned back on its caster, are yours to apply.

##### When something must counteract you

Guarded Thoughts, Prismatic Shield and the like work the other way round: the spell or effect has to counteract your protection. Click **Counteract check against this** on the card, or search for **Counteract check against you**. Check your rank and DC, and the GM rolls for it.

### Spells

Click a spell to cast it. The diamonds are the slots you have left in that rank: click one to set how many remain, or right-click to spend one.

![The Spells tab](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/spells.png)

#### Scrolls and wands

When there is more than one kind of thing to cast, the row under the window has **Spells**, **Rituals** and **Activations**. Activations lists the spells in your scrolls, wands and spell gems, with their rank, range, save or attack, and actions.

![The Activations view, with two scrolls and a wand](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/spells-activations.png)

- Click a spell to cast it. The scroll is used up, or the wand's use for the day.
- **Draw** means it isn't in your hand. The first click draws it for an action, and the next one casts it.
- A wand you already used today is greyed out.
- Something you haven't identified, or that is stowed away, isn't listed.

#### Sustaining a spell

On your turn, a card above the dock reminds you of the spells you are sustaining. See [Cards above the dock](Cards-above-the-Dock#spells-to-sustain).

#### Refocus

Outside encounters, **Refocus** under your Focus Points gives one back. See [Refocus](Cards-above-the-Dock#refocus).

### Skills

The actions are sorted by what they are for: hinder a foe, get around, stay unseen, find out, talk, and heal and live. Each group has its own colour. Click an action to roll it.

![The Skills tab in a fight, with every group showing](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/2-dock-skills.png)

- **Filter by group:** click a group's name in the row under the window to see only that group. Click it again to see everything. Fights and exploring each remember it.
- **Filter by skill:** click a skill's name at the top to see only what it can do. Those actions then roll with that skill.
- **Roll a skill:** click its number. The line under a skill is its rank. The **+** button has the skills that don't fit and the untrained ones, and the arrow puts the line of skills away.
- **The number** on an action is your bonus, or the roll you need when your target's DC is known. Attacks after the first show their penalty.
- **Show more** has what a fight seldom needs, what you hid, and what you are untrained in. Feint and Create a Diversion always show.
- **Right-click** an action to pick another attack penalty or another skill for it, or to hide it.
- **Drag** an action to move it within its group, onto another group's name, or onto the bar. Each character keeps their own order. **Put everything back** undoes your changes.
- **Drag a skill from the right-click menu** onto the bar, such as Demoralize's "Stealth +3". That slot rolls the action with that skill.

#### Roll an action with another skill

Some feats let an action use another skill, such as a bard who Demoralizes with Performance. Right-click the action, choose **Roll with another skill…** and pick the skill. The character keeps it:

- A click rolls the action with that skill, and the action shows that skill's bonus.
- The action also shows under that skill's filter, and stays in its group even if the character is untrained in the skill.
- Dragged to the bar, the slot rolls it with that skill too.

The usual skill stays in the right-click menu. **Stop rolling with…** undoes it.

**Skills tab: order** in the [[Settings]] sorts each group from A to Z.

In Starfinder worlds, the Skills tab groups Hack, Operate Device, Drive and the other vehicle actions under **Machines**.

If the GM shows you a button, it glows. If it's in another tab, or a filter hides it, what leads there glows first. Click what glows until you get there.

### Inventory

Click an item to hold, wear, stow or drop it. Consumables are used with a click, so right-click those to move them. On your turn in a fight, moving gear takes its actions. The gem invests an item. Coins, Bulk and invested items are on top. An item's Bulk is a small badge on the corner of its picture.

![The Inventory tab](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/3-dock-inventory.png)

#### Find an item

Type part of a name in **Find an item**, or click an icon beside it to show one kind: weapons, armor and shields, consumables, scrolls and wands, or what isn't identified yet. Only the kinds you carry have an icon, and the box shows once you carry 8 things or more. This needs version 1.17.0 or newer.

![Finding both staffs](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/inventory-find.png)

#### Repair something

Outside encounters, a damaged item has a hammer. See [Repair](Cards-above-the-Dock#repair).

#### Identify something

Outside encounters, an unidentified item has a magnifying glass. See [Identify without a break](Cards-above-the-Dock#identify-without-a-break).

#### Give something to someone

1. Open the item's menu, the same one that moves it, and choose **Give to…**

   ![Give to… in an item's menu](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/give-menu.png)

2. Pick who gets it: another party member, or the party's stash.

   ![Picking who gets the potion](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/give-who.png)

3. With more than one of it, say how many.

If another player runs that character, they are asked to accept first. To give coins, click your coins at the top of the tab.

#### Quick Alchemy

A character who can use Quick Alchemy has a second view in this tab. Click **Quick Alchemy** in the row under the window.

![Quick Alchemy, with bombs and elixirs from the formula book](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/quick-alchemy.png)

- The top line shows the versatile vials you have left, and the highest level you can make.
- Click a formula to make the item. It uses a vial and an action.
- **Quick Vial** costs no vial, and lasts until the end of your turn.
- **Made** lists what you made here, ready to use. Bombs are thrown from the Strikes tab.
- Items past their time say **Expired**, and **Remove expired** clears them away.
- With Double Brew, **Second item** makes the next item part of the same action.

An investigator's Quick Tincture is here too.

### Exploration

Outside encounters, pick what your character does while exploring. The activities are also in the dock's side panel. Both show only while the exploring bar is on screen. The bed beside your name is Rest for the Night.

![The Exploration tab](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/exploration.png)

### Macros

Click a macro to run it, and right-click to edit or remove it. Drag one onto the bar to keep it at hand.

![The Macros tab](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/macros.png)

## Conditions and effects

They are in the row above the hit points, next to your reaction.

- **+** opens the list of conditions, with − and + beside each. Right-click **+** to add one for a set time.
- Click a condition to raise it. Right-click or Shift+click to lower it.
- Effects show the time they have left, such as 3r for three rounds. The last round is amber.
- Point at an effect for its info card. One with no description still gets a card, with its name and what clicks do.

![The list of conditions](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/conditions.png)

## Find anything

Press **Ctrl+K** or click the magnifying glass, and type part of a name. Use the arrow keys and Enter to pick. A strike opens its choices: which attack, its damage, or drawing it. Esc goes back.

![Search](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/5-search.png)

## Size, place and colours

- **Move the dock:** drag its handle. **Dock: where it sits** puts it in the middle of the bottom edge or in the bottom-left corner.
- **Resize the dock:** drag the grip beside the handle.
- **Resize an open tab:** drag its top edge, its sides or its top corners.
- Double-click any of these to put it back.

With no token selected the dock closes, unless **Dock: stay open without a token** is on. The GM's empty dock shows the party instead: see [[For GMs|For-GMs]].

**Colours** in the settings offers Slate, which is blue-grey, and Charcoal, a plain grey.

**Frosted glass** lets the map show through, blurred. It is off at first, and each person chooses for themselves. This needs version 1.14.0 or newer.

![The dock with frosted glass](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/frosted-glass.png)

![The dock in Charcoal](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/10-dock-charcoal.png)
