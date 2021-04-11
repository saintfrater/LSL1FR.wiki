# Flags used by the interpreter

On the interpreter startup all flags are set to 0.
All flags and variables can be accessed by any script (0-255).  
If you need to pass information between one script and another, you have to use variables and flags.

Flags are Boolean and store 0 or 1 (True or False).

When a flag is set to True, we say it is “set.”    

When you set a flag to False, you can say you have “reset” it.  
Flags are good for storing simple information in.  
Instead of using a variable to just store a 0 or 1, you can use a flag.  
But, like LOGIC files, some variables and some flags are used by the system. 
*Your best bet is not to use any flags or variables under 40 for yourself.*

  0 - Ego base line is completely on pixels with priority = 3 (water surface).  
  1 - Ego is invisible of the screen (completely obscured by another object).  
  2 - the player has issued a command line.  
  3 - Ego base line has touched a pixel with priority 2 (signal).  
  4 - `said` command has accepted the user input.  
  5 - The new room is executed for the first time.  
  6 - `restart_game` command has been executed.  
  7 - if this flag is 1, writing to the script buffer is blocked.  
  8 - if 1, Var(15) determines the joystick sensitivity.  
  9 - sound on/off.  
  10 - 1 turns on the built-in debugger.  
  11 - Logic 0 is executed for the first time.  
  12 - `restore_game` command has been executed.   
  13 - 1 allows the `status` command to select items.  
  14 - 1 allows the menu to work.  
  15 - Determines the output mode of `print` and `print_at` commands:  
  ```
  1 - message window is left on the screen
  0 - message window is closed when ENTER or ESC key are pressed. 
      If Var(21) is not 0, 
         the window is closed automatically after 1/2 * Var(21) seconds  
   ```  
**Flag(2)**  
This flag is set when the user has entered an input line.

**Flag(4)**  
`said` command accepted the user input is set to 0.

**Flag(5)**
this flag is set to 1 whe the interpreter run first cycle after the `new_room` command all initialization parts of all logics loaded and called from the initialization part of the new room's logic will be called.  
In the subsequent cycle Flag(5) is reset to 0.

**Flag(13)**  
set Flag(13) = 1 to allow item selection.
A highlight appears which allows the player to select an item name.

**Flag(14)**  
If Flag(14) = 1, a menu system is shown on the screen, allowing the user to choose an item.  
Whether an item with the code c has been chosen can be tested using a command `controller(c)`, where c is the code assigned to the menu item.