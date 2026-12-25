Open **Game Settings → Configure Settings → PF2e Docker**.

Settings for **everyone** are the GM's and apply to the whole world. Settings for **you** change only your own screen. Those marked ↻ reload the page.

The settings call the initiative tracker the *initiative ribbon*.

![PF2e Docker in Foundry's settings](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/settings.png)

## The dock

| Setting | For | Default | What it does |
| --- | --- | --- | --- |
| **Dock** ↻ | Everyone | On | Show the dock at the bottom of the screen for everyone. Players can still hide it for themselves. |
| **Show the dock** | You | On | Show the dock on this client when you select a token you own, or for your assigned character. |
| **Dock size** | You | 1 (0.7 to 1.4) | Make the dock larger or smaller on this client. |
| **Dock: where it sits** | You | Bottom middle | In the middle of the bottom edge of the map you see, between the scene controls and the sidebar, or in the bottom-left corner, with the players list moved up above it. |
| **Dock: stay open without a token** | You | Off | Keep the dock on screen when no token is selected, with your macros in it. Handy for a GM who has no creature of their own. |
| **Colours** | You | Slate (blue-grey) | The look of the dock, the tracker and everything else from this module, on this client. Twelve to pick from: Slate, Charcoal, Crimson, Verdant, Midnight, Ember, Arcane, Glacier, Starfield, Abyssal, Parchment (light, for bright maps) and High contrast. |
| **Frosted glass** | You | Off | The map shows through the dock, the initiative ribbon, the party frames, the clock and the dice tray, blurred. Descriptions, menus and cards stay solid. Not used with High contrast. |
| **Frosted glass: background** | You | 70 | How solid the glass is, from 30 to 95. On bright maps, small text gets hard to read below about 50. |
| **Dock: the party with nothing selected (GM)** | You | Portraits with AC, Perception and conditions | What the GM's dock shows about each party member while no token is selected. Cards add saves and the exploration activity, and are taller. Only portraits keeps to names and hit points. Whatever isn't written out shows on hover. |
| **Dock: several creatures at once** | You | On | With two or more of your creatures selected, the dock shows them together, with damage, conditions, rolls and more for all of them. Off, it shows only the first. |
| **Hazards on the dock** | Everyone | On | Selecting a hazard shows the GM its defenses, Strikes, reactions and routine, and the checks to notice and disable it, with a button to ask a player for each. See [[Hazards]]. |
| **Dock bar** | You | On | Ten slots in the middle of the dock, filled to start with, and up to five pages of them. Drag anything onto a slot: a dock button, a macro, or something from a sheet, the sidebar or a compendium. Drag a slot off the bar to clear it. Number keys 1–0 use the slots, Alt+1–5 or the mouse wheel change the page. |
| **Dock: bar follows the mode** | You | On | Exploring, combat and downtime each have a bar of their own, five pages each. With this on, the bar changes to the mode's own when a fight starts or ends, or the GM starts downtime. With it off, it changes only when you click a mode tab on the dock's top edge. In a fight it is always the combat bar. |
| **Hide Foundry's macro bar** | You | Off | Never show Foundry's macro bar, even with the dock closed. Your macros stay in the dock's Macros tab. |
| **Open the sidebar on load** | You | Off | Foundry's sidebar opens on the chat when the game loads, for you only. |
| **Dock: Macros tab instead of Foundry's macro bar** | You | On | Your macros, all pages, are in a tab of the dock, and Foundry's macro bar is hidden while the dock is open. Turn this off to keep the bar under the dock instead. |
| **Dock: leave the number keys to Foundry's macro bar** | You | On | While Foundry's macro bar is visible, keys 1–0 run its macros and the dock's slots work by clicking. Turn this off to use the keys for the dock's slots. |
| **Dock: fold while others act** | You | On | In a fight, the dock shrinks to one line with hit points and reactions when it is not this creature's turn, and opens again on its turn. The arrow opens it in between. |
| **Dock: close a tab after using something** | You | On | Strikes, Actions, Spells and the other tabs close once you use something from them. A roll you call off leaves the tab open. Turn this off to close tabs yourself. |
| **Glow when the GM shows you a button** | You | On | The GM can point at a button on the dock and make it glow on yours. What leads to it glows first. |
| **Skills tab: order** | You | Standard | How the actions in each group are sorted. With the standard order you can drag them where you want them, for each character. |
| **Dock: names on the bar** | You | Off | Every slot shows its name, on a wider and taller dock. Off, slots show a picture with the cost and the roll needed, and the name on hover; a slot whose picture doesn't tell it apart keeps its name. |
| **Dock: where the info card opens** | You | Beside the dock, on the side with more room | The card about the spell, action or item you point at. Beside the dock it leaves the map in view, with the ranges shown there. Move the pointer straight to the card to scroll it or use its links. |
| **Dock: pictures only** | You | Off | The slots are pictures with nothing written on them: no names, costs or rolls. Those show on hover, and an amber dot marks a slot you can't use now. |
| **Recall Knowledge card** | You | Detailed | How the Recall Knowledge card in the chat looks to you. Detailed: a table each for skills and Lore. Compact: the best result on top, one short table, coloured results. |
| **Dock: share the roll needed with players** | Everyone | Off | With a target, the bar shows the d20 roll that succeeds, worked out from its AC and DCs. The GM always sees it; turn this on to show it to players too. |
| **Dock: NPC stat grades** | Everyone | On | Grades an NPC's AC, HP, Perception, saves, skills and Strikes from Terrible to Extreme for its level, for the GM. Needs the module pf2e See Simple Scale Statistics. |
| **Dock: quick damage and healing** | Everyone | On | Click the HP number in the dock to deal damage or heal, with a damage type for immunities, weaknesses and resistances. |
| **Dock: show quick damage and healing** | You | On | Use it on this computer. |
| **Dock: show NPC stat grades** | You | On | Show the grades on this computer. |
| **Action tracker** | Everyone | On | During encounters, show action and reaction glyphs and the multiple attack penalty in the dock. Actions reset at the start of each creature's turn; slowed, stunned and quickened change how many there are. |
| **Ranges on the dock** | Everyone | On | The dock shows how far strikes and spells reach and dims what is out of range of your targets. With Range Finder installed this includes feats, throws and skill actions. |
| **Show ranges** | You | On | Show ranges on your dock's strikes, spells, actions and slots. |
| **Spend actions automatically** | You | On | Using a strike, action, spell or item from the dock during an encounter spends its cost. Going past what the turn has shows a warning but is never blocked. On another creature's turn, uses take your reaction. |

## Cards above the dock

See [[Cards above the dock|Cards-above-the-Dock]].

| Setting | For | Default | What it does |
| --- | --- | --- | --- |
| **Saves, hits and turn reminders** | Everyone | On | Show saves to roll, hits a raised shield can block, spells to sustain, a dying character's recovery check, Escape, Aid, Ready and what is left to do at the end of a turn above the dock. Outside encounters, also Repair, Refocus and the 10-minute break. Saves PF2e Afflictioner asks for show there too. |
| **Show saves, hits and turn reminders** | You | On | Show these cards on your screen. The rolls stay in the chat either way. |
| **Roll initiative from a card** | Everyone | On | When a fight starts, each player gets a card to roll initiative, with Stealth picked for a character who was avoiding notice. The GM sees who still has to roll. Needs the saves, hits and turn reminders, and version 1.20.0 or newer. |
| **Since your last turn** | You | On | As your character's turn starts, a card lists the damage and healing it took, its new conditions and what ended. It only says what you could see happen. Needs the saves, hits and turn reminders, and version 1.20.0 or newer. |
| **Damage card for the GM** | Everyone | On | Show the GM a card to apply an attack's damage: full, half or double, with Undo. Needs the saves, hits and turn reminders. |
| **Move knocked-out characters in the initiative order** | Everyone | On | A character reduced to 0 Hit Points moves to directly before the creature whose turn it is. Undoing the damage moves them back. Left to PF2e Workbench when that does it. Needs version 1.16.0 or newer. |

## Treat Wounds

| Setting | For | Default | What it does |
| --- | --- | --- | --- |
| **Treat Wounds: show players their odds** | Everyone | On | The Treat Wounds and Battle Medicine window shows the chance of each outcome on every DC. Turn this off to keep the odds to the GM. |
| **Treat Wounds: roll the healing dice myself** | You | Off | Treat Wounds and Battle Medicine leave the healing on a button in the chat card, for you to roll. Also a switch in their window. |

## Initiative tracker

| Setting | For | Default | What it does |
| --- | --- | --- | --- |
| **Initiative ribbon: GM encounter tools** | Everyone | On | For the GM: encounter difficulty and XP in the ribbon, and buttons to hide a combatant, mark it defeated or show its name on its card. |
| **Initiative ribbon: show GM encounter tools** | You | On | Show them on this computer. |
| **Initiative ribbon** ↻ | Everyone | On | Turn order across the top of the screen during encounters. Players see health as a description for creatures they don't own. |
| **Show the initiative ribbon** | You | On | Hide the initiative ribbon just for you. |
| **Initiative ribbon: look** | You | Portrait plates | Portrait plates, Strip, Refined strip, Track, Banners, Spotlight or Carousel. See [[Around the Map|Around-the-Map]]. |
| **Initiative ribbon: picture** | You | Token image | Each creature's token image, or its portrait. Plates look best with portraits. |
| **Initiative ribbon: background** | You | 100 | How solid the ribbon's background is in every look, from 0 (none, names get a shadow to read on the map, and the round and buttons get small plates of their own) to 100. |
| **Initiative ribbon: whose turn it is** | You | Highlighted | The creature acting now is highlighted, drawn larger, or both. |
| **Initiative ribbon: turn buttons** | You | In a row | The GM's turn buttons beside the ribbon, in a row or in a column. |
| **Encounters: players move only on their turn** | Everyone | Off | What happens when a player moves a token outside its turn. Warn: the move goes through, and the GM is told who moved what. Block: it doesn't move. Tokens with no part in the encounter move freely, and the GM can always move any token. |
| **Show turn controls once** | You | On | Action glyphs and End turn are always in the dock. The initiative ribbon shows them only while neither the dock nor PF2e Combater's window does. |

## Creature card and hover tag

| Setting | For | Default | What it does |
| --- | --- | --- | --- |
| **Token hover tag** ↻ | Everyone | On | Hovering a token shows a small tag with its distance, its health and one thing that helps: a condition, or the roll that hits it. Players only see what they may know. |
| **Show the token hover tag** | You | On | Turn the hover tag off just for you. |
| **Creature card** | Everyone | On | Clicking a creature on the map, in the initiative tracker or in the party frames opens a card with its distance, defenses and things to do with it. Players only see what they have learned. |
| **Show the creature card** | You | On | Turn the card off just for you; clicks then only show and select tokens. |
| **Players target with a click** | Everyone | Off | A player who clicks a token they don't own targets it, with or without the creature card. Shift-click adds it to their targets, or takes it off. Nothing changes for the GM. |

## Party frames

| Setting | For | Default | What it does |
| --- | --- | --- | --- |
| **Party frames: GM checks** | Everyone | On | For the GM: each member's AC, Perception, Stealth and Will, and the party strip: checks and saves for the whole party, secret or as a prompt in the chat, a DC, hero points, Rest for the Night and the XP award. |
| **Party: levelling** | Everyone | Experience points | The party strip awards experience points, or, with milestones, takes members up a level. |
| **Party: hand out loot** | Everyone | On | When an encounter ends, the GM picks what the party finds from the defeated, and the players take it, stash it or split the coins above the dock. The sack in the party strip does the same for a selected chest or body. |
| **Party: award XP when a fight ends** | You | Off | For the GM: the XP award opens when an encounter ends, filled with what it was worth. |
| **Party frames: show GM checks** | You | On | Show them on this computer. |
| **Party frames** ↻ | Everyone | On | Each party member's HP and conditions in the top left. |
| **Show party frames** | You | On | Hide the party frames just for you. |
| **Party frames: one line each** | You | On | Name and health only; AC, Perception, Stealth and Will show on hover. |
| **Party frames: beside the dock** | You | Off | Pinned to the dock's left edge, or to its right when the dock is in the corner; on top of it if there's no room on either side. They move and scale with it. |
| **Party frames: hide during encounters** | You | On | The initiative ribbon already shows the party while an encounter runs. The GM keeps the group check buttons. |

## Clock and dice tray

| Setting | For | Default | What it does |
| --- | --- | --- | --- |
| **Clock** ↻ | Everyone | On | The date and time in the top right, from the system's world clock. It shrinks to one line during an encounter. |
| **Show the clock** | You | On | Hide the clock just for you. |
| **Clock: where it is** | You | Beside the sidebar | At the top of the chat log it leaves the map free. You can also drag the clock onto the chat log, and off it again. While the sidebar is folded away it goes back beside it. |
| **Clock: change the time (GM)** | You | On | Outside encounters, buttons on the clock pass 10 minutes, 1 hour, 8 hours or 1 day (right-click one to go back), and clicking the time lets you type a new one. |
| **Clock: Treat Wounds waits** | You | On | Outside encounters the clock shows when a hurt party member can have their wounds treated again, from the system's Treat Wounds Immunity effect. |
| **Dice tray** ↻ | Everyone | On | Quick dice buttons in the bottom right. |
| **Show the dice tray** | You | On | Hide the dice tray just for you. |

## With other modules

| Setting | For | Default | What it does |
| --- | --- | --- | --- |
| **Share actions with PF2e Combater** | Everyone | On | While PF2e Combater tracks a turn, the dock shows and changes its count of actions, reactions and attacks instead of keeping its own. Does nothing without PF2e Combater. |
| **Dock instead of Combater's window** | You | On | While the dock is on screen, the window PF2e Combater opens by itself each turn is put away. One you open yourself stays. |
| **Mark what works (PF2e Combater)** | Everyone | On | On its turn, the dock marks which strikes, spells and actions work from where the creature stands: a green dot when one can be used on an enemy, dimmed when it can't. Hover for the reason. Players see only what PF2e Combater lets them know. |
| **Show what works** | You | On | Show PF2e Combater's marks on your dock's buttons. |
| **Dock: RP Frame scenes** | Everyone | On | With RP Frame active, the dock shows its scene under the tabs: who speaks, the queue, and the buttons to join, ask to go next or hold on. RP Frame's own banner hides while the dock shows it. |
| **Dock: show RP Frame scenes** | You | On | Show RP Frame's scene in your dock instead of its own banner. |
| **Range on the map (Range Finder)** | Everyone | On | Resting the pointer on a strike, spell, action or slot shows its range on the map. Does nothing without Range Finder. |
| **Show the range on the map** | You | On | Show the range on your map while you hover the dock. |
| **Planned turn in the dock (PF2e Combater)** | Everyone | On | The turn planned in PF2e Combater shows as steps beside End turn. Hover a step to see its target, path or area, click to run or undo it, right-click for everything else. |
| **Show the planned turn** | You | On | Show the planned steps in your dock, unless PF2e Combater's window already shows them. |
| **Plan from the dock (PF2e Combater)** | Everyone | On | On its turn, pointing at a strike, spell, item or action shows a small + that adds it to the plan instead of using it. |
| **Show + to plan** | You | On | Show the small + on your dock's buttons. |
| **Auto-fill in the dock (PF2e Combater)** | Everyone | On | A button beside End turn plans the turn with PF2e Combater's Auto-fill, shows the next plan or clears it. PF2e Combater's own settings apply, also its Auto-fill at turn start and its limits for players. |
| **Show Auto-fill** | You | On | Show the Auto-fill button in your dock, unless PF2e Combater's window already has it. |
| **Delay and Ready in the dock (PF2e Combater)** | Everyone | On | A small arrow on End turn opens Delay and Ready. |
| **Show Delay and Ready** | You | On | Show the arrow on End turn, unless PF2e Combater's window already has it. |
| **Known intel on the hover card (PF2e Combater)** | Everyone | On | A player hovering a creature sees the weaknesses, resistances, immunities, saves and senses their character has learned. |
| **Show known intel** | You | On | Show what your character knows on the token hover card. |
