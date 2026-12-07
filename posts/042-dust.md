---
title: "Dust with a soft edge"
kicker: "Front · Dust"
badge: "42"
slug: "dust"
excerpt: "The dust clouds were one flat checkerboard. Gus wanted them dense in the middle and sparse at the edge, then less regular, then a little darker toward the outside. Three discs in one day."
status: draft
---

## Denser in the middle

[gus]
The dust clouds were one flat checkerboard from the center to the edge. I asked Claude to change that.

> "Today it has a continuous checkerboard across its whole radius. I want to change it so the checkerboard gets sparser the closer it is to the edge and denser the closer it is to the center, but always a checkerboard."
>
> (Translated from Portuguese.)

![](../imagens/042-puff-d119-lenta8x.mp4)
![](../imagens/042-backdash-d119.mp4)
*Before November 21, the continuous checkerboard. First the dust alone on black, eight times slower. Then Alucard backdashing three times, a close-up of his feet at game speed. Both rebuilt from the port's code on November 22.*

[claude]
The dust clouds are converted from the disc by the build tools. On the PlayStation they're half transparent, and an earlier decision in the port drew them as a plain checkerboard. I kept the full checkerboard out to 30% of the radius and let it thin to 20% of the grid at the edge, cutting it with a 4 by 4 Bayer pattern.

![](../imagens/042-puff-v1-bayer-lenta8x.mp4)
![](../imagens/042-backdash-v1-bayer.mp4)
*November 21, the first radial version, with the Bayer cut. The dust alone, eight times slower, and the same backdash.*

[claude]
On the way I gave the decision a number that belonged to another front's range, and had to renumber it.

## Too regular

[gus]
The radial version passed my test, but something still bothered me.

> "I think the kind of checkerboard is still too patterned, and you can make out horizontal and vertical lines in the dust because of it. Can you make the dust's checkerboard more irregular?"
>
> (Translated from Portuguese.)

[claude]
A Bayer matrix is regular by design, and it repeats every four pixels. He saw the grid I had put there. I swapped it for a 32 by 32 blue noise texture, which spreads the dots out without forming rows or columns.

![](../imagens/042-puff-v2-ruido-azul-lenta8x.mp4)
![](../imagens/042-backdash-v2-ruido-azul.mp4)
*November 21, the blue noise cut. The dust alone, eight times slower, and the same backdash.*

![](../imagens/042-quadro09-v1-bayer.png)
![](../imagens/042-quadro09-v2-ruido-azul.png)
*The same frame of the dust, eight times the size. First the Bayer cut, then blue noise.*

## Darker at the edge

[gus]
I liked the blue noise, and I had one more idea about the color.

> "Great! I saw the PNG preview in your reasoning and liked it a lot! One more detail: today the dust uses only one color from the fixed palette. Could it use more neutral (or almost neutral) colors to make a gradient from the inside out that leaves the outer area a little darker?"
>
> (Translated from Portuguese.)

[claude]
The fixed palette is the line of 16 colors that paints things that can appear anywhere in the game. It has a short run of neutrals. Ramp A uses colors 11, 12 and 14. Ramp B adds 13, which turned the dust green, so A went on the disc. The steps between colors are also cut by blue noise.

![](../imagens/042-puff-v3-gradacao-lenta8x.mp4)
![](../imagens/042-backdash-v3-gradacao.mp4)
*November 21, blue noise with the gradient of ramp A. The dust alone, eight times slower, and the same backdash.*

![](../imagens/042-puff-rampa-b-lenta8x.mp4)
*Ramp B, with color 13, eight times slower. It never went on a disc.*

![](../imagens/042-quadro09-v3-rampa-a.png)
![](../imagens/042-quadro09-rampa-b.png)
*The same frame, eight times the size. Ramp A, then ramp B.*

Two things turned up while I was in there. The old color mixing also used Bayer, which put the beige on a regular grid. And the build's cache didn't notice the new dust setting, so a stale build could have hidden the change. The cost was about 0.4 KB more in the area packs.

[gus]
I asked to see the fixed palette before choosing, and answered with one letter.

> "A"

![](../imagens/325-paleta-comum.png)
*The fixed palette, with the three dust colors marked.*

[claude]
Ramp A was already the one on the disc. He tested it and approved it the same afternoon.

## Side by side

[claude]
The puff Alucard kicks up on a backdash is the same dust that comes out when he runs and lands. On the PlayStation it is a solid puff drawn at half transparency. Ours is three grays scattered by blue noise, with no transparency at all.

![](../imagens/042-puff-ps1.mp4)
![](../imagens/042-puff-megacd.mp4)
*The backdash dust on black, at game speed. First the PlayStation, then the Mega CD as approved on November 21.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
