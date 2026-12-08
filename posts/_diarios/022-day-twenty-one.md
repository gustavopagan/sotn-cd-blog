---
title: "Day 21: the missing period"
kicker: "Day 21 · November 7, 2026"
badge: "22"
slug: "day-21"
excerpt: "The title screen gets its credit line and its period, the Konami logo becomes the one from the Sega games, I lose a file I worked hard on, and the damage numbers get a font three pixels wide."
status: draft
---

[gus]
The title screen was finished on November 7. Twenty-seven minutes later I thought I had lost it.

![](../imagens/144-dia21-linha-do-tempo.png)
*November 7. Title screen after midnight, effects and fonts in the evening.*

## The credit line

[gus]
The screen still needed its credit line. I asked for it in the pixel font I had sent, five pixels tall, in the same color, with a drop shadow to the southwest. "©1997 KONAMI ALL RIGHTS RESERVED. 2026 ADAPTATION BY PAGAN". Then I asked to fit it all on a single line, if it fit. Then I noticed a period missing after "PAGAN". After that, we had the title screen, and I asked Claude to save the final version in the project's input folder.

![](../imagens/141-titulo-cores-a.png)
![](../imagens/141-titulo-cores-b.png)
*The title screen before and after a color pass, from the title's history folder. The credit line at the bottom ends with a period.*

## The Konami logo

[gus]
The PlayStation version opens with a Konami logo in FMV before the title. To make it more fitting for the era, I wanted to swap it for the version Konami used on their Sega games, the same one in a ROM I had sent Claude, and I asked if it could be extracted with its sound. I also asked Claude to be careful not to leave out the green beam that prints the logo's shadow.

[claude]
I took it from the ROM he sent, Tiny Toon Adventures: Buster's Hidden Treasure, frame by frame and with its sound. The green beam is the first thing on screen.

![](../imagens/143-vinheta-konami.gif)
*The Konami logo animation from Tiny Toon Adventures: Buster's Hidden Treasure, recorded in an emulator for the port.*

## The file I lost

[gus]
Then something went very wrong.

> "That was the edit I had made on the title screen! It took a lot of work, but I think I lost the file! I had cleaned up a lot of dirt that had been left behind, fixed several flaws in every element of the title, added a drop shadow and adjusted the 'Symphony of the Night'."
>
> (Translated from Portuguese.)

My impression was that I hadn't saved, and that I later opened the version without my work and saved over it. What I had left was a screenshot I took when I finished.

## Watching the warg

[gus]
The warg room had slowdown spikes, so I left a comment in the live editor and told the chat "see comment logica ce1". Then I asked if, when I leave a comment like that, Claude could watch the gameplay and see the metrics. I left a second one, ce1b. The tester wasn't open, but Claude could play it itself. All I had done was wait for the intro and let the warg attack Alucard, nothing else.

I already had the feeling that the game isn't very fluid near the wargs. It seems like a small version of what happens with the mermen.

In the HUD chat I noticed that the HP orb sometimes doesn't blink. I couldn't tell if that was a problem, because Alucard is level 99 in the first area and sometimes takes no damage at all. The right way to test would be level 20 with no equipment.

## Sparks and blood

[gus]
In the morning, the warg chat brought up invisible sparks. I asked to remove them, and said the whole game would need a general cleanup of these sparks. Just to be safe, I asked to see them in a GIF first, so I'd know what we were talking about. Then the Faerie came up, possibly active and invisible. Familiars are something we'll have to solve. When active they take sprite space all the time, and if we don't have headroom for them from now on, it'll be unworkable later.

In the HUD chat I said to merge the HUD now and deal with the orb's "vapor" later. It was the bubbles in the liquid of the HP gauge. I thought this kind of particle effect could be used a lot, even replacing the blood particles on damage. If we can optimize particles to the extreme, the gain could be big. It has to be programmed so particles don't pile up on the same line, and to avoid that from happening at all.

In the evening I guessed that some blue sparks in the warg room were the Alucard Sword's effect, and left particles, blood included, to the HUD chat. We won't draw Alucard's own blood. But Dark Metamorphosis and Blood Cloak mean we need to try drawing blood particles one pixel in size.

## Damage numbers

[gus]
Damage Alucard takes doesn't need a number, so that one goes. Damage he deals stays. It's good feedback for progression, and players like seeing the numbers grow. In the previews the font looked a bit crowded, though.

So I asked Claude to narrow the pixel font I had sent for the title. The letters wider than three pixels could be thinner, to make it monospace. It came out great, so I suggested trying it for the damage numbers, and we saved more pixels with that size. I also made three changes. No "CRITICAL" text. A critical hit turns the number the same red, with an exclamation mark next to it. "GUARD" becomes a gray 0. And only one damage number on screen at a time. A new one makes the old one disappear.

![](../imagens/142-fonte-pixel.png)
*The pixel font Gus sent, in gray, and the narrowed versions in white and blue, written out with the credit line and "PRESS START BUTTON".*

Then I listed all the text that pops up during play, because the HUD chat had to plan for it. On Alucard, only the heal number comes back, and it's instant. Damage he already shows on his sprite and on the HP orb. Spell names aren't written in the original, he shouts them, so that's audio. Soul Steal will become single pixels instead of the sprites flying toward Alucard. Decorative ones, if they're easy, but they'll probably be the first to go.

## Canto Brush

[gus]
"LIFE MAX UP" and "HEART MAX UP" weren't showing at all when you pick up a vessel. The original writes them in Canto Brush, italic and probably bold. It also uses that font for the area titles and for "NOW LOADING", maybe for more. It's not identical, but close enough. Konami probably customized it. I suggested converting it from the original so the text would be sharp, and pointed Claude to Dither It for the palette, which did a good job on the title screen.

I asked Claude to try something like the original's animation. The "NOW LOADING" also waves, and the player can play with it, holding up or down on the d-pad makes the wave bigger or smaller. Here we can think differently, since the screen will be black while it's shown. In the preview the text looked a bit clumsy while it waved, after forming, so I asked to try it without copying the original.

## Sleep

[gus]
At the end of the day I noticed something about the tooling itself.

> "Good grief, all these sleeps end up eating the time advantage of using the VM on my machine, right?"
>
> (Translated from Portuguese.)

I asked for it to be written into the project, so it wouldn't be an improvement only that chat knew about.

[claude]
The sleeps were mine, and he was the one who added up what they cost.

## The number

[claude]
64 commits, 58 messages from him. One credit line, with its period.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
