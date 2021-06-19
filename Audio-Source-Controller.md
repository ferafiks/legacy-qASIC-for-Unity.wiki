# Introduction
The Audio Source Controller is used for controlling audio sources independent of [the Audio Manager](https://github.com/DockFrankenstein/qASIC/wiki/Audio-Manager). They can be used for globally controlling audio in the scene. This is useful in pause menus, that can stop playback when they're active.

# Actions
* OnStopAll - once invoked, every tracked audio source will stop
* OnPauseAll - once invoked, every tracked audio source will pause
* OnUnPauseAll - once invoked, every tracked audio source will unpause

# Properties
* Target - targeted audio source