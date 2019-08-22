#  AS91896/AS91897

# Solution

91896 (version 1) Use advanced programming techniques to develop a computer program (6 credits)

91897 (version 1) Use advanced processes to develop a digital technologies outcome (6 credits)

Digital Technologies 2.7_2.8 Version 1

Zachary Saunders - Year 12
------------------------------------------------------------------------------------------------
## Pseudo-Code

_Display Initial Screen_

_Declare The Variables To Be Used_

_Get a Valid Player Name_

_Get a Valid lives count_

_When the player clicks "Slime Slumber", "Turtle Trickery", "Yeti Confetti", "Seagull Assault", or "Monkey Madness" Display Instructions Depending on Which Button is Pressed_

_Make the Panel Visible_

_Make Panel Background Image Correspond with Chosen Level_

_Make Panel Enemy 'imageDraw' Correspond with Chosen Level_

_Start Player Character Timer and Enemy Character Timer_

_When The enemyRec Reaches X=675 On The Panel Re-position It At X=0 and Increase Int Score By 1_

_When The enemyRec Intersects with kroolRec -1 From Score Integer_

_If Lives Int Equals <1 Then Show Message Box 'Game Over' And Close The Form_

_Else_

_When The Score Int Reaches A Value Of 25 Change int rndmspeed = xspeed.Next(2, 5); to int rndmspeed = xspeed.Next(5, 15);_

_When The Score Int Reaches A Value Of 50 Change int rndmspeed = xspeed.Next(5, 10); to int rndmspeed = xspeed.Next(15, 25);_

## Inputs

**User's Name**

**Number Of Lives**

**A Mouse Click to Start, Pause and Exit the Program**

**Left and Right Arrow Keys Pressed to Move the Player Character Left and Right**

**Up and Down Arrow Keys Pressed to Move the Player Character Up and Down**

**Level int via button press*

## Outputs

**Display the players name that they have previously entered**

**Display the Initial Score of 0 and The Updated Score as the Program Runs**

**Display the value of Player Lives and Show When a Life is Lost**

**Display the Level Number that the User is on (1-5)**

**Display the Player Character in Idle Animation (lizard)**

**Display the Enemies Moving Across the Screen (Left to Right)**

## Variables

_Score As An Integer_

_Lives As An Integer_

_Level As An Integer_

_Left, Right, Down, Up As Bool_

_Move As A String_

## Processing 

_The program 'Kuluru's Moves' needs to move the enemies across the panel (KMPanel) from left to right with variable speeds. The program needs to alter the properties of the panel depending on the value of level_int. The program must ensure that a valid number of lives integer and a valid name string is entered before beginning. Displaying a list of instructions and helping the player understand what they need to do is necessary before beginning. The program will need to take into account the level it is currently on during the timer. Collisions between the player character and enemies must be acted on by the program in terms of the score and life variables. As the level Integer increases the speed and number of enemies must also gradually increase. The enemies must also be monitored in terms of location as when they pass a certain point on the right side of the panel their trajectory must reset. the program must ensure that the player character cannot make its way of the panel as to where to cannot see its location. A timer will be used to control the player characters movement and the movement of the enemies. The program will monitor for the input of a KeyDown event to know whether or not the user has clicked one of the keys. A similar strategy will be used for a KeyUp event to ensure smoother movements with the player character. A single panel will exist in the form called 'KMPanel1' this panel will have different properties depending on which button is clicked to start out of four. The different properties involved in the change are mostly to do with aesthetics and perhaps some performance changes._ 