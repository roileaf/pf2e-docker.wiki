## I can't see the dock

- Select a token you own, or ask your GM to assign you a character.
- Check that **Show the dock** is on in your settings, and that the GM hasn't turned **Dock** off for the world.
- In a fight the dock folds to one line while others act. Click the arrow, or turn off **Dock: fold while others act**.

## The tab names are cut off, or there are faces for the whole party

Before 1.3.12, players who own each other's characters got a face for every one of them above the dock, which left the tabs too little room. Update to 1.3.13 or later: each player gets faces only for their own creatures, in a row of their own above the tabs, so the tab names keep their room. A tab name that still doesn't fit ends in "…".

## I don't want the cards above the dock

Close one with its cross: it stays in the chat. To stop them, turn off **Show saves, hits and turn reminders**. The GM can turn off **Saves, hits and turn reminders** for everyone.

## The number keys don't use the dock's slots

If you turned off **Dock: Macros tab instead of Foundry's macro bar**, the number keys stay with Foundry's bar. Turn off **Dock: leave the number keys to Foundry's macro bar** to give them to the dock.

## Where did Foundry's macro bar go?

Your macros are in the dock's **Macros** tab, all pages. To keep Foundry's bar, turn off **Dock: Macros tab instead of Foundry's macro bar**. If it never shows, even with the dock closed, check **Hide Foundry's macro bar**.

## The party frames are gone in a fight

That is the default, because the tracker shows the party. Turn off **Party frames: hide during encounters**.

For the GM, the frames also step aside while the empty dock shows the party. Select a token to bring them back.

## The bar changed by itself

Each mode has its own bar, and by default the bar follows the moment: a fight shows the combat bar. The tabs on the dock's top edge show which one is on screen. To change bars only by hand, turn off **Dock: bar follows the mode**.

## The Exploration tab is gone

It shows only outside fights, with the exploring bar on screen. Click the compass on the dock's top edge.

## Something I added while exploring shows in combat too

Before 1.3.5, a mode you had never changed showed the exploring bar. Right-click the slot in the combat bar and remove it. From then on, combat has its own bar.

## I don't see the roll needed

It shows only with a target. Players also need the GM to turn on **Dock: share the roll needed with players**.

## The action count is wrong

Click a glyph to spend an action and right-click to get one back. While PF2e Combater counts the turn, only the GM can correct it.

## A panel is in the wrong place

Double-click the dock's handle, or Alt+double-click the tracker, party frames, clock or dice tray, to put it back.

## Drawing or giving hero actions fails

On Foundry 14, PF2e Toolbelt's Draw and Give could stop with "fromUuidSync was invoked on UUID 'Compendium.pf2e.journals…' which references an Embedded Document". Update to Docker 1.3.47 or later: it loads the Hero Point Deck when the game starts, so Toolbelt can name every card, for the GM and for players. Every client needs Docker turned on for this, since a player's draw can run on the GM's side.

## Something else

[Open an issue](https://github.com/roileaf/pf2e-docker/issues). It helps to say:

- your versions of Foundry, the PF2e system and PF2e Docker
- what you did, what you expected and what happened
- whether it still happens with only PF2e Docker turned on
- any red errors in the browser console (F12)
