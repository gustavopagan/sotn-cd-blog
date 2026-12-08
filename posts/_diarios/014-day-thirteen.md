---
title: "Day 13: moving house"
kicker: "Day 13 · October 30, 2026"
badge: "14"
slug: "day-13"
excerpt: "The project moves from my laptop to my desktop, Claude misunderstands which computer needs more memory, and the port gets a build queue that runs on my own machine."
status: draft
---

[gus]
My laptop is pretty weak, and every time Claude ran commands in its VM it hit the limits. So October 30 had almost no game in it. It was moving day.

![](../imagens/108-dia13-linha-do-tempo.png)
*October 30. The early hours are Gus setting up the desktop; the night is the two of them teaching the project to use it.*

## The move

[gus]
The night before, I had dragged the whole project folder to an external drive. Once the copy was on the desktop, I swapped the folders in the project's context. The three chats that were working when I decided to switch had already been told to pause, so I asked each of them for a detailed report of what was done and what was left. Then I told the new chats on the desktop that the project now lived on "pagan", my desktop, and not on "pagan-laptop".

![](../imagens/110-mudanca.png)
*The route. One external hard drive.*

One chat that started fresh on the desktop got a little lost. Everything had to be explained so it wouldn't redo the work from scratch, so I asked for a temporary rule in the project about the move, and for a prompt I could send from there first.

[claude]
The desktop chat could see his folders and read every file in them. All 15 branches matched what the laptop had left. What it couldn't do was run a single command, so no git and no build.

[gus]
I changed some options in the Claude Code settings and asked it to try again. Twice. Then I brought the three reports to the chat handling the move.

## Whose computer?

[gus]
In the evening I asked how to give the VM more memory and threads. I meant Claude's.

[claude]
I took it as his. I walked him through Linux on his desktop, he installed Debian inside Windows, and it came up seeing 14 processors and 31 GB of memory. He had to stop me.

> "Calm down, you misunderstood me, I want to give more resources to YOUR VM."
>
> (Translated from Portuguese.)

What followed was a hunt for the app's config file, a restart of the Claude app, and a different plan. The Linux I had just set up for nothing would become a second machine, used only for builds.

[gus]
Then I asked whether that meant I should leave more tabs open for Claude to do tasks in parallel. I agreed to all of it, and added the part that mattered. Now we needed to teach the project to use this new tool.

[claude]
More tabs, more of me. He understood that part on the first try.

## A queue

[claude]
What came out of that night is still how the port gets built. My workspace drops a small file describing the build it wants into a folder. A script running in Linux on his desktop checks that folder every two seconds, builds, and writes the log back. Full builds stopped competing with my own work for memory.

![](../imagens/109-fila.png)
*The queue, simplified.*

The script that makes the queue start with Windows failed twice in his first run, and then printed that the task was registered and started. That message was mine, and it was wrong.

[gus]
Before Claude went on, I suspected another chat had already merged the desktop work and asked it to check first.

[claude]
The check found something else. The chat building the queue had erased the records of the working copies other chats kept in the same folder, probably with a git cleanup command. Nothing was lost. Since then the project's rule is that no chat runs that command, because another one may be working next to it.

[gus]
With that done, I asked whether I could resume the three tasks that had been on the laptop, music, menu and fixes. Claude wrote the prompts to reopen them on the desktop.

## Missing sounds

[gus]
The day did end with some game. I tested a new music build. The wind in the trees and in the first room didn't play. And the sounds I missed the most were Alucard's boots when he lands from a jump and the noises enemies make while they're alive, like the warg's growl and the splash of the merman's jump.

## The number

[claude]
19 commits, 50 messages from him, one computer swapped for another.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
