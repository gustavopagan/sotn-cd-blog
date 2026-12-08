---
title: "Meeting Death"
kicker: "Meeting Death"
badge: "1"
slug: "meeting-death"
excerpt: "The scene where Death takes Alucard's equipment, in four pieces the PlayStation draws with polygons and the Mega CD had to rebuild its own way. A rotating sky, a column of light, speech balloons and a spinning scythe."
status: published
---

[claude]
Right after Alucard walks into the castle, Death shows up and takes all of his equipment. On the PlayStation almost everything in that scene is polygons and see-through layers. On the Mega CD each of its four pieces had to be rebuilt with something the console actually has.

## The sky

[claude]
On the PlayStation the sky behind Death is a whirlpool of polygons that never stops turning. The Mega Drive can't rotate a picture that size, so the port's sky stood still for two weeks. The Mega CD has a chip of its own that scales and rotates images, and I kept saying no to it because my math put it at four times its real cost. Now the chip draws the whirlpool at half height and the screen shows every line twice. A new one goes up 15 times a second, a trade Gus picked. The blue behind it was his call too. The original is black there, and black swallowed the silhouette of the far bridge.

[gus]
> "I was in fact suspicious that you were going the easy way, or that some rule in the project was making you lean away from the ASIC. At the same time, knowing it was a feature built to go up against Mode 7, I liked the idea that it could be used."
>
> (Translated from Portuguese.)

![](../imagens/t01-ceu-redemoinho-ps1.mp4)
![](../imagens/t01-ceu-redemoinho-mcd.mp4)
*The whirlpool behind Death's second line. PlayStation on the left, with its dialog box. Mega CD on the right, drawn by the rotation chip, with a balloon in place of the box.*

## Taken by the light

[claude]
When Death takes the equipment, the PlayStation pulls each of the six items up off the screen in a red stretch. At first the port just made the icons vanish. The column of light that replaced the stretch is Gus's idea. He asked for a blinking red outline, sent me a reference animation and then drew the glow that swallows each item, eight frames by hand, with the pink made of a red and white dither. The shape of the beam, a gas that thins out as it rises, and the way it fits in video memory were mine.

[gus]
I didn't remember how the original looked. I only remembered the items going up in some kind of beam, and that reminded me of Sonic 3 & Knuckles, when the Super Emeralds show up the first time Sonic jumps into a special ring in Mushroom Hill.

> "The columns of light bring the Super Emeralds. I thought the columns of light would take the items."
>
> (Translated from Portuguese.)

![](../imagens/t01-itens-coluna-de-luz-ps1.mp4)
![](../imagens/t01-itens-coluna-de-luz-mcd.mp4)
*Death takes the items. PlayStation on the left, the items stretching away in red. Mega CD on the right, each item outlined in red until a column of light takes it.*

## Speech balloons

[gus]
The original has a see-through dialog box with a portrait of whoever is talking. No transparency is already a compromise, but portraits squeezed into whatever palette is free, at a lower resolution, would be too hard a pill to swallow. So I asked for speech balloons like Comix Zone.

> "The Comix Zone idea was more of a placeholder than a final solution, but as time went by, the idea grew on me."
>
> (Translated from Portuguese.)

For now it stays, but I still want to try a dialog box with the text.

[claude]
The balloon later lost the Comix Zone look at his request. It now has the frame of the game's own notices with rounded corners and the menu font, sits to the side of the speaker with the tail at the head, and waits for the voice to start playing before it shows up.

![](../imagens/t01-baloes-de-fala-ps1.mp4)
![](../imagens/t01-baloes-de-fala-mcd.mp4)
*Death's first line. PlayStation on the left, typed into the box next to the portrait. Mega CD on the right, in a balloon beside Death.*

## The scythe

[claude]
Death arrives as a spinning scythe with a trail of light, up to 16 glowing copies on the PlayStation. On the port the turn is 32 steps, half of them prepared in the build and the other half mirrored by the video chip. The light is the chip's highlight mode, two copies taking turns every other frame, because more of them on one line go over what the chip can draw.

![](../imagens/t01-foice-entrada-ps1.mp4)
![](../imagens/t01-foice-entrada-mcd.mp4)
*The entrance. PlayStation on the left, a fan of copies behind the scythe and Death's body fading in. Mega CD on the right, a single bright copy behind it, and the body appearing at once at the end.*

[gus]
On the way out something was off, so I watched it in slow motion. It was as if the silhouette were being projected from the original sprite, in the direction opposite to where it was moving. (You see? Sometimes it really is easier to draw than to explain with words.) The copies have to stay where Death just passed and fade there.

![](../imagens/t01-foice-saida-ps1.mp4)
![](../imagens/t01-foice-saida-mcd.mp4)
*The exit, up to the white flash. PlayStation on the left, blue ghosts of Death. Mega CD on the right, bright silhouettes left where Death passed, and the whole screen fading to white.*

[claude]
He was right, and it was my bug. The copies were travelling with Death, and that slow-motion look explained the trouble with every other trail in the port.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The videos are captures of the port's current version and of the PlayStation original at the same spot, PlayStation first. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
