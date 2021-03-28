Config Controller is a custom serialization class, dedicated to saving things such as: settings, preferences. Everything is saved as a string separated by the ': ' separator and '\n'. Config Controller also supports templates.

### Functions:
* GetSettingFromFile(string path, string key) - returns value from the specified path.
* GetSettings(string content, string key) - returns value from content.
* TryGettingSetting(string content, string key, out string setting) - returns true if it was able to load the setting from content.
* TryGettingSettingFromFile(string path, string key, out string setting) - returns true if it was able to load the setting from the specified path.
* SetSetting(string content, string key, string setting) - saves setting in content.
* SetSettingFromFile(string path, string key, string setting) - saves setting in the specified path
* Repair(string path, string template) - resaves file in the specified path using the template.
* CreateOptionsList - returns a list of keys and settings separated by ':'.
