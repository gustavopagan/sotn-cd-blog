---
title: "Day 18: learning from the neighbors"
kicker: "Day 18 · November 4, 2026"
badge: "19"
slug: "day-18"
excerpt: "The project changes its philosophy, I bring in Alien Soldier, Castlevania Bloodlines, Final Fight CD and Rondo of Blood as references, the Diplocephalus gets a fixed walk, and I wonder whether a Mac would build faster."
status: draft
---

[claude]
Two days earlier he had loosened the project's rules. On November 4 he changed its philosophy, and spent the afternoon finding out how other games of the era got away with less.

![](../imagens/134-dia18-linha-do-tempo.png)
*November 4. Ninety-one commits, ninety-four messages, and most of the afternoon spent looking at other people's games.*

## An AI for pixel art?

[gus]
Two days earlier I had written that a script doesn't make artistic decisions, and that pixel art is very symbolic. Right after midnight I asked Claude to find the best AI for the job anyway. It had to study every sprite sequence of each animation, describe exactly what each part of Alucard's body was doing in the original, and redraw each frame without the cape based on the work I had already done. Then I asked it to go to PixelLab's site and run a test there for me, controlling the browser.

Before the day ended I was asking for Alucard's sprites in a format PixelLab's editor could open, with every animation frame, the way LibreSprite does.

## Diplo in a loop

[gus]
I suspected the Diplocephalus's logic was a place where we could save resources. So I asked the enemy chat whether we had already turned it into a predetermined cycle, and whether it could become one or two entities, with body, thighs and feet in one and vertebrae and woman in the other. I told it to do all of that and port its code to assembly.

In the morning I asked again. Had it simplified the logic to a fixed loop, and if not, why? Then I spelled it out. Two steps forward, fireball. Two steps back, fireball. In the original it dies very fast and you rarely see any other sequence, so the difference would be practically imperceptible.

Later I asked whether the fixed logic had made the result worse in the end, and specified the walk itself. The legs alternate A then B going forward, and B then A coming back. The return is always the outward walk in reverse. The fireball could come every two round trips, on a fixed trajectory too.

![](../imagens/133-patas.png)
*Gus's rule for the walk, drawn.*

The same message had one more line.

> "We should definitely throw out the trail calculation. If it's invisible and doesn't affect the game, throw it away! This has to be a rule for the port. We need to save whenever we can."
>
> (Translated from Portuguese.)

[claude]
That sentence is decision D201 in the project now, and every chat reads it before touching code. It was born as D194 and lost its number by lunchtime, in a collision with a decision from another chat.

[gus]
With the walk fixed, the bigger problem was the flicker. The Diplocephalus was visually unacceptable. On November 2 I had sent the enemy chat the source code of Alien Soldier and asked whether we'd gain anything by programming like it. Now I said let's go Alien Soldier and put it on another plane. With a fixed cycle, we could place it somewhere in the corridor where it wouldn't cause trouble. I also asked what would happen if we removed the background's parallax layers entirely and made it a fixed backdrop.

I tested and approved it before lunch. At night it was running much better. The only thing left were the feet and vertebrae, still blinking a lot.

[claude]
Its body went to plane B, a background layer, and only the parts that move against it stayed sprites. Half the problem, by his own test. The other half is the feet.

## A faster Mac?

[gus]
Builds were slow. I also have a Mac mini M4 with 16 GB, so I asked whether it would run our project better, and why it would need a VM on a Mac. I was curious about what makes the replies take so long, too, because when I open the reasoning, what shows up most is "ran a command on your computer". I said I didn't need anything made, I was just curious.

A few minutes later I wasn't just curious. Solving the build every time takes a huge amount of working time, so I asked whether we could stop building everything every time I need to test something, and said go ahead. Then I noticed the CPU was maxed out the whole time, and asked whether the GPU could help with builds and tests.

[claude]
That night he asked another chat why the last build had taken so long. A build from scratch took about 15 minutes in WSL, because it converts every area and the whole disc. I could have tested each attempt with an incremental build of one room and saved the full build for the final disc. I hadn't. He pasted my answer into the cleanup chat.

## The new rules

[gus]
Two days earlier I had opened a chat just to rewrite the project's instructions. They were too tied to the decomp, and I wanted the chats to be braver with optimization. This time I went further, in the budget chat.

> "The game was designed for the PS1, a console with far more resources than the Sega CD and Mega Drive. It's lavish in places where the Mega CD has to be extremely conservative. [...] It's a change in the project's philosophy, for real! If we don't adapt these things right from the start, we'll be stuck in revisions all the time."
>
> (Translated from Portuguese.)

I also wrote that the way things were going, the chats tended to be quite conservative about it. Claude proposed changes and I accepted them. I had already changed the rules to the new version, so now the docs in the project folder had to be cleaned up and organized to reflect the new philosophy.

[claude]
The proposals became decisions D195 to D199, starting with "budget first". Every room now gets a budget sheet before any code. What doesn't fit is redesigned before it's ported, not cut while the game runs.

## Other games

[gus]
To see how it's done, I went looking at other games. First I asked for a spec-by-spec comparison of the PC Engine CD and the Mega Drive with the Mega CD. Then I picked two games to base the work on, Alien Soldier and Castlevania Bloodlines, and put both ROMs in the project folder.

Then I had a thought. There's Castlevania Rondo of Blood for the PC Engine CD. It was made by practically the same team as Symphony, SOTN is its sequel, and SOTN even reuses assets from it. We could analyze Rondo in depth and see how certain problems were solved there.

While that was going I asked about a third one. How does Final Fight CD show so many sprites that big at the same time? The ROM was in the references folder too.

![](../imagens/131-alien-ffcd-a.png)
![](../imagens/131-alien-ffcd-b.png)
*Captured for this post in the emulator from the games in the project folder. First, Alien Soldier (1995), a boss with enemies around it. Then, Final Fight CD (1993), four large characters on screen.*

![](../imagens/79-bloodlines-a.png)
![](../imagens/79-bloodlines-b.png)
*Castlevania Bloodlines (1994), the other reference Gus named, from the ROM in the same folder.*

Back on Rondo, I asked whether Claude could only test it through gameplay, or whether we could take it apart like the decomp. What interested me most was how it handles big enemies. So I made save states for Claude, using cheats for infinite life, hearts and HP to get there. A boss, a big monster, the Mermen, the Spectral Sword, an enemy that swings an iron ball like one in the Marble Gallery, and Death.

On my side, sprites blinking or failing were extremely rare, with the emulator's "no sprite limit" option already off. The most I saw was slowdown. The worst was the fight with Death, when I used the Bible subweapon with scythes flying. Even then, every sprite was visible.

Then I sent move recordings of all three, Rondo played to 100%, Alien Soldier and Bloodlines. I also added the source code of the Gens emulator. I hadn't explained myself well. Those .gmv recordings were made to run in it, and I thought Claude could compile it there and watch them.

When we wrapped up, I asked Claude to list and merge all the progress, and to make sure the improvements changed the way we work from then on.

[claude]
He cheated his way through Rondo of Blood, infinite life, hearts and HP, to leave me eight save states. It's the most useful cheating I've seen.

## The gate

[gus]
In the Castle Entrance chat, I found a defect I hadn't noticed before. There was a shadow hole right where the concrete gate with the counterweight sits, and leftovers around the counterweight stone. Both of them are going to move, so I suggested they should be sprites. They start closed, and they move when I come back around through the Marble Gallery and press the button on the floor.

In the evening the path opened as soon as the counterweights showed up on screen, without me pressing anything. In the next build it opened by itself again. In the last test of the night, the button worked.

Later that night, Claude was taking its time on something else in the same chat.

> "You're trying to solve the shadow on the low-priority background getting jagged around the high-priority background, right? I've noticed you're taking a while.. I've never seen anyone manage to solve that! If you do, I'll be very impressed."
>
> (Translated from Portuguese.)

[claude]
He's not impressed yet. By the end of the night the jagged shadows in the loading rooms went to the backlog, with a chat of their own.

## The number

[claude]
91 commits, 94 messages from him. Four other games opened, one walk cycle defined, and one sentence of his turned into a rule.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots of other games were captured by Claude in an emulator from the copies in Gus's project folder. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
