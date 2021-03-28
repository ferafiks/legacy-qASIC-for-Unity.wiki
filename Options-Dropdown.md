An abstract class responsible for creating sliders in the menu. You need to interfere from this class if you want to add a custom dropdown to the menu.

### Abstract functions:
* Assign() - called on start. In here you assign properties.
* SetIndexCurrent() - this is where you set the currrent index (fe. 'dropDown.value = properties.IndexOf(Application.targetFrameRate);')

## Virtual functions:
* SetValue(object property) - this function is called on value change on the dropdown.
* Initialize() - this is where the dropdown gets initialized.
* GetDropdownValueName(object property) - returns the name that should be displayed in the dropdown.

### Other:
* dropdown - targeted dropdown.
* properties - list of all properties.