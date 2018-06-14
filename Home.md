## Project concept and requirements


#### Idea

A page that game host can load on his browser and use to determine who was first to press the button. 

#### Scenario with no false start

Variant A  

1. Open page, host enter names of players in textfield on button labels. 
2. Host enters all parameters of the game (timeout time, false starts, etc) and than enters "no-mouse-mode" using some shortcut. 
3. Host starts the game by pressing space. 
4. Game is started
5. Host reads the question and presses T button to start timer.  (6 can occur before T press with no change)
6. One player presses the button: 
    - sound sounds. 
    - label for this player lights
    - other buttons are blocked until host reacts to answer

7. Answer was correct
8. Host resets the game by pressing space go-to 3 

Variant B (from point 7)

7. Answer was not correct  
8. Host presses arrow down 
    - WA sound sounds
    - player label coloured inactive
    - new game is started for two left players only
    - buttons are unlocked for two players who did not try. 
    - timer starts for second attempt


Variant C (from point 6)

6. No one presses the button in timeout1-2 time limit
   - ATO sound sounds (pipipi)
7. Time is out
    - TO sound  (piiiiii)
    - buttons blocked
8. host resets the game by pressing space. 

#### Scenario *with* false start

Variant A(f)
1. Open page, host enter names of players in textfield on button labels. 
2. Host enters all parameters of the game (timeout time, false starts, etc) and than enters "no-mouse-mode" using some shortcut. Buttons are blocked. 
3. Host starts the game by pressing space. 
4. Host reads the question
5. Host presses T button to start timer. 
6. One player presses the button (same as no false start)

Variant B(f) form point 5

5. Some player presses the button before host presses T. It is false start. 

    - FS sound sounds.
    - label of player coloured in inactive colour.
    - label is blocked for this player


6. Host presses T. Timer starts same as Var A(f) from 5. But button is blocked for player with FS. 

