# Description
Intellectual scenario for active NPC.
Define NPC behavior. Trader npc have buy/sell lists. Teleporters have teleporter points list.

# Filename
> ai.obj


# BuySellList
BuySellList - trading format of items.

## Example
> buyselllist_begin SellList0  
> {5858; 10; 0.500000; 1 }  
> buyselllist_end

## Format
* **5858** - item ID
  * itemdata id (global Unique ID)
* **10** - Castle Tax (additional cost for item)
  * item price is "default_price" in itemdata.txt
  * Price only in Adena
  * Example: for default_price 10.000, summary cost be 11.000 adena
* **0.500000** - "Respawn" time in per day.
  * Where 1.000000 - 100%, day
* **1** - "Respawn" item amount.

## Ext description
PTS: 1.000000 - full day. Java: 1440 = time in minutes (1440 = 24 hours = day)

