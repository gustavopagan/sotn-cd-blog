---
title: "Flashing without new colors"
kicker: "Front · Hit flash"
badge: "37"
slug: "hit-flash"
excerpt: "On the PlayStation an enemy you hit changes its whole palette every frame. The Mega Drive can't afford that, so we borrowed a trick from Castlevania Bloodlines and pushed it further."
status: draft
---

## Never noticed it

[gus]
I was testing the subweapons front with the axe when I noticed that the damage feedback was very different from the original. I had never paid attention to the original effect before! And it woke up in me the wish to do something like it on the Mega CD, even knowing there would be difficulties. That kind of adaptation is what gives the port its flavor.

So I recorded the same moments on both consoles in the testing tool and asked Claude to compare them frame by frame.

![](../imagens/037-ps1-golpe-warg.mp4)
![](../imagens/037-mcd-antes-golpe-warg.mp4)
*November 19. The killing blow on a warg, at the game's speed. On the PlayStation the warg swaps between a red palette and a dark one, with the drawing still visible inside. On the port as it was, it just blinks and is gone. The two captures are from different rooms of the Castle Entrance.*

[claude]
I called what the PlayStation does a red and black silhouette. Gus corrected me. Those silhouettes have drawing inside them, and it looked like a radical palette change from frame to frame. He was right. The PlayStation keeps special palettes for damage, a red one, a dark one and a rainbow one for critical hits, and the game rotates the colors inside them as it goes.

![](../imagens/037-paleta-critico-ps1.png)
![](../imagens/037-paleta-escuro-ps1.png)
![](../imagens/037-paleta-vermelho-ps1.png)
*The PlayStation's damage palettes as they come off the disc. Critical, dark and red, each row one step of the rotation.*

![](../imagens/037-paleta-critico-mega-drive.png)
![](../imagens/037-paleta-escuro-mega-drive.png)
![](../imagens/037-paleta-vermelho-mega-drive.png)
*The same three palettes in the closest colors the Mega Drive can show.*

## Nothing else changes

[claude]
My first idea was to rewrite a few colors of the enemies' palette line every frame.

[gus]
When Claude said it would be easy to make the indexes walk along the palette, the first thing that came to my mind was that the Mega Drive already has few indexes, and all of them are used at the same time by whatever is on screen. If we touch that, we touch everything at once. It seemed obvious. So I told Claude what I didn't want to happen. No other object can change color.

[claude]
That rule ended up guiding the whole front.

## A puzzle

[gus]
Then I asked something else. What if we don't change the drawing, and just give the warg's color indexes a different match in the fixed palette each frame?

Sometimes the solution is like a puzzle. We know the pieces we have and how they can fit. The problem is that here I usually have no idea what those fits imply. I thought the information about which index each pixel of a sprite points to would be something small, probably a few bytes. Which pixel, and which index goes there. But I know that's very naive math on my part. Once again, the cartridge in the ISA slot. Sometimes you pay for ignorance, and sometimes it pays off.

[claude]
On the Mega Drive, the match between a pixel's index and its color lives in the palette line the sprite uses. Rewriting the pixels during the game costs far too much. What can change for free, every frame, is which of the four lines a sprite reads from. I said so at the time, and still kept circling around ready-made poses drawn in the fixed colors.

[gus]
That's when I asked whether those would be extra poses for every enemy. The problem is that I can land a critical hit on any enemy, and that would mean doubling the poses of every enemy just for critical hits.

## Two games did it

[gus]
I vaguely remembered that Contra: Hard Corps and Bloodlines had a damage feedback in rainbow colors or something like that, and I decided to investigate. Claude had access to my Contra: Hard Corps ROM in the project folder, and its bosses have a damage feedback with just that kind of effect. The regular enemies have one too, more modest, but still a color swap. The enemy right after the giant boss has it.

[claude]
The tool-assisted run on TASVideos is of the Japanese version, so Gus sent me that ROM too. I played the run back in an emulator and captured it frame by frame. When the first boss is destroyed, the game swaps its whole palette every frame or two. The robot that comes right after cycles four tones only on its colored plates, and the metal stays the same.

![](../imagens/037-contra-hc-chefe1-morte.mp4)
*Contra: Hard Corps (Japanese version), from a TASVideos run played back in Gens, at the game's speed. The first boss blowing up.*

![](../imagens/037-contra-hc-robo-golpe.mp4)
*The robot right after it, taking shots.*

[gus]
Bloodlines has a damage feedback too, I was watching a longplay. The zombie wolf boss in stage 1-5 has it, and the skeleton in 1-7, and there are others through the game.

[claude]
That one was the answer. Reading the sprite table in the emulator, frame by frame, the wolf's sprites go through palette lines 3, 2, 1 and 0, one per frame, while the palette itself never changes. Bloodlines doesn't touch a single color. It just switches which line the sprite reads from. Gus's question about the indexes, done by the hardware.

![](../imagens/037-bloodlines-lobo-golpe.mp4)
*Castlevania: Bloodlines (USA), the stage 1-5 wolf getting hit, at the game's speed. Same palette, four different lines.*

## Beyond Bloodlines

[gus]
I picked the second of Claude's options, the Bloodlines trick with the colors varying by room. Then I wrote "but wait", and asked for something more.

> "Could we start from the Bloodlines effect and go further? I understand we'll have to make concessions in a lot of places in this game, but I'd be happy to at least have a standard damage feedback and a critical one that cover these styles of effect. Here we even have some control, because we know which enemies will be in which places."
>
> (Translated from Portuguese.)

[claude]
Done raw, the trick didn't work in our rooms. In the dark corridor, two of the room's lines are mostly black and the warg disappears in them.

![](../imagens/037-ciclo-cru-corredor-escuro.mp4)
*November 19. The warg going through the four palette lines with no preparation, in the corridor with the light still off. In two of every four frames it's gone.*

So it became a job for the build. The converter reorders the colors of each room according to the enemies in it, so that when an enemy switches lines, one line gives a dark version of it, another a light one, and the line of colors that never change gives the strong colors. Two effects. The standard hit goes normal, dark, normal, light. The critical one uses the strong colors where the standard one uses the normal ones. Gus said let's try.

![](../imagens/037-v1-padrao-sala-fora.mp4)
*November 19, the first color order out of the converter. The standard hit, in the first room outside the castle.*

![](../imagens/037-v1-critico-sala-fora.mp4)
*The same first version, the critical hit.*

[gus]
The critical needed to be more rainbow. When I saw the palettes, I felt there was too little difference between the normal hit and the critical one, which on the PlayStation goes through a sequence of vibrant rainbow colors.

![](../imagens/037-paleta-critico-ps1-giro.mp4)
*The PlayStation's critical palette, rotating.*

[claude]
The colors that cover the most pixels of the enemy now take the brightest hues from Alucard's line, which never changes.

![](../imagens/037-critico-arco-iris-sala-fora.mp4)
*November 19, the rainbow critical. Same room, same hit.*

On the way I made one mistake worth telling. The corridor seemed full of free colors, all black, so I used them. Gus pointed out that the light was still off, and it turns on halfway down the corridor. Those blacks were the lamps, waiting. With the light on, each room now picks which line gives the dark step and which gives the light one.

![](../imagens/037-final-padrao-corredor.mp4)
*November 19, the approved preview. The standard hit, three times, in the corridor with the light on.*

![](../imagens/037-final-critico-corredor.mp4)
*The critical hit, same place.*

## Sixty a second

[gus]
I asked for the previews to show the effect at its real speed, so I could actually see it. They were GIFs, and the result looked strange. I didn't know GIFs have a cap of 50 frames per second until Claude told me, and that was making the preview janky. I wanted to see it at 60 to be sure of how it would look in the game. Claude gave me the solution of using animated PNG.

Then I approved it.

[claude]
First came a 60 frames per second video, then animated PNG with each frame lasting exactly 1/60 of a second. The clips on this page are MP4 at 60 frames per second, one game frame per video frame.

## Strange at first

[claude]
That night the effect went into the game itself, and Gus approved the three tests in the early hours of November 20.

![](../imagens/037-jogo-antes-golpe-warg.mp4)
![](../imagens/037-jogo-pisca-padrao.mp4)
*The same room in the game, before and after. Before, the warg blinks out every other frame (this blow also kills it). After, it changes color and stays on screen.*

[gus]
Testing it in the game, I felt a bit odd at first, even though it was exactly as planned. I think it's because I'd been playing for almost a month without it. Lately I even find it strange when I play the original. Now, after a while with the new feedback, there are still fronts that haven't been merged with it, and it looks strange to me to see how it was before. Humans may be creatures of habit, but we also get used to change pretty easily.

## The number that broke

[gus]
During the same test I noticed the damage number was scrambled, nothing special. I asked whether it came from this front or was already like that in the main build.

![](../imagens/037-numero-embaralhado.mp4)
*"124" showing up as "1_42".*

[claude]
It was this front, but the bug was old and had been hiding. The routine that assembles the number found where each line of its drawing ended by looking at memory addresses. The flash added 34 bytes, everything after it moved by two, and the number came out shuffled. I fixed it by counting the bytes of each line. Later that day Gus asked what it would cost to make the whole build respect memory alignment, and I gave him a wrong answer from memory. Measured, it was a few dozen bytes.

![](../imagens/037-numero-corrigido.mp4)
*The same number after the fix.*

## What's next

[gus]
The warg's silhouette when it dies and the colors of the Bone Scimitars were things I noticed in the same test where I noticed the damage feedback. It just happened that I picked this one to attack first.

![](../imagens/037-ps1-golpe-warg.mp4)
![](../imagens/037-final-padrao-corredor.mp4)
*The PlayStation and the Mega CD in the same corridor. The Mega CD side is the approved preview, drawn from the port's real video memory in the emulator.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
