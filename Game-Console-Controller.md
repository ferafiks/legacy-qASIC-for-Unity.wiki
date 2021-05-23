Console controller is the main brain of the qASIC game console system. It processes logs and commands. It can be configures using the GameConsoleConfig that gets assigned in the [GameConsoleInterface](https://github.com/DockFrankenstein/qASIC/wiki/Game-Console-Interface).

### Methods:
* Log - creates a new log. For consistency you can use tags for colors, that can be changed in the GameConsoleTheme. Type defines if the message was created by user, or by the game
* GetColor - returns a color from the GameConsoleTheme assigned by interface
* GetConfig - returns current configuration
* TryGettingConfig - returns true if configuration is not null
* AssignConfig - assigns config
* LogsToString - converts recent logs of specified count into text
* RunCommand - executes command