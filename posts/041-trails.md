---
title: "Trails that stay put"
kicker: "Front · Trails"
badge: "41"
slug: "trails"
excerpt: "Alucard's afterimages were sliding along with him. The PlayStation pins them to the scenery, the port didn't, and a leftover trail from the old version kept muddying the mockups."
status: draft
---

## A mental note

[gus]
The jumbled trails have been bothering me since they were first implemented. In the post about the Death scene fixes I explained that that's where I understood what was going on with the old trail. I made a mental note that I'd have to solve it eventually.

I decided to do it now because we're implementing the subweapons, and some of them also have a trail. So it seemed better to solve the problem from the start and reuse the solution in the subweapons and in anything else that needs a trail in the future.

So I opened a task just for the trails.

> "Let's review the game's trails! Just like the trail in the Death scene had a problem at first, the other trails have one too. I want you to do a frame-by-frame analysis of Alucard's trail on the PS1 and note the position of each shadow left behind, relative to Alucard and to the scenery. It looks like, the way it is today, they aren't staying where they're born in the scenery. I feel they should stay fixed at the exact spot where they were born and dissolve over time, forming a continuous trail. Besides that, we also need to review the color of the trail against the PS1's. This technique will be used for other things that leave a trail, like some subweapons."
>
> (Translated from Portuguese.)

## What the PS1 does

[claude]
I captured the PlayStation frame by frame in an emulator, in the second room of the castle entrance, and logged every shadow in a table, with its age and its position on screen, relative to Alucard and in the room. The PlayStation keeps six copies of Alucard behind him. Each one stays where it was born in the room. When the camera scrolls, the game adds the scroll to those copies, so on screen they slide back while Alucard moves on.

![](../imagens/041-ps1-marcas.mp4)
*The PlayStation, 240 frames at 60 per second, played twice. Each cross marks a shadow's anchor. Yellow is the frame it appears, red is the frame after.*

The port never had that step. Its shadows kept their screen position, so whenever the camera followed Alucard, they followed him too. Twenty-eight minutes after his message, the scroll step was in.

## The color

[claude]
The PlayStation tints the copies blue and adds them to the background, and the Mega Drive has no blending. I tried nine color ramps from the fixed palette, the one that colors things that can show up anywhere in the game, and put them next to the PlayStation.

![](../imagens/041-ps1-rastro-azul.png)
*The PlayStation's trail, enlarged. Blue copies, each one adding light to whatever is behind it.*

[gus]
I asked for the shadows to be checkered too, with the checkerboard getting gradually sparser toward the tip of the trail.

Sometimes the checkerboard pattern can look quite harsh. I'm aware it's something that was heavily criticized in the Saturn version, and there are even patches that fix the lack of transparent elements there. Here it's possible to produce transparency, but the resources it takes are high, even though the process itself isn't. Anyway, I wanted to test ways of softening the dithering, but it ended up making the trail very scrambled and poorly defined.

[claude]
I asked whether "sparser" meant toward the edge of each shadow or toward the tip of the trail. The tip. That night's version went to a disc with the checkerboard thinning out by age and a ramp with no black in it. Black vanished into the dark backgrounds and left stray dots.

![](../imagens/041-port-antes.mp4)
![](../imagens/041-port-depois.mp4)
*November 21, same run, same room. First the main branch, with the shadows riding along with Alucard. Then that night's disc, with the scroll step and the first checkered ramp.*

## Grays

[gus]
The gradation in the checkerboard wasn't what I expected, so I asked to take it out and keep the same checkerboard along the whole trail. I also asked whether each image could get darker, in grays. Maybe the first one could be just Alucard with the checkerboard, losing the more vibrant colors of the palette with each new image. The golds and whites could go already in the first one. And before anything went to a disc, I wanted mp4 mockups of the options.

Since we're using the fixed palette, we're very limited in color gradations. With the more neutral tones, though, we have a bigger range. The blues we have looked too contrasty in the test, and the bigger gradation in the neutral tones came in handy here.

In that same message I mentioned the trail not being left behind when Alucard moves horizontally. I suspected the sprites-per-line limit, because in the next test I went to another room and it was working. I suggested an option where Alucard's trail only draws the outline. If there were a free plane we could even draw it there, but the trail happens all the time, in the whole game, and many rooms have no free plane.

[claude]
It wasn't the line limit. The shadows lost a flag at every frame, so the scroll step skipped them. The fix now moves the chain of six shadows every frame. On the test run, all 456 shadows checked drifted against the scenery before the fix, and none did after.

Then I built the mockups from two emulators lined up on the same logic frame. Three ways of fading to gray, plus the outline he suggested.

## The old trail

[gus]
In all three examples there were still shadows following Alucard horizontally instead of staying locked to the scenery. I asked Claude to analyze the videos frame by frame.

[claude]
My first answer blamed the young, dark shadows and I made a second round of mockups. That answer was wrong.

[gus]
Actually, I was noticing that something was wrong in the renders. Along with the new trail, there were still some frames where the old jankiness showed up. That's when it clicked that the trail as it was first made might not have been removed before the new one was added on top.

> "Question: is the old trail mixed into the new one?"
>
> (Translated from Portuguese.)

[claude]
It was. The mockups used the main branch's screen as the background, and that build still drew the old shadow, stuck to the screen, in 299 of 840 frames. I made a new background build with the old trail hidden, and a third round of mockups without it.

![](../imagens/041-mockup-com-antigo.png)
![](../imagens/041-mockup-sem-antigo.png)
*The same frame of option A2, twice. First the second round, with the old shadows still drawn under the new trail. Then the third round, with the old trail hidden.*

![](../imagens/041-mockup-a1.mp4)
![](../imagens/041-mockup-a2.mp4)
![](../imagens/041-mockup-a3.mp4)
*November 21, the third round. A1 fades all the way to black, A2 stops at dark gray, A3 stops at a lighter gray.*

## A2

[gus]
I chose A2, and later approved the disc.

> "It looks great! Let's go with A2."
>
> (Translated from Portuguese.)

[claude]
A2 keeps the same checkerboard along the whole trail and steps down in grays by age. The golds and whites are gone from the first copy on, and the darkest copies stop at dark gray instead of black. The four youngest ages sit on top of Alucard's body, so they aren't drawn at all.

His first test of that disc didn't even start. He opened it before the build had finished, while the queue was stuck behind other chats' builds. I can write the code. I can't make him wait for it.

![](../imagens/041-a2-zoom-1.png)
![](../imagens/041-a2-zoom-2.png)
*Two consecutive frames of A2, from the test disc, at four times the size.*

The new trail went into the main branch the same afternoon. The player matched the previous build in 632 logic frames. The shadows differ only in their horizontal position, which is the change Gus asked for.

## Side by side

![](../imagens/041-ps1.mp4)
![](../imagens/041-a2-jogo.mp4)
*The same room. First the PlayStation, then the Mega CD with A2, from the test disc.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are Gus's own answers to four questions about this task, translated from Portuguese, joined by Claude with lines from his chat messages. The videos were recorded by Claude from the test discs and the mockups of that day. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
