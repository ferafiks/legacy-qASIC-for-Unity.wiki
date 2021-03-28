Info Displayer is an object that displays basic information about the game (fe. fps, cpu, version). It can be customized by calling DisplayValue(). It serves as a great way of checking simple information without having to dig through different recources.

### Parameters:
* DisplayerName - name of the displayer. You can have multiple displayers in the scene fe. for left side and right side, that can have heir own names.
* Seperator - text seperating line arguments and its value. By default it is set to ": ".
* ExceptUnknown - decides if a line should be displayed if it isn't defined by default in the defaultLines.
* defaultLines - default line names that will be displayed on start
* StartText - text that is added before displayed information. This can be used for text tags.
* EndText - text that is added after displayed information.
* Text - text to display information.
* ToggleKey - key that will be used to toggle the displayer. By default it is set to F3.
* ToggleObject - object that will be toggled when enabling/disabling the displayer.

### Static functions:
* Toggle(bool state, string displayerName) - toggles displayer.
* DisplayValue(string lineName, string value, bool hidden, string displayerName) - function for updating displayed information. You can toggle it's visibility by using 'hidden'.
* HideLine(string lineName, bool hide, string displayerName) - hides/unhides specified line.

### Functions:
* Toggle(bool state) - toggles displayer.