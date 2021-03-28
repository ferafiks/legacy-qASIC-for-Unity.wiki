Input Assign is a class for rebinding keys in the settings menu of your game. You can find an example in the Options Example scene. You need to call StartListening() on a button and you need to assign the input listener.

### Parameters:
* KeyName - name of the key.
* keyText - optional TMPro Text that will display the specified key.
* Listiner - InputListiner that will listen for key input. You can just add it onto the same Gameobject as the InputAssign.
* OnStartListening - UnityEvent that is triggered, when the listener will start listening for the key.
* OnAssign - UnityEvent that is triggered, when the key is assigned.

### Functions:
* StartListening() - enables key listening
* Assign(KeyCode key) - assigns KeyCode to specified key.