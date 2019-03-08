# Items!
Items in DunQuest have 3 attributes that diversify the game's overall feel. Those attributes are the name, the weight and the power of that item.

## How it works???
* `const char* name` - it's not really that useful. i added it to aid in identifying the object.
* `int weight` - the weight of the object is applied to the player's `maxweight` and it gives the game some realism
* `int power` - once equipped, the item will up the user's `strength` attribute
* `int x` and `int y` - position of the item in the current room
***

## Item list!

#### Weapons
* The Sword - Weight: 5, Power: 5
* The Longsword - Weight: 7, Power: 7
* The Dagger - Weight: 2, Power: 3
* Fist - Weight: 0, Power: 1
* Club - Weight: 5, Power: 6
* Spiked Club - Weight: 5, Power: 7

#### Potions (TODO) 
Weight is always zero by the way
* Small Health Potion - Power: 5