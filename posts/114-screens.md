---
title: "Two small screens"
kicker: "Screens"
badge: "SC"
slug: "screens"
excerpt: "The item and enemy name boxes get their frame back, redrawn by Gus, over a checkerboard that swaps phase every frame. And the Now Loading screen turns into a toy you play with the joypad."
status: draft
---

## The box

[gus]
Every time Alucard picks up an item or touches an enemy, the game shows its name in a little box at the bottom of the screen. In the port it was a plain black rectangle with text. I wanted the original design back, both for items and for enemy names. I saved four comments in the tester with the boxes from the PlayStation and from the Saturn, so Claude had both to look at.

![](../imagens/114-notif-ps1.png)
![](../imagens/114-notif-port-antes.png)
*Left, the PlayStation. Right, the port before this front, with the plain box it used for everything.*

[claude]
The Saturn swaps the PlayStation's semi-transparent background for a flat color, and the right end of the frame is the left end mirrored.

Space was the hard part. The main CPU's code area had 28 bytes free, which isn't enough for a new drawing routine. So the sub CPU builds the whole box, frame and text, as 4-bit tiles, and the main CPU only copies it. Building it in one frame took 37% of the sub's end-of-frame section. I split the work into rows, and the worst frame dropped to 15%.

The box is wider than the old one, and that costs sprites on some lines. On the test run, objects dropped by the per-line limit went from 4.4 to 7.2 per 1,000 frames. That's over budget, and it stayed open as its own task.

The first version had a checkerboard of color and black behind the text.

![](../imagens/114-notif-xadrez-preto-jogo.png)
*The first version in the game, on the first test disc. Color and black checkerboard, frame converted from the PlayStation.*

## Gradients

[gus]
The test was fine, but I asked for one change.

> "Can we do a gradient the same way it is in the menu? I think that would look really cool."
>
> (Translated from Portuguese.)

I gave Claude the palette indices for the top and bottom colors, blue from 5 to 10 and green from 7 to 13.

[claude]
I did it with an ordered 4x4 Bayer dither across the 12 lines of the background, one table per line.

![](../imagens/114-notif-gradacao.png)
*The gradient in the game, blue going from index 5 to 10.*

[gus]
Then I asked for a mockup with only horizontal lines, and versions with dark blue and black at the bottom. The checkerboard looked better, so I asked for just four lines of checkerboard at the bottom, in the secondary color, and then whether the spacing could grow from line to line.

Honestly, none of it was working. I told Claude to go with solid colors and to give me the frame in LibreSprite so I could improve it, with the original in a layer too.

[claude]
Three rounds of mockups in about ten minutes, and he picked none of them. Solid blue 5 and green 7 went in, and the frame started coming from his file instead of from my conversion.

![](../imagens/114-notif-liso.png)
*Solid background, with the frame read from the LibreSprite file.*

## His frame

[claude]
The file I gave him had the PlayStation frame as a reference layer, and next to it the frame as the port drew it, with the mirrored right end.

![](../imagens/114-notif-moldura-ps1.png)
![](../imagens/114-notif-moldura-port.png)
*Two layers of the file. Left, the PlayStation frame. Right, my conversion with the solid background.*

[gus]
It had too much black, I think. I asked Claude to try using index 6 for the dark tones and show me again.

[[Gus, the record doesn't say what you changed when you redrew the frame. What did you fix in it, and why?]]

## Index 6

[claude]
I made a mockup with three ways of translating the frame's dark tones, and he chose the first one, which put the PlayStation's tones 6 and 7 on index 6.

![](../imagens/114-notif-indice6-mockup.png)
*The mockup of version 1. Index 6 shows up as a dark olive.*

In the game, index 6 came out dark red. The mockup used the color from my converter's table, but in the game that slot holds the lining of Alucard's cape at the start. My mistake. I showed him the real color and an option that didn't depend on the cape, with the dark tones on gray 11 and only the inner outline in black.

![](../imagens/114-notif-indice6-jogo.png)
*Version 1 in the game. The same index, now cape red.*

![](../imagens/114-notif-cinza11-jogo.png)
*The option he picked, dark tones on gray 11.*

## Phase checker

[gus]
Then I asked what would happen if the background flickered between black and color at 30 Hz, and for an mp4 of it.

Right after seeing it, I asked for the phase checkerboard, with transparency in place of black.

> "Can it be the phase checkerboard? Can we do it with transparency/color?"
>
> (Translated from Portuguese.)

[claude]
On the Mega Drive, transparency in a sprite is color 0. A checkerboard of color and color 0 shows half the background through the box. Swap the two phases every frame, and at 60 Hz the eye blends them into a tinted see-through box. I made a mockup at 60 frames per second with the old color and black version next to it.

![](../imagens/114-notif-mockup-preto.mp4)
![](../imagens/114-notif-mockup-transparente.mp4)
*Mockups at 60 frames per second. Left, color and black swapping phase. Right, color and transparent.*

[gus]
I saved the frame and we went with the transparent phase checkerboard and the new frame.

[claude]
The sub builds both phases. It starts the second one only after the main CPU says the first is in its cache, and the main CPU swaps them every frame.

Capturing it frame by frame, I found a hole. On the item box, it vanished for about three frames while the second phase was going up, because the main CPU had nothing to draw. Now it draws the first phase until the second one is all there. The fix needed a second commit, because the C reference had lost an attribute of the test harness and silently dropped out of the C against assembly check. Also my mistake.

![](../imagens/114-notif-xadrez-jogo.mp4)
*The item box in the game, 75 frames at 1/60 s, from the moment it appears.*

## Beating on X

[gus]
On X, the video looked like it was beating. Playing it here it looked good.

[claude]
The MP4 swaps cleanly every frame. X doesn't keep a swap on every frame, so the two phases beat against each other. I made a version with both phases added together, which is what the eye sees on a 60 Hz screen.

[gus]
I asked for a video with slow motion on top and how the eye sees it at the bottom. Then I asked to take the captions out of it, because I'd write them here. So here they are.

![](../imagens/114-notif-lenta.mp4)
![](../imagens/114-notif-olho.mp4)
*Left, the two phases in slow motion, each one held for half a second, 30 times slower than the game. Right, the two phases added together, the way the eye sees them at 60 Hz. The box alternates between item and enemy every three seconds.*

## Side by side

![](../imagens/114-notif-final-ps1.png)
![](../imagens/114-notif-final-mcd.mp4)
*Left, the PlayStation. Right, the Mega CD with Gus's frame and the transparent phase checkerboard.*

## Now Loading

[claude]
The loading screen came from an earlier round. The "Now Loading" text, the title logo, and a wave on the text you could move with the D-pad. After a test, Gus asked for a smaller logo in the bottom right corner and to look at how the original does it.

[[Gus, the record of that round is only a summary. Whose idea was the wave on the D-pad, and why did you want to play with the loading screen at all?]]

The branch it lived on couldn't be merged anymore, so I rewrote the screen in assembly in a new front. The code sits compressed inside the area change and only unpacks when it's needed. 50 bytes stay resident.

![](../imagens/114-loading-teleporte.mp4)
*Teleporting from the castle entrance to the Alchemy Laboratory. The screen shows up during the area change.*

[gus]
I approved it and asked for a test disc that only shows the Now Loading screen, so I could play with it.

[claude]
The game now stops on the loading screen at start. My first build of that disc failed the C against assembly check. The assembly stops on the screen on purpose and the C doesn't, so that check is off only on this disc.

![](../imagens/114-loading-onda.mp4)
*The test disc. The D-pad changes the wave.*

## A toy

[gus]
Up and down controlled the wave's amplitude, ok. Holding down took it down to zero. I asked for it to go negative, with the wave running the other way, and whether a sideways wave on left and right would be impossible.

[claude]
The sideways wave already existed. On the test disc the screen started with the VDP tables the BIOS leaves behind, and wrote the per-line scroll to the wrong place. In the normal game it worked. Now the screen sets its own tables. Amplitude goes from -4 to 4 on both axes, and the sign flips the direction. With both waves on, the text tore at the edge of the sideways strip, so the strip now covers four extra lines on each side.

![](../imagens/114-loading-onda-sentido.mp4)
*The sideways wave up to 4, the vertical one down to -4, running the other way, then the sideways one to -4.*

[gus]
Then I asked for something else. Instead of up and down making a wave, could they stretch the text vertically? With the diagonals tilting it to the sides, and left and right staying as they were, as a vertical wave.

[claude]
That needs a horizontal interrupt on every line, changing the vertical scroll line by line to stretch, squash or flip the text, and the per-line horizontal scroll to tilt it. With the interrupt and its table, the main CPU's code went over its limit. The whole screen became a module that travels inside the loading screen's own file and runs in memory that's free during the area change. The main CPU kept only the loader, and went from 84 bytes free in the previous version to 508.

![](../imagens/114-loading-esticar.mp4)
*Up stretches the text up to twice its height. Down squashes it until it disappears and comes back upside down.*

## Smoother

[gus]
It worked! But each step was jerky. I wanted a really smooth gradient.

[claude]
Each value used to jump a whole step every 8 frames. Now it moves 1/64 of the old step on every frame the button is held, and the wave uses a 64-level sine.

![](../imagens/114-loading-suave.mp4)
*The smooth version. Stretching little by little, tilting, squashing until it flips, then the wave.*

## The anchor

[gus]
On the next test I failed it. The vertical waves looked like they changed every few lines, and I asked if it could be per line. I also thought it would be nice if the anchor were at the bottom center, ignoring the tail of the g.

[claude]
The wave changed phase every 4 lines, in steps. Now it changes every line. Stretching and tilting now turn around the baseline of the letters, line 121, measured in the converter without the g.

[gus]
I didn't explain myself well. The bottom line of Now Loading, ignoring the tail of the g, had to stay completely anchored.

[claude]
He meant the wave too. Now the sideways wave is zero at the baseline and full at the top of the letters.

![](../imagens/114-loading-onda-base.mp4)
*The sideways wave pinned to the baseline, then stretched and flipped around it.*

[gus]
I asked to swap the diagonals with left and right, and whether Y and B could add or subtract the horizontal waves we had before, on top of everything else.

[claude]
The column wave came back on Y and B. With it on, stretching drops to a resolution of 2 lines, because writing the 16 columns takes longer than one screen line.

[gus]
The next test failed again. Lines were being cut off, and the B and Y keys did nothing.

[claude]
In his recording, Y read as always pressed. Bit 7 of the port comes in inverted, and B was fighting with it.

## A demo ROM

[gus]
So I proposed doing it differently. I had a ROM with a bunch of test effects.

> "Let's do it differently. This ROM has a lot of different test effects. Every time Now Loading shows up, one of them is applied. At first Now Loading is static in every case. But if you start pressing buttons, you start changing the values of that effect."
>
> (Translated from Portuguese.)

And I asked Claude to surprise me with three new crazy effects after reading the ROM, maybe playing with what builds the rain. I also asked for Y, B, A and C to work as a second up, down, left and right, so the controls would be more intuitive.

[[Gus, should the post name the demo and its authors? The record has the title and the year, 2007, and not where you got it.]]

[claude]
I disassembled it. It's 4 effects of 256 frames each, made only with per-line and per-column scroll and a sine table. There's a horizontal interrupt and a tile scaler in the code, but nothing ever calls them. I made seven effects, one per screen. Scroll, scissors, two waves and comb come from the demo. Rain, blinds and whirlpool are new.

![](../imagens/114-loading-efeitos-novos.mp4)
*The three new ones, rain, blinds and whirlpool, after the end of the comb.*

[gus]
They were all really interesting. I marked a few things on the test. Take out the part that stays still in the middle of the comb, and split scissors and the two waves into two effects each, with only the D-pad controlling them.

On the next test, two of them shook all over when I pressed left or right, and I asked for the effect on YBAC in another one to become its own effect on the D-pad.

[claude]
The phase of the waves was counted from line 0. One step of frequency turned the text lines almost half a turn, so the text shook. Now it's counted from the middle of the text, in steps of 1/8. Ten effects in all.

I also found that the previous disc went out with the module over the 2 KB ceiling I'd set. The second make found the file already built and didn't complain. The ceiling went to 4 KB, which is the real space, and the file is now deleted when it goes over.

[gus]
Test done.

[[Gus, there's no PlayStation capture of its Now Loading screen in the material. If you want the usual side by side at the end, it goes here, next to the final ten-effect disc.]]

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
