---
title: "A coffin on film"
kicker: "Save room"
badge: "SV"
slug: "save-room"
excerpt: "The save room's crystal and coffin become a pre-rendered movie streamed from the CD, the dialog boxes get the pause menu's flourishes, and the game learns to save on the Mega CD's own memories."
status: draft
---

## Why a movie

[gus]
I wanted the coffin in the save room to work, even if it wasn't really 3D. It had to look pretty, run at a decent frame rate and have an acceptable texture, and the way it was, it looked really bad. We had come a long way in the project since the last try, so I asked Claude if we had learned anything new that could help.

[claude]
We had. From the moment the crystal explodes, the PlayStation plays the same sequence every time. Nothing the player does changes it. The castle door had already taught us that a fixed sequence can be shipped as finished pictures. So I proposed rendering the PlayStation's own polygons on the PC, frame by frame, and streaming them from the disc as a movie.

[gus]
I had been thinking about the Mega CD's standout features, and how they would have been used to pull off the game's events back then. FMV was part of what made the Mega CD new, and using it as a graphic resource in the 3D parts fits the project really well.

![](../imagens/111-sv-ps1-cristal.png)
![](../imagens/111-sv-ps1-caixao.png)
*The PlayStation, the target. The crystal floating over the carpet, and the coffin it turns into, cross and all.*

## The room first

[gus]
Before the coffin, the room. Every save room in the castle should have the same palette available, so we could tune it once and have all of them look good. Nobody else ever shows up in there, only Alucard, his familiars and his weapons, so all the palettes are free for the room to use.

The carpet under Alucard's feet looked strange in the previews, and the light walls had become too colorful. I asked to bring the carpet's reds closer to the background's reds, so both could share them and get a better gradient. Then I asked for a page where every color index had a slider, with the preview updating live, and after that, a pencil to paint any tile with the colors of its own palette line, and a stamp to copy tiles around.

I painted 22 tiles around the carpet myself. I asked Claude to use the free colors as in-betweens, to smooth out the reds on the wall, and to use dithering in the middle, where index 15 showed up, to blend it in better. Then I approved the room, and asked to keep the editor as a standard tool for the rest of the port.

[claude]
All 54 save rooms in the game load the same graphics and palettes from the same file, so one approved room is 54 approved rooms. In the build, each tile of the room is matched against the tiles Gus painted, and only the ones he didn't touch go through the regular conversion.

![](../imagens/111-sv-sala-antes.png)
![](../imagens/111-sv-sala-depois.png)
*The save room in the game on November 24, before and after Gus's palette. The coffin on the carpet is the 2D one he drew in October, still in place while the movie was being built.*

## Edges behind him

[gus]
The 15 pictures per second in the heavy parts of the first preview didn't bother me. One detail, though. Before the coffin is assembled, there's a moment where only its white wireframe shows. Since the coffin is 3D on the PlayStation, I asked Claude to check whether any of those white edges pass behind Alucard while it spins.

[claude]
They do. The wireframe has 18 lines, and each one sits at the depth of the triangle it belongs to, some in front of Alucard and some behind. Between 10 and 12 of them are behind him at any time, and in 60 of the 66 frames of the spin an edge disappears behind his body, up to 52 pixels of it. A movie can't put a line behind a sprite that moves, so the movie is drawn in layers. What sits behind Alucard goes on a background plane, together with the room. What sits in front goes into sprites. During the wireframe phase the whole frame goes into sprites.

## The crystal

[claude]
My first crystal was drawn live by the sub CPU, with a rasterizer in 68000 assembly. The first disc ran the sub at 145% of its frame. After a few rounds it ran at 7.6 pictures per second, with the sub at 82% in the 95th percentile.

[gus]
I rejected it. It had very little definition. The spin was important too, but the exaggerated sharpness of the PlayStation's 3D doesn't match the Mega CD's look, and the motion blur of FMV has a charm that belongs to its time.

[claude]
So the crystal went into the movie too. The first player stuttered, and Gus caught it on his phone.

> "It spun in jolts, and if I moved around a lot the crystal scrambled for a moment."
>
> (Translated from Portuguese.)

The scrambling was mine. The flag that says a picture is ready lived at the same address in Word RAM that the sub uses for the water every frame, and the save room's module wasn't even being rebuilt when that address changed. I also settled on 20 pictures per second at a fixed pace, instead of up to 30 at an irregular one. The disc couldn't feed 30 with room to spare, because of the pauses between bursts of reading.

Then the crystal got its heartbeat. Its angle comes from the same clock as the pulse, so the idle crystal is a 34-second loop of 3 turns and 16 beats, 683 pictures, 1.1 MB on the disc.

## The explosion

[gus]
When the explosion and the coffin came in, the white wireframe was a mess. It looked like there was more than one. On the PlayStation there are only the edges of the coffin, not every line of the model.

[claude]
He was right. The 18 lines on the PlayStation are the hexagon of the front, the hexagon of the back and the 6 lines joining them. My renderer joined the back corners to the center of the face, and the motion trail doubled the outline on top of that.

[gus]
The next one was cleaner, but it hiccuped at one point instead of playing the whole movie smoothly.

[claude]
The movie reader took one sector per interrupt, 60 per second. The drive delivers 75. Every half second the CD controller's buffer overflowed, the wrong sector came in, and reading it again cost about 16 frames of seeking. Now the reader keeps reading until the end of each stretch, and takes a second sector in the same interrupt when one is waiting.

The coffin's last stretch was the stubborn one. Gus wanted it to stop facing the camera exactly when "Data saved." comes up. That took four discs, and on two of them it still stalled for a moment just before. I blamed the save to memory. It was the drive seeking. The fix was making the front-facing picture the last one of the block that is already loaded.

![](../imagens/111-sv-sequencia-final.mp4)
*The whole save in the game on November 29, saving to the internal memory. Crystal, the new menu, the explosion, the coffin and the way out, at 60 frames per second.*

## The dialog boxes

[gus]
The save room was still using the old dialog box design. I asked for boxes in the same position and with the same behavior as the PlayStation, designed after the flourishes of the pause menu, but with colors from Alucard's palette, like the item notifications and enemy names.

![](../imagens/111-sv-dialogo-antigo.png)
*Before. The save question in the item notification box, at the bottom of the screen.*

![](../imagens/111-sv-mockup-placa.png)
*Gus's mockup, with the "Save" plate on top of the question.*

[claude]
I took the flow and the rectangles from the decompilation, and a converter builds every box from the flourishes in an Aseprite file. I drew the PSP version's button prompts at first instead of the PlayStation's. The first disc also made the boxes flicker, because the sprite budget, which counts in bands of 8 lines, saw the question's edge and the buttons' edge as one crowded band and started rotating all three boxes.

[gus]
When the boxes went into the movie, the frame came out reddish, and it should use the colors of the light wall. The buttons were also too low and not where the mockup had them. I asked to move the whole menu down, based on the screenshots I had sent. Then I asked for the menu to have top priority, and for every text and icon to sit at the right height inside its box, like in my mockup. Solving that, we'd have the save done.

[claude]
The reddish frame was mine. I had put it on palette line 3, which in the movie belongs to the crystal. The low buttons were also mine. I had mixed up the PlayStation's screen, which has 8 more lines at the top, with the mockup's. And the Yes and No were exactly where my own lettering layer put them, stuck to the top of the capsule. Gus's icons were centered. I had checked against the file, not against his screenshot.

![](../imagens/111-sv-mockup-slot.png)
![](../imagens/111-sv-jogo-slot.png)
*Mockup and game on November 29, twice the size.*

![](../imagens/111-sv-yesno-antes.png)
![](../imagens/111-sv-yesno-depois.png)
*The Yes and No before and after, centered in the capsule. In the first one the tip of the crystal also runs over the bottom edge of the question.*

The boxes also cost too much. On two lines the question and the buttons reached 12 sprites and 336 pixels, past the 256 the Mega Drive can show on a line. Gus OK'd making the box 2 pixels taller. The converter stretches the straight part of the frame instead of changing his drawing. Now the worst line is 9 sprites and 184 pixels, and the frames where the chip had to cut something went from 55 per thousand to none.

## Two memories

[gus]
Once the boxes were approved, I asked to swap the PlayStation's "Slot 1" and "Slot 2" for the Mega CD's own memories, the internal one and the RAM cartridge, with the BIOS icons. I edited the smaller icons myself. The first test said "Not enough memory." on the internal memory with 61 blocks free.

![](../imagens/111-sv-cartucho-escolhido.png)
*Choosing between the internal memory and the cartridge, on November 28.*

[claude]
The game was reserving space for the worst possible save. After that, the cartridge needed a real file system, written in assembly on the sub CPU. The first one wrote a broken directory, the name came out as "SOTNYAVE00", because the encoder used its own output buffer as scratch space. The test harness got that case.

![](../imagens/111-sv-cartucho-data-saved.png)
![](../imagens/111-sv-sem-cartucho.png)
*On November 28. A save written to the cartridge, and the same choice with no cartridge plugged in. This room still had the 2D coffin.*

The cartridge had one more surprise once the movie was in. Gus saw the coffin vanish when "Data saved." appeared, and come back when the box closed. A request to the cartridge leaves a mark on the word that tells the main CPU which room the crystal is in, and the main CPU was clearing it to zero. The crystal read "room 0", the main CPU thought the crystal had left, and put the room back over the coffin. It only happened with the cartridge, and every capture of mine saved to the internal memory. The fix cost 2 bytes.

![](../imagens/111-sv-tcf28-caixao.png)
![](../imagens/111-sv-tcf28-sem-caixao.png)
*The bug on November 29. The coffin facing front, and a few frames later the box opens and the coffin is gone.*

## A golden coffin

[claude]
On the PlayStation, if the save fails because the card is full or missing, the coffin shrinks while spinning until it turns back into the crystal. I asked Gus whether to keep the dithered return he had asked for, or follow the PlayStation. He answered.

> "You can follow the PS1, as long as it looks the same."
>
> (Translated from Portuguese.)

Then I found that on an error the PlayStation builds the coffin with the crystal's texture from the very start. A golden coffin.

![](../imagens/111-sv-ps1-caixao-normal.png)
![](../imagens/111-sv-ps1-caixao-dourado.png)
*The PlayStation. The coffin on a normal save, and the same moment with a full card.*

[gus]
Seeing the coffin with the crystal's texture was really weird. I asked for a recording of both side by side because I had never seen that in the game. On the PlayStation we start a game by picking an empty slot, so to see an error like that I would have had to swap the memory card for a full one in the middle of the game, which is very rare.

![](../imagens/111-sv-erro-ps1.mp4)
![](../imagens/111-sv-erro-port.mp4)
*From Yes to the crystal after a failed save, on December 1. The PlayStation, then the Mega CD with a full internal memory.*

## Twice the pictures

[gus]
Seeing the movie side by side with the original's save animation, the difference in smoothness bothered me. I knew Mega CD videos from back then ran at a reduced frame rate, but I still remembered them being a bit smoother. That's when I remembered a Coding Secrets video I had seen a long time ago, about how he pulled off the intro FMV of Sonic 3D Blast, and how impressive that was back then. I watched it again and thought, if our video runs at 15fps without line doubling, maybe we can improve it a bit with that.

Memory was tight, too. Alucard has a lot of resources allocated the whole time. During the save the player loses control of the character, so we can throw away what isn't being used and load it back at the end, before giving control back to the player.

[claude]
I measured first. The movie was showing 9.9 pictures per second in the explosion. The drive read fast enough, but only in 217 of 808 frames, and each stop cost about 22 frames of seeking. A simulator with the real sizes of all 992 pictures said that with half the lines, the trick Gus remembered, and a cap of 100 tiles per frame, it would get close to 20.

![](../imagens/111-sv-salvar-10fps.mp4)
*The Mega CD on December 1, before. About 10 new pictures per second.*

The target became one new picture every three frames. My first cap, 96 tiles per frame, went over the DMA limit together with the fixed part of the frame, so the movie only advanced every other frame. At 88 it worked. Measured in the emulator, the explosion and the assembly went from 9.9 to 11.9 pictures per second, and the end from 5.3 to 9.8. Better, but not 20.

![](../imagens/111-sv-salvar-20fps.mp4)
*The Mega CD on December 2, after.*

The faster movie had a cost. Skipped frames went from 9 to 14 per thousand. Each new picture rewrote about 300 cells of the plane, one video address per cell, and now it's one address per line. The worst frame wasn't even the explosion. It was the menu opening and uploading 182 tiles at once, now spread over 4 frames. In the end skipped frames went down to 6.5 per thousand.

## Continue

[claude]
On the PlayStation, loading a save puts you in the save room inside the coffin, which spins and opens. The port skipped that and started with the crystal. With the coffin back, it showed up about a second after the room lit up, with Alucard standing there alone. The first picture of the movie comes from the disc after the area loads. My choice was to keep the room black until the coffin is on screen, the way the PlayStation loads everything first. Gus approved it in the test.

![](../imagens/111-sv-continue-ps1.mp4)
![](../imagens/111-sv-continue-port.mp4)
*Continue in the save room on December 2. The PlayStation, then the Mega CD, lined up on the same step.*

## Side by side

[claude]
Between November 24 and December 2, the tests for this front on Gus's tester reached number 44. The sequence is the PlayStation's, step by step, and the pictures come from the disc.

![](../imagens/111-sv-salvar-ps1.mp4)
![](../imagens/111-sv-salvar-20fps.mp4)
*A full save, from Yes to the end, lined up on the Yes. The PlayStation, then the Mega CD on December 2.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
