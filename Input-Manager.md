Input Manager is the main class responsible for the custom input management.

### Functions:
* SaveKeys() - saves user preferences in the specified path.
* LoadUserKeys() - loads user preferences in the specified path.
* GetInputDown(string keyName) - returns true, if user has pressed the specified key down.
* GetInput(string keyName) - returns true, if user has pressed the specified key.
* GetInputUp(string keyName) - returns true, if user has pressed the specified key up.
* ChangeInput(string keyName, KeyCode newKey) - binds new KeyCode to the specified key.
* GetAxis(string positive, string negative) - returns axis of the two specified keys.