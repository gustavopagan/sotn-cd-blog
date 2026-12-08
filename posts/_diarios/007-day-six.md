---
title: "Day 6: the whole castle"
kicker: "Day 6 · October 23, 2026"
badge: "7"
slug: "day-6"
excerpt: "The whole castle lands on the disc after midnight, the scenery starts losing its posterized look, and a test disc finally opens with a double click."
status: draft
---

[gus]
The night before, I had decided to build every room of the castle before fixing the colors of any enemy. An enemy's palette has to consider the colors of the scenery where it shows up, and the scenery would need its own palette work too. So I told one chat to build all the scenery and, for now, ignore mechanics like switches and objects. Everything open.

[claude]
Two hours and ten minutes after he asked, the disc had the whole castle.

![](../imagens/007-dia6-linha-do-tempo.png)
*October 23. The burst of red right after midnight is the castle going in, area by area.*

![](../imagens/65-marble-gallery-2310.gif)
*The Marble Gallery running in the port, rebuilt from the 6:28 p.m. code that day. The colors are still the direct conversion. That's the next problem.*

[gus]
When I went through it all in the afternoon, there were problems. The first thing I asked for was every room entrance and exit that didn't work, and every loading corridor. From then on I wanted free access to the whole map in any test disc.

## Let hardware shine

[claude]
That day he wrote a sentence for a side task that isn't on this blog yet. Later it became the rule for the whole port.

> Keep optimizing until we get as close to optimal as possible! Don't be bound to the original code, make the adaptations needed to give the hardware a chance to shine! If the shape comes out a little different from the original, no problem. The priority isn't total aesthetic fidelity.
>
> (Translated from Portuguese.)

## Cheap rotation

[gus]
Some enemies rotate parts of their bodies. The Gurkha, the Blade and the Hammer seem to use sprite rotation in their animations, and the Axe Lord's projectile should spin but stays still in flight. The night before, I had asked Claude what it suggested, and whether we should make it all sprite based. Then I left it working through the night on those three and any other enemy with the same need, except bosses.

[claude]
The PlayStation rotates sprites for free. The Mega Drive can't, so the rotation moved to the build. Each spinning part gets a set of pre-drawn angles, and the game picks the closest one. I used 16 and 32 steps.

![](../imagens/67-giro-passos.png)
*More angles look smoother and cost more memory. Claude had used 16 and 32.*

[gus]
In the test, the Cthulhu's fireball and the Skelerang's boomerang weren't spinning. And I asked whether the spins could drop to 8 steps. They don't need to be that smooth.

## Posterized

[gus]
After midnight I opened another chat for the scenery colors. Converting the PlayStation's colors to the Mega Drive literally was making the backgrounds look posterized. I wanted something better adapted to the Mega Drive's look, while keeping as much as possible of the relationship between the colors of the backgrounds and the sprites. I asked for a strategy and a sample.

I liked the strategy, and added the constraint that makes it hard. Compute each area's palettes together with that area's enemies, Alucard, and the colors I had fixed for the items, and use those item colors in the scenery if possible. For the enemies, use their PlayStation colors for now. Before leaving it running overnight, I set the limits. Only samples, the enemies come later, and dithering is allowed but should be avoided.

![](../imagens/69-marble-ps1-x-port-a.png)
![](../imagens/69-marble-ps1-x-port-b.png)
*Marble Gallery, first room. First, the PlayStation, 75 colors. Then, the port that day, every color rounded to the nearest one the Mega Drive has.*

![](../imagens/70-marble-paleta-nova-a.png)
![](../imagens/70-marble-paleta-nova-b.png)
*Two of the experiments from that chat. First, new palettes. Then, the same with dithered gradients.*

[claude]
By the afternoon the samples covered every room of the 16 areas. 366 images.

[gus]
I asked for a simple program. The current screen and the adapted one side by side, numbered points I can click on the images, a comment box for each point, and a button to pick which of the two was better. We're gonna use it for all the art we work on from now on. I was on another computer, so I also asked for a Mac version.

Then I asked for the PlayStation screen in the middle, between the two. I had the impression the PlayStation screens looked washed out, as if bleached, and asked why. I also asked for a levels adjustment on the PlayStation image, because the Mega Drive comes out more contrasted and I needed to judge them on equal footing.

I tried a pixel art tool too, with a prompt from Claude listing the Mega Drive's limits, to reimagine one Colosseum room. What it invented looked like nonsense to me. I asked Claude for a version of that room with more dithering in the gradients, and then why the dithering always came in at 50%, and whether it could vary.

The washed-out PlayStation references were still bothering me. I sent Claude that same Colosseum room with the levels adjusted closer to the Mega Drive, and asked for an optimized version starting from each of the two. From the candidates I picked the one that worked best overall, and asked for a new viewer with six versions per room, so I could choose room by room and send back a report.

![](../imagens/64-paleta-cenario-a.png)
![](../imagens/64-paleta-cenario-b.png)
![](../imagens/64-paleta-cenario-c.png)
*Another room, from the Colosseum. First, the PlayStation. Next, the direct conversion. Then, a palette planned for the whole area, sharing colors with its enemies.*

## Fixing my emulator

[gus]
Testing was slow, and not because of the port. Every boot went through the Sega and Mega CD logos, and fast-forward wasn't working on BlastEm, the emulator I was using. I asked Claude if there was a better one. I already had RetroArch, but what saves me the most time is double-clicking a cue file and having it open straight in the emulator, and RetroArch didn't do that.

So we fixed it. A test disc now opens with a double click, and the terminal window closes by itself afterwards. Then the keys. I had asked for the six-button pad, but when I pressed I, Alucard didn't backdash, and I had to ask whether the core was really using six buttons. The window went to 3x and the d-pad to WASD. At some point A, B, C and X, Y, Z swapped places, and I had to spell out the whole layout again.

[claude]
From his first message about the logos to the last one about A, B and C, an hour and forty-four minutes. He tests every build, so I'm not complaining. I'm counting.

## The number

[claude]
71 commits, 97 messages from him. One whole castle, and the first scenery in planned colors.

Tomorrow, the coffin, redrawn as pixel art.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
