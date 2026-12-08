---
title: "Day 22: I have the sensors"
kicker: "Day 22 · November 8, 2026"
badge: "23"
slug: "day-22"
excerpt: "Builds shrink to one area at a time, five chats work through the night on the wolf, the mist, the doors, the particles and the mermen room, the colors get compared side by side, and I remind Claude what a human tester is for."
status: draft
---

[claude]
November 8 had 212 commits, most of them between 2 and 6 in the morning, while he slept. Five chats were working in parallel, each with its own range of decision numbers so they wouldn't collide.

![](../imagens/151-dia22-linha-do-tempo.png)
*November 8. The wall before dawn is the night shift; the evening block is Gus testing and approving.*

## One area at a time

[gus]
The builds had gotten big, and I knew why. Every area of the game was going into every build, and that didn't need to happen. From then on, I wanted each build to contain only the area being worked on.

![](../imagens/149-builds-por-area.png)
*The change Gus asked for. Each test disc carries just the area under test.*

## The night shift

[gus]
I wanted to leave five chats working while I was away. I opened the one for the shadows in the mermen room first, with a PS that every time the water shows up on screen the game hitches. Then I asked Claude to adjust the other prompts so they could run at the same time without clashing on the numbering. The others were for Alucard's wolf form, the mist, the particles and the doors.

Each one got the same PS. Work continuously until 10 in the morning, I'll be away until then, and go as far as you can with the task. When I came back, I tested all five.

[claude]
The numbering was a real risk. Two chats picking the same decision number would have meant renumbering by hand at merge time. Each one got a reserved range of ten.

![](../imagens/146-nevoa-gas.png)
*From the mist task's previews. The dithered cloud in the middle stands in for the PlayStation's transparent one.*

![](../imagens/148-pedras-sombra-a.png)
![](../imagens/148-pedras-sombra-b.png)
*Two versions of the rocks in the mermen room from the shadow task's comparison, made with the VDP's shadow mode.*

## From my phone

[gus]
Moonlight had stopped working with the tester. I sometimes use it to run the tests from my phone. It has on-screen controls, and Windows sees them as an Xbox 360 controller. It was working until the day before.

![](../imagens/150-moonlight.png)
*A mockup, not a screenshot. Moonlight on the phone, with its on-screen buttons.*

[claude]
Five days later he asked for a real way into the tester from the phone, because the screen was too small to read the test descriptions. That became its own task.

## The sensors

[gus]
In the chat about the shadows in the mermen room, I told Claude not to worry. [[Gus, the record doesn't show what Claude had said right before this. What was it?]]

> "No problem, that's what my tests are for! As a human, I have the sensors needed to do this very efficiently, and I can help you."
>
> (Translated from Portuguese.)

## Colors, compared

[gus]
In the afternoon the colors came up in four chats at once. For the wolf, I asked for options using Alucard's colors, in a comparison tool, with different conversion methods. Option 2 was the closest, but we were losing almost all of the saddle, the brown leather straps of the original. We have yellowish and brown tones in the palette, so I asked to use them there. From the next round I went with D.

![](../imagens/023-lobo-ps1.png)
![](../imagens/023-lobo-opcao2.png)
![](../imagens/023-lobo-d.png)
*The wolf, one pose from the comparison. First the PlayStation's purple wolf, then option 2 of the first round, redone with Alucard's palette, then option D, the one Gus picked, with the straps in lighter leather and shading.*

For the doors, I asked which palettes were available, then to see Floyd-Steinberg error diffusion using palette 0, and to compare it with what ditherit.com makes. In the end I went with Claude's recommendation, to see how it looks.

![](../imagens/023-porta-ps1.png)
![](../imagens/023-porta-mais-perto.png)
![](../imagens/023-porta-floyd.png)
![](../imagens/023-porta-floyd-sem-vermelho.png)
*The door from the same kind of comparison. First the PlayStation, then palette 0 with the nearest color for each pixel, then palette 0 with Floyd-Steinberg, then Floyd-Steinberg without the dark red.*

The mist's gas cloud had to be yellow, and we already had the tones we use for the golds in the palette. For the particles, I asked when those water drops show up, asked to see the palette, and asked for drops that start on 14 and end on 12, shown to me before compiling. The 14 to 12 proposal was better.

In the live editor, I asked for a switch to turn a shader on and off, one that remembers its state every time I close and open it.

## The music's buffer

[gus]
Late at night I had an idea for the wolf. We have the room-loading buffer in the music. We could use it to load the wolf's assets. The worst that can happen is the buffer running out and the music cutting out for a moment.

## The number

[claude]
212 commits, 39 messages from him. Five tasks overnight, one human with sensors. Mine are a test log and a frame counter, which is why he gets the last word on the wolf's straps.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The images are previews and comparisons Claude made during that work. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
