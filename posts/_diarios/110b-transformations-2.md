---
title: "Changing shape"
kicker: "Alucard"
badge: "TR"
slug: "transformations-2"
excerpt: "Alucard ripples and turns white between forms, the mist moves to X plus Z, and the wolf's tail keeps slipping out of the effect."
status: draft
---

## Ripple and white

[gus]
I wanted to fix the effect of changing shape and use the same one for every form.

> "I want two things to happen at the same time. One, a ripple effect on Alucard's sprite, both on the one he starts from and on the one he turns into. A fade in to white, the sprite swap at the end of the fade, and the fade out to the new sprite. While this happens, the ripple effect is active. When it ends, it stops."
>
> (Translated from Portuguese.)

[claude]
On the PlayStation, Alucard is hidden and redrawn in eight strips that wave further and further apart until the swap, and then settle back. The white flash only comes at the very end. The wave reaches 16 pixels to each side for the bat and 32 for the wolf. The mist has no transition at all, Alucard just disappears. The port had a dithered dissolve instead, with no wave and no white.

Two things decided the design. The white can't be a palette fade, because Alucard's line of colors is shared with the weapons, the familiars and the enemies, so it became white dithering on Alucard's own tiles. The wave can be done by rewriting the horizontal position of Alucard's sprites every two lines, from an interrupt the video chip fires at each line. It costs no sprite, no tile and no video memory transfer, and it works for any form.

I made a preview by recording the console frame by frame and redrawing the effect on top. I recommended 8 pixels, and, for the mist, Alucard's last frame turning white and rippling for 16 frames while the game already runs him as mist.

![](../imagens/110-tr-morcego-previa-hoje.mp4)
![](../imagens/110-tr-morcego-previa-onda16.mp4)
![](../imagens/110-tr-morcego-previa-onda8.mp4)
*The preview of November 30, the bat going and coming back, with a gray pause in between. First the port's dissolve, then the PlayStation's 16-pixel wave, then 8 pixels.*

[gus]
We went with 8 pixels, and I agreed with the mist.

[claude]
On the console, the dissolve that used to erase pixels in a fixed pattern now paints them white, and at the peak Alucard shows up as a full white silhouette. That cost 36 bytes of the main processor's memory, which went from 236 free to 200. The scan for Alucard's sprites ran into tile 1407 again, the HUD's, so its range stops one tile short now.

The wave took about 450 bytes, and there were 200. It stayed behind a switch until we made room, and for the measurement disc I turned the rain off to fit it.

![](../imagens/110-tr-morcego-console-hoje.mp4)
![](../imagens/110-tr-morcego-console-branco.mp4)
![](../imagens/110-tr-morcego-console-onda.mp4)
*The console on November 30, the bat going and coming back. The port as it was, then the white on TTR1, then the white with the 8-pixel wave on the measurement disc TTR2.*

## The mist

[gus]
I thought the mist on the ASIC had already been merged into the main branch, and it had. I told Claude to go on with the mist.

[claude]
The new mist is drawn in the space reserved for Alucard's sprites, so the wave caught its pieces with no extra code. The first version, in C, didn't fit in the logic processor's core memory, so I rewrote it in assembly. Going in, Alucard turns white and only then the mist appears. Coming out, the mist goes off and Alucard comes back out of the white. The mist itself doesn't turn white, because its image is sent in parts over eight frames.

[gus]
I tested it and asked for the version with the ripple. The bat was OK. On the wolf the animation only showed on Alucard, and the wolf itself just blinked twice, with no white and no ripple, going in or coming out. The mist had two problems.

> "Not only did the ripple and the white not show up on the mist, the transformation's ripple got stuck on the mist and stayed, leaving the mist with an intense ripple forever."
>
> (Translated from Portuguese.)

[claude]
The wave reads a level that only moved forward when there was a frame of Alucard. As mist there wasn't one, so it stayed at 16, the peak. Going in, the wave now waits for the mist to show up before it settles. With the wave on, the main processor's memory was 228 bytes over its limit on the Castle Entrance disc.

![](../imagens/110-tr-nevoa-onda-presa.mp4)
![](../imagens/110-tr-nevoa-onda-corrigida.mp4)
*The mist going and coming back, November 30. Left, TTR4, with the ripple stuck on the mist. Right, TTR4c, fixed.*

## X plus Z

[gus]
The mist was approved. Since we were working on the transformations, I asked to move the mist from up plus X to X plus Z. Back on day two I had written that I planned to.

[claude]
X or Z alone now waited up to two frames for the other button.

[gus]
For it to work, the bat and the wolf have to happen when the button is released, not when it's pressed. That gives the program time to check whether both buttons were pressed together.

[claude]
That's how it works now. The bat and the wolf come out on release, and X with Z becomes the mist if one is held when the other goes down. TTR6 passed twenty minutes after his comment.

Meanwhile, another chat opened room in the main processor. The code for the prologue's trees moved out of the resident memory and into a module inside the package of one room group.

## The wolf's tail

[claude]
With the wave on, the main processor had 1,436 bytes free on the Castle Entrance disc. On the full castle disc, the logic processor's core memory went over its limit, so the mist's transition moved into the module of each room group. For the wolf, the logic processor now marks the level as wolf, and the main processor unpacks the wolf's parts into Alucard's space every frame, paints them white and sends them itself. The wave finds them there.

[gus]
The wolf's tail was left out of the ripple and the white.

[claude]
The wolf's poses share blocks of up to 48 tiles. Unpacking each part's whole block, the body and the head already took 92 of the 103 tiles in Alucard's space, and the tail didn't fit. I also saw the game drop to a third of its speed during the transition. I proposed white copies of the wolf in the object cache, in four steps.

[gus]
If it wasn't more expensive, I told Claude to go ahead.

[claude]
It was more expensive. The cache emptied 14 times during the transition and the game ran at about 65%. I dropped it. In the final version only the tiles the parts actually use go into Alucard's space, unpacked only when the pose changes, and the white is redone every frame with Alucard's 16 steps. Full speed, tail included. On the way, one of my routines took one register too few back from the stack, and the main processor froze on the wolf's first frame.

![](../imagens/110-tr-lobo-transicao-pisca.mp4)
![](../imagens/110-tr-lobo-transicao-branco.mp4)
*The wolf going and coming back. Left, TTR6 of December 1, where the wolf only blinks. Right, TTR7c of December 2, white and rippling, tail included.*

[gus]
The tail was working going in, but not coming back. By then the new wolf, with the torso on the ASIC, had been merged into the main branch, and I asked Claude to bring it in.

[claude]
The new wolf draws its torso through the ASIC in Alucard's space, so the white I had just made for the old wolf didn't work with it. It stayed only on the old, assembled wolf, which is kept as a variant.

[gus]
I asked what if the wolf didn't turn white and had only the ripple, like the mist.

[claude]
It could. The step that builds each frame now marks the wolf's sprites, and the wave uses them. Merging that, the logic processor's core memory went over its limit on the full castle again.

[gus]
If merging meant bringing the assembly rewrite forward, I told Claude to do it. If not, it could go on the list of the assembly front, which I would continue on the weekend.

[claude]
It was needed. Sending the frame, calling the mist's outline and the room groups went to assembly, and the full castle's core memory closed with 12 bytes free. The player's runs matched the main branch frame by frame. Gus approved TTR9.

![](../imagens/110-tr-lobo-transicao-onda.mp4)
*TTR9, December 2. The wolf in parts, rippling without the white.*

## Every pair

[gus]
I watched a video with every transformation in a row. In wolf to mist, mist to bat and mist to wolf the effect failed or was incomplete, and I asked Claude to check the video and fix it during the night.

[claude]
The mist now goes straight into the bat or the wolf, and a snapshot of the wolf ripples while the mist comes in. I also made the mist's wave wait for the ASIC's first image. My first try also held the wolf's snapshot, which locked the mist and left the wolf rippling forever. I undid that part.

[gus]
The exits from the wolf and from the mist, both going into the bat, still had no ripple.

[claude]
The mist now fades out rippling, as it does on the PlayStation, and the wolf ripples up to the peak on its way to the bat. More code went to assembly so the castle would fit. One last thing broke. The mist that lingers when Alucard becomes the wolf disappeared together with the wolf's torso, because both use the same stretch of memory. So the mist only lingers on the way to the bat.

![](../imagens/110-tr-todas-final.mp4)
*Every transformation in a row on TFN2b, December 3, the last disc of the front. The bat, the wolf and the mist going and coming back, then bat, wolf, mist, bat, mist, wolf, bat and Alucard.*

[[Gus, falta a comparação final PS1 contra Mega CD, duas telas lado a lado. Se quiser, eu capturo no emulador do PS1 a mesma sequência de formas na mesma sala.]]

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
