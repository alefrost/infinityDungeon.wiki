_**NOTE**: this page outlines my plans for implementing this structure. It currently does not exist, but I hope to do it soon!_

Buffs and Debuffs are modifiers that will apply to the characters they are on. This is an easy way to apply health regen, poison, strength boosts, etc.

## Attributes
- **name** : _string_ : Name of buff
- **description** : _string_ : Description of buff
- **debuff** : _bool_ : True if buff is a negative effect
- **duration** : _int_ : Number of turns buff lasts

## Functions
- **hpMod(int)** : _int_ : Takes a value representing the current hp stat of the character and returns the modified stat
- **adMod(int)** : _int_ : Takes a value representing the current ad stat of a character and returns the modified stat
- **defMod(int)** : _int_ : Takes a value representing the current def stat of a character and returns the modified stat
- **apMod(int)** : _int_ : Takes a value representing the current ap stat of a character and returns the modified stat
- **mrMod(int)** : _int_ : Takes a value representing the current mr stat of a character and returns the modified stat
- **accMod(int)** : _int_ : Takes a value representing the current acc stat of a character and returns the modified stat
- **evaMod(int)** : _int_ : Takes a value representing the current eva stat of a character and returns the modified stat