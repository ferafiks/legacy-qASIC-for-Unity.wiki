### Introduction
The qASIC Game Console has been one of the first features ever created in qASIC. It is a powerful tool for ensuring your game runs properly and to debug, or fix certain issues on the spot. Everything is handled in the GameConsoleController, but to be able to visualize the results, you need to use GameConsoleInterface. You can write your own commands or use one of the built in ones.

### Setup
To create the console go to _GameObject/qASIC/Game console_. By default, the console uses the Static Toggler Basic. In it you can assign which key to use for toggling. You can use your own Toggler, or use one of the many built in ones.

### Logging
To log a message you can simply use `qASIC.qDebug.Log` or `qASIC.qDebug.LogError` to log an error message. You can also use `qASIC.Console.GameConsoleController.Log` for more advanced options. Logs can use a color, or a color tag. Tags can be assigned in the GameConsoleTheme object. By default, there are three tags: default, error and qasic.

### Creating custom commands
To create a command go to _Create/qASIC/Console Command_. In there you can change the name of the command, description, detailed description (Help), aliases and logic. In the Run method, you have access to the arguments. You can check if they are in a certain Range by `CheckForArgumentCount` and `CheckForArgumentCountMin`. You can log messages with Log and LogError. After finishing the command, you can execute it by running: `<command name> <arg0> <args1> ...`

### Customizing
You can assign your own GameConsoleConfig in the GameConsoleInterface. In there you can change if exceptions should get logged, how the Help command works, colors and more. You can find a more detailed description here. You can also replace GameConsoleTheme for your own.