# Overview
The goal of Milestone 4 is to add the final main world, Snow Mountain, to PepperTux. It’s known in SuperTux as Mountain Peak. This world is unique as it’s not an island, but it’s a mountain that the player has to climb up.

# Enemies
## Flying Spiky
Flying Spiky is a Flying Snowball with a Spiky hat. Flying Snowball and Spiky art was made by Grumbel and made for SuperTux

TODO: Make animations. I can do this as I have the xcf file for this that won't be put in the media repository due to everything in there having the license "CC-BY-SA-4.0" and this probably being GPL 2 or GPL 3 due to it being an edit of two enemies with their images that were made at the time where images in SuperTux didn't have a different license (or at least I don't think they did?)

<img width="64" height="64" alt="image" src="https://github.com/user-attachments/assets/995fd7e1-53d2-460a-ab17-db42cdf8a005" />

## Evil Penguin
Evil Penguin is a simple cannon replacement. It shoots metal balls from it’s mouth. It can be damaged by jumping on it. It looks like Penny but evil. The sprite is made by Grumbel and made for SuperTux.

TODO: Make animations and spritesheet (Just an idle image, shooting-metal-ball-at-tux image and a squished image)

TODO 2: Add metal ball to the game

<img width="95" height="74" alt="image" src="https://github.com/user-attachments/assets/1dc00bcb-11f0-434c-a7a9-65b27c0bee99" />

## Rusty Bomb
Rusty Bomb is from the SuperTux wiki. It's basically just a slower Old Bomb that's 3x3 tiles in size.

TODO: Make images and spritesheet, read Mr Rocket TODO for more information on how to do that.

TODO 2: Make explosion (could just be a larger version of the Mr Bomb explosion image)

## Metal Jumpy
Metal Jumpy is the old SuperTux Jumpy. It's unable to be killed, but it can be frozen. Art made by Grumbel and made for SuperTux.

<img width="47" height="54" alt="left-up" src="https://github.com/user-attachments/assets/26f7b226-5c83-4d64-b0ac-79678388654f" />

## Old Bomb
Old Bomb is the old SuperTux Bomb. It works the same as a blue bomb / Mr Bomb, but it takes less time to explode. Art made by Grumbel and made for SuperTux.

<img width="42" height="40" alt="center" src="https://github.com/user-attachments/assets/511ce335-b1eb-42e8-a27b-170c2e8429c8" />

## Mr Rocket
Mr Rocket works the same as a Kamikaze Snowball, but faster. Art made by ??? (I'm guessing either Stephen Groundwater or Wansti, check the first commit that includes the Mr Rocket enemy on the SuperTux repository to see why I think Wansti made it) and made for SuperTux

TODO: Remake Mr Rocket images. Once that is done, they need to be put into a spritesheet using a "Friday Night Funkin Spritesheet and XML generator" tool, because that's how all the spritesheets are made, since this uses the same spritesheet thing as FNF. This game has nothing to do with FNF except from that.

<img width="64" height="64" alt="image" src="https://github.com/user-attachments/assets/840d6a16-280e-4b32-a390-f348ccb4f7e1" />

## Metalblock
Metalblock works the same way as Iceblock did in extremely old Godot PepperTux (but not the more recent one) versions, by throwing ice (or metal) at Tux.

The image is a concept.

TODO: Make actual Metalblock sprite

<img width="64" height="64" alt="image" src="https://github.com/user-attachments/assets/133e34d3-6ff7-49ed-a339-f4ed6be645ff" />


# Music
This is the world with the most music.
- [x] Over The Blue Mountains (Made by FilipOK, made for PepperTux)
- [ ] Climbing To The Peak (Will be used as one of the songs before reaching the peak)
- [ ] Rocks Of Evil (Will be used as one of the songs before reaching the peak)
- [x] Peak Of The Mountains (Made by Vaesea, made for PepperTux) (Will be used as one of the songs after reaching the peak)
- [x] Snow Panic (Made by ZetaZero, made for OpenGameArt) (Will be used as one of the songs after reaching the peak (https://opengameart.org/content/snow-panic)
- [x] Snow 01 (Made by Fantasy Musica / Beau Buckley) (Will be used as one of the songs after reaching the peak)
- [x] Ice Level / Ice Music (Made by ZhayTee, made for SuperTux) (Will be used for a sky level, with a key placed at the end)
- [ ] Mountain River (Will be used for a water level, with a key placed at the end)
- [ ] Under The Peak (Will be used for a cave level, with a key placed at the end)
- [ ] The Mountain's Forest (Will be used for a level similar to Tree Fortress, with a key placed at the end)
- [ ] Lava On The Mountain (Will be used for a mountain level with lava, with a key placed at the end)
- [x] Nolok's Castle (Made by Vaesea, made for PepperTux)
- [ ] Factory (Updated) (Originally made by Wansti, originally made for SuperTux) (Will be remade if it isn't just not used / replaced) (Will be used for a factory level in the castle that makes bomb enemies)
- [x] Nolok Boss (Made by Vaesea, made for PepperTux) (Will be used for phase 1 of the Nolok Fight)
- [ ] Nolok Boss 2 (Will be used for phase 2 of the Nolok Fight)
- [x] Tux Victorious (Made by Wansti, made for SuperTux) (Will be used for the end of the fight)
- [ ] PepperTux Credits (Not the SuperTux credits song, it has to last until the end of the credits cutscene)

# Bosses
## Boss 2 / Penguin King (Miniboss)
Penguin King (or if you want to say the name for it's xcf file, Boss 2) is a big Evil Penguin that's blue and wears a Spiky helmet. It will be like Bowser from Super Mario Bros.

TODO: Create images and spritesheet. It can walk, jump, and shoot metal balls at Tux.

<img width="98" height="142" alt="image" src="https://github.com/user-attachments/assets/506eb6d2-d8bd-47c0-824b-c098b50719c1" />


## Nolok (Boss)
Nolok is the final boss. He works by throwing Bombs, Bouncing Snowballs and fireballs at the player. When the player reaches him and jumps on his head, he goes to a different side and does the same thing. It's also worth noting he's invincible while moving to the left or right and he can jump while staying in the position he's in. When he's down to 2 health, he finally makes things interesting by getting into a helicopter (helicopter sprites need to be made! I'm not just gonna use the 0.0.x one or the 0.7 one) and the player gets into a helicopter and it turns into a game of throwing bombs at the player and the player having to throw 15 fireballs at the helicopter using their helicopter to decrease Nolok's health by 1. When he's defeated, a cutscene will play of his helicopter being destroyed and going down to the ground, while Tux controls his helicopter to get to the castle to finally get Penny out of the castle. Once Tux and Penny are out of the castle, the credits start with Tux and Penny going back to Icy Island from Snow Mountain, visiting all the main worlds along the way, including Snow Mountain, Tropical Island's jungle, Tropical Island's beach, the Ghost Forest, Forest Island and Icy Island. Then, at the end, Tux and Penny have a picnic again, this time without Nolok.

That was a lot of words.

TODO: Make spritesheet

<img width="78" height="93" alt="image" src="https://github.com/user-attachments/assets/4977d04f-3dc0-4363-af64-d5523cba3367" />

Nolok image made by FilipOK

# Tiles
- Snow Mountain (Finished)
- Industrial (Finished)
- Industrial Unisolid (Finished)
- Nolok's Castle (Castle Background in SuperTux) (Finished)

# Worldmap Tiles
- Snow Mountain
- Crystals (I'm not sure these are in the game, but yes they are finished since they're from SuperTux)
- Rocks with snow on them
- Nolok Keys (Finished)
- Nolok's Castle (Only outside the castle, since it will be similar to the old Forest Castle

# Level Themes
- Snow Mountain
- Mountain Wall
- Cloudy Sky
- Front Of The Castle (Miniboss)
- Nolok's Castle
- Factory
- Top Of The Castle (Boss)
- Evening Sky (Boss Phase 2)

# SuperTux Images to use as inspiration
Everything here is made by Grumbel and made for SuperTux unless said otherwise.

<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/90fe9c74-5aa7-4ddf-b5ed-80888c6faedb" />

<img width="507" height="574" alt="tilemapmountain2" src="https://github.com/user-attachments/assets/91beb6a6-16cf-4b4d-9fcf-ed88a9c30c71" />

<img width="1280" height="800" alt="cave7" src="https://github.com/user-attachments/assets/c0084e4d-a23f-42a5-9658-0c3e36160462" />

<img width="1280" height="800" alt="icelavacave" src="https://github.com/user-attachments/assets/a0cf3aa8-cc29-4dda-85af-f6a62d30e13d" />
