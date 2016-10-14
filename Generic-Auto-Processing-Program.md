#Generic Auto Processing Program

The purpose of this program is to be a starting point for stock-level based auto-processing of any kind.  The concept behind this is simple.  The program has a control inventory that is used for managing what is to be produced and in what quantity.  This is done by defining control slots in a control inventory that are scanned for items to be auto-processed based on stock levels.

This program is based on an iron chest with the first 3 rows - 27 slots - allocated to the control slots and the remaining for crafting cards.  Simply placing one or more of an item in the first 27 slots of the inventory (the control slots) and a crafting card with ingredients and this item as the result in the next 27 slots of the inventory (anywhere as long as they are not in the control slots) will trigger stock-level auto-processing for that item.

image of inventory.

image of crafting card.

How it works.

The program scans the control slots, counts the number of items in that slot, multiplies by 64 then checks the storage scanner module inventory to see if it has more than this number of the item.  If not, it triggers the processing section of the program for this item.  If yes, it moves on to the next item.

The program can be adjusted to use smaller or larger chests by changing the number 27 to something else.  This is only used to check for items to be managed.  The crafting cards can be anywhere as long as they are not in the control slots.

Program.

coming soon ... I want to refactor the alloy smelter and sag mill programs and extract the generic part into its own program.