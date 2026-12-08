---
title: "Ten rounds of purple"
kicker: "Alchemy Laboratory · 1"
badge: "AL1"
slug: "alchemy-colors"
excerpt: "The Alchemy Laboratory gets its colors in ten rounds on a phone, the same skeleton shows up in five shades, and one room scrambles itself because of 24 missing tiles."
status: draft
---

## Scenery first

[gus]
Back in October I had already decided the scenery had to come before the enemies. The palette of an enemy depends on the colors of the room it shows up in, and the rooms were going to change. So the order stayed. First the area's scenery, then its enemies.

For the Alchemy Laboratory I asked for the same main steps that shaped the Castle Entrance. The scenery palette first, then the enemies, with comparators in stages. I left the fire containers in room 7 for later, because the area's palette was going to affect them.

[claude]
A comparator here is a page with the same rooms drawn with two to five candidate palettes, next to the PlayStation. Gus picks, points at what bothers him, and the next round comes out of his notes. The Alchemy Laboratory took ten rounds.

![](../imagens/112-sala07-ps1.png)
![](../imagens/112-sala07-conversao-antiga.png)
*Room 7, the one with the fire tube. On the PlayStation, and the port's old conversion before the first round.*

## The phone comparator

[gus]
At some point I was on my phone and asked for a way to open the comparator that would actually work there.

[claude]
I made a version for the phone. One palette at a time on the whole screen, swipe to change, hold to see the PlayStation.

[gus]
Later I couldn't click to comment on it from the Windows app. But I liked its design a lot, and I told Claude I wanted to keep it that way.

## Rounds one to four

[gus]
In the first rounds I found the walls yellowish in one of the proposals with shadow, and asked for fewer options and for the shadow to reach the backgrounds too. The shadow had to affect the pillar. In room 10, on the dithered reference, the pillar looked incredible. In room 17 one option looked great, and I asked if we couldn't generalize that palette to the whole Alchemy Lab as much as possible.

![](../imagens/112-sala07-r1-proposta.png)
*Round 1, room 7. The first proposal, with shadow.*

[claude]
In round 4 the colors of room 17 became a map for the whole area. My first try only pinned a few anchor colors, and the stone in room 7 came out salmon. That one was discarded.

![](../imagens/112-sala07-r4-mapa-sala17.png)
*Round 4, room 7, painted with the color map of room 17.*

## Shadow on the back

[gus]
The dithered reference looked so good that I asked whether it could go into the game or was only a reference.

[claude]
It could, but a whole room dithered spends more tiles than the room has. I recommended dithering only where he pointed.

[gus]
Then I asked where the shadow was being used, on the background only or on the walls too. My idea was to keep the shadow for the background layers. Only the walls with collision stay out of it. What's behind them can go in the shadow.

[claude]
My first version sent only the dark cells of the background to the shadow. Around the ornaments of room 7 that left rectangles of bright background, 7,588 pixels of fringe. The fix sent the decoration with holes in it to the shadow as well, and the fringe dropped to 307 pixels.

![](../imagens/112-sala07-r5-sombra-fundo.png)
*Round 5, room 7. Shadow only behind the walls with collision.*

## Same assets

[gus]
By round 5 the problem was a different one. Room 7 shares tiles with room 4, and the arabesques and the giant red pillar were hurting the palette a lot. I asked Claude not to give priority to room 4's colors in the tiles they share, and to adapt the rest somehow. I also asked for the save rooms and the loading corridors to stop showing up in the comparators. Every save room the same, every loading corridor the same.

Then I sent a picture of the wall with the ellipses. Every room with that pattern on the walls had to have the same palette, and the big pillar and the arabesques of rooms 7, 10 and 17 couldn't be allowed to pull it away. In the other rooms it was already good.

The next round still had it.

> "The most problematic rooms have the same assets. The wall with the ellipses, the giant pillars, the golden arabesques. Why are the colors coming out different between them? Can't we keep some unity between the rooms?"
>
> (Translated from Portuguese.)

[claude]
Each room had its palette computed from its own pixels, so the same wall came out in a different purple next to a red pillar. I locked the ellipse wall first. 40 tiles, 12 colors reserved for them, and the 20 original colors of that wall now come out identical in all 16 rooms that use it. On the way I found that the fire's dithering was borrowing the dark lilac of the stone.

Then one palette for the whole area. The arabesques came out orange, without their teal, and then gray. They ended up with both colors locked.

![](../imagens/112-sala07-r7-parede-presa.png)
*Round 7, room 7. The ellipse wall locked to the same colors in every room.*

## A middle ground

[gus]
Round 8 got a lot of notes. I missed the blue and greenish tones in the brick wall, and one tile had a hard line where the gradation should be. The extra contrast helped a lot to hide the lack of gradation, but we had reached a point where all the detail of the background was gone. I suggested a middle ground.

Room 17 still had some detail in the background, and I asked if the other rooms with that background could do the same. In room 18 the gradation on the light parts of the pillar looked good, and I asked to carry it over to the other places where that pillar appears.

![](../imagens/112-sala07-r8-paleta-unica.png)
*Round 8, room 7. The same two palette lines in every room of the area.*

[claude]
The fire tube went into a palette line of its own, with the colors of room 18, and the violet moved to the middle ground.

[gus]
In the next round room 7 still looked worse than room 10.

> "Why is this room worse than room 10? Shouldn't it be the same? They use the same assets."
>
> (Translated from Portuguese.)

Room 18 was the best one with those assets so far, so I asked to pass its palette to rooms 17, 10 and 7, for the repeated assets.

[claude]
I did, and option 1 of that round went out without the wall lock. It came back in round 10.

[gus]
In round 10, with everything side by side, I kept each room's own palette, in rooms 7, 10, 17 and 18 too. [[Gus, por que ficou a paleta de cada sala e não a cópia da sala 18 que você tinha pedido na rodada 9?]]

![](../imagens/112-sala07-ps1.png)
![](../imagens/112-sala07-final.png)
*Room 7 on the PlayStation, and with the colors Gus chose in round 10.*

![](../imagens/112-sala18-ps1.png)
![](../imagens/112-sala18-final.png)
*Room 18, the one Gus called the best with these assets. PlayStation, and the chosen colors.*

## Test done

[gus]
Then the disc. My report was short.

> "It froze, but the scenery colors were approved."
>
> (Translated from Portuguese.)

[claude]
The freeze was an address error in the code of Agunea, outside this front. Ten rounds for the walls, and an enemy crashed the test. He approved the walls anyway.

![](../imagens/112-jogo-sala-do-fogo.png)
*The fire room in the game, from the test disc, with the final colors.*

## The enemies

[claude]
With the scenery done, the enemies came next, and with them a surprise. Each room packs its enemies together with its other objects and reduces all their colors at once. So the same enemy came out with up to six different sets of colors, depending on the room. The first enemy comparator showed those versions side by side, so Gus could pick one per enemy.

![](../imagens/112-blood-skeleton-ps1.png)
![](../imagens/112-blood-skeleton-md-a.png)
![](../imagens/112-blood-skeleton-md-b.png)
*The Blood Skeleton over the background of room 10. On the PlayStation, and two of the five versions the rooms produced on the Mega CD. Three times the size.*

[[Gus, qual versão você escolheu para os inimigos e o que decidiu a escolha? O registro só mostra o comparador, não a sua resposta.]]

## The scrambled room

[gus]
The test of the whole area came back with lots of notes, and almost none of them were about color. The only room whose colors bothered me was Slogra and Gaibon's room, but that's also where the tiles looked strange. So that was left open before we could close the color stage.

[claude]
That's room 16. On the PlayStation it has 1,940 different tiles. The port has room for 1,178, so the build swaps the other 762 for the closest tile it kept. That's the merge.

My first conclusion was that the enemy colors had broken it. A build of the main branch with the same numbers said otherwise. My second guess was the dithering. Measured with no dithering at all, the room still needed 683 swaps. Wrong again.

The real cause was the method. On the earlier disc, with room for 1,202 tiles, the room's error score was 172,970. With 1,178, it was 1,550,184. Twenty-four tiles fewer, nine times the damage. The old merge replaced tiles with tiles that had already been replaced, so each swap drifted further from the original. The new one measures every swap against the PlayStation tile. Same 762 swaps, error 25,513.

![](../imagens/112-sala16-ps1.png)
![](../imagens/112-sala16-juncao-antiga.png)
![](../imagens/112-sala16-juncao-nova.png)
*Room 16, the whole room. On the PlayStation, with the old merge, and with the new merge. Both merges swap 762 tiles.*

[gus]
I had the impression that translating the original tile by tile was taking up a space the hardware just doesn't have. Maybe merging similar tiles should be an essential step in the work plan of every area.

[claude]
Most rooms fit without it. About 20 in the whole castle don't. I proposed counting tiles as a step of every area, with the merge as the last resort and the build failing when a room goes over its limit. The second test disc went back to him, and he approved it without a comment.

## A tile slider

[gus]
A few days later I asked how the Castle Entrance and the Alchemy Lab were doing on memory. I was thinking it might be good to save more tiles in general.

> "It would be great if we had an algorithm that analyzed the scenery as a whole, actually recognized what is what, and reallocated and replaced as many similar tiles as possible in a coherent way. It would have to be a powerful tool with a slider for how strong, from 0 to 100, I want the replacement to be. What could make it powerful is if it recognized the scenery and what each thing is, and so kept the original design as much as possible, working in a barely destructive way, or even merging tiles or editing a tile so it does more jobs in a scenery, replacing others."
>
> (Translated from Portuguese.)

[claude]
I disagreed with the "in general" part. In those two areas only three rooms merge with loss. Room 16 of the Alchemy Laboratory, and rooms 7 and 0 of the Castle Entrance. The memory that was really tight was somewhere else. So I proposed the tool for quality in those rooms. Tile classes read from the PlayStation disc (layer, collision, palette, repetition), error measured on the assembled image, the slider he asked for. I added an idea of my own, a brush to mark "don't touch here" and "simplify more here".

[gus]
I wanted it, and I liked the brush idea.

[claude]
The first version came out as a tie. On room 7 of the Castle Entrance, at strength 60 (874 of 1,646 tiles), the build's method scored 45,643 on its own ruler against 48,064 for the new one. On the new ruler it was 114,640 against 96,018. Each method wins on its own ruler. I told him the missing piece was retiling, cutting the scenery into new tiles instead of swapping old ones.

[gus]
I asked Claude to leave everything open on a first pass, to see the effect. If anything goes wrong, I can point out what to revert later. That way I don't simply assume which areas wouldn't work with retiling. And I asked for an evaluation of retiling from scratch, starting from a clean version.

[claude]
I measured first where the 1,646 tiles come from. 383 are the big rock, which is unique art. 351 are the brick of the background, which the PlayStation draws with a few repeated bricks in five palettes, one per band of light.

Then retiling, in 16 pixel blocks, with nothing protected. It lost badly. Error 197,802 against 45,643 for the build's merge. It flattened the rock into plates, and two statues in the niches disappeared. A mix of both methods only tied. My hypothesis from the night before, that retiling was what would win, didn't hold in this room.

![](../imagens/112-no3-sala07-ps1.png)
![](../imagens/112-no3-sala07-juncao-874.png)
![](../imagens/112-no3-sala07-retiling-871.png)
*Room 7 of the Castle Entrance, the whole room. On the PlayStation, with the build's merge at 874 tiles, and with retiling at 871.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
