# Introduction
So, you want to add things to PepperTux but you don't know how? Here's how to do it.

## Code
If you know how to make a game in HaxeFlixel, you know how to do this. Just put it in the correct folder, or if you're not sure, tell me and if it's a pull request you're trying to make, I could put the code in the correct folder on your pull request.

## Tiles
Tiles go into the normalTiles image. A version of that image but more clean and easy to find things in would be appreciated, but if it will break levels, fix the levels before making the pull request. It's best not to change the width of the image at all, as that's what breaks it.

## XML Spritesheets
Spritesheets need an xml file. I use a Friday Night Funkin' Spritesheet and XML generator for this. Here are the options I use and recommend using.

<img width="660" height="593" alt="image" src="https://github.com/user-attachments/assets/30353c9b-07c6-4be1-9637-6b66bae72aa2" />

Here's the link to the tool, it should have a Pico icon when you use it: https://gamebanana.com/tools/7136

If you use linux, use this version: https://uncertainprod.github.io/FNF-Spritesheet-XML-generator-Web/

If you don't know how to use the tool or you don't want to use it, tell me, send me the images and I can put them in a spritesheet. There should be an in-game menu for making spritesheets, but I'm not gonna work on that. If someone else wants to, that would be appreciated.

Also, make sure your images are the same size.

## Music
Make it an .ogg file and put it in the music folder.

I recommend using Airfont 340, but you can use another soundfont, like a SuperTux soundfont for example (Airfont 340 was used for SuperTux too), as long as it sounds sort of SuperTux-like, whether that be Milestone 2 or Milestone 1.

https://musical-artifacts.com/artifacts/633

If you want to make it sound Milestone 1-like, there's also a few instruments in the files with the .mod extension that, as far as I know, have never appeared in a SuperTux soundfont. You can find most of them uploaded here: https://github.com/PepperTux/stm1-samples

## Levels
Download the latest version of Tiled, then download the source code of PepperTux. You need to be able to compile the game to test your level. Then, open base.tmx, make your level, make sure you put a goal above the level (it will automatically extend so the player can reach it) in the "Level" object layer and make sure you put solid squares in the "Solid" object layer so Tux doesn't immediately fall when playing. Also, make sure you use copies of the objects at the top of the level and remove the ones on top of the level once you're finished with the level. Then, save your level. It has to have a .tmx extension at the end of it otherwise it won't work. Make sure you deleted the text! Then, add the level to the worldmap by either adding a new level dot or by replacing an old one's level path (it has to be the full path, so assets/data/levels/newlevel.tmx). Then, test your level, make sure the Jumpys aren't Snowballs. Once you're done and once you've confirmed the player can win in the level, you can put it in a pull request and if it's not extremely unfinished or extremely bad, it can be approved and added.

If you know how to make ReTux levels, you also probably know how to make PepperTux levels.

Some useful Tiled stuff is here:

https://doc.mapeditor.org/en/stable/manual/introduction/

https://www.youtube.com/watch?v=ZwaomOYGuYo (This looks like it's more for an rpg, but you can still use it for levels and worldmaps)

## Worldmaps
Unfortunately, to add new worldmaps, the code would need to be edited, but it's the same as making a level, just with different objects. Level objects will not work with worldmaps and worldmap objects will not work with levels.