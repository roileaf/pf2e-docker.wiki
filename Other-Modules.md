None of these are needed. PF2e Docker notices them by itself.

| Module | What it adds |
| --- | --- |
| PF2e Combater | Marks what works from where you stand. Adds the planned turn, Auto-fill, Delay and Ready, learned intel, and one shared action count |
| PF2e Afflictioner | Poisons and diseases on the dock, with their stage and next save |
| PF2e Hazarder | A hazard's status, successes and actions on the GM's dock |
| PF2e Visioner | Cover on the creature card, Take Cover through its preview, and its hidden-health rule |
| PF2e Guarder | Guardian reactions in the tracker |
| PF2e Workbench | Its Treat Wounds and Battle Medicine macro, for both from the dock |
| Range Finder | Ranges on the map while you point at a strike, spell or action |
| PF2e Dailies | Daily preparations from the dock |
| PF2e See Simple Scale Statistics | Grades an NPC's numbers from Terrible to Extreme, for the GM |
| Calendaria | Its date, weather, season, moon, festivals and notes on the clock |
| PF2e Toolbelt | Its Hero Actions on the Actions tab, with Docker's own windows to see, give and trade them. Its Identify tracker, from a 10-minute break or the Inventory tab |
| Smart Target | Not needed for players to target with a click: turn on **Players target with a click** instead. If Smart Target already targets on every click (its mode is "always"), Docker leaves it to that module |

## PF2e Combater

Use PF2e Combater 3.7.0 or newer. The arrows in a step's menu and the tactic need it. In 3.6.0, clicking a planned step can do nothing while several tokens are selected. From 3.8.4, a planned Exploit Vulnerability also Raises the Shield for a thaumaturge with the shield implement, the same as from the dock.

- A green dot marks what can be used on an enemy from where you stand. What can't is dimmed, and its hover text says why.
- Your planned turn shows as steps beside **End turn**. Click a step to run or undo it, and right-click it for everything else.
- Where Combater recommends several spots for an area or a Stride, the right-click menu has arrows. The menu stays open while you step through them, and the map shows each one.
- The small **+** on a button adds it to the plan instead of using it.
- **Auto-fill** plans the turn. The crossed arrows beside the plan show another one.
- The knight beside **Auto-fill** is the creature's tactic, such as Boss, Brute or Healer. Click it to change how Auto-fill plans. Beside a long plan only the knight shows.
- With PF2e Combater's own setting **Auto-fill at turn start** on, the plan is there by itself when your turn starts. Each person turns that on for themselves.
- The arrow on **End turn** has Delay and Ready.
- With 3.16.0 or newer, an action you Ready in Combater's window gets a [card above the dock](Cards-above-the-Dock#ready), and Aid prepared in either module shows in both. With an older version, the readied action stays in Combater's window, and Aid prepared in one module doesn't show in the other.

![Delay and Ready beside End turn](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/delay-ready.png)

PF2e Combater's catalog also tells the dock which Strikes and Strides an action such as Sudden Charge includes. Without it, the dock reads the action's own text.

While the dock is on screen, the window PF2e Combater opens by itself each turn is put away. One you open yourself stays. To get the window back, turn off **Dock instead of Combater's window**.

### Intel from the dock

With an NPC on the dock, the GM has a brain beside the info icon. It opens PF2e Combater's Intel window for that creature, in or out of a fight. Tick what the party has learned, for everyone or for one character.

![PF2e Combater's Intel window, opened from the dock](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/gm-intel-window.png)

This needs PF2e Combater 3.14.0 or newer, with its Intel turned on.

## PF2e Afflictioner

The dock lists each poison and disease its creature has, with the stage and when the next save is due.

![Giant Centipede Venom at stage 1, under the hit points](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/affliction-row.png)

Click one to read what the stage does. From there you can ask for treatment, and the GM can ask for the save early or open Afflictioner.

The saves Afflictioner asks for show as a [card above the dock](Cards-above-the-Dock). Roll there, and reroll with a Hero Point if you need to.

![The first save against Giant Centipede Venom](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/affliction-save.png)

Afflictioner keeps the rules, so its own settings still count: names it hides from players stay hidden, and a save it wants confirmed waits for the GM. If players reroll while saves need confirming, use Afflictioner 3.7.12 or newer.

## PF2e Hazarder

The GM's dock for a hazard shows its status, the successes so far and its actions this turn, with buttons to trigger, undo, reset and edit its plan. Disable checks you ask players for are counted by themselves. See [Hazards](Hazards#with-pf2e-hazarder).

## PF2e Workbench

Treat Wounds and Battle Medicine from the dock run Workbench's own macro. It asks which one, picks the DC, heals your target and gives the immunity effect. Battle Medicine still takes its action from the turn. Without Workbench, the dock uses PF2e's own Treat Wounds.

## Calendaria

With Calendaria on, the clock shows Calendaria's date and year, sunrise and sunset, and a daylight bar that follows them. Tags show the weather and temperature, the season, the moon phase and today's festival. Up to three of today's notes are listed: click one to open it. A click on the clock opens Calendaria's calendar, and the GM's click on the weather tag opens its weather picker. In a fight the clock stays one line, with the temperature and how many notes the day has.

With Calendaria's **sync clock with pause** on, the clock shows whether time is running: a green edge and a live dot while it runs, an amber edge and a pause mark while it is stopped.

## PF2e Toolbelt

With Toolbelt's **Identify** turned on, the **Identify** button in a [10-minute break](Cards-above-the-Dock#identify-an-item) or on [a player's request](Cards-above-the-Dock#identify-without-a-break) opens Toolbelt's tracker on that item.

With Toolbelt's **Hero Actions** turned on, the Actions tab has a **Hero actions** group for a character. Each action they drew from the Hero Point Deck is a card there.

![Hero actions on the Actions tab](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hero-dock.png)

- Click a card to use it. Toolbelt spends a hero point and posts the action to the chat.
- Point at a card to read the action.
- Right-click a card to use it, post it to the chat without using it, or discard it.
- **Draw** shows while the character has more hero points than actions, and **Discard** while they have more actions than hero points. Discard asks which one to drop. Until they do, the cards are greyed out.
- **Trade** shows when Toolbelt allows trading. The GM also has **Give**.

Toolbelt keeps the rules and the cards. Docker opens its own windows for them, in place of Toolbelt's. Hero actions don't go on the bar: each one is used once.

### Hand

**Hand** opens the character's cards in full, the trigger set apart from what the card does. Each card has **Use**, **Chat** and **Discard**. Draw, Trade and (for the GM) Give are at the foot, with the hero points beside them. The window keeps up as the hand changes.

![A character's hand of hero actions](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hero-hand.png)

### Give (GM)

**Give** shows the whole Hero Point Deck. Each card shows its name and trigger; point at one to read the whole card beside the list.

- Pick who gets them at the top. The number by each name is how many cards they hold.
- Search by name, trigger or text.
- **Held by** marks a card someone you picked already has. A card everyone picked holds is dimmed, and nobody is given a card twice.
- Pick as many cards as you like, then **Give**. **Post to chat** says who got what. In a deck where each card comes up once, **Mark as drawn** takes them out of the deck too.

![Giving hero actions from the deck](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hero-give.png)

### Trade

**Trade** lays your cards beside another character's. Pick theirs at the top, then one card on each side.

- If you control both characters, **Swap** trades them at once and posts it to the chat.
- Otherwise **Offer trade** sends Toolbelt's usual request, and the other player accepts or turns it down. Tick **Let them choose** to offer your card and let them pick which of theirs to give.
- When Toolbelt keeps hands private, you see their cards face down and they choose.

Toolbelt only allows a trade while the character holds as many cards as they have hero points, and only with characters a player owns.

![Trading a hero action](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hero-trade.png)

### New cards

When a character draws cards, is given some or gets one in a trade, their player sees the new cards turn face up. The GM sees them for draws made from their own screen.

![New hero actions turned face up](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hero-reveal.png)

## Range Finder

Point at a strike, spell or action to see its range on the map, with the distance to each creature. Range Finder also works out ranges from feats, throws and skill actions for the dock.

![A longbow's range on the map](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/range-on-map.png)
