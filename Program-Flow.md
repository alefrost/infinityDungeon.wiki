# Game Requirements

### HTML Page Requirements
- Include proper functioning javascript and css files in order to run the game.
- `<h1 id="endgame"></h1>`
- `<span id="health"></span>`
- `<div id="canvas" class="map"></div>`
- (_optional_) `<div id="debug"></div>`

### Javascript Global Variables
- **map** : 2-Dimensional array containing each cell of terrain on the current game world
- **player** : Character object that the player controls
- **actorList** : Array containing every actor object currently in the game
- **livingEnemies** : Number enemies currently still alive on the map
- **actorMap** : Dictionary where each key is the position of the corresponding object. (e.g. 0_1 denotes the character at y=0 and x=1)

# Function Call Stack
This is the order of functions called in the game loop:
1 At Game Start
  a. Map Initialization
  b. Place Characters