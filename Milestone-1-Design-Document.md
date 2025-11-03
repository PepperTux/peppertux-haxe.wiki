# Milestone 1 Design Document
## Main Things
- It should look and feel similar to SuperTux Milestone 1.
- There should be 27 levels for the main world, Icy island.
- There should be a worldmap (Added, thanks to AnatolyStev)

## Actions
Tux should be able to...
- Run
- Jump
- Duck
- Have an animation where he looks to the left when going to the right if the player presses left while going to the right. This should also work for the opposite.

## Levels
There should be 27 levels for the main world, Icy Island. A plan is in assets/data of the game, however, levels that don't have a specific theme or use another level's theme can be replaced with a new level if one is made.

## Objects
There should be enemies, bonus blocks, brick blocks and distros. Worldmap objects should include a rock, two different level dots and Tux. Tux is also part of the list of level objects, but that one is in the creatures tileset.

## Enemies
There should be every enemy from SuperTux Milestone 1.

## Bosses
There should be no bosses yet, but here's a Nolok. He'll be a boss later, but not for Icy Island. Instead, he'll be a boss for World 4, Snow Mountain. Notice how I said "a boss" and not "the boss". That's intentional. There won't be minibosses for other worlds, just Snow Mountain. But that's enough about World 4, it's not even being added in Milestone 1!

<img width="70" height="126" alt="nolok" src="https://github.com/user-attachments/assets/7df1ac96-1fac-4323-b104-3d4074073293" />

![ezgif com-animated-gif-maker](https://github.com/user-attachments/assets/56fc32bc-29f3-4de1-9702-b18126378b81)


## Animated Tiles
Right now, animated tiles are added by being in object layers. I see no other way to do this.

## Tiles
There should be every tile (except Waterfall tiles) from Milestone 1. There are also some extra tiles, like larger block tiles (the one that looks like chocolate) and tree tiles. These should only be used for bonus levels.

## Worldmap
The worldmap, which has been added by AnatolyStev, should be similar to RPGs, where there's free movement, however, you need to beat all levels in a section to get to a "hard level" and you need to beat the hard level to get to a new section.

TODO: Are afterHardLevel rocks even needed? I'm pretty sure the rocks could all be the same just with different sections since hard levels are already placed in a different section than normal levels.

## No Slope Tiles
Unfortunately, due to the way HaxeFlixel works, adding slope tiles would likely be difficult and not worth it due to the quite terrible slope physics shown in the FlxTilemapExt demo. (player goes too fast when on slopes) Milestone 1 of SuperTux didn't have slopes either.