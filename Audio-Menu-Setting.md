Script responsible for changing mixers parameter with a slider. It requires component 'Slider'. You need to attach this to a Gameobject with the slider, add PreviewValue(float value) to the OnValueChanged UnityEvent and add SetValue() to the PointerUp Event in the Event Trigger.

### Parameters:
* ParameterName - name of the parameter.

### Functions:
* PreviewValue(float value) - previews value in the audio manager.
* SetValue() - changes parameter in the audio manager from the slider.
* Initialize() - initializes Audio Menu Setting. This function is called on start.