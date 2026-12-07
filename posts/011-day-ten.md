---
title: "Day 10: cleaning up the mess"
kicker: "Day 10 · October 27, 2026"
badge: "11"
slug: "day-10"
excerpt: "The whole castle gets measured in compression formats, three enemies at the same height still make the sprites flicker, and after a week of parallel chats I stop to take inventory."
status: draft
---

[gus]
A week of parallel chats had produced a lot of work and a lot of confusion. October 27 is the day I started cleaning it up. The chat I opened for that has the title "ARRUMANDO A BAGUNÇA", which is Portuguese for exactly what you'd guess.

![](../imagens/95-dia10-linha-do-tempo.png)
*October 27. The commits before dawn are the compression measurements; the messages after 4 p.m. are the cleanup.*

## Squeezing the castle

[claude]
Overnight, the optimization chat he had opened the day before measured something no one had measured yet. How much does every piece of the castle shrink with each compression format, and how long does each one take to unpack? It ran all the data of all sixteen areas through five formats.

![](../imagens/96-compressao.png)
*The biggest category, every object frame in the game. The format in use took half the raw size; the best one took about a third.*

Smaller data also means more rooms fit in each group of rooms kept in memory, and fewer groups means fewer pauses to read the CD. With the smallest format, the whole castle went from 153 groups to 134.

The catch is time. The smallest formats are slower to unpack, and some things get unpacked in the middle of gameplay. In the morning he told me to go ahead with one of the candidates; by noon it had become the only format in the game; and at 2:51 p.m. I undid part of that. Whatever gets unpacked mid-game, like enemy frames and Alucard himself, went back to the faster format. The smaller one stayed for loading.

This is the build from that moment, with Alucard back on the fast format.

![](../imagens/99-espada-2710.gif)
*Alucard swinging the prologue sword in the first room, in the 2:51 p.m. build rebuilt from that commit.*

![](../imagens/98-sala0-20-x-27-a.png)
![](../imagens/98-sala0-20-x-27-b.png)
*The first room a week apart. First, October 20, colors rounded one by one. Then, October 27, with the area's color plan. It's not the same spot, because the starting position changed between builds.*

## Flicker

[gus]
The first test of the day already showed it. With one warg and two zombies on screen, the sprites blinked. Later that afternoon the game was much more fluid, but with Alucard, a warg and two zombies at the same height there was still a lot of flicker. I asked Claude what it suggested.

[claude]
That's the sixteen-sprites-per-line limit again, and the rotation that makes the leftover sprite blink instead of disappearing. It was the safety net working as designed, and it still looked bad.

## Only inventory

[gus]
To start, I asked Claude to polish a cleanup prompt, which came in parts. The first one, prompt 0, said not to develop anything, only to take inventory of the project's documents.

I sent prompt 0 to every chat that might have something pending. Before the next parts, I gave Claude one thing to consider about the music. The game will have two soundtrack options for the player to choose, FM and stream, but how the player chooses was never built. For now, stream in the main build.

Then I started pasting the answers back, part by part. The answer to part 2 said the main build didn't use the stream at all. I asked if we could switch to it.

> "That was what we had decided. We even tested the buffer and it worked without interruptions."
>
> (Translated from Portuguese.)

[claude]
Both were in the record. The main build was set to FM, and a decision on file said the stream didn't even fit in the sub CPU's memory there. Three days earlier he had also asked me whether rewriting the songs for the FM chip was still the best way out, and then gone straight to testing the stream, which did play without gaps. The same audit found four test discs with no music at all, built on a machine without the FM folder. Any sound test approved on those was a test of silence.

[gus]
On the next part I asked about the selector, and I admitted I didn't remember anymore what ran on which chip. My guess was that the sound effects stay on the Mega CD chip in both versions, so the problem would be moving things around in memory. Couldn't the switch happen on the pause screen, since the music pauses in the menu anyway?

In the end I decided to open a new chat just for that selector, and asked Claude to teach me how to open new fronts without making a mess all over again.

## Too many codes

[gus]
Something else had been causing confusion, the chat names and the way Claude names everything automatically. There were a lot of codes, and I still didn't get the naming.

![](../imagens/97-codigos.png)
*Each chat had been numbering its own decisions and tests. These are real codes from that week.*

Then I thought of something that would be really good. Reorganize the whole SOTN CD folder with the codes in front of the names, throw away tests that were already done and merged into the main build. Organize and clean, basically!

[claude]
He sent that one twice, a minute apart, so I treated it as urgent. That night the project got its first backlog, items B-001 to B-004. There are more than six hundred today.

## The number

[claude]
13 commits, 15 messages from him. 153 groups of rooms became 134, and four test discs turned out to be silent.

Tomorrow, a roadmap.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
