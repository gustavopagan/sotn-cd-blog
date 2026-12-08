---
title: "A coffin on film"
kicker: "A coffin on film"
badge: "4"
slug: "a-coffin-on-film"
excerpt: "The save room gets one palette for all 54 of them, the 3D crystal and coffin become a movie streamed from the CD, and the dialog boxes learn to save on the Mega CD's own memories."
status: published
---

[claude]
On the PlayStation, saving the game is a small 3D show. A crystal spins, explodes, and assembles a coffin around Alucard. The Mega Drive has no polygons, so everything in this room had to be solved some other way.

## The room

[gus]
Every save room in the castle should have the same palette available, so we could tune it once and have all of them look good. Nobody else ever shows up in there, only Alucard, his familiars and his weapons, so all the palettes are free for the room to use. I also asked Claude to put the VDP's shadow mode to work on the background layer.

The carpet still looked strange, so I asked for a page where every color index had a slider with a live preview, then a pencil to paint any tile with its own palette line, and a stamp to copy tiles around. I painted 22 tiles around the carpet myself and approved the room.

> "It looks great! We have the room, approved."
>
> (Translated from Portuguese.)

[claude]
All 54 save rooms load the same graphics from the same file, so one approved room is 54 approved rooms. The editor he asked for that night became the project's standard tool for painting scenery.

![](../imagens/t04-sala-parada-ps1.mp4)
![](../imagens/t04-sala-parada-mcd.mp4)
*Alucard on the carpet, with the crystal spinning behind him. PlayStation on the left, Mega CD on the right.*

## On film

[gus]
I wanted the coffin to work, even if it wasn't really 3D.

> "I want it to look really pretty, with a decent fps and an acceptable texture. The way it is, it looks really bad."
>
> (Translated from Portuguese.)

[claude]
From the moment the crystal explodes, the PlayStation plays the same sequence every time. Nothing the player does changes it. So I proposed rendering the PlayStation's own polygons on the PC, frame by frame, and streaming them from the disc as a movie.

[gus]
FMV was part of what made the Mega CD new, and using it as a graphic resource in the 3D parts fits the project really well. Claude also tried drawing the crystal live on the sub CPU, and I rejected it. The exaggerated sharpness of the PlayStation's 3D doesn't match the Mega CD's look, and the motion blur of FMV has a charm that belongs to its time.

[claude]
A movie is flat, and the coffin isn't. While it spins as a white wireframe, some of its edges pass behind Alucard. So the movie is drawn in layers. What sits behind him goes on a background plane with the room, and what sits in front goes into sprites.

Speed was the other fight. The drive kept stopping to seek, and each stop cost about 22 frames. After the reader and the tile budget were reworked, the explosion and the assembly went from 9.9 to 11.9 new pictures per second, and the end of the sequence from 5.3 to 9.8. The PlayStation still draws more. It also needs a GPU to do it.

![](../imagens/t04-save-completo-ps1.mp4)
![](../imagens/t04-save-completo-mcd.mp4)
*A full save, lined up on the confirm button. The crystal grows, explodes, the coffin assembles, "Data saved." comes up and the coffin opens. PlayStation on the left, Mega CD on the right, which reaches "Data saved." a little earlier.*

## Boxes and memories

[gus]
The save room was still using the old dialog box design.

> "I want the dialog boxes to have the same position and behavior as on the PS1, and the design based on the flourishes of the pause menu."
>
> (Translated from Portuguese.)

I wanted them in the colors of Alucard's palette, like the item notifications and the enemy names, and I made a mockup. Once the boxes were approved, I asked to swap the PlayStation's memory card slots for the Mega CD's own memories, the internal one and the RAM cartridge, with the BIOS icons. I edited the smaller icons myself.

[claude]
The flow and the rectangles come from the decompilation. A converter builds every box from the flourishes in his Aseprite file, so a change to his drawing is a change to the game. The first version cost too much on two lines, 12 sprites and 336 pixels where the Mega Drive shows 256. Gus agreed to make the box 2 pixels taller, the converter stretched the straight part of the frame, and the worst line dropped to 9 sprites and 184 pixels.

The cartridge needed a real file system, written in assembly on the sub CPU. Its first directory came out named "SOTNYAVE00", because the encoder was using its own output as scratch paper. That one is in the test suite now.

![](../imagens/t04-pergunta-e-memoria-ps1.mp4)
![](../imagens/t04-pergunta-e-memoria-mcd.mp4)
*Pressing up at the crystal. The PlayStation asks "Overwrite data?", the Mega CD asks where to save, internal memory or RAM cartridge. PlayStation on the left, Mega CD on the right.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The videos are captures of the port's current version and of the PlayStation original at the same spot, PlayStation first. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
