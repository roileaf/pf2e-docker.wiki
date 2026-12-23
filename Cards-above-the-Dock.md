When something needs an answer from you, a card shows above the dock: a save to roll, a hit to block, a spell to sustain. Everything also stays in the chat, so you can close a card with its cross and carry on there.

The cards need version 1.13.0 or newer. The GM can turn them off for everyone, and you can turn them off for yourself: see [[Settings]].

## Saving throws

When a spell or ability asks your creature for a save, the card says what it is, who used it and which save.

1. Click **Roll**. The number is your bonus.

   ![A Fireball asks a player for a Reflex save](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-save-player.png)

2. The card shows your result and waits for the damage roll. If you want another try, click **Hero Point reroll**. A mythic character spends a Mythic Point instead. The new roll stands, even if it is worse.

   ![The result, with a Hero Point reroll](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-reroll.png)

3. Once the damage is rolled, one button takes the right share for your result: all of it, half, double or none.

   ![Taking half the damage after a success](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-take.png)

The number on the button is before your resistances and weaknesses. They count when you take the damage.

You see the DC and the degree of success only if PF2e's own settings show them to players.

### What the GM sees

The GM's card lists everyone the effect asks, and who still has to roll.

![The GM's card for a Fireball, with everyone in its area](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-save-gm.png)

- **Roll for NPCs** rolls for all the NPCs at once.
- **Remind**, with a player's name, nudges someone who hasn't rolled yet: their card comes back up.
- **Damage NPCs** gives each NPC that rolled the damage its save leaves.

![Every NPC has rolled, and Damage NPCs is ready](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-save-gm-after.png)

### Area spells

Place the template of a spell such as Fireball, and everyone in it is targeted and gets the card. Move the template and the targets follow.

A spell without an area asks the creatures you had targeted when you cast it.

## Shield Block

When an attack hits you while your shield is raised, and you can Shield Block, the card says what a block would leave of the damage and what it would do to the shield. It warns you when the block would break or destroy it.

![Shield Block, or take the hit](https://raw.githubusercontent.com/wiki/roileaf/pf2e-docker/images/card-shield.png)

**Shield Block** uses your reaction. Hold **Alt** as you click to leave the reaction uncounted. The other button takes the hit without blocking.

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

## Afflictions

With the module PF2e Afflictioner, the saves it asks for against poisons and diseases show as cards too. See [Other modules](Other-Modules#pf2e-afflictioner).
