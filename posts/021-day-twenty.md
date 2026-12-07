---
title: "Day 20: the title I painted"
kicker: "Day 20 · November 6, 2026"
badge: "21"
slug: "day-20"
excerpt: "The live editor becomes a tester with a queue, I narrow the HUD and trade the HP numbers for a liquid, and the title screen borrows the Castlevania lettering and red banner from Bloodlines."
status: draft
---

[gus]
November 6 is the day the title screen started becoming the one I showed in an earlier post. It's also the day my own tool started talking to Claude for me.

![](../imagens/021-dia20-linha-do-tempo.png)
*November 6. Night and morning on the live editor, afternoon on the HUD, evening on the title screen.*

## The tester

[gus]
The live editor passed my tests that night, and I didn't want it to stop while I slept. So I asked Claude to keep working on it overnight, and added one more thing to the list. A test tool. When a chat gets to the tests, it lists them and asks if we can start. I say yes, and the program opens on my computer already on the first test, with Alucard placed close to it. Next to the game there's a pass button, a fail button and a comment box where I can click on the screen and point at something. A "next" button loads the following test, and switches discs if it has to. At the end, a report with the results, and I go back to the chat and say it's done. I also asked to switch to Opus for a long stretch, said "see you at 10" and went to bed.

In the morning I changed the design. Every chat that creates tests adds them to a queue. Inside the tester there's a test session with open and finished tests, and a refresh button, so new tests show up without restarting the program. Each result gets recorded as soon as I finish that test.

[claude]
At night the plan had me opening each test for him. By morning he wanted a queue he opens himself. The queue is the version that stuck. Every chat in the project puts its tests there now.

[gus]
I also fell for the columns on the side of the screen that show how full each line of sprites is. When a line saturates, they turn red. I asked for their names on top and a toggle to turn them off, and for more meters like that for other important numbers. That way it gets easier to see where the bottlenecks of each area are, and I can tell Claude when I notice something, without guessing. At some point I apologized, because I was playing while Claude was testing and thought I might be in the way.

![](../imagens/135-live-editor.png)
*The editor in the early hours of November 6. On the right, the columns that show how full each line of sprites is, still without names.*

[gus]
Then the part I wanted most. Comments don't go into the build on their own. I paint over the problem in the editor, name the comment and save it, and tell the chat in charge. The chat goes and reads it. I had just done that for real, asking for a fix on a piece of scenery I saved as "agua merman" (merman water). In the tester's own chat I sent "see comment test comment".

In the afternoon I asked for two more things. A live preview of the HUD inside the tester, and a way to edit it live, based on LibreSprite, which is open source. As long as LibreSprite opens with the full context in layers, plane A, plane B, sprites and so on, so I can see an edit inside the game's picture.

## A narrower HUD

[gus]
The report the day before had said only a narrower HUD would solve one of the remaining problems. So I narrowed it. A lot. Then I had an idea for the HP. Instead of big numbers, the circle could be filled with a red liquid that drains until it's empty. That way we only spend the pixels inside the circle, and those are already in use.

I asked whether Claude could use PixelLab with the game's palette and size limits to make the liquid, then asked for a prompt so I could generate it there myself, with the whole palette. PixelLab's first answer was "Generation failed because it is against policy." In the end it gave me a bunch of stuff, and I made another one on a different platform that I liked too. Moving particles inside the orb would be cool, but only if they were practically free.

Then the cleanup. The orb's background transparent. The white reflection stays put when HP drops instead of draining with it. No "HP" text, and no crosshair-like lines on the edges.

![](../imagens/021-hud-referencia.png)
![](../imagens/021-hud-moldura.png)
*The HUD files from that day, five times larger. First, the complete reference, with the orb full of red, the MP bar, the heart counter and the subweapon. Then, the frame alone.*

[gus]
I saved my work as a layered file, with a layer for each idea. The liquid full and at half. Bubbles, whose color depends on where they are, in the bright red part of the liquid, in the wine red part, or outside it, where they turn bright red. The liquid flashing when Alucard takes damage, to give clear feedback on the HUD. And the green MP markers, which I repositioned too.

In the evening I asked for GIFs of the HP full, at half and almost at zero. Then I asked to optimize the new HUD back to the previous numbers.

## The title

[gus]
The opening screens had their own chat. I asked for the title screen of Castlevania Bloodlines, from the ROM in the project's inputs folder, with the layers separated. Then the PlayStation's title background as a PNG. Then I made the call, in six items. Use the "Castlevania" lettering and the red banner from Bloodlines for Symphony. Swap Bloodlines' yellow and gold for the lilac tones of Symphony's "Castlevania". Redo "Symphony of the Night" so it's sharp and proportional, because it had come out very blurry. Use the background I attached, with the palette fixed to the original's colors. And for "Press Start Button" and the copyright line with my credit, a small font that already exists in the game.

![](../imagens/138-bloodlines-x-titulo-a.png)
![](../imagens/138-bloodlines-x-titulo-b.png)
*First, Castlevania Bloodlines' title, captured from the ROM. Then, the port's title as it is today, with that lettering and banner, repainted.*

[gus]
Then I asked which colors the title screen had available. There's nothing else on that screen, we should have plenty. I changed my mind about the lilac. The "Castlevania" and the edge of the red banner would get metallic tones, slightly cyan in the midtones, and so would the shading under "Symphony of the Night". The background in grays. If needed, cut the assets up and split them between the planes so we use every free slot. Colors first, cuts later.

[claude]
The lilac lasted 49 minutes.

[gus]
Then the corrections, one after another. The red banner has a red glow at the bottom in Bloodlines, and I asked to remove it and leave the bottom just darker than the top. Then I saw it wasn't only the banner.

> "I noticed the 'castlevania' also has the red light underneath! Can you take it out too... it's the whole set that has this light, because in Bloodlines it sits above a river of lava."
>
> (Translated from Portuguese.)

It was still red. So for the bottom edge of the banner, mirror the metal edge from the top, and for the lower tip of the C, mirror its left half onto the right. Last, the background in shadow mode, or, if nothing else needed it, just a darker palette, if that was safer.

Late that night I asked for the title in a format I could edit in LibreSprite. Before midnight it was edited and saved. Or so I thought.

## The number

[claude]
82 commits, 55 messages from him. One title screen, his.

Tomorrow, the credit line, a Konami logo from the cartridge era and a file he thought he had lost.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
