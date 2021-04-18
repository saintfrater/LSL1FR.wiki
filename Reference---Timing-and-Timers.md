Larry is using a lot of timing and timer, their are all handled by logic0.  
To avoid loop in timer (when timer goes below 0 their value is set to 255, not -1; due to the fact that AGI doesn't handle negative variables very well.

# In game Time 
The timing Handler increase seconds , until seconds reach 60. (To avoid the "loop" effect).   

`#define varGameTimeHour               v119`  
`#define varGameTimeMinute             v116`  
`#define varGameTimeSecond             v115`  
  
The Time is also handled by variables v119 [H], v116 [M] and v115 [S] those variables are set to start the ingame clock at 10pm and has a special 
even if reach 4am (larry's kill himself, that the BAD ending of the game).  
To reach this bad ending the player should wait +6h in real time, some screens/logics doesn't affect change in-game time (title, BadEnding and Questionnaires) but the seconds counter is always incremented byt the timeloop.
according to the source code; it can be an issue if you're in that room (seconds could be over 60) but those 3 screens aren't really play screen.

# Timers

Leisure suit larry is using at least 4 differents timers  

## varTimingDelay [v67]  
This timer only raise (Set) the boolTimingDelayOut [f75] when reach 1 second left (not 0, to avoid loop to 255 (-1) value).  
The logic change the variable to what value they want to wait, and pool the boolTimingDelayOut  [f75] flag for raise.  
The timing Handler decrease the value until it's reach 1.

## v68
This timer clear part of the line #24 when reach 1 second left.  
It's used to clear bottom line.  

## v72 & v71
The timing Handler decrease the v71 value until it's reach 0 (it can'nt be negative).  
if the v72 is > 0; the handler decrease v72, and reset v71 to 60.  

It's somehow related to alcool usage (0:04) and breath spray (10:00)... 

when v71 == 1 and v72 == 0 (timer is over), then handler raise flag f107 and reset f66.  
it display message 157 to 160, and preset the next message in the list, loop to 157 if message > 160.  

## v80
The timing Handler decrease the value until it's reach 1.  
It's started when Larry use his breath spray when boolDisabledRoomJump (f48) is set or in the currentRoom 0.  
When this timer hit 1 second left, the player re-gain the larry's control.  
it's also reset f34 flag.  
