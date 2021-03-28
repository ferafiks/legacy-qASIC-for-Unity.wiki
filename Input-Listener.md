Input Listener is responsible for getting a keycode pressed by the user. It is used for assigning binding in the settings and console.

### Events:
* onInputRecived - UnityEvent that is triggered, when it registers a KeyCode that isn't KeyCode.None.

### Functions:
* StartListening(bool stopOnKeyPressm bool destroy) - starts listening.
* StopListening() - stops listening.