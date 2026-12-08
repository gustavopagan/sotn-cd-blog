---
title: "An outline made of dots"
kicker: "Front · Outline"
badge: "43"
slug: "outline"
excerpt: "When the MP bar fills up, the PlayStation sends rings of Alucard's silhouette growing outward. Scaling a silhouette is out of reach here, so the rings became a few dots each, turning clockwise."
status: draft
---

## The emission

[gus]
There's an effect in the original that I wanted on the Mega CD too, so I brought it to Claude.

> "In the original game there's an effect done with scaling, where the object's outline expands and fades out at the same time. What can produce this effect: the Dark Metamorphosis spell, and every time MP finishes regenerating. Thinking about it, this effect is an offshoot of the outline, and if I'm not mistaken we ended up abandoning the outline and using particles. What do you suggest?"
>
> (Translated from Portuguese.)

[claude]
He remembered right. An earlier front had built an outline around Alucard and then deleted it in favor of a vapor made of particles. I advised against scaling the silhouette. A scaled copy of Alucard is a lot of new tiles to send every frame, and a wide row of sprites on every line it crosses.

What I proposed was a dotted outline that expands. Take dots from the edge of the current pose, push them away from the center, and fade by thinning them out. The budget argument is that a ring only has two dots on each line.

[gus]
> "Great idea! This could turn out really interesting. Make mp4 mockups, let's see how it looks."
>
> (Translated from Portuguese.)

## Mockups

[claude]
The first round had four versions. A was a rough reference of the PlayStation, B used 24 dots of one pixel, C used 48, D used 32 dots of 2 by 2. The timing, scale and color were still guesses.

![](../imagens/043-rodada1-a-referencia.mp4)
![](../imagens/043-rodada1-b-24-pontos.mp4)
![](../imagens/043-rodada1-c-48-pontos.mp4)
![](../imagens/043-rodada1-d-32-pontos-2x2.mp4)
*Round one, November 21, mockups over a capture of the port. A, the reference. B, 24 dots, up to 7 or 8 sprites on a line. C, 48 dots, 14 or 15 on a line, too many. D, 32 dots of 2 by 2, 9 or 10.*

[gus]
> "I think we can make it work. In the original, several outlines are emitted in quick succession. Do that with the dots, but change the starting position, moving the next generation clockwise so it lands right in the middle between the previous dots."
>
> (Translated from Portuguese.)

![](../imagens/043-rodada2-a-referencia.mp4)
![](../imagens/043-rodada2-b-4x12.mp4)
![](../imagens/043-rodada2-c-4x16.mp4)
![](../imagens/043-rodada2-d-3x12-2x2.mp4)
*Round two, November 21. Generations in sequence, each one turned half a step. A, the reference with four outlines. B, four generations of 12 dots. C, four of 16. D, three of 12 dots of 2 by 2.*

[claude]
I recommended D.

[gus]
> "Let's go with B."
>
> (Translated from Portuguese.)

[[Gus, the record doesn't say why B and not D. Want to add a line?]]

[claude]
Then I went to the decompiled code for the real numbers. The PlayStation sends six outlines, one every five frames. Each one holds for 8 frames and then grows for 26. It's cyan for MP and red for Dark Metamorphosis, and the same effect also shows up in Soul Steal, Sword Brothers, level up, Agunea, the cursed strike and the sword's teleport.

With those timings, B reached 15 sprites on a line and 57 in the sprite table, out of 64. So even and odd generations take turns on alternate frames. That brings it to 8 or 9 per line and 30 in total.

![](../imagens/043-rodada3-referencia.mp4)
![](../imagens/043-rodada3-b-alternadas.mp4)
*Round three, November 21, with the PlayStation's timings. First the reference, then B with six generations taking turns.*

## Spokes

[gus]
> "I don't know if it's beating from the mp4 or from my screen, but it doesn't look like the dots are evenly spread out."
>
> (Translated from Portuguese.)

[claude]
It wasn't his screen. It was my mockup. With a half-step turn and the even and odd generations alternating, every generation visible in a frame had the same angle. The dots lined up into spokes. I changed the turn to a sixth of a step per generation, so the three that are visible at once sit a third of a step apart, and spaced the dots by the real length of the outline.

![](../imagens/043-raios-antes-lento4x.mp4)
![](../imagens/043-raios-depois-lento4x.mp4)
*November 21, at a quarter of the speed. Before, all generations at the same angle. After, spread out.*

[gus]
> "It's great! You can open it."
>
> (Translated from Portuguese.)

[claude]
Open meaning the front, its own branch of the port.

## The real thing

[claude]
Before writing code I captured the PlayStation. The rings grow 8 units of scale per frame after the 8 still frames, from a pivot at Alucard's position. Only the outline is drawn, with additive blending. Dark Metamorphosis didn't cast on the first try. Alucard was standing at a ledge, and the tap back in the spell's input made him fall off it. Walking him 40 frames to the left first fixed it.

![](../imagens/043-ps1-dark-metamorphosis.mp4)
![](../imagens/043-mockup-raios-dark-metamorphosis.mp4)
*Dark Metamorphosis, November 21. First the PlayStation capture, then the mockup that finds the dots along rays from the pivot.*

On the Mega CD the main processor samples the pose along 12 rays from the pivot and writes the dots straight into the sprite table. On the way there were a few wrong turns. The first anchor was in screen coordinates instead of the video chip's, so the dots were off screen and nothing showed. The next one included the animation frame's offset, so the rings grew down and to the right. The first version also cost a lot. At the 95th percentile the main processor went from 26% without the effect to 73%. With a table per pose, it dropped to 47%, and no object was dropped by the per-line budget.

![](../imagens/043-port-primeira-versao-mp.mp4)
*The port's first working version, November 21, MP full, running in an emulator.*

Later the bookkeeping for the generations moved to the sub-CPU, which made the drawing code much smaller.

[gus]
Claude sent me two discs, one with the cyan outline and one with the red. I tested both, and both passed.

## Running

[claude]
The measurement standing still hid a problem. With Alucard running past enemies, the dots were re-sampled at every change of pose, and drawing the objects took 200 to 380 lines in a frame that has 262. 80 of 187 frames went over. Each generation now samples the pose once, when it's born, which was already what the plan said. After that, no frame went over, and the main processor's 95th percentile went from 84% to 88% compared with the game without the outline.

![](../imagens/043-correndo-antes.mp4)
![](../imagens/043-correndo-depois.mp4)
*Running and striking the zombie, November 21. Before, the outline re-sampled at every pose. After, once per generation.*

Then the fight was for bytes. After the forest intro merged, the main program had 1,096 bytes free, and the outline went 212 over. The generation table moved from one corner of memory to another until it settled at the end of the weapons' window, shrunk to six slots of 25 bytes, one per generation. The outline merged into the main branch at 5:15 a.m. on November 22, with 16 bytes free in the main program.

## Side by side

[claude]
Before the merge I also showed him a preview of the colors, with a darker dot proposed for the red. My advice was to leave them as they were. The dark dot would cost a tile from the space kept for text, and you can barely see it.

[gus]
> "It can stay like this. Colors approved."
>
> (Translated from Portuguese.)

![](../imagens/043-final-ps1-mp.mp4)
![](../imagens/043-final-megacd-mp.mp4)
*MP full. The PlayStation, then the Mega CD as merged on November 22.*

![](../imagens/043-ps1-dark-metamorphosis.mp4)
![](../imagens/043-final-megacd-dark-metamorphosis.mp4)
*Dark Metamorphosis. The PlayStation, then the Mega CD as merged on November 22.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
