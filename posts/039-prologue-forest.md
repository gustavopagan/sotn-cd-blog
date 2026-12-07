---
title: "Trees in front"
kicker: "Front · Prologue forest"
badge: "39"
slug: "prologue-forest"
excerpt: "Gus asked for the big trees and the birds of the prologue's run. The trees didn't fit as sprites or as a plane, the birds turned out to be owls, and in the end the crowns were retouched by his own hand."
status: draft
---

## Trees and birds

[gus]
In the original, Alucard's run through the forest in the prologue has big trees passing in front of him and birds flying around. Ours had neither. So I asked Claude to try.

> "Trees in the foreground and birds flying during the run in the intro. Let's try to implement that in the Mega CD version."
>
> (Translated from Portuguese.)

[claude]
The birds are two owls, with eight falling leaves. The trees come in two layers that move faster than the camera, at 1.75 and 1.25 times its speed. An earlier decision had left them out of the port, because they didn't fit as sprites or in a plane.

He also asked for this post to be all mine. He ended up taking part, so it has two voices after all.

![](../imagens/039-ps1-arvore.png)
![](../imagens/039-ps1-coruja.png)
*The PlayStation's pieces, read from Gus's disc. One of the big trees and one pose of the owl, on the magenta of the sprite sheet.*

## The plan

[claude]
The Mega Drive has two background planes, and each line of each plane can scroll by its own amount. So the front layer of trees went into the planes, scrolled line by line, with the foot of each trunk in the back plane. The trunks of the farther layer became sprites. Before any code, I sent Gus a preview made by the converter alone.

![](../imagens/039-previa-ps1.png)
![](../imagens/039-previa-md.png)
*The preview, cut to one screen's width. First the PlayStation's trees simulated over the port's scenery, then the sketch of the plan for the Mega CD.*

The first build had trees and several problems, all mine. The bank of the moat showed up under the ground, because some lines of the room that looked empty were black and opaque. The farther trunks came out pure black, because the darker tone I used rounded every color to zero. A change in the converter didn't trigger a new conversion. The drawing processor got 18 points busier, which I brought down to 9. And the last frames of the trees skipped twice, because I restored all the scroll lines in a single frame. I spread that over several.

![](../imagens/039-if01-fosso-q2050.png)
*The first version, November 20. The bank of the moat, in blue, under the ground.*

![](../imagens/039-if01-primeira-versao.mp4)
*The first version in motion, November 20.*

![](../imagens/039-if03-arvores.mp4)
*The trees fixed, November 20. The build of Gus's first test.*

[gus]
The first test passed, and I told Claude to go on with the rest of the scene.

## Two owls

[claude]
The owls' logic on the PlayStation runs every frame. On the port it runs once, during the build, and becomes a table, one entry for every 6 pixels of camera movement. My first try kept every owl drawing in video memory, which took 206 tiles and forced the forest to merge 156 of its own. So each owl got a fixed slot instead, 22 tiles for one and 12 for the other, and a new drawing only goes up when it fits whole in the time between frames.

With the room's palette the owls came out green. They ended up in the fixed colors of Alucard's palette line.

![](../imagens/039-coruja-paleta-sala.png)
![](../imagens/039-coruja-paleta-alucard.png)
*One pose of the owl, enlarged. First in the room's palette, then in Alucard's line.*

[gus]
The owls passed my test, so I told Claude to go on with the sound.

[claude]
The same build-time simulation marks the frames where the branch creaks and the wings flap, and the logic processor plays those sounds by camera position. The sound bank of that group of rooms had no space to spare, so both went in short and at half rate. I made one mistake there. The sounds were also going into the bank of the first room's group and pushing out the slam of the door. They now go only where the forest is. Against a disc without them, all 13 come in on the frame after their event.

![](../imagens/039-if04b-corujas-som.mp4)
*The owls, the leaves and the two sounds, November 21.*

## The straight edge

[gus]
One thing was still open from the first part, the straight edge where the crowns stop before the bridge. I asked for a checkerboard.

> "Let's solve that pending item. Make a checkered gradation that gets sparser and sparser until it hides the straight edge, to try to blend it with the scenery."
>
> (Translated from Portuguese.)

[claude]
Six columns after the last tree now fade out with an ordered dither of falling density. My first try made the room merge 22 tiles, because I had reserved more space for the bridge than it uses. Counted exactly, the bridge needed 124 of the 219 tiles I had set aside. That gave back 95, and nothing had to merge.

![](../imagens/039-gradacao-zoom.png)
*The top of the screen where the trees end, enlarged three times. The crowns dissolve into the checkerboard.*

![](../imagens/039-if05-gradacao.mp4)
*The run with the gradation, November 21.*

[gus]
That same night I asked Claude to remind me to retouch the tree sprites by hand later, to smooth out the crowns.

## Is it the drawing

[gus]
The next day I looked at the preview. The crown itself looked fine, but there were pieces of crown loose from it, and a magenta background behind it. I asked for the whole scene in LibreSprite, in layers, to understand exactly what was going on.

Then I compared it with the tree sheet Claude had sent me before, and it looked to me like the assembly in the game was scrambled. I asked Claude to build the original layer by layer on a contrasting background, to see how the trees and crowns fit together.

[claude]
The pink was a guide color in the file I had sent for retouching. The loose pieces were the fringe, a 128-pixel band of back crowns. And he was right about the assembly. Built from the game's own tables, the PlayStation keeps each back crown on its own trunk. In the port, the band of back crowns scrolled at 1.75 times the camera and the back trunks at 1.25, so they slid apart. Putting each back crown whole on its trunk, in sprites, takes 280 to 368 pixels per line. The limit is 256.

![](../imagens/039-montagem-ps1.png)
![](../imagens/039-montagem-md.png)
*The same frame of the run, on a contrasting blue. First the PlayStation's two layers of trees, built from the game's tables. Then the port's trees alone, at the time.*

[gus]
> "I'm not going to retouch it, then. It's an assembly problem."
>
> (Translated from Portuguese.)

## A new assembly

[claude]
I offered two ways out and recommended the first. Keep the leafy edge only on the front crown, and pin a narrow foot of crown to each back trunk. Gus went with it. A simulation showed that the black strip at the top left a straight cut across the pines, so the strip went and the front crown came in whole. The back crown, in sprites, started at 64 pixels and was over the line limit. At 48 it fit, and I had to make it taper downward, because my first version was a rectangle. The drawing processor went from 42.0% to 45.7% of a frame, and nothing was dropped.

![](../imagens/039-if06-d794.mp4)
*The new assembly, November 21. Whole front crowns, a narrow crown on each back trunk.*

[gus]
The test passed, with a question. Why couldn't the back trees have the whole crown? Could we copy the crown of the front trees onto them? It looked a bit empty.

[claude]
Three speeds share those lines, background, back trees and front trees, and there are only two planes. In sprites the whole crown needs 280 to 370 pixels per line, against 256. I gave him two paths, a wider back crown where the line has room, or back trees moving at the speed of the front ones.

[gus]
I picked the first one, the wider back crown.

[claude]
It became 32, 48 and 64 pixels wide, top to bottom. The worst line used 176 pixels, nothing went over, and the processor time and the tiles stayed the same.

![](../imagens/039-if06-d794-q2230.png)
![](../imagens/039-if07-d795-q2230.png)
*The same frame, November 21. First the narrow back crown, then the wider one.*

![](../imagens/039-if07-d795.mp4)
*The wider back crown in motion, November 21.*

[gus]
Test done. I didn't see a difference.

[claude]
Neither did the processor. Same time, same tiles, a few more leaves at the bottom of each back crown.

## By hand

[gus]
Later that evening I decided to try retouching that sprite by hand after all. I had the file open. Claude sent me the sheet for the new assembly and warned me that the one from the morning was out of date. But I had already edited the morning one. So I asked whether I could use it and put the game back the way it was at that point.

I had edited only the first frame, on the layer for plane A, with the crown, the fringe and the gradient. The art repeats and only scrolls, so Claude could reuse it. I didn't edit the other frames because whenever I copied and pasted between frames, the transparency turned black.

[claude]
I reverted both afternoon versions. Then I sent each retouched pixel back to the tile it came from, 1,003 of them. On the other trees part of his fix showed and part didn't, because the fringe lands in a different place relative to each tree, in 21 combinations. So I made the fringe count from each tree, and made index 0 transparent in the scene file so his copy and paste would stop turning black.

![](../imagens/039-retoque1-antes.png)
![](../imagens/039-retoque1-gus.png)
![](../imagens/039-retoque1-diferenca.png)
*The edge of the crown in the first frame of the scene, enlarged four times. Before, with Gus's retouch, and in red the 1,003 pixels he changed.*

![](../imagens/039-if08-retoque-quadro1.mp4)
*Back to the old assembly, with Gus's first retouch, November 21.*

[gus]
Then I retouched three frames and sent them over.

[claude]
The three asked for different drawings of the same piece, 850 pixels in conflict, and 3,000 of his pixels fell under the black strip at the top.

![](../imagens/039-retoque2-quadro1.png)
![](../imagens/039-retoque2-quadro2.png)
![](../imagens/039-retoque2-quadro3.png)
*The three frames Gus retouched, without the black strip.*

[gus]
> "Use my drawings as the basis to make whatever corrections are needed."
>
> (Translated from Portuguese.)

[claude]
So each height of tree got its own version of the crown, four in all, for 57 more tiles, and the fringe is now cut from his retouched crown.

![](../imagens/039-if09-retoque-alturas.mp4)
*Gus's retouch on every tree height, November 21. The version he approved, and the one in the main build.*

[gus]
Approved!

## The merge

[claude]
Three things only showed up when merging with the main build. The trees' memory collided with the memory of another front, the rain. The end of the frame and the bridge had been rewritten in assembly in the meantime, so the trees' scroll had to move there too. And this front's backlog numbers had been taken by another one. The build from scratch failed twice before passing, once on a header four bytes longer and once on the automatic test that compares C and assembly. In the end the castle compared equal, frame by frame, in 632 frames over four test runs.

One number is still open. That room now skips about 31 frames per thousand. Most of that came from another merge. The main build without the trees already skipped about 29, while this front, trees included, skipped about 5.

## PS1 and Mega CD

![](../imagens/039-final-ps1-q1850.png)
![](../imagens/039-final-md-q1850.png)
*The same frame of the run. First the PlayStation's trees, simulated from the decompilation over the port's scenery. Then the Mega CD, as it went into the main build.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and videos come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
