Commands are the most easiest way of fixing your game at runtime. In qASIC console you need to interfere from the GameConsoleCommand class.

### Abstract:
* CommandName {get; } - the name of the command to be executed in the console.
* Description {get; } - description that will be shown in the help command.
* Help {get; } - description that will be shown in the help command, when explicitly highlighting command (fe. help loadscene → loads scene)
* Run(List<string> args) - function that is called, whenever the command is triggered.

### Virtual:
* Aliases {get; } - a list of aliases that can be used as a command.

### Functions:
* CheckForArgumentCount(List<string> args, int min, int max) - returns true if the number of arguments fits between min and max. If not, it logs an error into console
* Log(string text, string color) - logs into console. You can use a color tag instead of a color that you can assign in the console theme in console config.
- NoOptionException(string option) - logs a special message to console "Options <option> does not exist!"
- ParseException(string text, string type) - logs a special message to console "Couldn't parse <text> to <type>!"