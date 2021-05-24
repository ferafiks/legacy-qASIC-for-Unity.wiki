Game Console Log is a special class that contains all log information.

### Properties:
* Type - type of log
* Time - creation time of the log
* Message - log message
* LogColor - color of the log
* colorName - color tag of the log. If it isn't null or empty, LogColor will be ignored
* UnityHidden - if the message should be logged in the Unity console

### Methods
* ToText - converts the log to string