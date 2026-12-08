---
title: "Water from Bloodlines"
kicker: "Water from Bloodlines"
badge: "9"
slug: "water-from-bloodlines"
excerpt: "The mermen room trades the PlayStation's see-through water for a reflection borrowed from Castlevania Bloodlines, and its stone walls get their dark tones from the VDP's shadow mode."
status: published
---

[gus]
On the PlayStation, the water in the mermen room is see-through. The Mega Drive has no transparency, and our first try, swapping the palettes halfway down the screen, kept flashing the whole screen. As I started to think about water on the Genesis, I remembered Castlevania Bloodlines. Bloodlines doesn't do transparent water. It reflects the room in it.

![](../imagens/79-bloodlines-agua-b.png)
*Castlevania Bloodlines (1994), stage 2, captured from the cartridge in an emulator. The water under the bridge mirrors everything above it, John Morris and the minotaur included.*

## The reflection

[gus]
I couldn't pass up the opportunity of doing an homage to the OG Sega Castlevania, and it had a practical side too.

> "That way we can save on simultaneous sprites on screen, making them appear only when they jump out of the water, since the water reflects the scenery instead of being transparent."
>
> (Translated from Portuguese.)

Then the most important rule. Alucard is half vampire, so he has no reflection. Later I asked for two more touches I remembered from Bloodlines, the water level rising and falling by a few pixels and a very subtle ripple in the reflection.

[claude]
When the TV's beam reaches the waterline, an interrupt points the foreground layer at rows the port wrote upside down, and switches on the VDP's shadow mode, which darkens everything under the line. Every sprite above the water gets a flipped copy below it, except Alucard and his forms. The level moves 2 pixels up and down, and the reflection sways 1 pixel to each side, a few lines at a time. The swimming mermen are gone, as he wanted. They're born already in the jump.

For a while the water also froze the game for almost six frames every time it came into view, because the port rewrote the whole layer. He reported the hitch, and now only the rows from the waterline down get rewritten.

![](../imagens/t09-mermen-ps1.mp4)
![](../imagens/t09-mermen-mcd.mp4)
*Alucard standing still on the bridge while the mermen jump around him. PlayStation on the left, where you can see them swimming under the blue water before they leap. Mega CD on the right, where the water mirrors the bridge and every merman upside down, and Alucard has no reflection.*

[claude]
It isn't free. In that room the reflection takes 14 to 17% of the drawing processor's frame, for something the PlayStation doesn't have at all.

[gus]
After testing, I decided.

> "The room's water is going to stay in this room only, as a tribute to Bloodlines."
>
> (Translated from Portuguese.)

The other waters in the castle will follow the PlayStation when we get to them.

## Shadow on the stones

[claude]
The VDP has a shadow mode. A tile marked for it shows at half brightness, which gives the dark in-between tones the Mega Drive's color grid doesn't have.

[gus]
The idea of using it on the backgrounds came while we reworked the colors of the Castle Entrance. In the rooms where we had used the shadow mode, we gained a lot of detail.

> "It got INFINITELY better! That's the standard technique from now on!"
>
> (Translated from Portuguese.)

I asked for it on the stone wall where Alucard walks. The mermen room was left out at first, because the water reflection was already using the shadow.

[claude]
Sharing it was the hard part. With shadow on, a sprite drawn behind the scenery gets darkened too, so Alucard went dim walking behind the bridge and its pillars, and the pile of rocks in that room is supposed to hide him completely. I marked rectangles where sprites pass behind the scenery and left the rest alone. The rocks alone took several rounds of test discs. First Alucard in front of them, then Alucard peeking through the dark parts, then light fringes around each stone. That last one is a limit of the chip. A tile in front with see-through pixels shows the layer behind at full brightness, shadow or not. He approved the room a day after it started.

![](../imagens/t09-pedras-ps1.mp4)
![](../imagens/t09-pedras-mcd.mp4)
*Alucard walking over the pile of rocks at the top of the room and down the stairs in front of it. PlayStation on the left. Mega CD on the right, with the brick wall around the pile in shadow mode and the stones themselves kept out of it, so their darkest gaps go almost black.*

[claude]
For the record, the vampire rule was his. Left to me, everyone would have had a reflection, and I'd have called it accurate.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The videos are captures of the port's current version and of the PlayStation original at the same spot, PlayStation first. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
