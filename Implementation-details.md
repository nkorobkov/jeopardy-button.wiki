
# States logic  


## Engine States
There should be two general states: operational and active

### Operational State

Host can use mouse and keyboard to enter Names and set parameters of the game. Mouse clicks does regular job. 
Host can enter active state by pressing cntrl+P or smth. 

### Active State

This is the state in which game is played. No settings could be changed and no mouse actions could be performed since all mouse actions interrupted by button controller. 

There is a set of states algorithm can be in when in Active. 
here is a list of possible states and transitions. Behaviour is different in respect to FS flag. 

* Ready state.   
Default state. Host can get back there by pressing `space` at any time. 
* Timer state.  
Question is read and system waits for some player to press the button or for timer to end.  
Can get to this state by pressing `T` from ready or some other states. 
* Button pressed state.  
Some player pressed the button *during timer state* or *during ready or timer state* in no FS mode.  
System waits for host to indicate weather the answer was correct (space -> ready for next Q) or wrong (Down -> timer for remaining players). Buttons are blocked for the players. 

Thats look like it. If in FS mode player presses the button in ready state, player gets disqualificated for this round and all other stuff stays the same. Still wait for host to start timer. So it basically do not change the game state (ready->ready)

However there is players states along with engine states. 

## Players States. 

Player can be in following states:

* Ready  
Eligible to answer, buttons do work in all but BP states. 
* Disq  
Disqualificated, Buttons do not work. After FS or wrong answer. 
* Active  
This player just pressed the button. He gets the right to answer. All buttons blocked for everyone. 
