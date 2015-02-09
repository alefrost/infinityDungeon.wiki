# Game Requirements

### HTML Page Requirements
- Include proper functioning javascript and css files in order to run the game.
- `<h1 id="endgame"></h1>`
- `<span id="health"></span>`
- `<div id="canvas" class="map"></div>`
- (_optional_) `<div id="debug"></div>`

### Javascript Global Variables - [`Game.js`](https://github.com/alefrost/infinityDungeon/blob/gh-pages/js/game.js)
- **ROWS** : Number of rows in the game map
- **COLS** : Number of columns in the game map
- **ACTORS** : Number of characters to place in the game map; includes player and enemies
- **map** : 2-Dimensional array containing each cell of terrain on the current game world
- **player** : Character object that the player controls
- **actorList** : Array containing every actor object currently in the game
- **livingEnemies** : Number enemies currently still alive on the map
- **actorMap** : Dictionary where each key is the position of the corresponding object. (e.g. 0_1 denotes the character at y=0 and x=1)
- **\*MIN_LEAF_SIZE** : Minimum number of cells a room must have in a row or column
- **\*MAX_LEAF_SIZE** : Maximum number of cells a room can have in a single row or column
- **\*root** : Leaf object representing the space of the entire map. It will be used as the parent leaf to split the map up into smaller rooms
- **\*leaves** : Array of all leaves contained in the map
- **\*halls** : Array of all the halls that are created to connect rooms in the map

***
\*Only used by Binary Tree Map generation

## Important Functions
- **display()** : renders the map in the "canvas" element on the html page
- **debug(_string_)** : takes a string and prints it on a new line of the debug element on the html page
- **debugJSON(_json_object_)** : takes a json object and prints it as a string on in the debug element on the html page

_Note: pressing the 'Esc' key will clear the debug element text_

# Function Call Stack
This is the order of functions called in the game loop:

## Game Start:

### Random Map - `runBasic();`
1. initMap();
2. initActors();
3. display();

### Binary Tree (Rooms and Halls) Map - `runComplex();`
1. initTestMap();
2. splitLeaves();
3. createRooms(root);
4. drawHalls();
5. initActors();
6. display();

## Game Loop:
There is a **keyup** event listener that attempts to move the player when an arrow key is pressed, it then proceeds to move all ai controlled characters on the map. This is where any code that should execute each turn should be placed.

`$(document).keydown(function(event) { ... } );`