Different details about original fallout2.exe mechanics will be posted here.

# Inventory system

In Fallout, there were objects. Each object had numeric ID, it could be created and deleted with scripts.
Critters, walls, scenery, items - are all objects. Some objects had inventories. When item object is placed into an inventory, it actually remains unchanged, but a "link" is created between it and an inventory. 
There were containers - items which could, in turn, contain other items. Most containers sit on the ground and cannot be moved, while others (bags) can be picked up. Bags were present in Fallout 1, but removed in Fallout 2 (if you try to add them via mods - they are bugged).

Following information was gathered from personal experience fiddling with inventories with scripts and save editors.

Inventory presumably is an array of **links**.
### Link structure
* objectID of item
* item count (for ammo this a number of full packs; for example if pack size is 20 and player see 55 ammo in inventory, stack size will be floor(55/20) == 2)

### How items are added to inventory
1. Search all links, if there is an item with the same PID, try merging:
  1. If this is an ammo:
    1. Calculate total ammo count for each object = link.count * pack_size(PID) + object.chargeCount
    1. Add them together
    1. Set existing link item count = floor(calculatedCount / pack_size(PID))
    1. Set existing object chargeCount = calculatedCount % pack_size(PID)
    1. Delete new object from memory
  1. In other cases (weapons, misc items, etc.)
    1. Compare "chargeCount" and "chargePid" properties of new and existing objects
    1. If they match, increment chargeCount of existing item by 1 (or by number of items in stack if you drag from other inventory directly), delete new object from memory
    1. If they don't match, create a new Link and place new object there
1. If no item with the same PID found, create a new Link with object

### Notes on relevant object properties
* Each item object has properties:
  1. Charge PID - for weapons, this is a PID of currently loaded ammo
  1. Charge count - number of charges left
    * number of rounds in magazine for weapons
    * number of rounds in topmost (not full) pack for ammo
    * number of uses left for misc items like Geiger counter, Med Kits, etc.
* Each item prototype (regardless of item subtype) always has 2 properties (4 bytes each): 
  1. Default charge PID - (default ammo PID for newly created weapons)
  1. Maximum charge count. When new item is created, it's "charge count" is set to maximum and cannot be larger after reload.

