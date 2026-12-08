---
title: "Death spins"
kicker: "Death scene · Part 4 of 4"
badge: "36"
slug: "death-scythe"
excerpt: "Death arrives spinning with a trail of light. On a Mega Drive that took 32 steps per turn, a highlight trick and a bug Gus found in slow motion."
status: draft
---

## The entrance

[claude]
On the PlayStation, Death arrives spinning. Death turns into the scythe and makes one full turn in 64 frames, moving up and to the right, with a trail of copies behind. Each copy adds light to whatever is behind it, a new one every two frames, up to 16 at once, fading out. When Death leaves at the end, the body leaves a copy every four frames.

![](../imagens/036-ps1-giro.mp4)
*The entrance on the PlayStation, from Gus's disc.*

## No spin

[claude]
When the scene first ran on the port, on October 22, Death came in without spinning. The rotation and the see-through copies were left out, along with the copies of the body on the way out.

![](../imagens/036-md-2210-entrada-sem-giro.mp4)
*October 22, rebuilt from that commit. Death floats in without turning.*

![](../imagens/036-md-2210-saida-sem-copias.mp4)
*October 22, same build. Death leaves with no copies behind.*

[gus]
On November 5 I made a list of what was still missing in the port, and the entrance was on it. In the original, the scythe sprite rotates.

## 32 steps per turn

[claude]
The front for this ran on November 8, starting before dawn, without Gus around. How to do it was my call. The turn is made of frames prepared during the build, not rotated by the console. One turn has 32 steps. The build makes 16 of them and the Mega Drive's own sprite mirroring gives the other half.

![](../imagens/036-md-0811-giro-sem-rastro.mp4)
*November 8, before dawn, rebuilt from that night's build. The scythe turns, still without a trail.*

For the light I used the video chip's highlight mode. This room was already running in shadow and highlight mode, a scenery technique Gus had picked on November 1. A silhouette painted in one special color brightens whatever is behind it, which is close to what the PlayStation's added light does. Only one copy per frame, though, taking turns by age. Two copies on the same line went over the 256 pixels of sprites the chip can draw per line.

![](../imagens/036-md-0811-giro-realce.mp4)
*November 8, before dawn. The first trail, copies as highlight, one per frame. Rebuilt from that commit.*

## Not fluid

[claude]
His first two tries don't count. My testing tool started him too late both times, and the second time it fast-forwarded right past the moment.

[gus]
When I finally got to see it, I rejected it.

> "The spin of the scythe is OK! The trail appeared, but just like Alucard's movement shadows, the scythe's trail isn't fluid and sequential. Alucard's trail when he moves isn't very consistent either."
>
> (Translated from Portuguese.)

[claude]
In the afternoon the trail went fixed, with two copies alternating at 30 Hz, and each new copy gets its drawing loaded before it shows up.

![](../imagens/036-md-0811-giro-rastro-fixo.mp4)
*November 8, afternoon. The fixed trail with two alternating copies.*

[gus]
That one I approved. But I noticed that when the screen goes bright and Death flies off, a dark checkerboard is left in the trail.

![](../imagens/036-md-0811-saida-quadriculado.mp4)
*November 8, same afternoon build. Death's exit, and the dark blocks in the bright flash.*

[claude]
My first fix, later that afternoon, turned the shadow off during the flash and drew Death's copies only while it was on. It didn't catch the whole flash.

## Slow motion

[gus]
I had been noticing that the trail effect in general was janky, on Alucard's trail, and I suspected the same problem would show up in the Death cutscene. So I watched Death leave in slow motion, and something really was off.

> "I understand why the trails look weird! I was watching Death's exit in slow motion, and the trails, when they appear, don't stay recorded where Death was! They move! The right way would be for them to appear at a coordinate Death just passed through and fade in a few frames."
>
> (Translated from Portuguese.)

It was as if the silhouette were being projected from the original sprite, in the direction opposite to where it was moving. (You see? Sometimes it really is easier to draw than to explain with words.) The checkerboard in the flash was still there, so I marked the bad tiles on the screen, twelve marks in all. It seems to have to do with the shadows.

![](../imagens/262-clarao-marcas-gus-a.png)
![](../imagens/262-clarao-marcas-gus-b.png)
![](../imagens/262-clarao-marcas-gus-c.png)
*Three of the twelve marks Gus made on the bright flash, in the testing tool, on November 8.*

[claude]
He was right on both counts, and both were my bugs. The exit copies were moving along with Death instead of staying where Death had been. And the shadow mode was still on in part of the flash, so the silhouettes left dark blocks on it. That evening the shadow came off from the second step of the fade on, and the copies stayed put. Gus approved it twenty minutes later.

![](../imagens/036-md-0811-saida-copias-paradas.mp4)
*November 8, evening. The copies stay where Death passed, and the flash is clean.*

[gus]
It was a bit hard to explain that to Claude, but the problem got solved. I'm planning to fix Alucard's trail soon, and the trails of other things, like the subweapons.

## Still open

[claude]
Two things are left. The first time each copy appears, its drawing isn't in video memory yet. And on November 20 the budget sheet for the scene showed that the scythe phase is where the scene still loses pieces. With its 16 shadows, one band of eight lines asks for 36 cells of sprites, and the limit is 32.

![](../imagens/036-ps1-giro.mp4)
![](../imagens/036-md-hoje-giro.mp4)
*The entrance on the PlayStation and on the port today.*

![](../imagens/036-ps1-saida.mp4)
![](../imagens/036-md-hoje-saida.mp4)
*The exit on the PlayStation and on the port today.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
