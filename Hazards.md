Select a hazard's token as GM, and your dock shows how to run it: what it does, how it is noticed and how it is disabled. Players never see this dock.

This needs version 1.14.0 or newer. To turn it off, see **Hazards on the dock** in [[Settings]].

![A Spinning Blade Pillar on the GM's dock](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hazard-dock.png)

- **On the left** are its hit points, AC, saves, Hardness (Hard), Broken Threshold (BT) and Stealth DC. A hazard without hit points shows only its Stealth DC. Click the hit points to deal damage or heal, and a save to roll it.
- The **eye** hides the token from players or shows it. Point at the **shield** for immunities, weaknesses and resistances.
- **In the middle** are its Strikes and other abilities. With two or more targets, a Strike also has a button that attacks each of them in turn. A hazard without any shows **Notice** and the buttons there instead.
- **On the right** are its reactions and free actions.
- **Routine** is what a complex hazard does on its turn. The rolls in the text work as they do on the sheet.
- **Notice** and **Disable** list the checks, each with its DC and the proficiency it needs.

## Ask a player to roll

1. Click **Ask** beside a check and pick who rolls. Those with the proficiency come first, best modifier on top.

   ![Picking who rolls to disable the trap](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hazard-ask.png)

2. Their player gets a card above the dock, and a button in the chat. The DC isn't on either.

   ![The player's card, with the check to roll](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hazard-player.png)

3. Your card shows who you are waiting for, then the result. **Roll for them** rolls it yourself. Closing your card before the roll takes the question back.

You can ask someone without the needed proficiency too, for when the player wants to try anyway. They are dimmed, under a line that says what they need.

### Noticing it

The player's card asks only whether they notice something. It doesn't say there is a hazard. The roll is secret: the player learns that they rolled, not the result, unless your world shows secret checks.

When they succeed, your card has **Reveal token**.

![Valeros noticed the trap](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hazard-notice.png)

### Disabling it

While the token is hidden, the player's card says "the hazard" instead of its name.

When they succeed at a hazard that takes one success, your card has **Mark disabled**. That greys out the hazard on your dock and leaves the token alone. **Not disabled** takes it back.

![Fumbus disabled the trap](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hazard-disable.png)

A few hazards describe their check in words, without a roll link. The dock then shows the text without an **Ask** button.

### Counting successes

Many hazards take more than one success to disable. The dots beside **Disable** keep count of them. This needs version 1.15.0 or newer, and no other module.

![A Mushroom Ring with all three successes](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hazard-count.png)

- **Click a dot** to fill up to it. Click the last filled one to take it back.
- **How many it takes** is read from the hazard's text. When the text doesn't say, it is one. Click the numbers beside the dots, such as 0/3, to change it.
- When any check counts, all share one row of dots. When each check takes a number of its own, each has its own dots.
- **Mark disabled** turns green when the dots are full. The hazard isn't disabled until you click it.

When a character you asked succeeds, your card has **Count success**, or **Count 2 successes** for a critical success. Nothing is counted until you click it. Once the dots are full, the card has **Mark disabled** instead.

![Seoni's critical success counts as two](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hazard-count-card.png)

If the player rerolls after you counted, correct the dots yourself.

Each token keeps its own count, so two copies of the same trap are counted apart. With PF2e Hazarder, that module keeps the count instead.

## With PF2e Hazarder

Everything above works without any other module. With the module PF2e Hazarder, the dock also shows what it keeps track of. You don't have to start the hazard there first.

![The hazard's turn, with PF2e Hazarder](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hazard-turn.png)

- **Where it stands:** armed, triggered, active or disabled, with **Trigger**, **Undo**, **Reset** and **Edit plan**.
- **Its actions this turn**, beside the routine. Click one to spend it or give it back.
- **Its successes so far**, when disabling it takes more than one. They replace the dots you click. Checks that count toward the same total show the same dots.

![A haunt that takes three successes, with one so far](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/hazard-successes.png)

A roll you **Ask** for counts in Hazarder by itself. The **+** counts a success without a roll. Characters Hazarder doesn't allow to try are greyed out in the list.

With several GMs, only one runs the hazards at a time. For the others these buttons are greyed out.

This works best with PF2e Hazarder 1.0.0 or newer. Older versions don't show the actions, or the successes before the hazard is started.
