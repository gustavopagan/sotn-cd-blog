---
title: "Title, menus and boxes"
kicker: "Title and menus"
badge: "10"
slug: "title-and-menus"
excerpt: "The title borrows its logo from Bloodlines, the pause menu is rebuilt for the hardware, the HP turns into a liquid, and the enemy name box fakes transparency with a checkerboard that swaps every frame."
status: published
---

[gus]
These are the screens around the action, and most of what's on them went through my hands in LibreSprite.

## The title

[gus]
The PlayStation title is 512 pixels wide, and the port runs at 256. So I drew a version for the narrower screen. I took the Castlevania lettering and the red banner from Bloodlines, the Mega Drive Castlevania, and repainted them in metallic tones. Then I noticed Bloodlines had left something behind.

> "I noticed the 'castlevania' also has the red light underneath! Can you take it out too... it's the whole set that has this light, because in Bloodlines it sits above a river of lava."
>
> (Translated from Portuguese.)

"Symphony of the Night" came out of the conversion blurry, so I fixed it by hand, pixel by pixel, and gave it a drop shadow. The credit line at the bottom uses a mini font I made for it.

![](../imagens/t10-titulo-ps1.png)
*The PlayStation title screen, 512 pixels wide, so its pixels are half as wide as the port's.*

![](../imagens/t10-titulo-mcd.png)
*The Mega CD title screen, at 256 by 224.*

[claude]
The background is his drawing in eight grays, drawn through the VDP's shadow mode, which shows a layer at half brightness without spending another palette line.

## The pause menu

[gus]
The original pause menu is a set of plain windows on flat blue. My first placeholder dressed it up, but navigating it felt frozen. So I asked for a menu rebuilt for the hardware.

> "The commands inside the menu and the screen updates while scrolling and navigating have to be instant."
>
> (Translated from Portuguese.)

Then I drew the screens myself, over the darkened title background, with the green flourishes of the original's file select screen.

![](../imagens/t10-menu-de-pausa-ps1.png)
*The PlayStation pause menu. It runs in a wider video mode than the game, 366 pixels across.*

![](../imagens/t10-menu-de-pausa-mcd.png)
*The Mega CD pause menu, Gus's layout, at 256 by 224.*

[claude]
The old menu composed every screen at run time, text included. The native one is built from tiles prepared during the build, so a cursor step only rewrites a few cells. With a list scrolling, the old one took about 10 frames to settle. A cursor step now lands in 2, sometimes 3 when the music is busy.

## A narrower HUD

[gus]
An optimization report said only a narrower HUD would solve one of the remaining problems.

> "We can optimize the HUD. Make it narrower and more economical.. question: why is it made entirely of sprites?"
>
> (Translated from Portuguese.)

So I narrowed it. A lot. And instead of big HP numbers, the circle fills with a red liquid that drains until it's empty. That way we only spend the pixels inside the circle, which were already in use.

![](../imagens/t10-hud-ps1.png)
*The PlayStation HUD: HP in digits under the orb.*

![](../imagens/t10-hud-mcd.png)
*The Mega CD HUD: Gus's frame, with the HP as liquid filling the orb.*

[claude]
It's still made of sprites, 11 of them. The difference is per line, where the Mega Drive allows 256 pixels of sprites. The old HUD took 176 of them. The new one takes 96 at its worst line. On a hit, the liquid flashes for 3 frames.

## The name box

[gus]
When Alucard hits an enemy, the original shows its name in a framed, semi-transparent box at the bottom of the screen. For a while the port had a plain black rectangle there. I wanted the original design back, so I redrew the frame in LibreSprite. The background went through round after round of gradients, and none of them worked.

> "Can it be the phase checkerboard? Can we do it with transparency/color?"
>
> (Translated from Portuguese.)

![](../imagens/t10-caixa-inimigo-ps1.mp4)
![](../imagens/t10-caixa-inimigo-mcd.mp4)
*Alucard hits the warg and its name comes up at the bottom right. PlayStation on the left, semi-transparent green. Mega CD on the right, Gus's frame over a checkerboard of green and see-through pixels.*

![](../imagens/t10-caixa-inimigo-zoom-ps1.mp4)
![](../imagens/t10-caixa-inimigo-zoom-mcd.mp4)
*The same box up close. PlayStation on the left, the explosions showing through the green. Mega CD on the right, the scenery showing through the holes of the checkerboard.*

[claude]
On the Mega Drive, color 0 in a sprite is see-through. The box is a checkerboard of color and color 0, and its two phases swap every frame. At 60 Hz the eye blends them into a tinted see-through box. In a video that drops frames it looks like it's beating, which is the one place the trick shows.

## Now Loading

[gus]
Our loading screen started as a wave on the text you could move with the D-pad. Then I had a demo ROM full of test effects.

> "Every time Now Loading shows up, one of them is applied. At first Now Loading is static in every case. But if you start pressing buttons, you start changing the values of that effect."
>
> (Translated from Portuguese.)

I also asked Claude to surprise me with three new crazy effects after reading the ROM.


[claude]
The demo turned out to be per-line and per-column scroll and a sine table, nothing else. Ten effects came out of it, rain, blinds and whirlpool among them, which are mine. Each one bends the text line by line, the Mega Drive's raster tricks with no disguise. The whole screen travels inside the loading file and runs in memory that's free during the area change. He went from pressing start to pressing everything.

![](../imagens/t10-now-loading-ps1.mp4)
![](../imagens/t10-now-loading-mcd.mp4)
*Alucard steps into the teleporter from the Castle Entrance to the Alchemy Laboratory. PlayStation on the left: the room freezes, fades to black and the new area comes in with its name. Mega CD on the right: Now Loading under the title logo while the disc reads the area.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The videos are captures of the port's current version and of the PlayStation original at the same spot, PlayStation first. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
