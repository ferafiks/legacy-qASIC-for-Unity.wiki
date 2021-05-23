The console interface is your way of using the qASIC Console. It displays logs and can send commands. It doesn't process commands or logs, it just displays information and communicates with the controller.

### Setup
The interface component requires a Toggler. You can make your own or use on of the built in ones, for toggling objects. You also need to assign: Logs, Input and Scroll for proper functionality.

### Properties:
* LogLimit - limit of how much logs will be displayed in the interface. By default it's set to 64
* ConsoleConfig - the config file of your console, that will be updated in the controller.
* Logs - TMPro text that displays logs
* Input - TMPro input field of the console
* Scroll - the scrollrect of the console
* IgnoreReselectPlatforms - platforms that won't reselect the input field

### Methods:
* AssignConfig - assigns config to controller
* DiscardPreviousCommand - resets command index
* RefreshLogs - resets logs
* RunCommand - runs the command specified in the input field
* ResetScroll() - resets scroll position