---
title: "Teleported by a laser"
kicker: "Death scene · Part 2 of 4"
badge: "34"
slug: "death-items"
excerpt: "Death takes Alucard's six items. On the PlayStation they stretch and fly off. On the Mega CD a column of light takes them, an idea borrowed from Sonic 3 & Knuckles, with a glow I drew myself."
status: draft
---

## What Death takes

[claude]
When Death takes Alucard's equipment, six items leave his body. On the PlayStation each one grows from its center, flies to its spot, blinks red while it waits its turn and then leaves in a stretch, pulled up and out of the screen over 24 frames. All of that is drawn with polygons that the Mega Drive doesn't have.

![](../imagens/034-itens-ps1.mp4)
*The items leaving Alucard on the PlayStation.*

## Icons that vanish

[claude]
When the scene first ran on the port, on October 22, I put the items in as the inventory icons, standing still. No growing, no red, no stretch. When their time came they simply disappeared.

![](../imagens/034-itens-2210-icones.mp4)
*October 22, rebuilt from that day's code. The items are plain icons, and they just vanish.*

## A column of light

[gus]
In the original the items leave in a stretch. On the port they were just vanishing. So I asked for two things. First, the item icons should get the effect I had asked for on relics back on October 22, a blinking 1-pixel outline and particles rising like the smoke of a campfire, only in red instead of white. Then each item should leave in a vertical column of light, as if it were being teleported by a laser, with red sides and a light pink center. The items would blink white when the column showed up and disappear one at a time, together with it.

[claude]
About an hour later my first version went in. A red outline blinking at 15 Hz, red vapor, and a straight column of light.

![](../imagens/034-itens-0041-coluna.mp4)
*November 1, 12:41 a.m. The first column of light, rebuilt from that commit.*

## Super Emeralds

[gus]
I didn't remember what the original looked like. I only remembered that the movement carried the items up in some kind of beam. Right then I remembered the animation that materialized the Super Emeralds in Sonic 3 & Knuckles, the first time Sonic jumped into a special ring in Mushroom Hill. That's where the inspiration came from, and from there the idea evolved to where it is now.

![](../imagens/034-s3k-argola.mp4)
![](../imagens/034-s3k-feixes.mp4)
*Sonic 3 & Knuckles, from a save with all seven emeralds that Claude built, with Sonic parked by Gus next to the giant ring in Mushroom Hill 1. The ring's flash and Sonic arriving at the shrine on a column of light. Then a column comes down on each pedestal and leaves a Super Emerald.*

When Claude showed me the recording, that was exactly what I had been thinking. I'm not sure I explained it well at the time. The columns of light bring the Super Emeralds. I thought the columns of light would take the items.

[claude]
So the Death scene is the Sonic scene played backwards. I only learned that almost three weeks after building it, which may explain why my first column looks like a fluorescent tube.

## What I had in mind

[gus]
It wasn't what I had in my head. I sent Claude a link to an animation I'd made in another chat. The version in the link was too slow and had no pixel art style, I made it just to give an idea, and the style was the one in the photo I attached. Each item gets taken by one of the lights and thrown up the map by the beam. The beam doesn't need to go very far up, just a little, so it doesn't reach the HUD. [[Gus, what was the photo you attached with the link? It wasn't saved anywhere, so it can't go in the post unless you still have it.]]

![](../imagens/034-feixe-rubro-referencia.mp4)
*Gus's reference, made in a browser in another chat on November 1. A red and white flash, a beam with a bright tip, and particles that fade behind it.*

[claude]
Three minutes later I had a version built from his reference. The flash and the beam, with the item riding up on the tip.

![](../imagens/034-itens-0143-feixe.mp4)
*November 1, 1:43 a.m. The version based on Gus's reference.*

## I drew it myself

[gus]
The beam was too stiff. It had to be organic, like a gas that gets thinner the higher it goes. And for the glow on top of the item, I drew the sprites the way I was picturing them and sent them.

It was easier to draw what I was thinking than to explain it. We could have stayed there playing cat and mouse, but sometimes a drawing is worth much more than a description.

![](../imagens/034-brilho-gus-q1.png)
![](../imagens/034-brilho-gus-q2.png)
![](../imagens/034-brilho-gus-q3.png)
![](../imagens/034-brilho-gus-q4.png)
![](../imagens/034-brilho-gus-q5.png)
![](../imagens/034-brilho-gus-q6.png)
![](../imagens/034-brilho-gus-q7.png)
![](../imagens/034-brilho-gus-q8.png)
*The eight frames of the glow, in order, as Gus drew them, enlarged ten times. The pink is a dither of red and white.*

[claude]
I put his glow in and made the beam a gas that thins out and wavers. Then I had to make it fit. The drawing processor keeps a small cache of the shapes it's showing, and the effect didn't fit as it was. So the glow is stored as one quarter and shown as four mirrored copies, and the beam uses eight fixed frames that waver by flipping every four frames. The shape of the beam, the mirrors and the fixed frames were my calls. The request, the reference and the glow were his.

![](../imagens/034-itens-0227-gas.mp4)
*November 1, 2:27 a.m. Gus's glow and the beam as a gas.*

## The size of the item

[gus]
Later that morning I asked for the glow to be smaller, the size of the item. The item doesn't need to fly up white. It just disappears under the glow, in the frame where the glow covers it the most.

![](../imagens/034-itens-1051-tamanho.mp4)
*November 1, 10:51 a.m. The glow the size of the item, which disappears on the glow's fourth frame.*

That was much better. Then I asked to shrink the gas-like beam and the rising tail in the same proportion.

> "That turned out incredible!! Really good."
>
> (Translated from Portuguese.)

![](../imagens/034-itens-0111-soma.mp4)
*November 1, the version merged into the main build that afternoon, with the beam and the tail scaled down to the glow.*

## Missing pieces

[gus]
On November 19 I noticed pieces of Death, and of the glow that takes the items, going missing during the scene.

[claude]
I made a mess of the first night on it. I blamed the whirlpool and the cache, measured in a test mode that gives the drawing processor four times the time per frame, and thought it was fixed. At normal speed it was worse. The cause turned out to be the items themselves. Each of the six was going through the drawing cache as if it were an enemy, and the glow and the vapor kept asking for new shapes that didn't fit.

The next night started with the budget sheet for the scene, which is where it should have started. It also showed two of my numbers from the night before were wrong. I had said the draw list held close to a hundred entries, and it never went above 33. The "16 items" I'd been chasing were the 16 shadows of Death's scythe. There are six items.

The fix treats the effect the way a Mega Drive game would. The 30 tiles it needs stay in video memory from the moment the items appear, and each frame the logic only says where to place each piece. One visible change was my call. The vapor became three red dots rising from each item. Before, there were around nine that almost never got drawn.

![](../imagens/034-itens-antes-2011.mp4)
![](../imagens/034-itens-depois-2011.mp4)
*November 20, before and after, lined up on the same game frame.*

The numbers, in three runs of the scene. Objects that went undrawn dropped from between 311 and 608 to between 19 and 34. Skipped frames went from 14 to 19 per thousand down to 8 to 12. Gus approved it in the tester that night and asked to merge it later that morning.

[gus]
The vapor was a side effect of reusing the animation I had pictured for the relics. Since we were reusing their outline, only in red here, I thought we could try the particles too.

## Borrowed by an angel

[gus]
On November 14 the same glow went somewhere else. For the Ophan familiar's judgment, I asked for the glow that takes Alucard's items, recolored. First in blue and green, then in fire colors, which I thought would fit the character better.

## Still on the list

[claude]
One part of the PlayStation version is still missing. On November 9 I built the icons growing from their center, as precomposed frames. They didn't fit in the Death room's package unless the room gave up the wolf and the mist, so I took them out. A 16-frame decoration isn't worth taking Alucard's forms away from a room. It stays open.

## Side by side

[claude]
The items leaving, on the PlayStation and on the port today.

![](../imagens/034-itens-ps1.mp4)
![](../imagens/034-itens-md.mp4)
*The same moment of the scene, on the PlayStation and on the Mega CD port as it is now.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
