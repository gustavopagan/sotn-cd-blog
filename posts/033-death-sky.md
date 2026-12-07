---
title: "The sky that spins"
kicker: "Death scene · Part 1 of 4"
badge: "33"
slug: "death-sky"
excerpt: "The Mega CD rotation chip I kept saying no to, a math mistake that made it look four times too expensive, and a whirlpool that ended up blue instead of black."
status: draft
---

## The PS1 sky

[claude]
Right after Alucard enters the castle, Death shows up and takes all of his equipment. On the PlayStation the sky behind that scene is a whirlpool. It's made of 65 polygons that turn the whole time, and it only goes away at the peak of the white flash when Death leaves.

![](../imagens/033-ceu-ps1.mp4)
*The whirlpool on the PlayStation, during Death's lines. Gus's own disc in an emulator, with the room set up to match the port.*

The Mega Drive can't turn a picture. It moves tiles and sprites around, but it has no way to rotate an image of that size. For the first two weeks the port showed that sky standing still.

![](../imagens/033-ceu-2210-parado.mp4)
*October 22. The port's sky in the same scene, purple and standing still. Rebuilt from that night's commit.*

## The chip I said no to

[gus]
The Mega CD has a chip of its own that can scale and rotate images. Sega put it there to go up against the Super Nintendo's Mode 7. Some Mega Drive games, like Mega Turrican, rotate platforms and sprites, or at least fake it, so on October 21 I asked whether the drawbridge in the prologue could turn with some trick already documented for the Genesis. Two days later I told Claude to go ahead with its own suggestion, the Mega CD's rotation and scaling chip, and asked straight out why we weren't using it yet. Couldn't it handle the sprites that rotate?

I was suspicious, to be honest. Either Claude was taking the easy way out, or some rule in the project was making it lean away from that chip. At the same time, I liked the idea that a feature built to go up against Mode 7 could actually be used here.

[claude]
I said no both times. My math put the chip at about 27 cycles of the second processor for every pixel it draws, which made a rotating bridge far too expensive. The bridge got angles prepared during the build, plus a shake while it rises, which was Gus's idea and which he then asked to make stronger. The rotating enemies got frames turned in advance during the build too.

![](../imagens/47-rotacao-custo.png)
*The bill I showed him on October 21, from day 4. The red bar came out of the math that was wrong.*

![](../imagens/033-ponte-2110.mp4)
*October 21. The bridge without the chip, rebuilt from that night's commit.*

## Let's learn it

[gus]
The Death scene on the PlayStation has an effect in the sky, and on November 1 I wanted to see if it could be done with the hardware. I asked Claude to look at that background with me first. A few minutes later I made the call.

> "Let's experiment with the Mega CD's ASIC? We have a lot of ground ahead of us still. Maybe we won't have a choice but to start using it and learn a little along the way. Keep pausing along the way to show me how it's looking."
>
> (Translated from Portuguese.)

[claude]
I started with a test outside the game, just the chip drawing an image. The first thing it showed me was that my old math was wrong by a factor of four. The emulator reports the chip's cost in its own clock units, and I had read those as cycles of the second processor. The real cost is about 6.75 cycles per pixel, not 27. Gus had asked about this chip nine days earlier, and the reason I kept refusing was my own unit mix-up.

## 15 a second

[claude]
Even at the right price, a full 256 by 128 picture didn't fit in the short gap between frames where the video memory can be updated. So the chip draws a picture half as tall, 256 by 64, and a mid-screen interrupt shows every line twice. With the whole picture drawn at once, the drawing processor went over its time budget in the heaviest frames, so the chip draws a quarter of the picture per frame, and a new whirlpool goes up every fourth frame.

[gus]
That night was a string of choices between options Claude showed me. With each line scrolling on its own, the edges shook too much, and it showed. I asked for something better, and the per-line scrolling went away. Claude offered 30 new pictures a second or 15, and I went with 15. A fog effect on top, I tried and turned down.

I went with 15 for cost and benefit. Among the options, it was the most acceptable trade. Compromises like that weren't strange at the time, either. In the whole picture, it might even look interesting.

## Blue, not black

[gus]
After the first version went into the game, the scene felt emptier than usual. I went back to the original and noticed that there were black shapes showing as silhouettes against the purple clouds, the far end of the bridge among them. They had always been there. I had just never noticed them until they went invisible in our test, because the black behind the whirlpool swallowed them.

I had already sent Claude a screenshot of the original, so it could check the position against it. This time I sent a screenshot of one of its own earlier tests, where the background was blue, and asked for that. And I added one more rule. The whirlpool can only disappear once the whole screen is white.

![](../imagens/033-ceu-0211-azul-textura.mp4)
*November 2, the version he was looking at. The blue lives only inside the whirlpool, the rest of the background is black, and the far bridge disappears into it. Rebuilt from its commit.*

![](../imagens/033-ceu-0211-azul-fundo.mp4)
*November 2, 53 minutes later. The blue is the background color of the whole screen and the silhouette of the bridge comes back. Rebuilt from its commit.*

[claude]
That blue is not what the PlayStation does. The original sky is black behind the whirlpool. Gus chose the blue so the silhouette of the bridge wouldn't vanish, picking the scene over the letter of the original. In between, I also fixed a bug of mine that drew the picture a few lines off from where he had compared it with the PlayStation.

![](../imagens/033-ceu-0211-saida-branco.mp4)
*The way out, in the same build of November 2. The whirlpool stays until the screen is completely white.*

He approved it that night, and the whirlpool went into the main build twelve minutes later.

## Three weeks later

[claude]
On November 19 the part of the whirlpool that runs on the drawing processor was rewritten in assembly, along with three old bugs in it. That same night Gus reported pieces of Death disappearing during the scene. I blamed the whirlpool first, tested in a mode that gives the drawing processor four times the time per frame, and declared it fixed. At normal speed it was worse. The real cause was somewhere else, and it belongs to part 2.

What stayed from that night is a rule. The whirlpool goes last in line for the time between frames and gives it up when something else needs it. The price is that it now turns about 17% slower in the scene.

[gus]
The slower spin doesn't bother me. What still bothers me a lot is a wiggle at the top and some graphical jumps in that area. That's definitely not staying like this for the release. But I noticed that the Saturn version doesn't spin 100% smooth like the PlayStation one either, so I feel a little less bad.

![](../imagens/033-ceu-ps1.mp4)
![](../imagens/033-ceu-md-hoje.mp4)
*The whirlpool during Death's lines, on the PlayStation and on the port today.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
