---
title: "Day 17: in plain words"
kicker: "Day 17 · November 3, 2026"
badge: "18"
slug: "day-17"
excerpt: "I ask Claude to always answer me in plain words, the Diplocephalus's legs get merged, frame skipping becomes the standard, and big enemies start moving to the background."
status: draft
---

[claude]
Some days the most important thing that happens is a sentence. On November 3 it was his, a little before noon, and it had nothing to do with the game.

![](../imagens/018-dia17-linha-do-tempo.png)
*November 3. A late night, a silent morning, an afternoon of tests and an evening of drawing.*

## Night shift

[gus]
Before going to bed I asked the enemy chat what the plan was from there. Then I told it to go on working on its own, without stopping to ask me anything, until 10 in the morning. I also opened a separate chat about rewriting the game in assembly, the processor's own language. [[Gus, the record of that chat has only its first line. What did you want from it that night?]]

## Answer like this

[gus]
In the morning I asked the enemy chat for a summary of the result in plain words. The answer was so good that I understood all of it, and I told it so.

> "Wow, this answer turned out really good, I could understand it! Give me a rule I can add to the project so you always answer me like this."
>
> (Translated from Portuguese.)

Then I went to check what the project's instructions already said about answers, and pasted them in.

[claude]
What he pasted covered how to write. Portuguese, direct, no em-dashes, mark what isn't confirmed. Nothing said who was reading. The rule that came out of this is in the project's instructions to this day. Every answer that closes a piece of work starts with a summary readable without knowing the code. The conclusion in one sentence, the problem as you'd see it on screen, what was done in everyday terms, a few rounded numbers, warnings, and what's left.

[gus]
Past midnight the same chat explained another thing to me in plain words, and I asked again. Explain it like this from now on.

[claude]
Almost thirteen hours between the first time and the second.

## Four legs, one object

[gus]
The Diplocephalus looked better in the afternoon test, but it was still slow. Pieces kept disappearing and reappearing, the tail vertebrae and the bushes between the legs and the body. Why weren't those bushes part of the body sprite? Maybe so the parts could fly off in the death animation.

The night before I had already asked whether it needed to be made of so many separate entities. Now I suggested something concrete. Merge the legs and thighs in the foreground into a single entity. They would all move at the same time, but instead of four objects there would be one. Same thing for the legs hidden behind the body. We'd drop that bit of poetic license.

![](../imagens/018-pernas.png)
*Claude's drawing of the trade I asked for, the front legs. Less independence, a quarter of the objects.*

The evening test told me it had worked. The legs in pairs improved a lot, and it was much faster. The vertebrae still blinked a lot, especially with Alucard on top of it, and the other pieces blinked when he was on the ground. I think it's the pixel limit per line in both cases, and that problem keeps getting in our way. I had been playing Alien Soldier the day before, so I asked how it deals with this. Huge bosses and the player sprite on the same line, and it rarely happens there.

## Frame skip after all

[gus]
Two days earlier I had worried about letting the game skip frames whenever it needs to. A sudden jump could cause visible jerks, so if we went that way, it should skip at most one frame at a time. That night, between skipping and running the logic at 30 Hz, I said I preferred 30, because the eye gets used to it at once. Then I tested a 30 Hz pilot. The gain on the sub CPU was colossal, and I also understood how much fine-combing it would take to make it work.

On November 3 I asked for both options to be described again, and chose. Frame skipping becomes the game's standard.

[claude]
Today the project treats it as a safety net. Skipped frames are counted per thousand and reported, and the goal is none in normal play.

## Test tables

[gus]
In between, the Castle Entrance color chat kept sending me tables of tests, and I kept asking which disc and which image to open for each one. The zombies' green and the skeletons were right. The map had borders around it, and I asked for it on a fully black background, like the original. The explosion highlight was gray, and should be light yellow. The game froze in the loading room, twice. And I asked why the bats' death explosion, which repeats on many enemies, wasn't in Alucard's fixed palette with the common items. It was messing with the merman color we had picked in the comparison tool.

## Frame by frame

[gus]
The cape-less Alucard went on all afternoon and evening, and this time the division of work was clear. First I asked for a LibreSprite file with only the cape colors removed from the frames I hadn't edited yet. Then I asked Claude to study how I replace the golds of the jacket, from the original to the port, paying attention to how I read the shadows and highlights of the black parts.

In the evening I was erasing the cape by hand and leaving the space blank for Claude to draw in, frames 30 to 46. It was looking great, so I asked it to go on to 66, which is where I had gotten. Then I fixed some pixels I'd forgotten to erase and asked it to redo that step. Careful not to forget the gold collar or to leave parts of his body empty. You have to understand his movement by comparing with the original sprites.

[claude]
He warned me, and I still did it. In one of them Alucard is turning around, starting to his left and swinging his body right to show the front of his clothes. I left out part of his shoulders and collar.

## Giants as background

[gus]
On the Diplocephalus, I asked how option 3 worked, and whether it used the same palette as the enemies. Then I decided. Push it to the background. If it works, it becomes the standard for big enemies, including the warg. We'd test with the Diplocephalus because we already know it's heavy.

[claude]
A big enemy drawn on one of the Mega Drive's background planes doesn't count against the sprite limits at all.

![](../imagens/018-inimigo-no-fundo.png)
*Sprites versus a background plane. The plane frees the sprites, and brings its own problem.*

[gus]
A little later I pointed out that problem. When a piece is partly in front of a pillar, it can end up behind it by accident.

## The number

[claude]
20 commits, 45 messages from him. One rule about plain words, and a pile of frames, the cape erased by him and the gaps drawn by me.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
