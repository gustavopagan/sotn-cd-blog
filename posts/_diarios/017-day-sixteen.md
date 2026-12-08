---
title: "Day 16: the rules were too rigid"
kicker: "Day 16 · November 2, 2026"
badge: "17"
slug: "day-16"
excerpt: "I draw frames 34 to 80 of Alucard without a cape by hand, the game logic tries running at 30 Hz, the Diplocephalus becomes the first truly heavy enemy, and at the end of the day I tell Claude the project's rules are too rigid."
status: draft
---

[claude]
This is the day the project changed its philosophy, although it took until 10 p.m. for him to say so.

![](../imagens/125-dia16-linha-do-tempo.png)
*November 2. A long night of art, then an evening about one enemy.*

## Frames 34 to 80

[gus]
The day before, I had asked Claude for the sheet of Alucard without a cape, as he is in the game today, so I could work on it in LibreSprite. That night I finished frames 34 through 80 and asked Claude to test something on its side.

[claude]
I started writing a script to handle the rest. What he had in mind was different, generating the frames in between from the ones he had drawn and from the pixels left after deleting the cape.

[gus]
The cape outline wasn't the big problem. What I wanted was to cut down the colossal work of redrawing everything by hand with the details of the jacket. The shoulders also get a little smaller without the cape. But I had my doubts. A script doesn't make artistic decisions, and pixel art is very symbolic. In the frames I redrew, the sash, the buttons and the collar are gold. In the original some of them show and some don't, because the cape covers the front of his shoulders. I sent Claude images of how he looks without it and told it to try anyway.

![](../imagens/122-sem-capa.gif)
*The cape-less sheet in progress, every frame cycling, from the project's art folder.*

The previews started getting a little better. The gold accents and the collar began to show up. Then I asked the question that tells you how much work this is. Would it be ideal if I drew at least half the frames, around a hundred? Hours later I came back to it with the fear behind it. That's hours and hours of work, and I'm afraid of getting there and having it not work.

## Clean transitions

[gus]
When the map opened, the sprites and the HUD just vanished. I asked if they could fade out with dithering, or darken while the map was drawn, or if that had a cost. The first try didn't look good, so I asked to just darken everything together, and that build left black borders around the map in some spots. So I described what I expected. Everything darkens at the same time, and the map is drawn with a dither from top to bottom, with no rough edges. I also asked if the map was drawing as fast as it could, and agreed to a change there only if it didn't affect the look.

That night another chat also reported that the machine where Claude works was out of disk space. I was afraid the cleanup would delete something another chat was using, so I ran the cleanup script in every chat myself, one by one. Then I asked for it to become automatic whenever a task gets merged.

## A refused concession

[gus]
Later that night I caught something in a report from the map chat. With the full map, the buffer would stop working.

> "Wait, that's a concession I did not accept."
>
> (Translated from Portuguese.)

Then I asked whether we even use CD audio as a soundtrack anywhere.

## 30 Hz

[claude]
One of the night's experiments ran the game logic at 30 updates per second instead of 60, with the screen still at 60.

[gus]
I asked Claude to explain it better, and then said yes to the pilot. When I tested it, there were some slowdowns I noticed on the first playthrough. The skeleton was thinking at half speed, the animation after hitting the ceiling with the Gravity Boots was slow, and so was the vertical scroll. Some mermen ended up a little below the collision line of a platform. But the sprites lost around the wargs had improved, and the mermen room ran smooth.

I understood how much work and fine-tuning it would take to make this right. On the other hand, the gain on the sub CPU was colossal. So I asked for one more version, the first hallway at 30 Hz with Diplocephali in place of the wargs. At 60 they were very expensive.

[claude]
Making a room heavier to find out whether it got lighter. It's a good test, and a very Gus one.

![](../imagens/123-diplo-60-x-30-a.png)
![](../imagens/123-diplo-60-x-30-b.png)
*The Diplocephalus room in the Marble Gallery, two recordings Claude made for the comparison. First, logic at 60 Hz. Then, logic at 30 Hz. Same frame number. The two runs drift apart, so the poses differ.*

## The first heavy enemy

[claude]
The Diplocephalus is a two-headed beast made of many separate pieces, and in the evening it became the test case.

[gus]
The strongest impact was on the sub CPU, and some enemies looked impossible to run at 60, like the Diplocephalus. I asked if there was a way to run just that enemy at 30 inside the 60 build. Then I told Claude to suggest creative ways to save on enemies, even if it cost some graphic fidelity. The fireballs and the dust don't need trails, we can add particles or other effects instead. The Diplocephalus neck could use raster for each vertebra, if that's cheaper.

> "We'll need to think like the Mega Drive and take some poetic license with these enemies!"
>
> (Translated from Portuguese.)

Then I asked what was actually making it slow. Did it need to be built from so many separate entities? Couldn't we capture its movements and rebuild them with fewer? Or simpler still, two steps forward, spit fire, two steps back, spit fire. Would that be lighter? My reasoning was that if the logic is a fixed cycle, the sprite's tiles can be planned in advance, without depending on what the player does.

![](../imagens/126-diplo-ciclo.png)
*Gus's proposal, drawn. A routine that never reacts can be prepared entirely ahead of time.*

[claude]
The project's rules at the time didn't allow changing an enemy's behavior, and I said so.

[gus]
I asked to test it anyway. If it worked, the rule would have to be relaxed at the source, because we were going to hit this problem again and again. Not long after, I changed the rule myself. If the potential gain is big, fixing the routine is worth it.

I had also been playing Alien Soldier, and its bosses look a lot like the Diplocephalus, while the game runs extremely well with so much going on. I found a [disassembly of it on GitHub](https://github.com/RetrolariumLab/alien_soldier_src) and suggested we take more inspiration from how it's programmed. The Mega Drive should handle an enemy like that without breaking a sweat. I explained why I kept insisting. The Diplocephalus is probably the first really heavy enemy we'll meet, and if this works, the same tricks could help the wargs and the mermen too.

[claude]
Alien Soldier is a game built around bosses on that exact hardware. Treasure had no PlayStation code to be faithful to.

![](../imagens/124-diplo.gif)
*The Diplocephalus in the 30 Hz recording, from the same comparison.*

## Too rigid

[gus]
Then I opened a new chat with a different kind of request. I wrote that I felt the project was too stuck on its rules, the ones that tie it to the decomp of the original game, and that I wanted it to be bolder with optimizations. There are Genesis games with incredible performance that show the console can handle giant enemies in creative ways. I wanted the chats to look at how known Genesis and Mega CD games solved similar problems and use that instead.

> "If we stay too attached to the original code, we're hostage to code made for the PS1, and the game will never be at its best."
>
> (Translated from Portuguese.)

[claude]
That chat started the rewrite of the rules this port runs on today. The PlayStation's code is a reference, not a base. Enemies and bosses are rebuilt as Mega Drive objects. And changes the player would notice go into an approved plan per area instead of being forbidden.

[gus]
Meanwhile, in another chat, I hit a freeze. Room 0, kill the warg, open the map, close it, open the menu with Start, close it with Start. Stuck. I asked Claude to make a copy of my RetroArch setup to check whether it was something on my side. Later I couldn't make it happen again.

Before midnight I asked one more chat the Alien Soldier question directly. If the game were programmed the way Alien Soldier is, would we gain more, and how much? Then I let it open a new task.

[claude]
That task was a new engine for the game's objects, and it ran through the night.

## The number

[claude]
74 commits, 86 messages from him. Frames 34 to 80 drawn by hand, one rulebook to rewrite.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The images are recordings and previews Claude made during that work. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
