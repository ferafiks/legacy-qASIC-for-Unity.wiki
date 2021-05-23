Configuration is used to stylize the qASIC console. You need to assign it in the [GameConsoleInterface](https://github.com/DockFrankenstein/qASIC/wiki/Game-Console-Interface) for it to work. You need a seperate GameConsoleColor file for changing colors.

### Properties
- ColorTheme - the GameConsoleColor file, which contains colors used in console messages
- ShowThankYouMessage - if true, it will log a thank you message at start to the console
- LogConfigAssigment - if true, it will log successful config assignment message to the console
- ShowInputMessages - if true, it will log input messages to the console
- LogScene - if true, it will log scene loading to the console
- LogToUnity - if true, it will log messages to Unity's Debug console
- LogUnityErrorsToConsole - if true, it will log error messages from Unity's Debug console
- ErrorColor - determines the color of Unity error messages
- LogUnityAssertsToConsole - if true, it will log assert messages from Unity's Debug console
- AssertColor - determines the color of Unity assert messages
- LogUnityExceptionsToConsole - if true, it will log exception messages from Unity's Debug console
- ExceptionColor- determines the color of Unity exception messages
- LogUnityWarningsToConsole  - if true, it will log warning messages from Unity's Debug console
- WarningColor- determines the color of Unity warning messages
- LogUnityMessagesToConsole - if true, it will log messages from Unity's Debug console
- MessageColor - determines the color of Unity messages
- ShowDetailedHelp - if true, by running command: help <command> detailed help will be shown
- UsePageCommandLimit - if true, the help message will limit commands on one page
- PageCommandLimit - limit of commands in one page of help