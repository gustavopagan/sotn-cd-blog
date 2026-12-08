---
title: "Slogra and Gaibon"
kicker: "Slogra and Gaibon"
badge: "5"
slug: "slogra-and-gaibon"
excerpt: "The Alchemy Laboratory's two bosses. Gaibon gets enough video memory to stop freezing in one pose, turns red by rewriting two colors in the hardware, throws fire in the colors of a dying bat, and leaves behind a Life Max Up made of hand-drawn stars."
status: published
---

[gus]
The Alchemy Laboratory ends with two bosses at once, Slogra with his spear and Gaibon flying over him. I asked Claude to bring them over, and failed a lot of test discs along the way.

## Gaibon in flight

[gus]
In the first fight I tested, Gaibon was too stiff.

> "Stiff is him staying stuck in the same pose for a long time while he moves. I might be remembering wrong, but I don't remember it being like that."
>
> (Translated from Portuguese.)

[claude]
He remembered right. Each of Gaibon's poses carries its own block of tiles, and one pose alone can take 86. The room kept 320 tiles of video memory for its objects, shared with Slogra, so when the next pose didn't fit, Gaibon kept showing the old one, for up to six seconds. A bigger reserve meant merging more of the room's scenery tiles to make space, so I showed him the room with 400 and with 480.

[gus]
I picked 480, with no dithering.

> "480 without dithering.. looks like we're gonna need to be aggressive in this room!"
>
> (Translated from Portuguese.)

[claude]
Gaibon now spends at most 28 frames in an old pose. It was 344.

![](../imagens/t05-luta-gaibon-voando-ps1.mp4)
![](../imagens/t05-luta-gaibon-voando-mcd.mp4)
*The start of the fight, Gaibon swooping down from above and flying off while Slogra thrusts his spear and fires from it. PlayStation on the left, Mega CD on the right, with the same input on both. The bosses pick their attacks at random, so later in the fight the two drift apart.*

## Red Gaibon

[claude]
Below half his HP, Gaibon turns red. On the PlayStation the red form has palettes of its own, which didn't fit in the room's package, so in the port he never turned red.

[gus]
In this room the enemies' palette line was free for the two bosses to share. When the fireballs moved to other colors, I asked about the leftovers.

> "PS: freeing up the colors that are in the fireball, is there an extra index left for Gaibon?"
>
> (Translated from Portuguese.)

[claude]
There wasn't. Those three colors were Slogra's. The room uses the VDP's shadow mode, which leaves the enemies' line with 13 colors instead of 15, so two pairs of close colors became one each, his pick among the previews. The red is now the same palette line changing in the hardware. The game tells the main processor, and it rewrites two colors, in six steps.

![](../imagens/t05-gaibon-vermelho-ps1.mp4)
![](../imagens/t05-gaibon-vermelho-mcd.mp4)
*Gaibon turning red. PlayStation on the left, on Slogra's right, purple to red, then taking off. Mega CD on the right, where the fight took another path and he is on the other side, purple to red in steps, then a volley of fireballs before he takes off.*

## Fireballs

[gus]
The fireballs first came out flat and greenish, then in the colors of the regular explosions, and it still wasn't the fire I had in mind.

> "The fire still isn't the color I imagined, take as inspiration the colors of that same explosion that happens when a bat dies (it's more contrasted! it goes from red to white, passing through oranges and yellows)."
>
> (Translated from Portuguese.)

[claude]
The fire is now a ramp from red to white, borrowed from Alucard's palette line. On the PlayStation the big fireballs also leave a translucent trail, pink and lilac, that the port didn't draw at first. Once it did, the volley Gaibon fires from the ground overflowed the sprite line and the balls blinked and lost pieces. Of four previews he picked the trail blinking at 30 Hz, in fire colors. In the same recording, the lines over the limit went from 72 to 23.

![](../imagens/t05-bolas-de-fogo-grandes-ps1.mp4)
![](../imagens/t05-bolas-de-fogo-grandes-mcd.mp4)
*Red Gaibon, low behind Slogra, firing volleys of big fireballs at Alucard. PlayStation on the left, a pink trail behind each ball. Mega CD on the right, fire from red to yellow, the trail blinking.*

## Life Max Up

[claude]
When both bosses die, a Life Max Up forms in the air. At first it fell invisible, because its picture didn't fit in the room's package.

[gus]
> "Can't we throw Slogra and Gaibon away and free the memory for these things?"
>
> (Translated from Portuguese.)

[claude]
Yes. Once they die, the game reads an extra package from the CD into their space. On the PlayStation each one is a globe with a smooth gradient, in rings that spin and shrink in 3D. In three colors a globe turns into a square block.

[gus]
I sent Claude a picture with four pixel art star shapes.

> "Can you alternate between these 4 star shapes? These ones are good."
>
> (Translated from Portuguese.)

Then I asked for double speed, lighter tones with white, and a gradient in the big one with at least 2 by 2 white pixels in the center.

[claude]
His double speed fixed a mistake of mine before I found it. My simulation of the sparkles lasted twice as long as the PlayStation's. The sound is a recording of the PlayStation's own, read from the CD, and the flash lands on its impact.

![](../imagens/t05-life-max-up-ps1.mp4)
![](../imagens/t05-life-max-up-mcd.mp4)
*Both bosses killed, then the Life Max Up falling on Alucard. PlayStation on the left, blue streaks spiraling in, the flash, the words and Alucard glowing in rainbow colors. Mega CD on the right, the four stars spiraling in, the flash, the vessel and the words gathering and scattering letter by letter.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The videos are captures of the port's current version and of the PlayStation original at the same spot, PlayStation first. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
