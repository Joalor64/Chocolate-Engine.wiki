# Polymod Tutorial

## Creating the Mod Folder

Create a folder in the `mods` folder and rename it to whatever you want.

Doing this manually is not a problem, but it would be faster if you copy-and-pasted the Template in the `mods` folder.

![](https://github.com/Joalor64GH/Chocolate-Engine/blob/master/art/polymodtutorial/polymods1.png?raw=true)
![](https://github.com/Joalor64GH/Chocolate-Engine/blob/master/art/polymodtutorial/polymods2.png?raw=true)

## In-Game Mod Info

The information for the mod is stored in two files. Those two files are `_polymod_icon.png` and `_polymod_meta.json`.

### `_polymod_meta.json`

In [`_polymod_meta.json`](https://github.com/Joalor64GH/Chocolate-Engine/blob/master/example_mods/Template/_polymod_meta.json), you can define the mod name, the name of the author, etc.:

Example:<br>![example](https://github.com/Joalor64GH/Chocolate-Engine/blob/master/art/polymodtutorial/polymods3.png?raw=true)

### `_polymod_icon.png`
Now, about [`_polymod_icon.png`](https://github.com/Joalor64GH/Chocolate-Engine/blob/master/example_mods/Template/_polymod_icon.png), it's just a simple `.png` icon for the mod. Just keep in mind that **whatever image it is, it will always be squished into a** `150 by 150` **resolution**. So a `1:1` aspect ratio is recommended for your image.

When you're done with that, you're basically good to go!

## Quick Example
Here's an example mod by [Master Eric](https://twitter.com/EliteMasterEric) » [here](https://github.com/EnigmaEngine/ModCore-Tricky-Mod) «