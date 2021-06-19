# Introduction
Info Displayer is an object that displays basic information about the game. It can be customized by calling `DisplayValue()`. It serves as a great way of checking simple information without having to dig through different recourses.

# Parameters:
* DisplayerName - name of the displayer that will be referenced by other scripts
* Seperator - text separating arguments and values
* ExceptUnknown - if the value should be displayed
* DefaultLines - default line names that will be displayed on start
* StartText - text that is added before displayed information. This can be used for text tags
* EndText - text that is added after displayed information
* Text - text to display information

# Methods:
* DisplayValue - updates specified line's value
* ToggleValue - toggles line's visibility