Script that loads user preferences and reduces lag. You can specify the path, the editor path and template of the settings file.

### How does it reduce lag?
qASIC's Options Controller uses reflections to get every single OptionsSetting attribute in the entire solution. This takes a very long time when the game is running, so by loading it on awake, the lag is unnoticeable. You can also select to load once, so the lag will be even smaller.

### Parameters:
* LoadOnce - if it should only load once, or on every awake
* UserSavePath - save path of the settings file in the persistent data path
* EditorUserSavePath - save path of the settings file in the persistent data path that is only used in the editor
* SaveFilePreset - template of the setting file. If you want to use it, create a text asset and edit it to your liking