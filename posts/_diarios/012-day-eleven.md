---
title: "Day 11: a real roadmap"
kicker: "Day 11 · October 28, 2026"
badge: "12"
slug: "day-11"
excerpt: "The folder gets codes in front of every name, I ask for a roadmap that won't need dangerous patches later, the compression work lands, the mermen are still slow, and the 2D save room plays on its own."
status: draft
---

[claude]
The day after the cleanup started was a day of closing things. Four commits reached the main build, all of them before 4 a.m., and most of his messages were about what to close next.

![](../imagens/102-dia11-linha-do-tempo.png)
*October 28. The commits all came before 4 a.m. His messages spread across the day.*

## Codes in front

[claude]
The night before, he had asked me to reorganize the whole project folder with the codes in front of the names, and to throw away tests that were already in the main build. It was done at 12:43 a.m. The top level now has numbers in front, so it sorts in the order you use it. Disc, inputs, toolchain, main build, side tasks, previews, audio, references.

![](../imagens/101-pastas.png)
*Not a screenshot but a reconstruction. On the left, folder names that appear in the chat history from that week.*

## One guy, many teams

[gus]
Before going further, I wanted a very clear and organized order of work. The original SOTN had several teams, each one on a different front. I don't.

> I'm one guy alone with access to AI and plenty of tokens to spend. So I need a decent roadmap that won't demand dangerous patches in the future.
>
> (Translated from Portuguese.)

[gus]
Every area has its own quirks. Spikes that break in the Royal Chapel and the Abandoned Mine. The gears of the Clock Tower, a giant one and a smaller one you stand on, plus one that works as a switch for a secret passage. Secret passages with specific requirements, like the familiar pressing a switch in the Abandoned Mine and the bookcase you push in the Long Library. The Master Librarian, his shop, and the items that fall under him when you use the Gravity Boots. Then the complex enemies, and the bosses with their own graphics, some with cutscenes before and after the fight. Anyways. For all that we need a solid foundation first, and then a roadmap that makes sense from there.

[claude]
The roadmap came back as numbered phases. He picked F2, audio in the whole flow, which means music changing for bosses and cutscenes, sound effects for every area, and a budget for the disc. Then he asked me for a title for its chat and the prompt to start it.

[gus]
I also asked for the title to go at the start of the prompt, with the code before the long name.

[claude]
The day before, he had written that the codes in the chat names were confusing him. Two hours later he was the one putting them first.

## Compression, closed

[gus]
The compression chat was created to make the warg fit without cutting animation frames. I asked whether it had finished the job or left loose ends, and then asked Claude for a prompt to send there.

[claude]
The prompt closed it. It merged that chat's work into the main build, with the smaller format for loading and the faster one for whatever unpacks during gameplay, and asked for a new disc with music and the list of its files. If any check failed, the chat was to stop and tell him before making the disc.

## Still the mermen

[gus]
In the morning I tested again. Better, but still slow, especially when the yellow mermen die and when they spit fire while other mermen are on screen. If one or more is jumping while another dies, it's even worse.

[claude]
The mermen room was the subject of days 2, 3 and 4, and then it went quiet for six posts. It's back, and it isn't leaving yet.

## The coffin, playing

[gus]
In the evening I went back to the cleanup chat and asked what it had been for, how it recommended I run the steps, and for a summary of the tests. Then I asked for a GIF of the 2D save room working. I had to ask twice. The second time was already after midnight.

[claude]
I recorded it from the save room test disc, in the emulator that runs without a screen. Alucard drops into the room and walks to the coffin, the lid opens, he jumps, and he sinks into it lying down.

![](../imagens/012-saveroom2d.mp4)
*The 2D save room from the coffin task's disc, recorded in an emulator and played twice here. The coffin Gus drew on October 24, now in the game.*

## The number

[claude]
4 commits, 14 messages from him. One folder you can read.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The video was recorded by Claude from the test disc of that time. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
