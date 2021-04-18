# Variables used by the interpreter

On interpreter startup all variables are set to 0.

  0 - Current room number (parameter `new_room` cmd), initially 0.  
  1 - Previous room number.  
  2 - Code of the border touched by Ego:  
```
        0. Touched nothing;  
        1. Top edge of the screen or the horizon;  
        2. Right edge of the screen;  
        3. Bottom edge of the screen;  
        4. Left edge of the screen.  
```
  3 - Current score.  
  4 - Number of object, other than Ego, that touched the border.  
  5 - The code of border touched by the object in Var (4).  
  6 - Direction of Ego's motion.  

                    1  
               8    |    2  
                \   |   /  
                 \  |  /  
            7 ------------- 3    0 - the object is motionless  
                 /  |  \        
                /   |   \  
               6    |    4  
                    5  
     
  7 - Maximum score.  
  8 - Number of free 256-byte pages of the interpreter's memory.  
  9 - If == 0, it is the number of the word in the user message that was not found in the dictionary. (I would assume they mean "if != 0", but that's what they say. --VB)  
  10 - Time delay between interpreter cycles in 1/20 second intervals.  
  11 - Seconds (interpreter's internal clock)  
  12 - Minutes (interpreter's internal clock)  
  13 - Hours (interpreter's internal clock)  
  14 - Days (interpreter's internal clock)  
  15 - Joystick sensitivity (if Flag (8) = 1).  
  16 - ID number of the view-resource associated with Ego.  
  17 - Interpreter error code (if == 0) (Again I would expect this to say ``if != 0''. --VB)  
  18 - Additional information that goes with the error code.  
  19 - Key pressed on the keyboard.  
  20 - Computer type. For IBM-PC it is always 0.  
  21 - If Flag (15) == 0 (command reset 15 was issued) and Var (21) is not equal to 0,:
       the window is automatically closed after 1/2 * Var (21) seconds.  
  22 - Sound generator type:  
```
    1 - PC;  
    3 - Tandy.  
```
  23 - 0:F - sound volume (for Tandy).  
  24 - This variable stores the maximum number that can be entered in the input line. By default, this variable is set to 41 (29h). (information by Dark Minister)  
  25 - ID number of the item selected using status command or 0xFF if ESC was pressed.  
  26 - monitor type  
```
    0 - CGA;  
    2 - Hercules;  
    3 - EGA.  
```