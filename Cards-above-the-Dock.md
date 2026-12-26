When something needs an answer from you, a card shows above the dock: a save to roll, a hit to block, a spell to sustain. Everything also stays in the chat, so you can close a card with its cross and carry on there.

The cards need version 1.13.0 or newer. The GM can turn them off for everyone, and you can turn them off for yourself: see [[Settings]].

## Roll initiative

When a fight starts, each player gets a card to roll initiative. This needs version 1.20.0 or newer.

![Seoni was avoiding notice, and Fumbus scouts](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-initiative.png)

- **Stealth** is picked for a character who was avoiding notice. Everyone else starts with their usual skill, mostly Perception.
- **Another skill** is for when the GM lets you roll something else.
- When someone in the party was scouting, their bonus is added by itself: +1, or +2 with Incredible Scout.

The GM's card shows who still has to roll. **Remind** brings a player's card back up. For a character without a player online, the GM rolls with the die.

![The GM's card, before anyone has rolled](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-initiative-gm.png)

The GM sets the exploration activities with [the compass in the party strip](For-GMs#exploring). Turn these cards off with **Roll initiative from a card** in the [[Settings]].

## Since your last turn

As your character's turn starts, a card lists what happened to it since its last turn: damage and healing, new conditions, and what ended. This needs version 1.20.0 or newer.

![Two hits and a new condition since Seoni's last turn](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-since.png)

It names an attacker only if you could see it and may know its name. Otherwise it only says **Damage**. An unidentified effect is never listed.

Turn it off for yourself with **Since your last turn** in the [[Settings]].

## Saving throws

When a spell or ability asks your creature for a save, the card says what it is, who used it and which save.

1. Click **Roll**. The number is your bonus.

   ![A Fireball asks a player for a Reflex save](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-save-player.png)

2. The card shows your result and waits for the damage roll. If you want another try, click **Hero Point reroll**. A mythic character spends a Mythic Point instead. The new roll stands, even if it is worse. A rerolled result is marked with a small icon, on your card and the GM's.

   ![The result, with a Hero Point reroll](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-reroll.png)

3. Once the damage is rolled, one button takes the right share for your result: all of it, half, double or none.

   ![Taking half the damage after a success](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-take.png)

4. If your result gives conditions, the card has a button for each, with how long it lasts. See [Conditions](#conditions).

   ![A critical failure against Fear: reroll, or take Frightened 3 and Fleeing](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-save-conditions.png)

The number on the button is before your resistances and weaknesses. They count when you take the damage.

You see the DC and the degree of success only if PF2e's own settings show them to players.

### What the GM sees

The GM's card lists everyone the effect asks, and who still has to roll.

![The GM's card for a Fireball, with everyone in its area](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-save-gm.png)

- **Roll for NPCs** rolls for all the NPCs at once.
- **Remind**, with a player's name, nudges someone who hasn't rolled yet: their card comes back up.

Once everyone has saved, the card finishes the job. This needs version 1.19.0 or newer.

- **Roll damage** rolls the damage of the spell or ability. When an ability lists several damage rolls, pick one in the chat instead.

![Everyone has saved against Constrict](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-save-gm-roll.png)

- **Take**, beside each creature, gives it the damage its save leaves. You can click it for players' characters too. Whoever clicks first, you or the player, settles it for both.
- **Apply to all** gives everyone their damage and conditions at once. **Apply to NPCs** leaves the players' characters to their players.

![The damage is rolled, and each creature can take its share](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-save-gm-take.png)

- The round arrow undoes what a creature got from the card: its damage and its conditions.

### Conditions

The card reads the spell or ability and offers each creature the conditions of the result it rolled. Nothing is given until someone clicks.

![Fear: each creature gets the conditions of its own result](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-save-gm-conditions.png)

- A condition with a simple duration, such as "for 1 round", ends by itself. Any other stays until you remove it.
- A creature that already has the condition at that value or higher keeps what it has.
- When the text leaves a choice, or isn't clear, there is no button. Read the description and add the condition yourself.

![Everyone has their condition, and each can be undone](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-save-gm-done.png)

### Area spells

Place the template of a spell such as Fireball, and everyone in it is targeted and gets the card. Move the template and the targets follow.

A spell without an area asks the creatures you had targeted when you cast it.

## Shield Block

When an attack hits you while your shield is raised, and you can Shield Block, the card says what a block would leave of the damage and what it would do to the shield. It warns you when the block would break or destroy it.

![Shield Block, or take the hit](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-shield.png)

**Shield Block** uses your reaction. Hold **Alt** as you click to leave the reaction uncounted. The other button takes the hit without blocking.

## Damage (GM)

When the damage of a Strike or a spell attack is rolled against a target, the GM gets a card to apply it. This needs version 1.14.0 or newer.

![The damage card for the GM](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/damage-gm.png)

- The card shows the creature's hit points now and after.
- **Apply** takes all of it, **Half** and **Double** what they say.
- The numbers already count resistances, weaknesses, immunities and hardness. When a special rule could still change them, the card says so and shows the number as rolled.
- **May Shield Block** means a player can still answer with their own card. Give them a moment first.

After you apply it, **Undo** puts everything back. The card stays for 20 seconds; after that, use the undo button in the chat.

![Damage applied, with Undo](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/damage-undo.png)

A bomb also lists every creature within 5 feet of the target, for the splash.

![A bomb that also splashes](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/damage-splash.png)

Damage applied from the chat settles the card too. Spells with a save keep the card they have. To stop these cards, turn off **Damage card for the GM** in the [[Settings]].

## Dying

When your character starts its turn dying, a card asks for the recovery check. This needs version 1.16.0 or newer, and an encounter that has started.

![The recovery check, with what each roll would do](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-dying.png)

The boxes show what each number on the d20 would do. They count your Doomed value and anything that changes the DC.

- **Roll recovery** rolls the check, and your dying value changes with it.
- **Stabilize** spends all your Hero Points. You are no longer dying, stay unconscious at 0 Hit Points, and your Wounded value doesn't go up.

If you fail and still have Hero Points, nothing changes until you choose:

![A failure, with Hero Points left](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-dying-held.png)

- **Reroll** spends 1 Hero Point. The new roll stands, even if it is worse.
- **Stabilize** still works.
- **Take** accepts the result.

When a check ends your dying, you stay unconscious at 0 Hit Points and your Wounded value goes up by 1.

### What the GM sees

![The GM's card for a dying character](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-dying-gm.png)

- **Remind** nudges the player: their card comes back up.
- **Roll for them** rolls the check yourself.

If the character dies, **Undo** takes it back for 20 seconds.

![A character has died, with Undo](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-dying-dead.png)

If no player is online for the character, the GM gets the player's card. NPCs don't get one.

### Place in the initiative order

When a character is reduced to 0 Hit Points, they move to directly before the creature whose turn it is, as the rules say. Everyone gets a turn to help before the first recovery check. On their own turn, they stay where they are.

Undoing the damage moves them back. Healing doesn't.

The GM can turn this off with **Move knocked-out characters in the initiative order** in the [[Settings]]. If PF2e Workbench is set to do this, the dock leaves it to Workbench.

## Escape

When your creature starts its turn grabbed, restrained or immobilized by someone, a card offers the ways out, the best first. This needs version 1.17.0 or newer.

![The ways to Escape, best first](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-escape.png)

Click one to roll it. It takes an action and counts as an attack, so the next try has the multiple attack penalty.

- **Success:** the condition is removed, with **Undo**.

  ![Free, with Undo](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-escape-free.png)

- **Failure:** try again, or reroll with a Hero Point.

  ![A failure, with another try or a reroll](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-escape-again.png)

- **Critical failure:** you can't Escape again until your next turn.

When nothing says who holds the creature, the GM is asked. Pick the creature, or **Set a DC…**.

![The GM says who is holding Seoni](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-escape-gm.png)

## Aid

This needs version 1.17.0 or newer.

1. On your turn, use **Aid** and pick whom to help. It spends an action. **Aid without preparing…** is for when the GM lets you skip that.

   ![Picking whom to Aid](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-aid-who.png)

2. When that ally's turn starts, a card offers your best skills and a Strike. The boxes show what each number on the d20 gives.

   ![Your reaction to Aid Valeros](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-aid.png)

3. Click one to roll it as your reaction. The bonus is added to the ally's next attack roll or skill check, then it is gone.

   ![What the ally sees](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-aid-ally.png)

The DC is usually 15. The GM's card can change it and remind you.

![The GM's card, with the DC](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-aid-gm.png)

## Ready

This needs version 1.17.0 or newer.

1. On your turn, use **Ready** and pick a Strike or another single action. It takes two actions and ends your turn. The numbers are the attack penalty the Strike keeps.

   ![Picking what to Ready](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-ready-pick.png)

2. Say your trigger out loud. The card stays until you use the action as a reaction, let it go, or your next turn starts.

   ![A readied Strike](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-ready.png)

With PF2e Combater, Ready opens Combater's window instead. See [Other modules](Other-Modules#pf2e-combater).

## End of your turn

When your turn ends, a card lists what is left to do:

- **Persistent damage:** take it and roll the flat check with one click. **Helped** rolls the check against DC 10, for when someone helped you end it.
- **Frightened:** lower it by 1.

![Persistent fire damage and Frightened at the end of a turn](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-turn-end.png)

With more than one thing to do, the GM can do them all at once for a creature.

## Spells to sustain

On your turn, a card lists the spells you are sustaining.

![A spell to sustain](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-sustain.png)

- **Sustain** spends an action and keeps the spell going. Hold **Alt** as you click to leave the action uncounted.
- **Let it end** ends it.

If you end your turn from the dock or the tracker with a spell not yet sustained, you are asked first. A spell you don't sustain ends with your turn. The dock knows about spells cast during the encounter.

## Loot

When an encounter ends, the GM gets a card with what the defeated creatures carried. This needs version 1.14.0 or newer.

### Hand it out (GM)

1. Click **Choose loot**.
2. Untick what the party doesn't find. **Select all**, or the tick beside a creature's name, does several at once.
3. Click **Show to players**.

![The GM picks what the party finds](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/loot-gm.png)

You see what an unidentified item really is. The players don't.

As items are taken, your card says who has them, and **Undo** puts one back. Closing your card puts the loot away for everyone: what nobody took stays on the bodies, and you can't undo from there any more.

The sack in the [party strip](For-GMs#the-party-strip) does the same for a selected chest or body, or for every body on the scene when none is selected.

### Take it (players)

![What the players see](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/loot-player.png)

- **Take** gives the item to your character.
- **Party stash** puts it in the party's inventory.
- **Split evenly** shares the coins between the characters. What can't be split goes to the stash.

The first to click gets it, and everyone sees who has what. A GM has to be online.

![Seoni took the armor and the coins are split](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/loot-taken.png)

## Repair

Outside encounters, a damaged item in your [Inventory tab](The-Dock#inventory) has a hammer. A broken shield also has **Repair** on the dock, in place of Raise. This needs version 1.17.0 or newer.

![A broken shield in the inventory, with its hammer](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/repair-item.png)

Click it for a card with the item's Hit Points, the DC and what each number on the d20 does.

![The card to repair a Steel Shield](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-repair.png)

Click **Crafting** to roll. The Hit Points go on by themselves, with **Undo**.

![The shield is repaired](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-repair-done.png)

After a failure you can try again or reroll with a Hero Point. A critical failure damages the item: 2d6, less its Hardness.

![A critical failure damages the shield](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-repair-damaged.png)

Repairing doesn't move the world's clock. The GM does that, or a [10-minute break](#10-minute-break) does.

## Refocus

Outside encounters, a **Refocus** button is under your Focus Points in the Spells tab while some are missing. This needs version 1.17.0 or newer.

![Refocus, under the Focus Points](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/refocus-button.png)

One click gives one Focus Point back. The card has **Again** while more are missing, and **Undo**.

![Seoni has 2 of 3 Focus Points](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-refocus.png)

Like Repair, it doesn't move the clock.

## 10-minute break

The GM can call a break for the whole party. Everyone picks what they do with it, and the clock moves once. This needs version 1.17.0 or newer.

### Pick what you do (players)

![What does Fumbus do?](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-break.png)

The card offers what would help right now:

- **Treat Wounds**, when someone can be treated. It opens the Treat Wounds window.
- **Repair**, when someone in the party carries something damaged. With several damaged items, you pick one. For another player's item, a GM has to be online.
- **Refocus**, when you are missing Focus Points.
- **Identify**, when the party carries something unidentified. See [Identify an item](#identify-an-item).
- **Nothing listed here** is for anything else, or nothing at all. When nothing would help, there is only **OK**.

### Run the break (GM)

1. Click the tent in the [party strip](For-GMs#the-party-strip).

   ![The tent in the party strip](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/break-button.png)

2. The card shows what each character does and how it went. **Remind** nudges a player. When no player is online for a character, you pick for them, or leave them alone if they do nothing special. The count at the top is for the players who still have to answer.

   ![Everyone has chosen](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-break-gm.png)

3. Click **Pass 10 minutes**. The card then lists what is still missing.

   ![What is still missing after the break](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-break-over.png)

4. **Another 10 minutes** starts the next break. **Done** ends it.

Closing the GM's card ends the break for everyone.

### Identify an item

This needs version 1.18.0 or newer.

![Identify shows how many items are unidentified](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-break-identify.png)

1. The player picks **Identify**. With several unidentified items, they pick one. Their own come first, then the rest of the party's and the party stash.

   ![What to identify](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-identify-pick.png)

2. Their card waits for the GM. **Do something else** takes the choice back.

   ![The GM handles the check](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-identify.png)

3. The GM clicks **Identify** on that character's row. It opens the identify window for the item: PF2e Toolbelt's tracker when Toolbelt's Identify is on, PF2e's own window otherwise.

   ![The Identify button on the GM's card](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-identify-gm.png)

4. When the GM marks the item identified, the player's card shows what it is.

   ![The item is identified](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-identify-done.png)

Docker doesn't roll the check or tell the player how it went: the check is secret. After the break, the GM's card counts what is still unidentified.

### Identify without a break

Outside encounters, an unidentified item in your [Inventory tab](The-Dock#inventory) has a magnifying glass. This needs version 1.20.0 or newer.

![An unidentified item, with its magnifying glass](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/identify-item.png)

Click it to ask the GM.

![Waiting for the GM](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-identify-ask.png)

The GM gets a card. **Identify** opens the identify window for the item, and **Not identified** turns the request down. When the item is identified, your card shows what it is.

![Seoni asks the GM](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-identify-ask-gm.png)

A GM's own click on the magnifying glass opens the window straight away. The clock doesn't move.

## Hazards

The GM can ask you to notice or disable something. Click the button on the card to roll. See [[Hazards]].

## Afflictions

With the module PF2e Afflictioner, the saves it asks for against poisons and diseases show as cards too. See [Other modules](Other-Modules#pf2e-afflictioner).
