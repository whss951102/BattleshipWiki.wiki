![Home page](https://lh3.googleusercontent.com/R1R44l_Kzei0U4OiAJgLyjbnHJzoYZJmuomkYkPzijhkZ-j309GQxb6OWvKFUrcMfOP4)

# Team and Title Details
Team: 7  

Name: Willy Hii Soon Siong (101213197)  
      Jasper Wong Siew Wu (100076014)  
      Jong Chun Chen (101209727) 

Title: Battleship

# Overview of the gameplay
### Description
The battleship is a guessing game for two players. It plays on the dominant grid, and each player's fleet is marked on it. The position of the team is hidden in the position of other players. Players alternately take turns to "shoot" on other players' ships, and the goal of the game is to destroy the opposing player's fleet.

The game is played in four grids, two for each player. The grid is usually square - usually 10 x 10 - and each square in the grid is identified by letters and numbers. On a grid, the player arranges the boat and records the opponent's shot. On another grid, players record their own shots.

Before the game began, each player secretly placed their boat on their main grid. Each ship occupies multiple consecutive squares on the grid, arranged horizontally or vertically. The number of squares per ship is determined by the type of ship. Ships cannot overlap. The type and number of vessels allowed per player is the same. These may vary according to the rules.

### Target Platform
PC/Mac, Possibly mobile platforms. 

### Visual Style
Generic blocky 'grid-like' textures with icons for all ships and markers. 

### Audio style
Possibly stock firing and explosion sounds for 'hits' and a splashing sound for 'misses'.

# Game screens and flow
The game will start with a splash screen and it will be followed up by the main menu screen. Main menu will have Play, High Score, Settings and other. Some screens can indicate what triggers or events are causing a change from one screen to another, such as when the player is in play mode they can click the "Exit" button to exit the game.

![game screen flow](https://user-images.githubusercontent.com/43191037/46051109-28ccba80-c16a-11e8-9843-ba35c223582c.jpg)

# User Interface
The game interface will consist of two 10 by 10 grids, one representing your own ship grid and the other representing your opponent. You can interact with this simple UI by clicking on each square on the opponent's grid in your own turn. Doing so will mark the block or hit or miss based on the opponent's ship layout. The hit will be represented by X and the miss represented by Dot.

### Main menu
The main menu can be clicked on the button to allow the player to start the game or exit the program.

![Menu](https://ubistatic19-a.akamaihd.net/ubicomstatic/en-US/global/media/Battleship-ubicom-SS-01-main_menu_259507.jpg)


### Battleships Grid
The user playing will have an interface presented to them where they are able to place 7 ships down onto the Battleships Grid.

![Grid](http://www.zoitek.com/wp-content/uploads/2011/11/battleship.jpg)

It shows all the players on the left hand ship and the opponent's attack on the player. The right side of the screen shows the player's attack on the opponent.

![GAme Mode](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS615Js-TsskGc8uESo3chODcOA_IIntQokDYgxtBYQvGill-Kfwg)

# Gameplay
### Components
* 2 game units
* 10 plastic ships
* 4 runners of white pegs
* 2 runners of red pegs
* Label sheet

Each player's fleet contains 5 different ships:
* Carrier (5 holes)
* Battleship (4 holes)
* Cruiser (3 holes)
* Submarine (3 holes)
* Destroyer (2 holes)

### Setup
You and your opponent sit facing each other and neighter can see the other's ocean grid.
Place your fleet of 5 ships on the ocean grid.

Rules for placing ships:
* Place each ship in any horizontal or vertical position but not diagonally.
* Don't place a ship so that any part of it overlaps letters, numbers, the edge of the grid or another ship.
* Don't change the position of any ships once the game has begun

### Game Play
Decide who will start. You and your opponent will alternate turns, calling out one shot per turn to try to hit each other's ships.
On your turn, pick a target hole and call out its location by letter and number
When you call a shot, your opponent must tell you whether your shot is a hit or a miss.

  1. It's a hit!
     If you call out a shot location that is occupied by a ship on your opponent's ocean grid, your shot is a hit!
     Your opponent tells you which ship you have hit (cruiser, submarine, battleship, etc...).
     Record your hit by placing a red peg on your target grid. Your opponent places a red peg in the corresponding hole of 
     the ship on his ocean grid.

  2. It's a miss!
     If you call out a shot location not occupied by a ship on your opponent's ocean grid, its a miss.
     Record your miss by placing a white peg in the corresponding target hole on your target grid, so you will remember 
     this location and won't call this shot again.

### Sinking a Ship
Once all the holes in any one ship are filled with red pegs, the ship will sink. The owner of that ship must announce which ship was sunk.

### End of the Game
If you are the first player to sink your opponent's entire fleet of 5 ships, you win the game.

# Assets
## Pictures and screenshot
### Main menu
![Menu](https://ubistatic19-a.akamaihd.net/ubicomstatic/en-US/global/media/Battleship-ubicom-SS-01-main_menu_259507.jpg)

### Ships
![Ships](http://lecampsurleweb.com/media/zoo/images/battleship-clipart-battleship-game_8da5b6c5fae20df2b1edf9f495e4c4ea.jpg)

### Boards
![Sketch of Board](http://www.datagenetics.com/blog/december32011/progress.png)

![Multiple player on board](http://img.bhs4.com/95/D/95D550FDD0C1DD4888B206C17857C36C26110B6B_lis.jpg)

### End Screen
![End screen](https://i1.wp.com/apk4best.com/wp-content/uploads/2018/05/PREVIEW_SCREENSHOT3_493605.png?fit=1280%2C720&ssl=1)

### Sound
[Background Music](https://www.proudmusiclibrary.com/en/track/they-are-returning)

[Error sound](https://www.soundsnap.com/wrong_item_touch_2_wav)

[Boat sinking sound](https://ship.ambient-mixer.com/bowels-of-a-sinking-ship)

[Bomb drop sound](http://soundbible.com/1582-Bomb-Drop.html)

[Winner sound](http://soundbible.com/1823-Winning-Triumphal-Fanfare.html)

[Loser sound](http://soundbible.com/1830-Sad-Trombone.html)

# Code conversion issues
All team member was been assign to convert their part of coding within the battleship game. Although the conversion is successful,all the parts of the code compile it as a whole could not functional and would not be able work. 

# Bug Fixed
We found two bugs which are ship deployment error and ship direction error.