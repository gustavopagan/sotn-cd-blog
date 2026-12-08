---
title: "Changing shape"
kicker: "Changing shape"
badge: "2"
slug: "changing-shape"
excerpt: "Alucard turns into a bat, a wolf and a cloud of mist. On the PlayStation each change is a wave of stretched strips and the mist is a see-through cloud. On the Mega CD the wave is redone line by line, the mist is drawn by the rotation chip, and the wolf leans on the stairs one body part at a time."
status: published
---

[claude]
Alucard has three other bodies, and the game cuts between them in a fraction of a second. On the PlayStation that cut is a wave of stretched strips, and the mist is a see-through cloud. Neither exists on the Mega Drive, so both were rebuilt with what the console has.

## Ripple and white

[gus]
I wanted one effect for every change of form, and I described it to Claude.

> "I want two things to happen at the same time. One, a ripple effect on Alucard's sprite, both on the one he starts from and on the one he turns into. A fade in to white, the sprite swap at the end of the fade, and the fade out to the new sprite. While this happens, the ripple effect is active. When it ends, it stops."
>
> (Translated from Portuguese.)

[claude]
The PlayStation cuts Alucard into strips that wave further and further apart, up to 16 pixels to each side for the bat, and only flashes white at the very end. On the Mega CD the wave costs nothing in sprites, tiles or video memory. The video chip can interrupt the processor on every line, and every two lines the port moves Alucard's sprites sideways. The white couldn't be a palette fade, because Alucard's line of colors is shared with the weapons, the familiars and the enemies, so it's a white dither painted over his own tiles. I recommended 8 pixels instead of the original's 16, and Gus took it.

![](../imagens/t02-transicao-morcego-ps1.mp4)
![](../imagens/t02-transicao-morcego-mcd.mp4)
*Alucard turns into the bat and back. PlayStation on the left, the strips stretching and a white bat at the end. Mega CD on the right, a white silhouette rippling in and out of each form.*

[gus]
For the wolf, I asked if it could skip the white and have only the ripple, like the mist.

[claude]
My white didn't work with the new wolf in parts anyway. Easy yes.

![](../imagens/t02-transicao-lobo-ps1.mp4)
![](../imagens/t02-transicao-lobo-mcd.mp4)
*The same with the wolf. PlayStation on the left, the strips pulled almost flat, 32 pixels to each side. Mega CD on the right, Alucard goes white and the wolf comes out of it rippling, without the white.*

## Mist on the ASIC

[claude]
The PlayStation draws the mist as a see-through cloud around a 16-point outline. The port first built it from a grid of small sprites, which pulled apart into visible gaps whenever it moved, and blinked at 30 Hz to fake the transparency. Now the logic processor traces the same outline, the ASIC, the Mega CD's scaling and rotation chip, fills it with the mist's texture, and the main processor shows it as one image. No gaps, and the center stays locked on Alucard while the scroll moves.

![](../imagens/t02-transicao-nevoa-ps1.mp4)
![](../imagens/t02-transicao-nevoa-mcd.mp4)
*Alucard becomes mist and comes back, standing still. PlayStation on the left, a translucent cloud. Mega CD on the right, a solid cloud with dithered edges. Both are gold because the test disc has the Gas Cloud.*

[gus]
Once it was working I asked to see the mist without the 30 Hz blink, always visible.

> "We go without the blink. I noticed that when I change direction the ASIC really takes a while to fill the sprite chunks, and some pieces end up with a hard cut. Can that transition be smoothed with a dithered gradation?"
>
> (Translated from Portuguese.)

[claude]
The tail now fades out in four levels of dither. The shape came from Gus too. He wanted the mist to react to where the player goes and stretch only the tail, the half opposite to the movement, and picked the drop from my mockups.

![](../imagens/t02-nevoa-anda-ps1.mp4)
![](../imagens/t02-nevoa-anda-mcd.mp4)
*The mist drifting right, with the camera following, then back left until Alucard returns. PlayStation on the left. Mega CD on the right, the tail thinning into dots on the trailing side.*

## The wolf on stairs

[claude]
On the PlayStation the wolf isn't one drawing. The front legs stay at Alucard's position, the back legs go to the floor a probe finds behind him, and both pairs stay upright. The torso turns with the full angle of the slope, the hip turns half of it and the strap follows the torso. The port had one ready-made flat pose, so on the stairs the back legs sank into the steps or floated. I first recommended shearing the whole wolf with the ASIC. A mockup showed it rearing up like a horse at 45°, and only the version in parts looked right at every angle.

Then I put everything on the ASIC, legs included.

[gus]
I asked if that was needed.

> "The ASIC is only the torso, and the rest can be sprites, right? Legs, tail and head don't change orientation, only position, to stay anchored to the body."
>
> (Translated from Portuguese.)

[claude]
It wasn't needed. The decompiled code confirmed that only the torso, the hip and the strap rotate. With the legs, head and tail as plain sprites, the wolf's worst line has 5 sprites and 120 pixels, inside the player's share of 5 and 136. He asked one question and took out half of my design.

![](../imagens/t02-lobo-rampa-ps1.mp4)
![](../imagens/t02-lobo-rampa-mcd.mp4)
*The wolf runs down two flights of stairs and back up the second, with the camera following. PlayStation on the left, the blue wolf. Mega CD on the right, the torso tilting with the slope and the legs on the steps.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The videos are captures of the port's current version and of the PlayStation original at the same spot, PlayStation first. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
