# Milestone 1 Design Document
## Main Things
- It should look and feel similar to SuperTux Milestone 1.
- There should be 27 levels for the main world, Icy island.
- There should be a worldmap (Added, thanks to AnatolyStev)

## Actions
Tux should be able to...
- Walk
- Run
- Jump
- Duck
- Have an animation where he looks to the left when going to the right if the player presses left while going to the right. This should also work for the opposite direction.

## Levels
There should be 27 levels for the main world, Icy Island. A plan is in assets/data of the game, however, levels that don't have a specific theme or use another level's theme can be replaced with a new level if one is made.

## Objects
There should be enemies, bonus blocks, brick blocks and distros. Worldmap objects should include a rock, two different level dots and Tux. Tux is also part of the list of level objects, but that one is in the creatures tileset.

## Checkpoints
Checkpoints should be added, but they'll be invisible.

## Enemies
There should be every enemy from SuperTux Milestone 1.

## Bosses
There should be no bosses yet, but here's a Nolok. He'll be a boss later, but not for Icy Island. Instead, he'll be a boss for World 4, Snow Mountain. Notice how I said "a boss" and not "the boss". That's intentional. There won't be minibosses for other worlds, just Snow Mountain. But that's enough about World 4, it's not even being added in Milestone 1!

<img width="70" height="126" alt="nolok" src="https://github.com/user-attachments/assets/7df1ac96-1fac-4323-b104-3d4074073293" />

![ezgif com-animated-gif-maker](https://github.com/user-attachments/assets/56fc32bc-29f3-4de1-9702-b18126378b81)

## Music
- [ ] SuperTux Theme (Milestone 1) (Made by Wansti, made for SuperTux, not added yet)
- [x] Salcon (Mod) (Made by Mystical, made for modarchive?)
- [x] Mortimer's Chipdisko (Made by Mortimer Twang, made for modarchive?)
- [x] The Cave (Milestone 1) (Made by Wansti, made for SuperTux)
- [x] The Fortress (Milestone 1) (Made by Wansti, made for SuperTux)
- [x] Fortress 2 (Unused Milestone 1 Song) (Made by Wansti, made for SuperTux)

## Animated Tiles
Right now, animated tiles are added by being in object layers. I see no other way to do this.

## Tiles
There should be every tile (except Waterfall tiles) from Milestone 1. There are also some extra tiles, like larger block tiles (the one that looks like chocolate) and tree tiles. These should only be used for bonus levels.

## Worldmap
The worldmap, which has been added by AnatolyStev, should be similar to RPGs, where there's free movement, however, you need to beat all levels in a section to get to a "hard level" and you need to beat the hard level to get to a new section.

TODO: Are afterHardLevel rocks even needed? I'm pretty sure the rocks could all be the same just with different sections since hard levels are already placed in a different section than normal levels.

## No Slope Tiles
Unfortunately, due to the way HaxeFlixel works, adding slope tiles would likely be difficult and not worth it due to the quite terrible slope physics shown in the FlxTilemapExt demo. (player goes too fast when on slopes) Milestone 1 of SuperTux didn't have slopes either.

## Images from the SuperTux Media Repository that could be used as inspiration
All images here are made by Grumbel and made for SuperTux unless said otherwise.

![graphictest2](https://github.com/user-attachments/assets/a3b3e5db-4b20-475d-819b-f1ca17195a9b)

<img width="1200" height="900" alt="supertux-olpc" src="https://github.com/user-attachments/assets/7aa51066-6728-437a-a815-e718325e652b" />

<img width="640" height="480" alt="startscreen" src="https://github.com/user-attachments/assets/e20a5500-8c25-494f-988e-1e000b8549a3" />