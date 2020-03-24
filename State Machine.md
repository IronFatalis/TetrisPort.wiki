# AI System:

Type B mode will enable the AI to take the place of the player in the game. The AI will run through a state machine that will run through a series of states to attempt to place each block in it's most suitable place.


# State Machine

#### Check Current Piece:

The state machine will first check which block out of the avalible seven tetramino is the current piece it is controlling. Once it has registered which piece it currently has, it will search, starting from the bottom of the game grid, for an empty space by following the game grid. 

#### Check Lowest Accessible Space:

Once it has located an empty space, it will check the entire column above the empty space and if all spaces are empty it will move onto the next state. If not, the search will continue to it's next next empty space in the row and repeat until it has found a suitible location.

#### Move Piece Toward Location:

Once the location of the empty space is found the AI will move the current piece left or right towards the found empty space until it is directly above it. During these movements it will check for colision with blocks that may be beside the current piece and will not move if the space is currently occupied.


#### Rotate Piece:

While the AI is moving the piece towards it's desired location, it will be checking this state to see if the current piece should be rotated to fit into it's desired location. To check this the state will check both sides of the empty space to see if there are more empty spaces beside them. If there are then the AI will check if the current piece has a block that could fill that empty space as well. If it doesn't the tetrimino will rotate and check again, until it finds a match or has rotated foue times.


#### Drop Piece:

If the piece is lined up above the found empty space, then the AI will drop the piece the same way as if the player held the down arrow key. Once the piece hits the desired location, it will lock into place and move on to the next state.

#### Game Over?

This final state will check to see if the AI has lost the game by checking to see if it's last piece has hit the ceiling of the game board. If it has, the game will end and the high score screen will be showm. If it has not, then the AI will switch back to the first state, checking what the new piece it has recieved is and continuing.


# AI State Machine Chart:

![alt text](Images/StateMachine1.png "AI State Machine")

# TDD:

![alt text](Images/TDD1.png "TDD")

