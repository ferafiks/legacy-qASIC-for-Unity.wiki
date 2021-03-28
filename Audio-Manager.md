Audio Manager can be used for playing music or sound effects in fe. 2d game. It works tag based, where you can only play one sound with the same tag.

### Parameters:
* Mixer - the audio mixer that will be used for changing parameters and loading them
* RoundValue - if set to true, the manager will only saved rounded values.
* SaveFilePreset - preset for the audio save file (read more on config controller)
* UserSavePath - path in the persistent data path, where users settings will be saved to
* EditorUserSavePath - user save path that will be used in the editor.

### Static functions
* LoadSettings() - loads user settings. This function will be called at start
* GetParameterFloat(string name, out float value) - gets a parameter out of the mixer.
* ChangeParameterFloat(string name, float value, bool preview) - changes mixers parameter. If preview is set to true, the result will be saved and logged to console. This can be used in the settings to preview sliders
* Play(string channelName, AudioData data) - plays sound in the specified channel
* Stop(string channelName) - stops clip playback in the specified channel
* Pause(string channelName) - pauses clip in the specified channel
* UnPause(string channelName) - resumes clip playback in the specified channel