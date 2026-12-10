---
title: "Light on Alucard"
kicker: "Light on Alucard"
badge: "7"
slug: "light-on-alucard"
excerpt: "Everything that comes off Alucard's body. The PlayStation draws it with transparency and scaling, the Mega Drive has neither, so the trail, the dust, the MP outline and the status steam all had to become dots and grays."
status: published
---

[claude]
Afterimages, dust, the flash when MP fills up, the steam of a status effect. On the PlayStation all of it is light added on top of the room, and the Mega Drive can't add light. Every capture here is the same room, with no enemies. PlayStation first, then the Mega CD as it is in the current build.

## Trail shadows

[gus]
The old trail was sliding along with Alucard, and that had been bothering me for a while. I opened a task just for it, because some subweapons leave a trail too, and I wanted to solve it once.

> "It looks like, the way it is today, they aren't staying where they're born in the scenery. I feel they should stay fixed at the exact spot where they were born and dissolve over time, forming a continuous trail."
>
> (Translated from Portuguese.)

![](../imagens/t07-rastro-ps1.mp4)
![](../imagens/t07-rastro-mcd.mp4)
*Alucard runs right, takes the stairs down, jumps and comes back. PlayStation on the left, blue copies of Alucard adding light to the room. Mega CD on the right, gray checkered copies that stay where they were born and fade out.*

[claude]
The PlayStation tints its copies blue and adds them to the background. With no blending, I tried nine ramps from the fixed palette, and Gus pulled the trail toward grays, where the palette has more steps. In December he asked me to bring the shadows closer to the PlayStation again. Now the port shows the same three shadows per frame the original does, in three grays, all checkered. The two youngest sit on top of Alucard's body, so they aren't drawn. His last note was that it looked too subtle, so the grays got a little lighter.

## Backdash dust

[gus]
The dust was one flat checkerboard from the center to the edge.

> "I want to change it so the checkerboard gets sparser the closer it is to the edge and denser the closer it is to the center, but always a checkerboard."
>
> (Translated from Portuguese.)

![](../imagens/t07-poeira-backdash-ps1.mp4)
![](../imagens/t07-poeira-backdash-mcd.mp4)
*Three backdashes to the left. PlayStation on the left, soft puffs of half transparent smoke at his feet. Mega CD on the right, a cloud of gray dots, thick in the middle and thin at the edge. The trail shows up in both, since the backdash leaves one too.*

[claude]
My first cut used a Bayer pattern, and he could still make out horizontal and vertical lines in it. Bayer is regular by design. Blue noise scatters the dots without rows or columns. Then he asked for the cloud to get a little darker toward the outside, and picked ramp A, three of the fixed palette's neutral grays. Three colors and no transparency, and it reads as smoke.

## Dotted outline

[gus]
When MP fills up, and when you cast Dark Metamorphosis, the original sends copies of Alucard's outline growing outward. Claude proposed dots taken from the edge of the pose instead of a scaled silhouette. I thought of how the original does it.

> "In the original, several outlines are emitted in quick succession. Do that with the dots, but change the starting position, moving the next generation clockwise so it lands right in the middle between the previous dots."
>
> (Translated from Portuguese.)

![](../imagens/t07-contorno-mp-cheio-ps1.mp4)
![](../imagens/t07-contorno-mp-cheio-mcd.mp4)
*The MP bar fills up with Alucard standing still. PlayStation on the left, cyan outlines growing and fading around him. Mega CD on the right, rings of cyan dots moving outward.*

[claude]
A scaled copy of Alucard means a lot of new tiles every frame and a wide row of sprites on every line it crosses. A ring of dots only has two on each line. Each generation samples the pose once, along 12 rays from his center, and even and odd generations take turns on alternate frames to stay inside the sprites per line. I recommended a version with bigger dots. He picked the one with 12 small dots per generation, and that's the one in the game.

![](../imagens/t07-contorno-dark-metamorphosis-ps1.mp4)
![](../imagens/t07-contorno-dark-metamorphosis-mcd.mp4)
*Dark Metamorphosis. PlayStation on the left, red outlines and a red glow that stays on Alucard, with the whole screen leaning a little toward red. Mega CD on the right, the same dots in red, and no tint on the screen.*

## Status steam

[gus]
I first asked for an outline that changes color with each buff and debuff. The cost came from the glow, which is never in a known place in each pose. Otherwise it would be just another sprite on screen. We tried sparks, and then I suggested something else.

> "It would need to come off Alucard like steam, it can come from the top of him. The problem will be when he walks, do the particles stay behind? That would be right, by gravity, right?"
>
> (Translated from Portuguese.)

![](../imagens/t07-vapor-def-ps1.mp4)
![](../imagens/t07-vapor-def-mcd.mp4)
*Alucard drinks a Shield Potion. PlayStation on the left: white circles, a white flash on Alucard and "DEFENCE -UP" at his feet. Mega CD on the right: the same "DEFENCE -UP", and steam rising from his head.*

![](../imagens/t07-vapor-veneno-ps1.mp4)
![](../imagens/t07-vapor-veneno-mcd.mp4)
*A Warg bite poisons Alucard. Both show "POISON". The PlayStation darkens him; the Mega CD tints him green and lets green steam drift around his body once the word is gone.*


[claude]
Each status gets two colors from the fixed palette, his rule. The base color goes on the bigger particles and the second color on the single pixels. The DEF bonus rises and poison falls. Once born, the particles don't follow him, so when he walks they stay behind, as he guessed.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The videos are captures of the port's current version and of the PlayStation original at the same spot, PlayStation first. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
