# Gameplay
NOTE for diagrams:
* Blue is a free space on the game board (game map).
* Red is a coordinate that has been hit.
* Black is a piece of a battleship.

## Core Mechanics
A two-player game where battleships of various shapes and sizes are placed onto a game board (game map). Players take turn choosing a coordinate and firing, trying to sink each other's battleship. If a players' ships are all sunk; you lose the game.

## At the start of the game
Legal Moves
* Both players must place their battleships onto the game board (game map).
* Battleships must be inside the boundary of the game board (game map).
* Battleships can not overlap each other.

### During Players Turn
Legal Moves
* The player can choose a coordinate(s) on the game board (game map).
* Choose to fire.
* If all enemy ships are sunk; you win.  
If the player's choice of coordinate overlaps with the opponent's ship(s):  
It is a hit.  
![HIT](https://github.com/LeafItToMeAUS/BattleShips/blob/master/HIT.png?raw=true)  
Or else it is a miss.  

![Miss](https://github.com/LeafItToMeAUS/BattleShips/blob/master/MISS.png)  
Illegal Moves
* You can not choose another coordinate after firing.

### During Opponent's turn
* If all your battleships are sunk, you lose the game.
* Wait for your turn.
 
## Other Mechanics and rules
* The ship is not sunk unless all parts of it has been hit by a torpedo.  
This is sunk.  
![Sunk](https://github.com/LeafItToMeAUS/BattleShips/blob/master/SUNK.png)  

This is not sunk.  
![Not Sunk](https://github.com/LeafItToMeAUS/BattleShips/blob/master/NOT%20SUNK.png)