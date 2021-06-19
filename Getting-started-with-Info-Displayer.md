# Introduction
Info Displayer is used for displaying values on screen at runtime. Most common use cases are displaying hardware information or player's position. In qASIC you can already use some built in scripts for displaying resolution, framerate, specs and version.

# Setup
You can simply create a displayer by going to _GameObject/qASIC/Displayer_. If you are using more than one, change the tag of the displayer and toggler. The created displayer already has a [Basic Displayer](https://github.com/DockFrankenstein/qASIC/wiki/Basic-Displayer) and a [Version Displayer](https://github.com/DockFrankenstein/qASIC/wiki/Version-Displayer). You can remove them if you want. In the [Info Displayer]() you can change what values are viewed and what tags they use.

# Built in
In qASIC there are two built in displayers: [Basic Displayer](https://github.com/DockFrankenstein/qASIC/wiki/Basic-Displayer) and [Version Displayer](https://github.com/DockFrankenstein/qASIC/wiki/Version-Displayer). The [Basic Displayer](https://github.com/DockFrankenstein/qASIC/wiki/Basic-Displayer) can display: framerate, resolution, fullscreen mode, CPU, GPU, Memory and OS. The [Version Displayer](https://github.com/DockFrankenstein/qASIC/wiki/Version-Displayer) displays: Unity's version, game's version and qASIC's version.

# Displaying your own values
By calling `InfoDisplayer.DisplayValue()` you can display your value to the displayer. You can also use the [DisplayerValueAssigner](https://github.com/DockFrankenstein/qASIC/wiki/Displayer-Value-Assigner) to customize the tag and visibility in the inspector.