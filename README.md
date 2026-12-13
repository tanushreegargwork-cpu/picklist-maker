# Picklist maker

One sheet in, one clean picking message per warehouse out.

A dispatch team keeps the day's pieces in one Excel sheet: warehouse, SKU, size, quantity. Someone used to read that sheet and retype a message for each warehouse group by hand, every morning, for 500 to 1,000 SKUs a day. This tool does that pass instead: it reads the sheet, splits it by warehouse, works out the brand from the SKU prefix, and posts one formatted message per warehouse group on Telegram.

![no build step, one HTML file](https://img.shields.io/badge/build-none%20needed-brightgreen)

## What it replaced

- Before: one person retyping the day's pieces into four warehouse chats, message by message.
- After: drop the sheet, check the preview, send. One message per warehouse, formatted the way the floor reads it.
- The failure it was built to prevent: a warehouse receiving another warehouse's list. A group can only be wired to a warehouse whose name it matches, one group can never serve two warehouses, and a send refuses rather than falling back to "whichever group is around".

## How it works

1. **Load the sheet.** Drag a `.csv` in, or paste straight from Excel (tab separated). Expected headers: `warehouse`, `sku`, `size`, `qty`.
2. **Brand from the SKU prefix.** The prefix decides, not the length of a brand name. The mapping is a list of prefixes you control (defaults in the settings panel); the longest matching prefix wins, so `AB` and `ABC` can coexist without one shadowing the other.
3. **One message per warehouse.** Each piece is four lines, with bold on the quantity and the size only:

   ```
   Pcs - 1
   Size - 250X225 cm
   Brand - Northline
   ABBF-2600-Yellow
   ```

   A piece with no size in the sheet posts three lines. A blank Size line is one more thing to misread on a warehouse floor.
4. **Preview, then send.** The confirm box shows the message exactly as Telegram will render it, and names the group and its id. What you approve is what lands.
5. **Group wiring.** "Check my groups" reads the groups the bot has been added to. A group is offered only to the warehouse its name matches. Anything unmatched stays blank and says why.
6. **Formatting never fails a send.** If Telegram refuses the formatting, that one message is resent as plain text with the markers stripped, so a piece is never missed because of a bold flag.

## Run it

Open `picklist-maker.html` in a browser. No build, no server, no dependencies.

Telegram sending needs a bot token, which you paste into the settings panel; it is kept in that browser's local storage and never leaves the page. Without a token the tool still parses, previews and copies text, which is the whole job minus the sending.

Try it on `sample/warehouse-sheet.csv`.

## What is not in this repo

The production copy runs on a real brand's live sheet, so this build ships with dummy warehouses, dummy SKUs and dummy brand prefixes. No real SKU codes, supplier names or prices are in this repository, and no bot token.

## Credit

Built with AI assistants at the owner's direction: the rules, the message format and the failure cases came from the person doing the dispatch work; the code was written with AI assistance and reviewed against real sheets before it was used.
