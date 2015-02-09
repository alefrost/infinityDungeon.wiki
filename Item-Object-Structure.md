_**NOTE**: this page outlines my plans for implementing this structure. It currently does not exist, but I hope to do it soon!_

Items include anything that the player can hold in their inventory, wield, wear, etc.

## Attributes
- **name** : _string_ : Name of item
- **description** : _string_ : Description of item
- **class** : _string_ : Class of item
- **consumable** : _boolean_ : Whether or not the item can be consumed by the holder
- **breakable** : _boolean_ : Whether or not the item loses durability and/or can be destroyed at all.
- **hp** : _int_ : Number of uses the item has
- **value** : _int_ : Amount of currency the item is worth

## Functions
- **hpMod(int)** : _int_ : Takes a value representing the current hp stat of the character and returns the modified stat
- **adMod(int)** : _int_ : Takes a value representing the current ad stat of a character and returns the modified stat
- **defMod(int)** : _int_ : Takes a value representing the current def stat of a character and returns the modified stat
- **apMod(int)** : _int_ : Takes a value representing the current ap stat of a character and returns the modified stat
- **mrMod(int)** : _int_ : Takes a value representing the current mr stat of a character and returns the modified stat
- **accMod(int)** : _int_ : Takes a value representing the current acc stat of a character and returns the modified stat
- **evaMod(int)** : _int_ : Takes a value representing the current eva stat of a character and returns the modified stat
- **throwEffect(object, direction)** : _void_ : Takes the object hit and the direction thrown and applies an effect
- **hitEffect(object)** : _void_ : Takes the object hit and applies an effect
- **consumed(object)** : _void_ : Takes the object consuming the item and applies an effect