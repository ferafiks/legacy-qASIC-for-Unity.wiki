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
* GetFloat - returns float parameter value from the mixer
* SetFloat - changes a specified float parameter in the mixer. If preview is set to true, changes won't be saved nor logged to console
* Play - plays audio clip in the specified channel
* Stop - stops audio clip in the specified channel
* StopAll - stops all audio clips
* Pause - pauses audio clip in the specified channel
* PauseAll - pauses all audio clips
* UnPause - resumes audio clip in the specified channel
* UnPauseAll - resumes all audio clips