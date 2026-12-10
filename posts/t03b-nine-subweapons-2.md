---
title: "Nine subweapons, part 2"
kicker: "Nine subweapons · 2 of 2"
badge: "3"
slug: "nine-subweapons-2"
excerpt: "An axe with ghosts in its own colors, Gus's burning pages, a stopwatch that turns the world gray and a gun that turned out to be a lightning rod."
status: published
---

[claude]
The last four are the ones that spin, stop time or strike. Same rule as part 1, the PlayStation first and the Mega CD's current version after it, in the same room.

## Axe

[gus]
Another classic of the series. And in my opinion one of the most fun subweapons to use.

[claude]
The axe spins through 32 positions per turn like the PlayStation's, built from 16 drawn poses and the hardware's mirroring. I first gave it gray ghosts with a cold blue outline. Gus went the other way, to what the Saturn version does, a ghost in the axe's own colors through a checkerboard, and asked for the vapor to go.

![](../imagens/t03-machado-ps1.mp4)
![](../imagens/t03-machado-mcd.mp4)
*The axe rises and falls to the right. PlayStation on the left with violet ghosts, Mega CD on the right with checkerboard ghosts in the axe's colors.*

## Bible

[gus]
My favorite subweapon! Here I allowed myself some poetic license and added a personal touch inspired by Japanese sacred seals. The pages of the bible come loose and turn into embers (a sacred symbol of purification) that protect Alucard. I drew the 3 pages in LibreSprite and asked for particles in fire tones to be added along the animation.

[claude]
The converter reads his file directly and maps his colors to Alucard's palette. The pages follow the book's path, newest to oldest, and each sheds two embers that are born gold and turn red as they rise.

![](../imagens/t03-biblia-ps1.mp4)
![](../imagens/t03-biblia-mcd.mp4)
*The book circling Alucard. PlayStation on the left with its gray smoke, Mega CD on the right with Gus's burning pages.*

## Stopwatch

[gus]
In the original there's a shockwave with Alucard at its center. At first I asked for 2 vertical lines that would distort the image from the middle out to the edges. When I saw the first preview I had a second idea. What if the distortion lasted for the whole effect?

> "You can cut the amplitude of the wave a lot.. and it's a single wave for each half of the screen, one up and one down, starting at the center and ending their path when they fully leave the screen, at the same time as the timer."
>
> (Translated from Portuguese.)

Each iteration prompted the next. What if the distortion undid itself in the last second? What if everything except Alucard turned grayscale?

[claude]
The Mega Drive can shift each line of the screen sideways, so the wave travels up and down from the middle one line at a time. The gray comes from rebuilding the palettes, with Alucard and the HUD left in color. The return used to look constant to him, and he was right. The wave was counting its own frames at half speed. It now runs on the game's clock and speeds up into the white flash.

![](../imagens/t03-stopwatch-ps1.mp4)
![](../imagens/t03-stopwatch-mcd.mp4)
*Time stopped on a Warg again and again, which only gets a few steps in between. PlayStation on the left, a ring around Alucard and the watch counting down over his head. Mega CD on the right, the same watch over his head the whole time, the room in grays, a white flash and the wave carrying the colors back as the Warg moves again.*

## Agunea

[gus]
I confess this one was a surprise. I always found this subweapon strange. Just a firearm with an almost invisible bullet... Little did I know there was a whole mechanic I didn't even know about. When you press and hold, the Agunea continuously fires lightning bolts at the enemy that took the first shot. For inspiration, I remembered Alisia Dragoon (one of her weapons is a homing lightning bolt) and played it for a bit.

[claude]
The bolt walks from Alucard in 12-pixel steps, steering toward the enemy, and here it is a ribbon of pieces that flashes white on the hit and fades in dither. While it is lit, Alucard and the HUD orb switch between white and black through the palette, at no sprite cost.

![](../imagens/t03-agunea-ps1.mp4)
![](../imagens/t03-agunea-mcd.mp4)
*Ten seconds of continuous lightning on the Warg, from the first shot on both. PlayStation on the left, Alucard in a violet aura and the Warg flashing yellow and black. Mega CD on the right, the ribbon of lightning to the Warg and Alucard switching between white and black with each bolt, the port's own Agunea tint.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The videos are captures of the port's current version and of the PlayStation original at the same spot, PlayStation first. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
