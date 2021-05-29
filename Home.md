<p align="center">
  <img src="https://github.com/DockFrankenstein/qASIC/blob/main/qASIC/Sprites/qASIC%20banner%20background.png">
</p>


### Introduction
qASIC is a simple set of tools that help you make games quicker. It's a great tool for prototyping or just game development. With such features as the console you can easily fix errors at runtime or debug faster.

### qASIC features:
* [Console](https://github.com/DockFrankenstein/qASIC/wiki/Getting-started-with-Game-Console)
* [Options](https://github.com/DockFrankenstein/qASIC/wiki/Getting-started-with-Options)
* [Audio manager](https://github.com/DockFrankenstein/qASIC/wiki/Audio-Manager)
* [Input manager](https://github.com/DockFrankenstein/qASIC/wiki/Getting-started-with-Input-Manager)
* [File Manager](https://github.com/DockFrankenstein/qASIC/wiki/File-Manager)
* [Custom Config Serialization](https://github.com/DockFrankenstein/qASIC/wiki/Config-Controller)
* [Info displayer](https://github.com/DockFrankenstein/qASIC/wiki/Getting-started-with-Info-Displayer)
* [Toggler](https://github.com/DockFrankenstein/qASIC/wiki/Getting-started-with-Toggler)

### [Console](https://github.com/DockFrankenstein/qASIC/wiki/Getting-started-with-Game-Console)
The qASIC Game Console has been one of the first features ever created in qASIC. It is a powerful tool for ensuring your game runs properly and to debug, or fix certain issues on the spot. Everything is handled in the GameConsoleController, but to be able to visualize the results, you need to use GameConsoleInterface. You can write your own commands or use one of the built in ones.

### [Options](https://github.com/DockFrankenstein/qASIC/wiki/Getting-started-with-Options)
Settings menus in unity have been one of the most messy parts of every game. A giant list of random functions isn't the cleanest solution. In qASIC you can use the Options System for simple and quick settings in your game. Instead of the aforementioned giant list, qASIC uses a reflection based tag system. You can easily add a component to a toggle and assign a setting. There are some built in options like fullscreen, or resolution. You can add your own settings, or your own Menu scripts depending on your game. Even without a menu, you can use `changeoption` in the console.

### [Audio Management](https://github.com/DockFrankenstein/qASIC/wiki/Audio-Manager)
For many games, you want to have one place for your music or sound effects that will be heard globally. The Audio Manager creates an organized group of audio listeners which you can easily control from any script. For now it is a fairly simple system, but in the future there are some bigger plans for it such as: pausing all sounds (fe. for a pause menu), animations, getting sources and a more refined control.

### [Input Managment](https://github.com/DockFrankenstein/qASIC/wiki/Getting-started-with-Input-Manager)
It's based on top of unity's legacy input system and it will only work with it. It let's you create custom configurations and add remappable buttons to your menus. It's very fast and simple for adding accessibility support to your games. It's better to let users decide their preferences for which buttons to press, especially if they are using different keyboards with different layouts.

### [File Managment](https://github.com/DockFrankenstein/qASIC/wiki/File-Manager)
Saving files is quite difficult in Unity. You can use Player Prefs, but for a long term solution you will have to use serialization. Instead of wasting time on writing your own File Manager you can use the built in qASIC one. It supports Saving and loading files in Binary, JSON and FileWriter. There is also a custom [Config serialization](https://github.com/DockFrankenstein/qASIC/wiki/Config-Controller) which is more useful for multiplayer games, or preference saving. There are even more specialized methods such as `DeleteFolder` which deletes a directory with it's items.

### [Info Displayer](https://github.com/DockFrankenstein/qASIC/wiki/Getting-started-with-Info-Displayer)
For quickly identifying simple problems (such as user using outdated hardware or using the wrong version) or testing performance, Info Displayer can be used for viewing system and app data. There is a built in [Basic Displayer](https://github.com/DockFrankenstein/qASIC/wiki/Basic-Displayer) for hardware and a [Version Displayer](https://github.com/DockFrankenstein/qASIC/wiki/Version-Displayer). You can also display your own data, by calling `DisplayValue`.

### [Toggler](https://github.com/DockFrankenstein/qASIC/wiki/Getting-started-with-Toggler)
The Toggler is a more open solution for toggling objects. It is used by the Game Console and for the Info Displayer, to not limit you to a single Input System. You can also add an option to toggle UI, by adding it to your canvas. You can [make your own](https://github.com/DockFrankenstein/qASIC/wiki/Making-your-own-Toggler) or use one of the [built in ones](https://github.com/DockFrankenstein/qASIC/wiki/Toggler). It also supports [simple singletons and static Game Objects](https://github.com/DockFrankenstein/qASIC/wiki/Static-Toggler), if you want to keep something between scenes.

### Other
qASIC isn't only a set of simple systems, but also tools. Things such as [extended Unity Events](https://github.com/DockFrankenstein/qASIC/wiki/Unity-Events) and better [vector string conversion](https://github.com/DockFrankenstein/qASIC/wiki/Vector-String-Conversion) come useful every day. Instead of writing new code, you can use the built in tools.