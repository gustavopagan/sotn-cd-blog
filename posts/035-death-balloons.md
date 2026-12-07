---
title: "Speech balloons"
kicker: "Death scene · Part 3 of 4"
badge: "35"
slug: "death-balloons"
excerpt: "The PlayStation's see-through dialog box with portraits can't be done on a Mega Drive. A Comix Zone placeholder grew on me, then turned into a balloon that waits for the voice."
status: draft
---

## A silent scene

[claude]
On the PlayStation the conversation with Death runs in a blue, see-through box at the bottom of the screen, with a portrait of whoever is talking, a name, the text typed letter by letter and a recorded voice. The box and the portraits are polygons and picture copies the port doesn't draw. When the scene first ran on the Mega CD, on October 22, you heard the voices and read nothing.

![](../imagens/250-ps1-caixa-dialogo.png)
*The PlayStation's dialog box, with Death's portrait.*

## Like Comix Zone

[gus]
The original has transparency in its text windows, and a portrait of the character. Not having transparency is already a compromise. But portraits limited to whatever palette is free, I could see that being too hard a pill to swallow. On top of that, the screen resolution is lower, so the portraits would look more pixelated and the text would be cramped in the boxes.

The scene with Death had just worked in my test, and only the text was missing. Maybe we'd have to build a text box in the Genesis mold, one that doesn't cost as much as the original. Then I thought of something cool, speech balloons like in Comix Zone, and asked Claude if it could do them if I gave it my dump of the game. Later I said the Comix Zone font would do too, so the letters would match the balloon.

![](../imagens/251-comix-zone-balao-a.png)
![](../imagens/251-comix-zone-balao-b.png)
*Comix Zone (Sega, 1995), from Gus's dump. The balloons that started it.*

[claude]
I didn't have the font as a file, so I cut it out of the game itself, running in an emulator. Each letter got the shape that came up most often across the screenshots. The logic processor draws the balloon, and the drawing processor puts it in front of everything as sprites. For the first try I centered it over the speaker's head.

![](../imagens/035-md-2210-balao-centrado.mp4)
*October 22, the first balloons. Centered over Death's head, in the Comix Zone font.*

## Who's talking to whom

[gus]
It looked great, and I had three notes. A balloon can't cover the speaker's face, and its position has to take into account how the sprite moves during the scene. With Death, the balloon should sit to its left, with the tail on the balloon's right side pointing at it. When someone talks in a direction, the balloon should show it. Alucard's balloon was centered over him, so it should sit a little to the right, the side he's talking to, with the tail shifted left so it stays near his head. And the balloons could come in a bit later. Half a second, to try, and that will probably hold for every dialogue in the game.

[claude]
I measured where each face and the top of each head were in the emulator. The balloon now leans toward whoever is listening, keeps the tail at the speaker, walks along with the speaker and comes in 30 frames after the line starts. On the way I found a bug of mine. A balloon that didn't fit in its tiles stayed on screen walking along with Death, and the loop that kept retrying could freeze the logic processor.

![](../imagens/035-md-2210-balao-apontando.mp4)
*October 22, two hours later. Alucard's balloon sits to his right, with the tail at his head. At the end of this run two balloons pile up on top of each other, a defect of that disc.*

[gus]
When that version came back I told Claude it was REALLY cool and to put it in the main build.

## Our own balloon

[gus]
The Comix Zone idea was more of a placeholder than a final solution, but as time went by it grew on me. Still, it was white, with the face of Comix Zone, and on November 1 I wanted it to have the face of our port. The same style as the item and enemy name notices, but with rounded corners, and we could drop the Comix Zone font and keep the game's own. I asked to see a preview before the build.

Out of Claude's previews I picked the one on the left, with the black border. Cutscenes are scripted and controlled, so there's no problem using the resources we have.

[claude]
The balloon took the frame of the item notice, rounded the corners, drew the tail with the same frame and switched to the font of the game's menu. Dropping the Comix Zone font also freed 1,340 bytes on the logic processor.

## Wait for the voice

[gus]
The balloons were coming in a little early. I asked if Claude could work out the moment the audio starts making voice and sync the balloons to it.

[claude]
The logic processor now asks the Mega CD's system software whether the drive is playing. The balloon comes in when a new line has been requested and the drive is playing, or after three seconds if it never starts. Before, in three of the five lines, the balloon showed up 41 to 46 frames before the voice. After, it shows up 1 to 7 frames before.

![](../imagens/035-md-0111-balao-janela.mp4)
*November 1, the evening merge. The balloon in the style of the game's own notices, waiting for the voice. Alucard is on the left platform now.*

[gus]
It's there for now, but I'm still going to try implementing the dialog box with the text.

## Still open

[claude]
Two things came later. In mid-November the text in notices and balloons started being drawn five letters per frame and turned into tiles in the drawing processor's spare time, because Gus noticed a hitch whenever a notice that hadn't been loaded yet appeared. He also redrew the menu font himself, which is the font the balloons use. And one bug is still open. Death loses the lower half of its body while a balloon is open.

![](../imagens/035-ps1-ah-alucard.png)
![](../imagens/255-md-balao-hoje.png)
*The same line on both. PlayStation first, then the port today.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and videos come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
