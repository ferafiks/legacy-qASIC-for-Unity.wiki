# Console
Console controller is the main brain of the qASIC console. It processes logs and commands. Commands use a very advanced split system, that allows you to write long messages as one argument.

### Functions:
* Log(string text, string color, LogType type) - creates a new log. You can use a color tag instead of a color that you can assign in the console theme in console config. Type defines if the message was created by user, or by the game. You can also use qDebug to quickly log a message to console.
* GetColor(string colorName) - gets color from the console theme scriptable object from the console config assigned by interface.
* GetConfig() - returns current config.
* TryGettingConfig(out GameConsoleConfig _config) - returns true if config is not null
* AssignConfig(GameConsoleConfig newConfig) - assignes config
* LogsToString(int logLimit) - converts recent logs of specified count into one string
* RunCommand(string cmd) - executes command