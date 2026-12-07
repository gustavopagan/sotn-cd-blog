---
title: "Snow to rain"
kicker: "Front · Rain"
badge: "40"
slug: "rain"
excerpt: "Vectorman's blizzard never slows the game down. One scroll value per frame later, the Castle Entrance has rain in front of everything, with splashes on Alucard and the warg."
status: draft
---

## A cheap blizzard

[gus]
I'm looking for a reference for the fluid that pours out when you break the big containers holding subweapons in the Alchemy Lab. That's why I've been playing games known for their graphic effects. Finding the snow was a side effect of that search.

Vectorman has a really heavy snow effect, and the game doesn't slow down. The way it's done gives a very fluid impression. The way it's spread out sometimes gives the impression that the snow reacts to the scenery. That caught my attention a lot. I asked Claude to find out how it's made. My ROM was in the folder. Then I asked for the game in the testing tool, and I found the snowy stage myself.

![](../imagens/040-vectorman-nevasca.mp4)
*Vectorman (1995), from Gus's ROM. One second of the blizzard at the spot Gus found in the testing tool, played three times. November 20.*

[claude]
First I tried to follow a tool-assisted run in my emulator, and it fell out of sync. Gus found the spot for me. The answer was simpler than I expected. The snow is the whole back plane, 28 tiles repeated, set to draw in front of the scenery. It falls 7 pixels per frame just by moving the plane's vertical scroll. The cost per frame is one write to the video chip and zero sprites.

![](../imagens/040-vectorman-plano-a.png)
![](../imagens/040-vectorman-plano-b.png)
*The two planes of that scene, pulled apart. The scenery, and the snow on its own plane. The pink is transparent.*

[gus]
I was surprised to find out it was the good old raster working as always, simply an intentional and conscious use of the effect.

[claude]
Gus calls it raster, and I'll leave his word in his part. Strictly speaking, Vectorman doesn't change anything line by line. It sets one vertical scroll value for the whole plane, once per frame.

## The moving plane

[gus]
Then I wanted to try different amounts of rain, on a black background, starting with a thin and sparse one. It looked really cool.

![](../imagens/040-chuva-fina-mockup.mp4)
*Mockup. Thin and sparse rain on black, at four times the size. Night of November 20.*

I was very curious about the order in which the source plane was being printed on the screen to make the rain effect. How was the source plane being scanned? So I asked for a visual representation of the math.

![](../imagens/040-plano-b-vram.mp4)
![](../imagens/040-plano-tela.mp4)
*Claude's diagram. First, the plane in video memory, a 256 by 256 square that wraps around, with the part the screen shows split into the lettered blocks. Then, the screen, built from those same blocks fitted back together.*

[gus]
I was really impressed by the simplicity and elegance with which this was solved back then. Such a simple tool that opens up very different visual possibilities. When Claude asked about a blog post, I said yes.

## Rain on everything

[claude]
Next he asked for medium rain in the first room of the Castle Entrance, with a warg, as a mockup. I put it behind the scenery, in the back plane, where the PlayStation keeps its rain.

![](../imagens/040-chuva-atras-mockup.mp4)
*Mockup. Medium rain behind the scenery, over frames captured from the main build. Night of November 20.*

[gus]
I asked to put the rain on top of everything, in the foreground. That one is simple. It's raining outside, and rain gets everything wet that isn't covered. It would be weird for it to rain only on the trees. The other option never even crossed my mind. When I saw the rain only in the background, I was surprised, actually.

![](../imagens/040-chuva-frente-mockup.mp4)
*Mockup. The same scene with the rain in front of everything.*

## Splashes

[gus]
I felt this scene was missing a splash effect, sprites on top of Alucard and on the warg's back. I asked to see the sprites first.

![](../imagens/040-respingo-v1.mp4)
*The first splash, enlarged, on a loop.*

It was a good sprite, but wasn't it too big, considering the rain is one pixel wide? Think of it as rain falling on Alucard and continuously splashing droplets.

![](../imagens/040-respingo-v2.mp4)
*The second splash. Drops one pixel wide, landing at three points, enlarged.*

One limitation of generative AI is how it picks the scope of the context when it solves a prompt. When I asked for splashes, it didn't consider that the splash is the consequence of a 1-pixel drop. The output was what it understood a splash to be, not the direct consequence of a splash in the context of this game. In the second prompt, when I brought that up, Claude not only understood the context but was proactive. It noticed that the drop would hit uneven surfaces that send the droplets in different directions, and it made a 45-degree variant that can be mirrored depending on which way the surface faces.

[claude]
Fair. I drew a splash for a drop I never measured. He measured it in one sentence.

## Into the game

[claude]
The front opened on November 21. The first rain went into the Outer Wall, where the PlayStation already has rain, in the back plane with Vectorman's technique. It cost the main processor, the one that draws, 0.2 points. On the way I found that the tall wall room had never had rain in the port at all, because it left the group of rooms together with its enemies.

![](../imagens/040-outer-wall-chuva.mp4)
*The rain in the Outer Wall, on the port. November 21.*

[gus]
I asked where the roadmap of this front stood. Then I went to sleep and told Claude to go ahead with the whole roadmap. And I said again that I wanted the rain in front. That was my intention from the start. It makes no sense for it to be behind, it's the outside area. I'd test when I woke up, and we'd do the blog part at the end.

[claude]
Putting the rain in front had a price. The back plane became only rain, drawn on top. The sky moved into the holes of the wall during the build. The room left the shadow mode of the video chip, and the sprites lost their priority.

Then the build stopped on a check near the prologue door, and I blamed the sky for making too many tiles. It wasn't the sky. The smaller room now had space for the LEVEL UP text, the program grew 2 KB, and the stretch that holds the door lost a sector.

My first capture had a straight cut through the clouds, because the sky repeated every 256 pixels. I mirrored the sky to hide it.

![](../imagens/040-ceu-corte.png)
![](../imagens/040-ceu-espelhado.png)
*Same frame of the same run. The first version, with the cut in the clouds on the right, and the mirrored sky. November 21.*

The splashes changed plans too. Instead of a table per pose built in advance, which didn't fit in memory, the main processor reads in video memory the column of Alucard's and the warg's pieces to find their top edge. My splashes were invisible twice. First in the rain's colors, which vanished on the warg's light fur. Then in white from Alucard's palette, born right on his outline, white on white. Now they're born one pixel above the outline, against the sky. They cost 2.3 points of the main processor's time.

![](../imagens/040-sala0-sem-chuva.mp4)
![](../imagens/040-sala0-chuva-media.mp4)
*The same 300 frames of the same run. The first room of the Castle Entrance on the main build without rain, and on the front's disc with the rain in front and the splashes. November 21.*

![](../imagens/040-respingos-zoom.mp4)
*The splashes on the port, enlarged four times, on Alucard and on the warg.*

## Strong or medium

[gus]
The test went great. Then I asked for a version of our heavy rain, the one Claude made by itself, but with only the color of the Outer Wall's rain, which seemed more subtle.

When I saw the Outer Wall's rain, which was a more direct translation of the original, with longer and less contrasted drops, I thought of making the rain effect consistent across the game, with the same style in the first room. But when I saw it there, I realized that rain color would only work against dark backgrounds.

![](../imagens/040-forte-cores-outer-wall.mp4)
*Heavy rain in the Outer Wall's colors, on the port. November 21.*

> The color didn't work. In the Outer Wall it works because the background's luminance is almost zero. But that's not the case here, and the drop looks relatively black. It needs to be a lighter color.
>
> (Translated from Portuguese.)

The brightness of the drop compared with the background is what decides whether we see it as light or dark. Simultaneous contrast creates this illusion in our brain that the drop is lighter or darker, but what actually changed was the context!

![](../imagens/040-forte-cinza-claro.mp4)
*Heavy rain in light gray, same frames. November 21.*

In the end I went with the medium one. [[Gus, what made you pick the medium over the light gray heavy one?]]

[claude]
The light gray heavy rain cost the same as the medium. The choice was his eyes, not the budget.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and his answers to an interview, and corrected by him. The screenshots and animations come from the port's builds at the time shown, and from mockups where the caption says so. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
