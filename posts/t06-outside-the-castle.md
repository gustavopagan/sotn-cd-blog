---
title: "Outside the castle"
kicker: "Outside the castle"
badge: "6"
slug: "outside-the-castle"
excerpt: "The prologue's run and the first room in the rain. Crowns retouched by hand, a drawbridge that waves instead of turning, a 3D door turned into pictures, and rain borrowed from Vectorman."
status: published
---

[claude]
The game opens outdoors, with Alucard running through a forest toward the castle. On the PlayStation most of that scene is 3D or stacked layers of sprites. Here each piece had to become something the Mega Drive draws cheaply.

## Trees in front

[claude]
The big trees that pass in front of Alucard come in two layers, both faster than the camera. The front crowns live in the background planes, scrolled line by line, and the farther trunks are sprites. A whole crown on every back tree would need up to 370 pixels of sprites on one line, against a limit of 256, so the back trees got narrower crowns. The two owls run their logic once, during the build, and become a table of poses by camera position.

[gus]
At first I thought the crowns were a drawing problem, and then I saw the assembly was scrambled. In the end I retouched the crowns by hand anyway, three frames, and sent them over.

> "Use my drawings as the basis to make whatever corrections are needed."
>
> (Translated from Portuguese.)

![](../imagens/t06-arvores-ps1.mp4)
![](../imagens/t06-arvores-mcd.mp4)
*The run through the forest, PlayStation on the left, Mega CD on the right. The Mega CD has Gus's crowns, one version per tree height, an owl perched on a trunk, and a black sky where the PlayStation has purple clouds.*

## The drawbridge

[claude]
On the PlayStation the drawbridge is 24 polygons turned by the 3D chip as it rises. The Mega CD's rotation chip would take about 26 milliseconds to redraw the deck once, more than a frame and a half. So the first bridge used 17 angles prepared during the build, and in its first version every change of angle stalled the frame.

[gus]
For now the whole bridge stays down, flat. I still wanted it to feel like it was moving, so I asked for something else.

> "Can we split it into several parts with vertical cuts and make a raster effect where those parts shake up and down in sequence, forming a fast wave?"
>
> (Translated from Portuguese.)

![](../imagens/t06-ponte-ps1.mp4)
![](../imagens/t06-ponte-mcd.mp4)
*The drawbridge with Alucard running up it, PlayStation on the left, Mega CD on the right. The PlayStation's bridge tilts up toward the chain. The Mega CD's lies flat, with a small wave running along it.*

[claude]
The VDP can scroll each 16-pixel column of a plane on its own. While the bridge would be rising, its columns move 2 pixels up and down, and the wave advances one column per frame. Underneath, the original logic still runs the bridge, so Alucard's run and jump are the PlayStation's. It fit with 4 bytes to spare, and he called the bridge great.

## The castle door

[gus]
When Alucard walks into the first room of the castle, the door swings shut behind him. In the original it's a 3D object, and for a while ours didn't move at all.

> "The gate in room 0 doesn't show closing behind Alucard like in the original."
>
> (Translated from Portuguese.)

![](../imagens/t06-porta-ps1.mp4)
![](../imagens/t06-porta-mcd.mp4)
*Alucard is pushed into the first room and the door shuts behind him. PlayStation on the left, the 3D door. Mega CD on the right, the door turning in dithered steps, in the rain, and staying shut.*

[claude]
On the PlayStation the door is a box turned by the 3D chip over 56 frames, with light on each face. The port does the same math during the build and keeps six of those pictures. They don't fit with the room, so they come from the CD when Alucard arrives, and the door turns in steps of about nine frames. The room has no grays, so the pictures are dithered. He picked Floyd-Steinberg, which overflowed the room's memory by about 720 bytes. An ordered pattern fit.

## Rain from Vectorman

[gus]
I was playing games known for their effects, looking for a reference for something else, and Vectorman has a really heavy snow that never slows the game down. I asked Claude to find out how it's made. When the rain came, I wanted it in front of everything. It's raining outside, and rain gets everything wet that isn't covered. I also asked for splashes on Alucard, from drops one pixel wide.

[claude]
The snow is a whole background plane of repeated tiles, drawn in front of the scenery and moved down by its vertical scroll. One write to the video chip per frame, zero sprites. Our rain is the same trick, and the sky moved into the holes of the scenery. Each splash starts one pixel above the top edge of Alucard's sprite, found in video memory, for 2.3 points of the main processor's time.

![](../imagens/t06-chuva-ps1.mp4)
![](../imagens/t06-chuva-mcd.mp4)
*Alucard standing on the ground of the first room of the Castle Entrance while the warg walks back and forth around him. PlayStation on the left, where it doesn't rain. The rain exists only on the Mega CD, on the right, falling in front of everything, Alucard and the warg included.*

[claude]
The cheapest effect in this post came from a 1995 game he was playing to find something else.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The videos are captures of the port's current version and of the PlayStation original at the same spot, PlayStation first. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
