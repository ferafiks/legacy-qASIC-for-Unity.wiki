Script that loads user preferences and reduces lag. You can specify the path, the editor path and template of the settings file.

### How does it reduce lag?
qASICs Options Controller uses reflections to get every single OptionsSetting attribute in the entire solution. This takes a very long time when the game is running, so by loading it on awake, the lag is unnoticable. You can also select to load once, so the lag will be even smaller.

### Parameters:
* LoadOnce - if it should load once.
* UserSavePath - save path of the settings file in the persistent data path.
* EditorUserSavePath - save path of the settings file in the persistent data path that is only used in the editor (fe. max settings on player, minimum in the editor).
* SaveFilePreset - template of the setting file. If you want to use it, create a text asset outside unity and edit it to your liking.