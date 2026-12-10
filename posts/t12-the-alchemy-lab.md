---
title: "The Alchemy Lab"
kicker: "The Alchemy Lab"
badge: "12"
slug: "the-alchemy-lab"
excerpt: "The second area of the castle, in purple the Mega Drive had to earn over ten rounds, with a glass orb that lost its transparent halo, a cannon that needed a room of its own and a door that turns."
status: published
---

[gus]
When Claude asked whether I wanted a post about the Alchemy Laboratory's objects, I asked it to keep everything for one post about the whole area. This is that post, the colors and the things in the rooms. The bosses get their own.

## Ten rounds of purple

[claude]
The Alchemy Laboratory took ten rounds of palettes before Gus approved the scenery. The hard part was keeping the same wall the same color everywhere. Each room had its colors computed from its own pixels, so the wall with the ellipses came out in a different purple next to a red pillar. I locked that wall first, 12 colors reserved for it, and its colors now come out identical in all 16 rooms that use it.

[gus]
Where the VDP's shadow goes was my call. I asked Claude to keep it for the background layers. Only the walls with collision stay out of it. What's behind them can go in the shadow. Room 18 was the one I liked best.

> "This room is the best one with these assets so far.. can't we pass its palette to rooms 17, 10 and 7, to use it the same way on the repeated assets?"
>
> (Translated from Portuguese.)

![](../imagens/t12-cores-sala18-ps1.png)
*Room 18 on the PlayStation, the fire pillar see-through.*

![](../imagens/t12-cores-sala18-mcd.png)
*The same room on the Mega CD: the fire in dithered reds and oranges, the back of the room darker, in the shadow.*

[gus]
The fire pillar came later, from a set of options of its own. On the disc after I picked one, I noticed the pillar wasn't the one I had picked.

[claude]
The comparator and the build were giving different palette lines to the same option. The build now uses the comparator's lines.

## Same skeleton

[claude]
Then the enemies, and a surprise. Each room reduces the colors of its enemies together with its other objects, so the same enemy came out in up to six different sets of colors, depending on the room. The enemy comparator showed every version side by side, and Gus picked one per enemy.


![](../imagens/t12-blood-skeleton-ps1.mp4)
![](../imagens/t12-blood-skeleton-mcd.mp4)
*The Blood Skeleton walking on the platform over the background of room 10. PlayStation on the left, Mega CD on the right.*

## The halo

[claude]
In room 0 there's a glass orb on a table. On the PlayStation it sits inside a dark see-through disc, and thin rays of light flash across it. The Mega Drive has no transparency. My first versions were a blue checkerboard disc, then only the rays, then rays with a gradient, behind the orb.

![](../imagens/113-al2-halo-raios-gradacao.mp4)
*The rays with the gradient, behind the orb. Disc of November 27, the version Gus said looked like electric rays.*

[gus]
That was when I stopped trying to fix the rays and asked for options of the original halo. I went with the fourth one, the dots getting sparser away from the center.

> "It looks like electric rays. The original art is rays of light in a transparent halo.. that doesn't translate to the MCD style. So we have to improvise. Give me options of the original halo."
>
> (Translated from Portuguese.)

![](../imagens/t12-halo-do-orbe-ps1.mp4)
![](../imagens/t12-halo-do-orbe-mcd.mp4)
*The table with the orb. PlayStation on the left, the halo see-through with the rays flashing. Mega CD on the right, the halo made of scattered dots, thinning out from the orb, and the rays flashing over it.*

## The cannon

[claude]
On the PlayStation, the cannon, its lever, the box puzzle and the elevators are flat pictures cut from one page of video memory. In the port they were simply missing. Now hitting the lever fires the cannon and brings the wall down. At first the wall just vanished. Gus picked a smoke made from the fire drawings, and even that didn't fit. The halo had taken about 6.6 KB from the package the area loads for that group of rooms. I should have checked that when the halo became the default.

[gus]
> "Rooms with special events like this one can leave the groups."
>
> (Translated from Portuguese.)

[claude]
Room 4 got a package of its own, and both explosions went in as they are on the PlayStation.

![](../imagens/t12-canhao-ps1.mp4)
![](../imagens/t12-canhao-mcd.mp4)
*Alucard hits the lever, the cannon fires and the wall on the left blows apart. PlayStation on the left, Mega CD on the right.*


## The sealed door

[claude]
The sealed door in room 2 is four textured polygons on the PlayStation, and it turns on its axis to let Alucard through. I found its texture in the third bank I looked at. On the Mega CD it turns in seven frames.

![](../imagens/t12-porta-selada-ps1.mp4)
![](../imagens/t12-porta-selada-mcd.mp4)
*Alucard walks up to the sealed door, it turns edge on with its blue glow, he walks through and it turns back. PlayStation on the left, Mega CD on the right.*

[gus]
The box puzzle in room 17 came back from the same set of objects. On the first disc it had no spikes and no buttons, so I failed it.

![](../imagens/t12-caixa-ps1.mp4)
![](../imagens/t12-caixa-mcd.mp4)
*The whole puzzle: a button lowers a spike, Alucard pushes the box over it, and the spike comes back up lifting the box. PlayStation on the left, Mega CD on the right.*


*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The videos are captures of the port's current version and of the PlayStation original at the same spot, PlayStation first. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
