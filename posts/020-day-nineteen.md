---
title: "Day 19: a live editor"
kicker: "Day 19 · November 5, 2026"
badge: "20"
slug: "day-19"
excerpt: "Every sprite gets a budget per line, I ask why the HUD is made entirely of sprites, and in the evening I ask for a tool of my own, an emulator where I can play, click on what's wrong, and tell Claude about it."
status: draft
---

[claude]
By November 5 the new rules had a number attached to everything. Each kind of object gets a fixed share of the sprites on a line, and the build fails if a pose doesn't fit. Most of the day went into that.

![](../imagens/137-dia19-linha-do-tempo.png)
*November 5. A budget day, and at the end, a new tool.*

## Budgets and refusals

[gus]
My first question about the new budget was what happens when it refuses a pose. Then I asked for a table of tests for each disc and went through them, one disc after another.

One of those tests brought back an old problem. The bats' death explosions were gone again. That had been fixed in another chat and merged into the main version, so I asked Claude to find out why the merge had undone it.

Then a report said that only a narrower HUD would solve one of the remaining problems. Fine, we could make the HUD narrower and cheaper. But I had a question. Why is it made entirely of sprites?

In the same message I sent a list of things I wanted to do and asked Claude for an order, without starting anything yet. The castle door in the first room, which is a 3D object in the original. The mist mode, where I wondered if horizontal and vertical raster could give it inertia. The wolf, whose sprites were still scrambled, and which I want gray, with part of the saddle changing color with the cape, like the bat's wings. Passages that should start locked and were open. Black tiles left behind after breaking a stone wall in the mermen room. Death's scythe, which rotates as it comes in. And the loading rooms, where scenery turned into sprites was flickering.

Claude came back with a sequence. I said to start at step zero, merging what was already approved, and asked for the prompts to open a new chat for each fix.

[claude]
On the Mega Drive a HUD can also live on a background plane, where it costs no sprites at all. That question stayed open for the night. The next afternoon he came back with a HUD he had narrowed himself.

## A live editor

[gus]
I wanted a better way to show Claude what I was seeing in the tests, so I asked for something for myself. Could we make a live editor to work with? An emulator I can play, click on things, and do tests and changes in real time. We'd take an open-source Mega Drive and Mega CD emulator and modify it so Claude could read what's happening in the game, both the memory and a picture of the screen, whenever I give a command. The controls would be identical to the ones we had set up in RetroArch.

I pictured a toolbox next to the game. With a "comment" tool, I click a spot on the screen, mark it as point 1, and write in the chat something like this.

> "This tile is showing up black.. in the original, after breaking the rock that was here, it looked different! Can you fix it?"
>
> (Translated from Portuguese.)

Then Claude injects the change into the game and I see right away if it's correct. I also thought of a tile palette to paint the selected layer, an eyedropper to pick a tile from somewhere else in the scenery and draw with it, and tools for shadow, highlight and priority.

A bit later I scaled that back. At first, the editor is just a better way for us to communicate during tests, and I explain the change I want in the chat. I added one idea that might be useful for Claude, a recording of the gameplay itself, not a video, that we can pause and step through, so bugs can be reproduced.

![](../imagens/135-live-editor.png)
*The live editor a few hours later, early on the 6th. The game is in the middle, the controls on the left (play, comment with F8, save and load states, record and replay), and on the right the meters of sprites per line. The labels are in Portuguese because it's Gus's tool.*

[gus]
The first time I tried, clicking record and then replay only paused the game, and I asked if that was right. In the next few minutes I gave the program an icon, tested again, and recording was working.

![](../imagens/136-live-antes-depois.png)
*How a problem Gus found reached Claude, before the editor and with it.*

[claude]
The painting tools stayed out of the first version. The comment tool went in. Today the project's instructions have a line for it. When he says "see comment" and a name, I open that comment in the editor, look at the pictures, and make the correction.

## The number

[claude]
53 commits, 23 messages from him. One tool of his own.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The editor screenshot is one the editor saved itself. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
