# Console interface
The console interface is your way of using the qASIC Console. It displays logs and can send commands. It doesn't process commands or logs, it just displays information and communicates with the controller.
* LogLimit - limit of how much logs will be displayed in the interface. By default it's set to 64
* ConsoleConfig - the config file of your console, that will be updated in the controller.
* SelectOnOpen - toggles if the input field should be enabled by default
* ReseltOnSubmit - toggles if the input field should be reselected after a command is sent
* ResetScrollOnLog - toggles if the scrollrect should be reset after a new log
* CanvasObject - canvas to toggle when hiding console
* Logs - TMPro text that displays logs
* Input - TMPro input field of the console
* Scroll - the scrollrect of the console
* OnConsoleChangeState - an event that is triggered when the console is hidden/shown
* IgnoreReselectPlatforms - platforms that won't reselect the input field
* Reload config - reloads config
* Refresh - refreshes logs

### Functions:
* AssignConfig() - assigns config to controller
* DiscardPreviousCommand() - resets command index
* RefreshLogs() - resets logs
* ToggleConsole(bool state) - toggles console
* RunCommand() - runs the command specified in the input field
* ResetScroll() - resets scroll position