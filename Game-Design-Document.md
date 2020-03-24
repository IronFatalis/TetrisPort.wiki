# GAME OVERVIEW:

Tetris is a puzzle game where players compete for a high score, controlling falling blocks and trying to form horizontal lines, which are then cleared. Every ten lines cleared will increase the drop speed of the blocks. It is primarily composed of a field of play in which pieces of different geometric forms, called "Tetrominos", descend from the top of the field. The player has their own play area on screen which they will control directly. A player loses if the fallen stack of blocks reaches the upper border of the play area.   
 
# Setting Information: 

The "Field of play" is the main focus of game play. The screen space where a single player's game is presented. Consists of a 10x24 grid where each grid unit may or may not be occupied by a piece of a "Tetromino". On the left side of the screen the amount of pieces previously given is shown, while on the right side shows the high score, player's current score, the next "Tetromino" in line, and the current level the player has achieved.
 
# GAME PLAY:

The player assumes control of a play field where a random sequence of "Tetromins" fall down the play field, one at a time. The shape that is currently falling will be referred to as the "active" shape, and the player may control the active shape by moving it sideways and rotating it by clockwise in 90 degree units. When the active shape touches the bottom border of the play field, or the top of any other shapes, the shapes is fixed and a new random active shape spawns at the top center of the play field. The aim is to create a horizontal line that spans the entire play field and does not contain gaps. When such a line is formed, it disappears, and any block above the deleted line will move down by 1 unit. Each ten lines that are cleared, the game will increase in level and the blocks will fall at a faster pace. The game ends when the stack of fixed shapes reaches the top of the playing field. 

Shapes are capable of single, double triple and quadruple (Tetris) clears, where one shape will contribute to more than one line when it enters the fixed state. This will remove all the lines and cause the remaining blocks above to move down by the corresponding number of units. 


### PLAYER END GOALS: 

The main goal of Tetris is to get the highest score by clearing as many lines as possible before the blocks reach the top of the play screen. 


### INTUITIVE DIFFICULTY:

Speed and timing are factors in this game. As the game progresses blocks will fall at a greater speed until eventually the player is overwhelmed and the blocks hit the ceiling. Skill is required to rotate and place on time before it reaches the bottom line. 
 

# GAME PLAY MECHANICS:
 
In Tetris the player will be given a randomly generated "Tetromino" out of the seven predetermined shapes; I, L, J, S, Z, O, and T. Each "Tetromino" is made up of four individual blocks. The player can move or rotate these blocks to attempt to create full horizontal lines to score points. 


# Player:

The player will recieve one of the seven tetrominos, chosen at random, to control. 

The player can move the piece left or right across the game grid while it slowly moves downwards on a timer. The player can also speed up this downwards movement by holding the down arrow key.

Once the current block has either reached the bottom of the game grid or "landed" ontop of another already place block, the current block will lock into place and the player will be given another random piece and again start at the top of the game grid.

The goal of the player is to score points by filling full rows with blocks. If an entire row is filled the blocks will disapear and all blocks above it will move down acordingly. The more rows the player can clear with a single piece, the more points they will earn.

This cycle will continue until the current piece is locked in above the game grid, causing the player to end thier run and go to the high score screen.

# AI:

In "Type B" instead of a player controlling the "Tetromino", an AI will control it in their place. The AI will search for the lowest open, accessible block and move the current piece towards it, rotating or dropping it into place.


# Keyboard Interface:

Left/Right Arrow Keys - Move Piece Left/Right
Down Arrow Key - Increase Drop Speed
Space - Rotate Piece
Enter Key - Confirm Selection


# Flow Chart:

![alt text](Images/StatechartDiagram1.png "State Chart Diagram")



