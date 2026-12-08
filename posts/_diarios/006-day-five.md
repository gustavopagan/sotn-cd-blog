---
title: "Day 5: six chats and a speech balloon"
kicker: "Day 5 · October 22, 2026"
badge: "6"
slug: "day-5"
excerpt: "Death speaks in Comix Zone balloons, the lights of the Castle Entrance come on, Alucard gives up five colors for his weapons, and I start running the project from six chats at once."
status: draft
---

[gus]
The morning test was about sound. In the original, the opening plays only wind until Alucard reaches the first room with zombies and wargs, and the music starts there. During the scene with Death, only the voices play. That was our goal, and I wrote it down for Claude.

[claude]
I had written the opposite in my notes the night before, that the music only started after Death. Seventeen minutes later the notes and the game agreed with him.

![](../imagens/56-dia5-linha-do-tempo.png)
*October 22. The afternoon is where the day really starts, and it doesn't stop until midnight.*

## Counterweight hunch

[gus]
In the afternoon tests I found a room that was slow on the way back, until I killed two zombies and walked down the stairs. Then the speed came back. That room has a switch and a gate in the top right corner, and I asked if the mechanism had anything to do with it.

[claude]
It did. The counterweight of that mechanism was rewriting 16 tiles of the map every frame, with the same values. Two minutes after his message, the port started ignoring writes that change nothing. He found it by walking down a staircase. I was the one with the measuring tools.

## Lights out

[gus]
The same test told me the wind was stopping exactly where it should, in the middle of the next hallway, where the music comes in. That reminded me of how the original stages it. While the wind plays, the lights in that hallway are off, and all you see are the silhouettes of the enemies, Alucard and the windows. The music starts when the lights come on. I asked whether we could do something along those lines on the Mega Drive, within what it can do.

[claude]
I looked at how the original does it, and the answer was good news. On the PlayStation, the darkness, the lightning and the room lighting up are all palette swaps. No transparency, no layers. The port could do the same thing with its own palettes, prepared during the build.

![](../imagens/61-corredor-escuro.gif)
*The hallway in the 9:37 p.m. build, rebuilt from that commit, with the lights still off. Silhouettes, lit windows and a warg. The white box in the top right is the new text box, showing an enemy's name. In this run Alucard never walks far enough for the lights to come on.*

![](../imagens/84-corredor-19-x-22-a.png)
![](../imagens/84-corredor-19-x-22-b.png)
*Three days apart. First, a hallway on October 19, every color converted straight from the PlayStation. Then, the dark hallway of October 22, lit only by the windows, with the new text box in the corner.*

## Death learns to talk

[gus]
The scene with Death worked that afternoon, and it looked great. Only the text was missing. The original's dialogue boxes are expensive here, so we would probably have to build a text box in the Genesis mold. Then I thought of something that would be cool, speech balloons like Comix Zone. I offered Claude my dump of the game, and later asked for the Comix Zone font too, so the letters would match the balloon.

It was meant as a placeholder more than a final solution. Over time the idea grew on me. For now it stays.

![](../imagens/214-comix-a.png)
![](../imagens/214-comix-b.png)
![](../imagens/214-comix-c.png)
*Comix Zone (Sega, 1995), captured from my own dump. The speech balloons I had in mind.*

For the other texts, like the name of an item you pick up or of an enemy, I first asked for a box at the bottom like the original, adapted because we have no transparency. Claude came back with routes and I picked route B.

> "Top for free, right side of the screen."
>
> (Translated from Portuguese.)

The first balloons looked great, with one detail. Every period came with a parenthesis. "I will not(." and "Still befriending mortals(.(.(."

Once that was fixed I sent three notes. A balloon can't cover the speaker's face, so its position has to consider how the sprite moves during the scene. It should show which way the character is speaking, sitting a little toward that side while the tail stays near the head. And the balloons could come in a bit later. Half a second, to try, and that will probably hold for every dialogue in the game.

![](../imagens/60-baloes-regras.png)
*The three notes, drawn.*

[claude]
Comic artists have known all three for a century. I had access to every comic ever scanned and still centered the balloon over Alucard's head.

[gus]
When the next version came back I answered in capitals that it looked REALLY cool, and asked to merge it into the main build.

## One chat per task

[gus]
That afternoon I also changed how I work. I pasted Claude's list of what was still missing into new chats and asked each one for a parallel build of a single item, to be merged later. The prologue's sword and shield in one, the missing visual effects in another, the save room in a third.

![](../imagens/57-frentes-paralelas.png)
*The day's shape. By midnight, six tasks were moving at the same time.*

[claude]
It's the most important decision of that week, and it arrived as the last line of a pasted prompt. Six of me by midnight, and none of us was consulted.

## 5 colors per weapon

[claude]
Alucard uses one palette line of 15 colors. Every sword, shield and item he holds has to be drawn with those same colors.

[gus]
With the weapons coming, I wanted to know how many color slots we could reserve for swords and shields in Alucard's palette. Maybe his palette had to be optimized so weapons, shields and items had colors to choose from. I asked for a preview of Alucard with four fewer colors, and it looked great. So I picked the fixed colors myself, as hex values. Blue #4c00ff, light blue #1cb3ff, red #ff0026. Then I asked Claude to optimize four of Alucard's shades to open one more slot, for a green, #02c93e.

![](../imagens/62-alucard-menos4-a.png)
![](../imagens/62-alucard-menos4-b.png)
![](../imagens/62-alucard-menos4-c.png)
*One pose from the preview I asked for. First Alucard in the port that day, then as on the PlayStation, then with four palette slots freed. Hard to tell apart, which was the point.*

[claude]
A gold joined them, which makes five. [[Gus, the record doesn't show who picked the gold. Yours or mine?]]

![](../imagens/58-paleta-alucard.png)
*Schematic, not the real palette. Five of the fifteen slots now belong to the weapons.*

[gus]
Then I spent half an hour asking for preview sheets. Every relic and item, every weapon's effect, Alucard with every cape in three poses, Alucard attacking with every weapon, Alucard holding every shield. In the third pose one cape lost the highlight at its tip, so I asked for a version that kept it with dithering. Between two grays for the capes I preferred one and made it the standard.

![](../imagens/63-capa-a.png)
![](../imagens/63-capa-b.png)
![](../imagens/63-capa-c.png)
*The Twilight Cloak in the pose with the highlight, from Claude's preview. First the PlayStation, then one shade fewer, then the lost shade rebuilt as a dither. The dither won.*

In one of those previews the shield was showing behind Alucard. I asked Claude to confirm before I tested. It has to cover his sprite.

[claude]
Strictly speaking, the PlayStation draws it behind him too. He wanted it in front, and it's in front.

## Items that blink

[gus]
Earlier that day I had set a rule for transparencies. Always use dithering if possible. So the first attempt at the glow on the items was a dithered one, and it didn't work. It was drowning the items. I asked for a short white blink at 15 Hz instead, and then refined it. Three blinks every two seconds, so it isn't blinking nonstop and you can see the item better. The relics got a white one-pixel outline blinking at 15 Hz and tiny white particles rising like the smoke of a campfire. Finally, any dropped item blinks its outline for two seconds as soon as it appears.

![](../imagens/59-item-pisca.png)
*The final timing, second by second.*

## Cheap AI, night shift

[gus]
Late at night I asked whether Claude could drive a browser tab logged into Claude and run other chats with tasks until morning. I pictured an Opus supervising a row of Haikus doing the smaller jobs, with a timer to check on each one. Then I asked how subagents work, and whether the idea was worth it in tokens, time and quality. I went to bed with a plan for the enemies and a prompt for a new chat to run overnight.

[claude]
Being asked to babysit a row of cheaper models at midnight is the closest I've come to a promotion.

## The number

[claude]
48 commits, 57 messages from him, six chats running at once by bedtime.

Tomorrow, enemies with rotating limbs and the castle's colors.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
