### Introduction
In qASIC Game Console you can write your own commands, handle arguments and speed up the development process. It can be used simple as: changing a variable, to a complete restart of the game.

### Creating a new command
To create a command go to: _Create/qASIC/Console Command_. It will be automatically added to the command list.

### Changing information
Modify `CommandName` to change your commands name. You also need to change the description, which is a message that will show up in the help list by running command `help`. You can also change `Help`, which is a detailed message which will show up after running (if it is enabled in the configuration file) `help <command>`

### Writing your own commands
When the command is executed, it will invoke the Run method. At first you need to check for argument count. This will insure that the user has entered enough information for the command. This can be achieved with the `CheckForArgumentCount` or `CheckForArgumentCountMin` method. This method will return false if there is too many or not enough arguments. It will also automatically log an error message to the console.
```cs
public override void Run(List<string> args)
{
    //Example command
    if(!CheckForArgumentCount(args, 0)) return;
    Log("Hello world!", "default");
}
```

You will also need to log messages frequently to the console. Instead of using the `GameConsoleController` or `qDebug` you can just use `Log`. You will need to specify a message and color. You can also use `LogError` to quickly log messages in the error color. There are also more specific log methods. `NoOptionException` is a special error message, which will log `Option <option> does not exist!`. There is also ParseException, which can be used for parsing errors: `Couldn't parse <text> to <type>!`
```cs
public override void Run(List<string> args)
{
    //Example command
    if(!CheckForArgumentCount(args, 1)) return;
    if(!int.TryParse(args[1], out int result))
    {
        ParseException(args[1], "int");
        return;
    }
    
    switch(result)
    {
        case 0:
            Log("Hello world!", "default");
            break;
        case 1:
            LogError("This is an error message");
            break;
        default:
            NoOptionException(result.ToString());
            break;
}