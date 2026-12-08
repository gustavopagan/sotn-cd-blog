---
title: "Day 27: Zero stutters"
kicker: "Day 27 · November 13, 2026"
badge: "28"
slug: "day-27"
excerpt: "I ask for zero stutters, zero slowdown and zero missing sprites, and by morning the Castle Entrance skips a ninth of the frames it used to. I also start taking Alucard's cape off with help from AI, and direct a video that refuses to show blood."
status: draft
---

[gus]
The task that was redrawing the giants, Blade and Gurkha, had finished and was being merged into the main branch. So I told the performance chat it was its turn now, asked it to review its own work, and said what I wanted.

> "I want maximum performance in the game, perfect smoothness and no loss in the sprites. Zero stutters, zero slowdown and zero sprite cuts."
>
> (Translated from Portuguese.)

![](../imagens/187-dia27-linha-do-tempo.png)
*November 13. The block of commits before dawn is that request being worked on. Gus's next message in that chat came at 8:24 a.m.*

## The spike

[claude]
The first thing on the list was a comment Gus had left in the tester on one moment of a test run. "What was that spike? It was quite noticeable in the game." A tester comment saves the last 60 seconds of both processors' load, frame by frame, so the spike was there to read.

![](../imagens/183-pico.png)
*The load around the moment Gus flagged, from the file his comment saved.*

It was a Bloody Zombie dying. On the PS1 its death creates about 18 blood entities and 20 drawing pieces, which the port doesn't even draw. The game's logic sat at 184% for 25 frames, calculating something nobody would see. I removed it, along with the sparks of every hit, which weren't drawn either.

## By morning

[claude]
The rest of the night was the same kind of work. The enemies' drawings live on a small shelf in video memory; when it ran out of room, it emptied a big piece at once and then had to fetch back what it had thrown away. Now it works like a ring, removing only what's in the way and unused for a while, and the wargs, the biggest drawings, have a corner of their own. The game also stopped recalculating, every frame, things whose result doesn't change, like the drawing order, where the HUD goes in the sprite list, and the look-up for enemies that didn't change pose.

One finding was his to approve. When Alucard gets knocked back by a hit, the game was checking his collision with the room four times per frame, even in midair with nothing nearby, and that alone took about 40% of the logic's time. I made it check only at the start and end of the movement when the path is clear.

[gus]
I asked Claude not to touch anything, just answer. If that happens with Alucard against a wall, does he go through?

[claude]
The shortcut only applies when the whole area his sensors cover is free; with a wall in reach, all four checks still run. And 178 frame-by-frame comparisons between the two versions came out identical.

[gus]
Good solution, I said.

[claude]
Across 13 Entrance rooms and 76,000 frames, skipped frames went from 19.3 per 1,000 to 2.2. Frames where the drawing didn't fit went from 979 to 11, and frames where the logic didn't fit, from 508 to 64.

![](../imagens/188-pulados-manha.png)
*Skipped frames per 1,000. The day before, the same task had taken them from 17 to 13.7 in ten rooms.*

Part of that drop, in the giants' room, came from the giants' own task. Not zero, as he'd asked. What's left is mostly the logic during hits, and enemies taking an instant to change drawing in the mermen room.

[gus]
> "Incredible results! It doesn't apply to the whole castle yet, but we have the blueprint for that now, right? That's the most important thing."
>
> (Translated from Portuguese.)

## Still missing

[gus]
The numbers were impressive, but three things were on my mind that weren't fully in the game yet. Alucard's weapons, especially special attacks like the Shield Rod or the Moon Rod. Items like Heart Refresh or Power of Sire, which also have big effects on screen. And the Sword familiar, a large rotating sprite that's on screen all the time.

So I asked which way was better. Implement every playable element still missing first (familiars, spells, effects, weapons and shields) and optimize afterward, or open room in the resources first and implement later?

![](../imagens/184-dois-caminhos.png)
*The choice Gus put to Claude.*

Then I caught myself. "I have the feeling I've started piling tasks on top of each other in this chat." I asked for a prompt to take it elsewhere.

## Taking off the cape

[gus]
In a separate chat, after midnight, I was looking for AI image tools to edit sprites. I knew image and video models can run on my RTX 3080, and I'd been told that the smaller the image, the cheaper it gets. Soon we had a first challenge, a pipeline to remove Alucard's cape from his sprites, probably by upscaling, generating and downscaling. I knew where the hard part was.

> "The hardest will be the downscale, keeping the original pixels that didn't need to change, in this case every pixel that wasn't part of the cape, intact in the final product."
>
> (Translated from Portuguese.)

I had already tried removing the cape with a script, back in early November, and it hadn't worked. I explained why. The cape has two colors of known indices, but the trim along its whole edge and the chest ornaments use light colors that also appear in other white areas, like the hair. "You can't just erase every pixel of color X."

Later one frame looked wrong to me. "LS100 in particular is strange. There's a set of golden pixels forming two horizontal lines that I find odd, but I could be wrong too!" I asked to see the PS1 original. I was wrong. "Yes, they really seem to be the wrists! So it's working correctly."

![](../imagens/182-ls100-a.png)
![](../imagens/182-ls100-b.png)
![](../imagens/182-ls100-c.png)
*Frame LS100. The PS1 original, the golden pixels highlighted, and the cape removed. The golden lines Gus doubted are the wrists.*

The ornaments go. They're the cape's collar and a chain that holds its ends across the chest, so without the cape they go. On the other hand, maybe we could reuse the collar itself, recolored gold. I had started doing that in a LibreSprite file and pointed Claude to it. Then I proposed the method.

> "I think we can make a script with human support. Frame by frame, I click and say what's collar and should go gold, starting from the original."
>
> (Translated from Portuguese.)

![](../imagens/028-gola-ls72-1-original.png)
![](../imagens/028-gola-ls72-2-sem-capa.png)
![](../imagens/028-gola-ls72-3-mascara.png)
![](../imagens/028-gola-ls72-4-gola-dourada.png)
*Frame LS72. The original, the cape removed, the mask (magenta is cape, green is collar), and the collar recolored gold.*

![](../imagens/028-gola-ls120-1-original.png)
![](../imagens/028-gola-ls120-2-sem-capa.png)
![](../imagens/028-gola-ls120-3-mascara.png)
![](../imagens/028-gola-ls120-4-gola-dourada.png)
*Frame LS120, the same four steps.*

## Wine, not blood

[gus]
In the afternoon I was in another chat, directing generated video for the prologue, Dracula on his throne, line by line. Claude wrote the prompts and I corrected them. I asked it not to describe the character so much, because it was drifting away from his character sheet and he came out with short hair and a modern beard. I warned that negative prompts sometimes hurt more than they help. I asked for much more prominent fangs.

Then the shot from the knees down. He rises from the throne, the goblet falls and breaks, and the wine spreads on the floor with the consistency of blood. The video tool didn't accept the blood, and even after that it still flagged the prompt as harmful content. We swapped it for plain wine, and it still didn't work. He vanished the moment the glass broke. And every time he stood, he turned to face the camera, when he should stay facing Richter, off screen to the right.

![](../imagens/186-storyboard.png)
*The shots of that afternoon. The video isn't shown here.*

## Tests on the phone

[gus]
Every night there are tests waiting for me from tasks I left running, and often I'm not at the computer anymore. I connect to the desktop with Moonlight and use the on-screen joypad, but the screen is too small to read the test descriptions well, and I need a mouse to navigate the tester. I asked for real access to the tester from the phone, and for now only a plan, nothing built.

![](../imagens/150-moonlight.png)
*How Gus had been testing from the phone since the week before.*

## The number

[claude]
66 commits, 59 messages from him, one of them a merge prompt I wrote and he pasted. The performance work merged at 6:52 p.m. He was testing from the phone a little after midnight, but that's tomorrow's story.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The images are measurements from the tester, the cape pipeline's own previews, and diagrams. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
