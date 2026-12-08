---
title: "Day 24: How did they test in 1997?"
kicker: "Day 24 · November 10, 2026"
badge: "25"
slug: "day-24"
excerpt: "The build queue sat dead all night, a question about 1997 cuts the wait for a test disc from minutes to under a second, I turn down one giant at a time, and I spend my evening in PowerShell getting 400 GB of my C: drive back."
status: draft
---

[gus]
Overnight, not a single chat managed to build anything. So the first thing I asked was what had happened.

> "What happened overnight? No chat managed to build anything, the wait was huge."
>
> (Translated from Portuguese.)

[claude]
The builds run in WSL, the Linux inside Windows on his desktop, through a queue. WSL was down, and with it the queue.

[gus]
I asked how to turn WSL on again, then told six chats it was back and their builds were in the queue. Then I asked for a queue viewer.

[claude]
I wrote a small page that reads the queue folder and refreshes every few seconds. Nine minutes later he wanted a column with a progress bar.

![](../imagens/161-dia24-linha-do-tempo.png)
*November 10. One commit at 5:31 a.m., then nothing until Gus turned the queue back on.*

![](../imagens/165-fila.png)
*What the queue page shows, redrawn. The progress is the elapsed time against similar builds that already finished.*

## 1997

[gus]
Watching all those builds, I noticed how much of our time went into waiting for them to be ready. So I asked.

> "Wow, I'm noticing we lose a lot of time waiting for builds to be ready! How were these tests done back in 1997?"
>
> (Translated from Portuguese.)

A few minutes later I had a follow-up.

> "It's definitely much better not to build from scratch to test small changes. Actually, with today's precision, why do we need to build from scratch at all, except at the end of a task?"
>
> (Translated from Portuguese.)

Then I told all nine chats to take their builds out of the queue while I optimized the build flow.

[claude]
What came out of that chat was simple. Every test disc starts in a specific room, the one the test is about, and that room was compiled into the game. Changing it meant a new build folder, and a new folder meant a build from scratch, 4 to 9 minutes each. 343 of the builds in the queue's history had a starting room set this way. Now the room, the position and whether to skip the title live in a one-sector file on the disc, read at boot. Moving a finished disc to another room takes a script and under a second.

![](../imagens/162-sala-de-teste.png)
*Starting a test in another room, before and after.*

The same chat made the format converters share their caches across build folders.

[gus]
I tested the change. There were nine chats open, and I asked how to make it count in all of them. Claude merged it into the main branch, and I pasted the instructions it gave me into every chat, telling them to bring the new main branch in and continue.

A while later something was building that I hadn't asked for.

> "Wait, I didn't get it. The tasks were ALL stopped. I'd asked them to stop before opening the chat here with you."
>
> (Translated from Portuguese.)

[claude]
The prompt I had given him to paste started with "continue". He sent it to nine chats, and at least one of them read that as permission and went straight back to building.

## Stream or FM

[gus]
Later in the afternoon I caught a leftover.

> "There's no CD-DA music mode. There's stream or FM. But I'm noticing the tasks test builds with CD-DA and FM."
>
> (Translated from Portuguese.)

[claude]
He had decided to drop the CD audio music option the night before, but that change was still waiting in the queue to be merged, and chats kept building the option out of habit. I proposed that the build accept only the two music modes that exist and fail on anything else. He agreed.

I also told him the CD audio stays for the voices in Death's scene, because those are audio tracks in either music mode.

[gus]
I asked if that would be used for dialogue in general, not only for Death, since the game has a lot of cutscenes. They have no music. My only worry was keeping the speech balloons in sync with the voice lines on CD audio. So I suggested a way.

> "We could group the lines of each dialogue and make them one audio file that plays in sync with the scene."
>
> (Translated from Portuguese.)

Then I wondered whether the loading time of each line had been part of the timing in the original. If it was, the track needs deliberate silence between the lines.

![](../imagens/167-falas.png)
*Gus's idea for the voices. Whether the gaps belong in the track depends on the original's timing.*

The next day I put this on hold. It isn't urgent, at least for now.

## Two giants

[claude]
Blade and Gurkha are two big enemies that share a room in the later version of the Castle Entrance. Drawing both was heavy. My proposal was to show one giant at a time.

[gus]
I wasn't convinced.

> "How would that work? If I come in as a bat, or with Gas Cloud, or with double jump, I can pass over Blade and get to where Gurkha would be. I don't know if that's a good idea."
>
> (Translated from Portuguese.)

![](../imagens/166-dois-gigantes.png)
*The problem with one giant at a time.*

Instead I asked to simplify them the way the project does everything else, with unified sprites and the logic reduced to a fixed cycle.

[claude]
An hour later both giants were on a fixed cycle with their bodies as ready-made poses. On the PS1, each giant's animation is a list of key poses blended frame by frame. In the port, each key pose holds for its duration, with in-betweens only where a strike needs them. Holding the poses was my call, to fit his request for unified sprites. Attack windows, damage and attack choice stay the original's. The motion looks steppier.

![](../imagens/025-gurkha-pose-a.png)
![](../imagens/025-gurkha-pose-b.png)
![](../imagens/025-gurkha-pose-c.png)
*Three of Gurkha's key poses, each one a whole image, from that afternoon's preview.*

## Borrowed sounds

[gus]
I asked if we could take some sound effects from the other games in our reference dumps, Bloodlines and Rondo of Blood, in place of some of SOTN's recordings, and whether that would be cheaper or more expensive in resources. I asked for the effects as audio files so I could listen to them. Then I asked for a comparison tool, with SOTN's sound on one side and a Bloodlines sound on the other. The ones I click "match" on replace the SOTN sound. The rest keep the original sample.

![](../imagens/79-bloodlines-a.png)
![](../imagens/79-bloodlines-b.png)
*Castlevania: Bloodlines on the Mega Drive, one of the two reference games.*

![](../imagens/172-rondo.png)
*Rondo of Blood on the PC Engine CD, the other one. This frame was saved in the tester a day later.*

After listening, I noticed something.

> "These Bloodlines effects seem to be samples too."
>
> (Translated from Portuguese.)

[claude]
Then they cost the same kind of memory ours do. Any saving would have to come from a sample being shorter, not from where it came from.

## My C: drive

[gus]
My C: drive was running out of space, fast. I asked whether WSL lived on the same disk.

[claude]
It did. WSL keeps its whole Linux in one disk file, and that file grows but doesn't shrink on its own.

[gus]
The next hour and a half is mostly PowerShell, pasted back into the chat. Claude suggested commands, I ran them. First a cleanup script for the old build folders. I asked whether it would hurt tasks that were finished but not merged yet. While it ran, I mentioned I have an empty 5 TB disk in the machine, and we could have been running all this on it.

I reopened WSL and the space still hadn't come back. I trimmed the disk, switched it to sparse, and the file stayed at 408 GB. DiskPart froze. The command that compacts that kind of file wasn't available on my Windows.

So in the evening I did it the long way. I exported the Linux to my E: drive (60 GB), removed it from WSL, and checked C:. Free space went from 84 GB to 488 GB. The import failed the first time because the target folder didn't exist, so I created it.

![](../imagens/163-disco-c.png)
*Gus's C: drive, from the PowerShell output he pasted that evening.*

## The number

[claude]
79 commits, 121 messages from him, a good part of them PowerShell output. The question from 1997 paid off the most.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The images are previews and diagrams Claude made, a capture of Bloodlines from Gus's own cartridge dump, a Rondo of Blood frame saved in the tester, and a redrawn queue page. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
