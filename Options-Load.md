# Introduction
This is the script that is used for loading user preferences and reducing lag. Currently options save all user settings with the [ConfigController](https://github.com/DockFrankenstein/qASIC/wiki/Config-Controller), but there are plans for the future to add support for [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs).

# How does it reduce lag?
Getting all options and their tags takes a long time. While your game is running such a simple thing as toggling fullscreen will freeze your game for even a couple of seconds. To prevent that OptionsLoad loads them on awake.

# Properties:
* LoadOnce - decides if it should only load once, or on every awake (fe. when the scene reloads)
* UserSavePath - save path of user preferences in the persistent data folder
* EditorUserSavePath - save path of user preferences in the persistent data folder that is only used in the editor
* SaveFilePreset - template of the setting file for [ConfigController](https://github.com/DockFrankenstein/qASIC/wiki/Config-Controller)