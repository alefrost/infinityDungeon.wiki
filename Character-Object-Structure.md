_**NOTE**: this page outlines my plans for implementing this structure. It currently does not exist, but I hope to do it soon!_

Every Character created in/for/by this game will follow this structure. That being said, any amount of custom characters (players, enemies, npc's, etc.) can be created and used in a given game as long as they have these attributes/functions. The goal is to make this as modular as possible

## Attributes
- **name** : _string_ : The name of the character
- **display** : _string_ : The ascii character to display on the map for this character
- **hp** : _int_ : The amount of hit points the character has remaining
- **weapon** : _object_item_ : The equipped weapon object
- **inventory** : _array(object_item)_ : List of items the character is holding (not counting the weapon)
- **gold** : _int_ : Amount of money the player possesses
- **buffs** : _array(object_buff)_ : List of (de)buffs currently applying to the player
- **ad** : _int_ : Base attack damage power
- **def** : _int_ : Base physical defense
- **ap** : _int_ : Base ability power
- **mr** : _int_ : Base magic resist (ability defense)
- **acc** : _int_ : Base accuracy
- **eva** : _int_ : Base evasive ability
- **head** : _object_item_ : Item worn on head
- **chest** : _object_item_ : Item worn on chest
- **hands** : _object_item_ : Item worn on hands
- **legs** : _object_item_ : Item worn on legs
- **feet** : _object_item_ : Item worn on feet
- **x** : _int_ : x coordinate of position
- **y** : _int_ : y coordinate of position
- **level** : _int_ : Character's current level

## Functions
- **adPower()** : _int_ : Returns the current computed attack damage of the character
- **defense()** : _int_ : Returns the current computed defense of the character
- **apPower()** : _int_ : Returns the current computed ability power of the character
- **magicResist()** : _int_ : Returns the current computed magic resist of the character
- **accuracy()** : _int_ : Returns the current computed accuracy of the character
- **evasiveness()** : _int_ : Returns the current computed evasiveness of the character
- **\*aiMove(map[y-axis][x-axis], enemies{})** : _{x, y}_ : Takes a two-dimensional array representing the current map (in the form ) and a dictionary containing the list of living enemies and returns a direction in the form of an object containing x and y movement. The enemies object will have an attribute for each enemy named by the position in the form \<y-position>_\<x-position>. Valid values for x and y are -1 to 1. Negative numbers denote leftward and upward movement, while positive numbers denote rightward and downward movement. 0 denotes no movement on that access
- **onHit(object)** : _void_ : Takes the object hitting the character and applies effects of that object
- **onThrowHit(object, direction)** : _void_ : Takes the object thrown and the direction it was thrown in and applies effects of that object.

***

\* Require implementation only for any non-player controlled unit

\** Require implementation only for any player-controlled unit