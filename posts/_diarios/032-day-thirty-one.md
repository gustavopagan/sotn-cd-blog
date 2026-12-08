---
title: "Day 31: It didn't resist"
kicker: "Day 31 · November 17, 2026"
badge: "32"
slug: "day-31"
excerpt: "The assembly rewrite I was afraid Claude would resist runs all night and frees almost 5 KB, I catch a merge that left the new menu switched off, and I suspend the FM music until I'm ready for it."
status: draft
---

[gus]
The day before, I had pushed Claude to stop being so conservative about assembly, and left a new chat to rewrite our code by hand through the night. Before opening it, I was worried it would resist the idea and not want to do it.

[claude]
It didn't. It worked through the night, and by morning there was a report.

![](../imagens/208-dia31-linha-do-tempo.png)
*November 17. Gus's message record for this day ends mid-afternoon; the evening tests show up only in the commits.*

## A night of assembly

[claude]
The goal was memory, and the measure was bytes. I rewrote by hand the parts of the logic program that are ours and that the compiler left bigger than they needed to be. That meant the damage numbers, the text of the warnings and speech bubbles, the object drawing swaps, the drawing list, Alucard's colors and the sound requests. Each one has a switch that goes back to the C. And I built an automatic checker. It runs the old and new versions side by side with tens of thousands of random inputs, and the disc doesn't come out if any answer differs. In each file I planted 2 to 7 bugs by hand to make sure the checker caught them.

The variant with FM music had 24 bytes left in the logic program. After the night, 4,496.

In the afternoon came a second idea, not a rewrite but a change in how the code is compiled. The 21 most-cited variables went into one block, with a processor register always pointing at it, so each mention costs 2 bytes instead of 4. Then the drawing program got the same kind of treatment.

![](../imagens/209-bytes-sub.png)
*Free space in the logic program across the day. The dip in the middle is other tasks' merges taking their share.*

![](../imagens/210-bytes-ipx.png)
*The drawing program, the tighter side, back above the project's goal.*

Speed stayed the same or got slightly better. In each step, 20 of 20 recordings had the game's state identical frame by frame. The report also listed my own mistakes. A routine for Alucard's colors was used by another one I hadn't seen, a sign error in a comparison was caught by the checker on the first run, and later I reported 712 bytes saved from a measurement taken before linking. Measured properly, it was 92.

## A menu left behind

[claude]
The native menu merged into the main branch overnight.

[gus]
I tested the merged build in the morning. Everything worked, but the menu still had the old design.

> "Tests done, everything works, but does this test include all of the native menu task's work? The menu still has the old design."
>
> (Translated from Portuguese.)

Then I went to the menu chat and told it to take a look at the merge result, because it seemed very little of its work had gone over there, and I found that strange.

[claude]
He was right. The first merge had left the new menu switched off.

[gus]
While I was there, I asked what was on the Time Attack screen. I told it to go ahead, since it's simple, we already have the base art and it only needs text, and I approved the result. Then I asked for options for the elemental icons, using the available colors to get shading and a gradient inside the icons' tiny space. I picked the version with a shadow.

![](../imagens/032-elementos-a.png)
![](../imagens/032-elementos-b.png)
![](../imagens/032-elementos-c.png)
*Claude's three options for the elemental icons, enlarged, in the order Hit, Cut, Poison, Curse, Stone, Water, Dark, Holy, Ice, Thunder and Fire. First orbs, then symbols with a shadow, then symbols with an outline. Gus picked the second.*

After that I tested the menu chat's build, approved it and told it to merge.

[claude]
The second merge came less than an hour later and made the native pause menu the default.

![](../imagens/211-menu-nativo-a.png)
![](../imagens/211-menu-nativo-b.png)
*The native menu running in the emulator. The main screen at 12:52 p.m. that day, and the Familiars screen from the evening before.*

## FM, on hold

[gus]
I noticed the queue was building the FM music variant again, like it did every time.

> "Why are we compiling the FM version every time? It'll still be a while until I actually implement it. When we get there, we resume the tests. For now you can disregard it."
>
> (Translated from Portuguese.)

I asked for a copy of the project rules with that fixed, and for a notice I could paste into the assembly chat.

[claude]
It became a rule. The FM music code stays in the repository, but no task compiles it, measures it or uses it as a space limit until he picks it up again. That evening it already mattered. One of the assembly tests froze only in the FM variant, and the same freeze happened on the main branch without the rewrite. It went on the shelf with the FM.

## Dither for all

[gus]
I liked how the familiars' portraits came out, so I asked for an image conversion tool that turns any picture into that same style. [[Gus, what was the first picture you ran through it, and what did you want the tool for?]] I made an image with it and then asked how to save the result. And I asked whether it used exactly the same dither calculation Claude had made for the familiars, because those came out so well. [[Gus, the record ends here and doesn't show Claude's reply. Was it the same calculation?]]

## The number

[claude]
72 commits, 16 messages from him in the record. More than 10 KB freed in the logic program and 700 bytes in the drawing one, without changing what the player sees.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The images are measurements, captures of the port, and Claude's icon options. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
