---
title: "The mist and the wolf"
kicker: "Alucard"
badge: "TR"
slug: "transformations"
excerpt: "The mist stops looking frozen, loses its gaps and ends up drawn by the Mega CD's rotation chip. The wolf learns to lean on the stairs, one body part at a time."
status: draft
---

## Frozen checkerboard

[gus]
Most of the time the mist looked fixed to me. The checkerboard is supposed to swap its pixels every frame, and it just sat there. I asked Claude whether it was alternating the same way as the one in the notifications. The answer was yes, so I told Claude it was very common for the mist to look stuck, and we tried the other method Claude had suggested.

[claude]
The measurement agreed with him, and my first fix didn't change it. Before and after, the same 20% of frames repeated the half of the checkerboard that should have switched. The cause was in how the mist is built. It's a grid of cells that drift with some inertia, and a cell that drifted by an odd number of pixels swapped halves on its own, undoing the swap. With every cell kept on an even offset, the repeats fell to 1%.

The fix also had nowhere to live at first. The whole castle had 16 bytes left in the main processor's memory and the change took 24, so the swap moved to the logic processor.

![](../imagens/110-tr-nevoa-xadrez-antes.mp4)
![](../imagens/110-tr-nevoa-xadrez-depois.mp4)
*November 29, the mist's checkerboard at full speed. Left, the main branch, where one frame in five repeated the same half. Right, with the cells on even offsets.*

## Blinks and gaps

[gus]
The alternating checkerboard doesn't look good when the mist moves, so I asked to swap it for the mist blinking at 30 Hz. The gaps between the pieces of the mist were also drawing too much attention, and I asked what we could do about them.

> "The Now Loading screens have some incredible effects! I think it should be possible to have good effects to show the 8 directions."
>
> (Translated from Portuguese.)

[claude]
The blink went in the same afternoon, with 456 of 465 frames alternating on the test run. The gaps were a different problem. The mist is a set of cells, and when it moves they pull apart. I logged it with a proposal, drawing the whole mist as one image with the ASIC, the Mega CD's scaling and rotation chip.

![](../imagens/110-tr-nevoa-frestas.png)
![](../imagens/110-tr-nevoa-frestas-zoom.png)
*November 29, the mist rising with the 30 Hz blink and the Gas Cloud's gold. On the right, the same frame up close. The dark holes inside the cloud are the gaps between the cells.*

## Mist on the ASIC

[gus]
We went with the first version of Claude's prototype, and I asked it to keep going until there was a first test for me. Then I went to bed and asked it to keep working until there was a disc in the tester, following its own recommendation if it needed to decide something.

[claude]
The prototype followed the PlayStation, which draws the mist around a 16-point outline. In the port the logic processor traces that outline, the ASIC fills it with the mist's texture in strips, and the main processor sends each strip to the screen. The first version that ran had the logic processor at 124% of its frame, because of 32-bit divisions in the trace. In 16 bits it dropped to 100%, still with 240 skipped frames per 1,000.

The night went into that number. Tracing each edge only on the lines it crosses took the logic processor from 100% to 85%. A test with an empty delivery showed the cost was in sending the image, not in the ASIC. One of the problems was mine. I had parked a copy of the weapon graphics inside the space where room modules load, and moving it raised the strips that matched my model from 155 to 384 of 457.

Sending a whole strip every frame took over the queue the main processor empties during the vertical blank, and the enemies started losing their poses, 165 frames per 1,000. What worked was a cycle of eight frames with one job per frame, the outline, then trace and ASIC for each half of the image. The mist's image now changes 7.5 times per second. Skipped frames fell to 3.8 per 1,000, the same as Alucard walking, with the logic processor at 69% on average and 90% at the 95th percentile. Disc TNA1 went to the tester a little after 3 a.m.

![](../imagens/110-tr-nevoa-pisca-celulas.mp4)
![](../imagens/110-tr-nevoa-asic-tna1.mp4)
*Left, the mist made of cells, with the 30 Hz blink, from the disc of November 29. Right, the first ASIC disc, TNA1, November 30, gray, with no gaps, stretching as it moves.*

## Test, break, fix

[gus]
TNA1 didn't pass. I marked three points in the tester. A tile disappeared from the MP and I had the impression it blinked at the edge of the mist. When I killed the Bone Scimitar with the Gas Cloud power, half of the mist's tiles got corrupted. And the center of the mist was lagging.

> "The center of the mist needs to stay always fixed in the same place on screen. In SOTN Alucard is never lagging behind the scroll."
>
> (Translated from Portuguese.)

[claude]
Three causes, all mine. I had put the middle of the texture in the middle of the outline, while the PlayStation builds the mesh from Alucard plus the mist's offset. The image was 104 pixels wide and reached tile 1407, which belongs to the HUD, so it went down to 96. And the box with the enemy's name drew its tiles over the mist's trace.

[gus]
Killing the other Bone Scimitar in TNA2 still broke the mist, so I asked for a broad review of the problem.

[claude]
My TNA2 fix only covered the box going away. With the box on screen, its tiles still covered the mist's map. So I listed who else reads and writes each piece of memory the mist was using. The weapon space is also read while the mist is on screen, by the flash of a hit, and the copy of the weapons got lost when the room group changed. The mist left both places.

On the way I broke something else. The main processor's new code came out with an addressing mode from the 68020, a later chip, and the game froze the moment Alucard turned into mist. The exception stack in the emulator pointed at it. TNA3 matched my model in 115 of 115 strips, also with the name box on screen, and skipped no frames.

![](../imagens/110-tr-nevoa-lixo-caixa.png)
*TNA2, November 30, with Gus's mark from the tester. Half of the mist turns into garbage while the Bone Scimitar box is on screen.*

## A drop of mist

[gus]
TNA3 froze when I changed rooms. The 7.5 didn't bother me, but I thought we needed to rethink the animation itself, so it reacts better to the direction the player goes and stretches only the tail, the half opposite to where he's going. I wasn't sure the ripple was right either. It didn't seem to translate well to the game. I asked for new mockups that took into account what we had seen in the implementation, now that we had tested it.

[claude]
The freeze came back every time on a script that walks as mist into the next room. Fixing it took two steps. The mist leaves when the room change is sent, and only returns once the main processor has built the new room. The first step alone wasn't enough, because the main processor keeps drawing the old room for a few frames.

The mockups had four panels, with the game's limits simulated. The mist as it was, a drop shape, the drop with the tail rippling, and the drop with a wave done by the main processor.

![](../imagens/110-tr-nevoa-mock-hoje.mp4)
![](../imagens/110-tr-nevoa-mock-gota.mp4)
*Claude's mockups of November 30. Left, the mist as it was on TNA3. Right, the drop with the wave, the option Gus picked.*

[gus]
I went with Claude's recommendation, the fourth panel, but asked for a slightly lower frequency. Before testing it, I asked to fix the mist's color gradation. It was too contrasted. I asked to start from the lightest tone and use a gradation with less contrast.

[claude]
The drop went in with its math in C, and the game skipped 13 frames per 1,000. In assembly it skipped none. For the colors, the mist's art now uses only the two light grays.

## No more blinking

[gus]
TNA4 and TNA5 passed. I asked if we could remove the 30 Hz blink and leave the mist always visible, and if so, I wanted to see how it looked. We went without the blink. I also noticed that when I change direction, the ASIC really takes a while to fill the sprite chunks, and some pieces end up with a hard cut. I asked if that transition could be smoothed with a dithered gradation.

[claude]
The tail now fades in four dithered levels, and the shape is kept inside what each image can hold. Then the full castle disc failed to fit by 164 bytes. The ASIC went from a 48 by 32 window every two frames to a 48 by 16 window every frame, and the castle fit with 288 bytes to spare. My first build of that failed on a check I wrote in the build file with a shell feature that the build tool doesn't have.

[gus]
Approved. It looked good, so I told Claude to merge it.

[claude]
The mist on the ASIC went into the main branch the same evening, with the player's runs identical to the previous build.

## The wolf on stairs

[gus]
We were merging the mist on the ASIC, and I wanted to fix the wolf's body next. It needs to rotate on slopes, using the ASIC too. Until then it stayed horizontal.

[claude]
The PlayStation doesn't rotate the whole wolf. The front legs stay at Alucard's position and the back legs go to the floor point a probe finds 8 to 14 pixels behind. Both pairs stay upright. The torso turns with the full angle of the slope, 45°, 26.6° or 13.4°, the hip turns half of it, and the strap follows the torso. The port drew one ready-made pose, so on a slope the back legs sank into the stairs or floated. I recommended a vertical shear with the ASIC instead, and a mockup before any code.

[gus]
I agreed with the recommendations. I wanted a post about this, but with MP4 animations of every stage instead of a sprite sheet. They came out too fast to understand, so I asked for slow versions too.

[claude]
The mockup changed my mind. The first one was wrong, with the rotation going the wrong way and the floor guessed 24 pixels below the foot. In the second, the floor goes through the front foot of each pose. The shear deforms at 45°, which is the angle of the stairs, and the wolf looks like it's rearing up. Only the version in parts, like the PlayStation's, works at every angle. It's also smaller. The ready-made poses take 9,656 bytes. The legs on their own take 3,406 for the front and 3,660 for the back, and the torso, hip and strap are seven small drawings of 2 to 6 tiles each.

![](../imagens/110-tr-lobo-mock-hoje.mp4)
![](../imagens/110-tr-lobo-mock-cisalhamento.mp4)
![](../imagens/110-tr-lobo-mock-ps1-partes.mp4)
*Mockup of November 30, the wolf's body running down a 45° slope at a quarter of the speed, without the head and the tail. First, the flat pose the port used. Then the vertical shear I recommended first. Then the wolf rebuilt from its parts with the PlayStation's formula.*

## Parts, like the PS1

[gus]
I chose the wolf in parts, like on the PS1.

[claude]
I measured three ways of doing it and picked the one with everything on the ASIC, which kept the wolf at 4 sprites and 88 pixels on its worst line.

[gus]
I asked whether the legs really needed to be on the ASIC. The ASIC is only for the torso, and the rest can be sprites. Legs, tail and head don't change orientation, only position, to stay anchored to the body.

[claude]
They didn't need to be. I had compared against the 4-sprite limit of one of Alucard's poses, but the player's share of a line is 5 sprites and 136 pixels, and the wolf carries no weapon. With the legs as sprites, the worst line has 5 sprites and 120 pixels. The decompiled code confirmed that only the torso, the hip and the strap rotate. He asked one question and took out half of my design.

The first discs went wrong in order. One stopped at a black screen, because the room converter crashed with the prologue door turned off. The next one had the wolf walking without a torso, because the mist cleared the module address every frame and the wolf wrote it before the mist did. Then the torso showed up made of tiles from the start of video memory. The fourth disc had the torso, hip and strap leaning on the stairs in both directions, and straight on flat ground.

![](../imagens/110-tr-lobo-sem-tronco.png)
![](../imagens/110-tr-lobo-tiles-errados.png)
*Two early discs, December 1. Left, the legs, head and tail without the torso. Right, the torso drawn with the wrong tiles.*

![](../imagens/110-tr-lobo-escada.mp4)
![](../imagens/110-tr-lobo-escada-lento.mp4)
*TLR1, December 1, the wolf in parts going up and down the stairs. At full speed and four times slower.*

## Making it fit

[gus]
It was looking very good, and I asked what was missing.

[claude]
Fitting in every room, measuring and comparing, and the finishing touches. To fit, the wolf's code and the ASIC's output moved out of the wolf's package into the room module, in the space the mist uses, since the two forms are never on screen together. Room 9 of the Castle Entrance only had space for a smaller package, so I left the old wolf there.

[gus]
I rejected the old wolf in that room, because it really doesn't work in the game. It looks visually disjointed.

[claude]
That room had 12,130 bytes free, 158 short. The wolf's package can now start in the middle of a disc sector, and it fits exactly up to the end of the room group's space.

[gus]
In the next test I marked three more points. A transition where something went wrong, the front leg freezing while a warg's sprite disappeared, and a room where the wolf still didn't fit.

[claude]
On the way back from the wolf, only Alucard's own sprite was left for a moment, and now the other parts come from the last complete list. The wolf's tiles were reserved in blocks of 64 that squeezed video memory, and they went back to 48. The room where it didn't fit now loads a different package in the wolf's place. The leg and the warg came back in later discs, and were fixed for good by letting each frame of the legs load on its own. The skipped frames were a harder problem. They doubled with the wolf in parts, from 70 to 157 per 1,000, because the logic processor works to build each new torso image. Keeping three torso images in video memory halved the shaking. The skipped frames are still an open item.

Then the full castle didn't build. The wolf's code didn't fit in the modules of 14 room groups.

[gus]
I asked a lay question. Could Alucard's package be compressed while he's a wolf, and the other way around?

[claude]
Not that lay. Alucard is already compressed, and swapping the man for the wolf in memory doesn't work, because the player can turn back at any moment and reading from the CD takes 38 to 56 frames. I proposed keeping the wolf next to Alucard instead, and Gus asked me to measure it. Alucard's space had 88 bytes free, and making room would have left 27 room groups without space. Discarded.

[gus]
Then I asked if the wolf could still get smaller without losing much.

[claude]
Compressing the legs and the head with a better method took the wolf's package from 10,880 to 9,728 bytes, with the same pixels on screen. The code went into the package in the groups that carry the wolf, and into the module in the groups that read it from the CD. The full castle built with the wolf in parts, with 108 bytes to spare in the Royal Chapel.

The changes between Alucard, the bat, the wolf and the mist are in the next post.

[[Gus, o post termina sem a comparação final PS1 contra Mega CD. Não há captura do PS1 da névoa nem do lobo na escada no mesmo ponto. Se quiser, eu capturo as duas no emulador do PS1 na mesma sala.]]

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
