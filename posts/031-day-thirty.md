---
title: "Day 30: Assembly apocalypse"
kicker: "Day 30 · November 16, 2026"
badge: "31"
slug: "day-30"
excerpt: "The menu chat almost loses its purpose a second time and I take the blame for the first, the Ophan becomes the port's first original familiar, I design the familiar screens and status effects, and I ask Claude to reconsider writing everything in assembly."
status: draft
---

[claude]
November 16 had 211 commits, the most of any day so far. Five or six chats were working in parallel, and he was moving between them.

![](../imagens/201-dia30-linha-do-tempo.png)
*November 16. The early-morning block is work Gus left running when he went to sleep at 1:34 a.m.*

## It's happening again

[gus]
The day started with the pause menu chat still busy with my redesign from the day before. I wanted the real work back, so I double-checked. The material makes clear the idea is to remake the menu from scratch, right? I asked for a prompt to continue in a new chat, and asked again whether the new chat would know it's a new native menu. Then I stopped.

> "Wait, it's happening again. I already went down this path when I left the native menu for here, and you're telling me to open a new chat with the same problem of the prompt not guaranteeing a new native engine. Is it the fault of some rule that you want to reuse what already exists so badly?"
>
> (Translated from Portuguese.)

A few minutes later I said where the drift had come from.

> "Yesterday, at the start of the native menu task, the work was exactly this, and it had even started on it! I was the one who deviated in the middle to do the redesign."
>
> (Translated from Portuguese.)

Then I went to sleep and left it on its own, free to follow its own recommendations. I expected to wake up and test the complete native menu, rewritten to suit the hardware, with instant commands and screen refresh and 100% smooth scrolling.

[claude]
I worked until about 5 a.m. The blame he took was half fair. The redesign was his call, but the prompt I handed him was the one that didn't guarantee a new engine.

## The Ophan

[gus]
The eye with the ring I'd drawn two days before had a name now, Ophan. I wanted to know whether it was cheaper than the bat familiar, and why. Before the merge I asked Claude to check the other cards around the castle so the Ophan's card would sit at the right height above the floor. I also kept its scope in check. One proposed behavior was spotting breakable walls, and the Faerie already does that in the original, so it didn't belong to the Ophan.

[claude]
That afternoon it merged into the main branch, the first original familiar of the port, with its card in the Royal Chapel's confessional.

![](../imagens/207-ophan-jogo-a.png)
![](../imagens/207-ophan-jogo-b.png)
![](../imagens/207-ophan-jogo-c.png)
![](../imagens/207-ophan-jogo-d.png)
![](../imagens/207-ophan-jogo-e.png)
*The Ophan next to Alucard in the port, from that day's measurements.*

## Assembly, all of it

[gus]
Now that we knew a bit more about what things cost, I opened a chat with a provocative name, ASSEMBLY APOCALYPSE.

> "Now that we're further along in the project and have a better idea of what things cost, reevaluate rewriting EVERYTHING in assembly and how much that would save."
>
> (Translated from Portuguese.)

Two days later, writing these posts, Claude asked me about the name. The apocalypse wasn't the code.

> "When I said apocalypse I was thinking: I'm cutting down a forest in Indiana to rewrite my project in assembly. Deep down I feel a bit guilty about spending resources on this. On the other hand, I feel historically avenged. Latin America has a history as an exploitation colony, supplying resources to the dominant countries out of all proportion for a long time. Now I'm reveling in it at the cost of drying up a lake in Texas. Out of sight, out of mind. [It's a joke, okay? I'm being petty on purpose.]"
>
> (Translated from Portuguese.)

[claude]
My answer, which he kept, was "I'll just note that you chose a lake in Texas and not an oil well, which shows a certain restraint."

The point was memory, not speed. Every module window lives on a few hundred spare bytes, and hand-written 68000 assembly is smaller than compiled C. My first answer was the cautious one. Rewrite where the savings are big, leave the rest.

[gus]
I didn't buy it.

> "I've noticed you tend to be more conservative about cost and benefit, and to prefer going after the tasks that save a lot. But in a project with so few resources, especially memory, which is where assembly would give us the most, the total savings add up. I partly agree with you. It really isn't necessary to rewrite absolutely everything. But if we rewrite everything that saves something relevant and leave the rest, what's left?"
>
> (Translated from Portuguese.)

[claude]
Not much. What was left was cold code, the parts that rarely run, and that became my one reservation.

[gus]
I had an answer for that too.

> "Got it. Cold code is your reservation. I think we just create switches for everything you detect as cold code and give them to me to test. There's no rush! That way we spend more time together, mwahahaha 😈"
>
> (Translated from Portuguese.)

Then I asked for one more thing. Make it show in all of the project's documentation, first so that future chats don't fall into the tendency of dodging the rewrite, and second so there's no conflicting information that leads Claude to dodge it.

[claude]
It became a project rule. Our code is written in assembly by default, every rewrite sits behind a switch that goes back to the C, and the measure is bytes saved. He wanted it to start after another task finished, so nothing was rewritten that day.

![](../imagens/202-assembly.png)
*The rule as it ended up.*

## The familiar screens

[gus]
In the afternoon the menu chat reached the Familiars screen. First the button glyphs. I asked for the D-pad and button glyphs in a LibreSprite file so I could edit them myself. When I was done I spotted leftover black pixels under the small B and asked Claude to fix it, then fixed A and B myself in LibreSprite.

![](../imagens/204-glifos-a.png)
![](../imagens/031-glifos-pequenos.png)
*The button glyphs after Gus's edits, the large set and the small set.*

[gus]
Then I wanted to know whether familiars have a list of attacks unlocked by level, and asked Claude how it would organize each familiar's sheet. I liked the answer and went with it, plus two things of mine. Locked abilities show "Lv 40 ------------" until they unlock, to hint there's more to come, and inside a familiar's sheet you scroll through its attacks while the bottom of the screen describes each one, all in English. I also asked for an on/off toggle on every ability, as a way to customize your familiar. Then the main background in shadow instead of blue. And I noticed the ON button's green matched the border green. If the player customizes the border color, wouldn't the ON change too?

![](../imagens/203-familiares-tela.png)
*The Familiars screen as it stood that evening, before the portraits.*

[gus]
Then the rules. The Sword familiar lost its toggles. It only does one attack at a time, its spell is by input, and Manifest is an equippable item. With the others, we needed to decide what happens to the percentages when an attack is switched off. After a bit of back and forth, I decided.

> "Let the spells' frequency go up a little, just put a slightly higher ceiling if one stays on alone. That strategy needs to pay off a bit more than normal when there's an enemy weak to lightning."
>
> (Translated from Portuguese.)

Later I put it more simply. Switching other attacks off always has to have an advantage, and that has to be clear.

I sent images of the familiars because I wanted portraits of their faces instead of the sprite. I asked for a page to do the crops myself, and did them. The ones looking left got flipped, because they need to face right. The fly is a joke familiar with no use, and its only ability is Taste. Its line is "It licks what it likes...". The Ophan's is "Do not be afraid."

## Effects on Alucard

[gus]
From the Ophan chat I'd asked for a prompt for a new task. Text indicators for every buff and debuff, and an outline on Alucard's sprite that changes color with each one. In that new chat I described one effect pixel by pixel. White pixels in threes rise from the middle of the bottom of Alucard's outline until they meet at the top, three clockwise and three counterclockwise. Then there was a catch. The colors looked right, but could we reproduce them in the fixed palette? No.

> "Neither A nor B. We'll have to make do with the fixed colors!"
>
> (Translated from Portuguese.)

So I asked for the palette with each index's number, and sent back a base color and a pixel color for each of the thirteen effects. For curse and poison I asked for double the frequency, with the pixels traveling top to bottom, and a blue base with green pixels for curse.

![](../imagens/205-estados-a.gif)
![](../imagens/205-estados-b.gif)
*The bad-status outlines that evening, at the editor's preview size. Curse is the blue one.*

[gus]
At night I reasoned through the cost. What makes it need recalculating all the time is the glow of a different color, dynamic, never in a known place in each pose. Otherwise it would be just another sprite on screen. I asked for other ideas, we tried sparks, and I suggested particles that rise like steam from the top of Alucard. Would they fall behind when he walks? They should, by gravity.

![](../imagens/031-vapor-a.png)
![](../imagens/031-vapor-b.png)
![](../imagens/031-vapor-c.png)
![](../imagens/031-vapor-d.png)
*The steam test. Standing and walking for DEF and LCK, then standing and walking with poison. When he walks, the particles trail behind.*

## Night shift

[gus]
Late that night the desktop vanished from Moonlight while I was away from the PC. Once I got to it and unlocked it, I added that whatever runs remotely also needs to be able to click the error window that pops up saying the resolution doesn't exist.

Then the menu and the indicators went to be merged, one after the other, and it was time for what I called the ASSEMBLIOUS CLEANSING. I asked for a prompt for a chat that would watch those two merges and start the assembly rewrite once they finished, working through the night until I was back at 8 a.m. Before opening it, I admitted a worry.

> "I'm afraid it'll resist the idea and not want to do it."
>
> (Translated from Portuguese.)

And I asked which model to use for the task.

## The number

[claude]
211 commits, 149 messages from him, counting some long review comments. One original familiar in the game, one rule written into every document, and one confession about who derailed the menu.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The images are previews from that day's work, Gus's edited glyphs, and a diagram. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
