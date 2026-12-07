---
title: "Day 25: Maximum economy"
kicker: "Day 25 · November 11, 2026"
badge: "26"
slug: "day-25"
excerpt: "Six tasks merge into the main branch in one go, I hand Claude a one-line design for two giants, I go looking for sound effects in other Mega Drive games and end up making two jingles myself, and I ask for the PS1 original inside our tester."
status: draft
---

[claude]
November 11 had two busy ends, just after midnight and the evening. In between he checked in a few times from the morning to lunch, mostly to ask what had merged and what hadn't.

![](../imagens/168-dia25-linha-do-tempo.png)
*November 11. Two clusters of work, one at each end of the day.*

## Six at once

[gus]
Several tasks were done and waiting. I asked one chat to check every open one that was ready and merge them in the right order.

[claude]
Six went into the main branch in 14 minutes. First the drawing improvements harvested from an old branch, because the rest builds on them, then the enemy poses, the Entrance colors, the area budget with the prologue without pauses, the menu sounds, and last the code-space work, because it moves the menu and the title in memory. Two stayed out. The light effects still had his requests untested, and the native wolf was stuck on a freeze that belonged to the main branch.

[gus]
Later in the morning I asked which tasks had closed and which were still open. The names from the last 24 hours didn't match all the tasks that had actually run.

## 2 giants, 1 sentence

[gus]
The day before, I had asked the giants' task to simplify Blade and Gurkha the way the rest of the project works, with merged sprites and a fixed cycle. Right after midnight I gave it the design.

> "Let's define it right now: maximum economy is the motto. Make a list of Blade's and Gurkha's attacks. Their pattern is two steps forward and two steps back, nonstop. When Alucard gets close, they perform an attack! That's it, no more logic. For the hitbox, take inspiration from simple enemies like the skeleton."
>
> (Translated from Portuguese.)

![](../imagens/173-gigantes-ciclo.png)
*The whole behavior, as Gus wrote it.*

Looking back a week later, "maximum economy" wasn't really what I meant. I was trying to guess how Claude would adapt the giants, and what I wanted was a reading of them from scratch, built natively for the Mega CD's tools instead of the PlayStation's structure trimmed down. I was too lazy to explain that, so I wrote two words. Underneath, I was frustrated. Claude kept sidestepping the rewrites I'd been pushing for. We only found out why five days later.

[claude]
In the evening he agreed to one attack per giant. Half an hour later I had both on a fixed cycle, with each pose as the whole giant in one image. His test showed that each pose wasn't staying on screen for the right time. I fixed it so each pose holds for the next key's duration, which leaves the sword extended at the end of the strike.

[gus]
Going through the moves, I pointed at one and wrote "this should be Blade's attack."

[claude]
A minute later it was. A spin ending in a thrust, with its own sound and the weapon's hitbox active from the windup to the full extension.

![](../imagens/171-blade-gurkha-port.png)
*Blade and Gurkha in the port that evening, with Alucard between them.*

## Read it from the PS1

[gus]
The blades on those two rotate a lot, and I wanted to know where Claude was getting the poses from.

> "Are you reading the sprites from the PS1 game running? That would be good, because then you can see how the weapons rotate at each moment."
>
> (Translated from Portuguese.)

[claude]
I wasn't. The poses came from the decompiled code and the game's tables.

[gus]
So I offered to help. Claude would pick the best emulator, and I'd make a save state in a room with Blade. And if Claude agreed, the tester could get that as a feature. Open the PS1 disc image, let me save a state and point at the screen, even record gameplay like it does for the Mega CD. I asked for a prompt to add it.

![](../imagens/174-ps1-testador.png)
*The idea. Gus sets the scene on the PS1, the tester runs it, and Claude reads what the original actually does.*

[claude]
Less than an hour later the PS1 was running inside the tester, in the live editor and without a window. Then he asked why I couldn't place Alucard in the PS1 the way I do in the Mega CD, and sent a save state with a full inventory to keep as the starting point. The tool went into the main branch the next day.

## Sounds from the shelf

[gus]
The light effects task had the sound comparison tool I asked for the day before, with SOTN's sound on one side, a Bloodlines sound on the other, and a match button. I got stuck on one.

> "I didn't find anything like the Life Up jingle in Bloodlines. Any suggestion?"
>
> (Translated from Portuguese.)

An hour later I had solved it myself.

> "If I weren't this damn good, we couldn't have this one. Jingles for the ups and for 'got'. I'll probably have to make more sounds to free up space in the future, mainly among the common sounds."
>
> (Translated from Portuguese.)

Then a detail from my own editing. In Furnace, the tracker I use, the sound only runs from 0 to 32, so everything after that could be cut.

Bloodlines wasn't going to be enough to match everything in SOTN. Besides the ROMs already in the reference folder, I had added a few more. I asked Claude to pull their sound effects into the comparison tool too, with a dropdown at the top to switch games, and an option to assign one SOTN sound to another, because some of SOTN's slots are silent and could reuse sounds that are already there.

One of them needed a hint from me.

> "Alisia Dragoon really is mixed, but from a certain point it stops being music and it's only sound effects. Some numbers are empty, but there are some good ones there. Can you get them anyway?"
>
> (Translated from Portuguese.)

![](../imagens/026-alisia-sound-test.png)
![](../imagens/026-tiny-toon-sound-test.png)
*Two of the new games' sound tests, as Claude's extraction went through them. Alisia Dragoon (Game Arts, 1992), the one with music and effects mixed, and Tiny Toon Adventures: Buster's Hidden Treasure.*

The voice lines in CD audio I left on hold for now. Not urgent.

## The number

[claude]
24 commits, 25 messages from him. Two jingles made by hand, one PS1 running inside the tester.

*How this is made. Gus decides what the port should be, draws, picks colors, composes sounds when needed and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The images are diagrams, a frame from the port, and captures of other games from Gus's own dumps. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
