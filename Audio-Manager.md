# Introduction
Audio Manager lets you play audio clips globally. It can be used for playing music, or sound effects. It uses channels, to keep track of audio sources.

# Properties:
* Mixer - the audio mixer that will be used for changing parameters and loading preferences
* RoundValue - if set to true, the manager will only save rounded values.
* SaveFilePreset - preset for the preferences file
* UserSavePath - path in the persistent data folder, where user preferences will be saved
* EditorUserSavePath - path in the persistent data folder, where user preferences will be saved for the editor

# Methods
* LoadSettings - loads user settings
* GetParameterFloat - returns float parameter value from the mixer
* ChangeParameterFloat - changes a specified float parameter in the mixer. If preview is set to true, changes won't be saved nor logged to console
* Play - plays audio clip in the specified channel
* Stop - stops audio clip in the specified channel
* Pause - pauses audio clip in the specified channel
* UnPause - resumes audio clip in the specified channel