Commands are the most easiest way of fixing your game at runtime. In qASIC console you need to interfere from the GameConsoleCommand class.

### Parameters:
* CommandName - the name of the command to be executed in console
* Description - description that will be shown by running command help <pageIndex>
* Help - detailed description that will be shown by running command help <command>
* Aliases - a list of aliases that can be used as a alternative command

### Functions:
* Run - this function is called when the command gets executed. This is where you handle the logic
* CheckForArgumentCount - returns true if the number of arguments fits between min and max. If not, it logs an error to the console
* CheckForArgumentCountMin - returns true if the number of arguments is greater than min. If not, it logs an error to the console
* Log - logs message to console
- NoOptionException - logs a special error message to console: "Options <option> does not exist!"
- ParseException - logs a special error message to console: "Couldn't parse <text> to <type>!"