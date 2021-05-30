# Introduction
Audio Menu Setting is used for changing mixer parameters in game.

# Setup
Attach component to a slider and add an [Event Trigger](https://docs.unity3d.com/2018.3/Documentation/ScriptReference/EventSystems.EventTrigger). In the slider add `PreviewValue` to `OnValueChanged` event. Then in the Event Trigger add `SetValue` to `PointerUp` event. You cannot add `SetValue` to `OnValueChanged`, because then the game will keep saving and logging every frame the slider is changed.

# Properties:
* ParameterName - name of the parameter

# Methods:
* PreviewValue - previews value in the [Audio Manager](https://github.com/DockFrankenstein/qASIC/wiki/Audio-Manager)
* SetValue - changes value in the [Audio Manager](https://github.com/DockFrankenstein/qASIC/wiki/Audio-Manager)
* Initialize - initializes Audio Menu Setting. This function is called on start