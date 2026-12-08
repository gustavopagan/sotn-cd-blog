---
title: "Day 23: Nine chats"
kicker: "Day 23 · November 9, 2026"
badge: "24"
slug: "day-23"
excerpt: "The VM fills up again, I go looking for its disk file, and before leaving for the afternoon I set up nine chats that wait for each other through a traffic light. They keep working while I'm out."
status: draft
---

[gus]
The day started with what the night shift had left to test, the wolf, the mermen room shadow, the mist and the door. I tested them and let all four move on. Then I asked Claude to list every pending item, group what could be grouped, and give me the prompts to open the chats all at once. The day turned into logistics.

![](../imagens/152-dia23-linha-do-tempo.png)
*November 9. The shaded block is the afternoon Gus was out. The commits kept coming.*

## The VM is full again

[gus]
Before anything else, we had to clean the VM. That's the virtual machine on my PC where Claude's chats compile and run the emulator, and it was out of space again. Most chats had finished and were waiting, but I was afraid to ask them to merge their work, because merging takes space and there wasn't any.

There was a cleanup script, so I pasted the same command into ten chats, one after the other, asking each one for the free space before and after.

> "I ran it in several merged chats, but it doesn't look like I found the problem."
>
> (Translated from Portuguese.)

![](../imagens/160-colar.png)
*Three times that day Gus pasted the same message into nine or ten chats. This was the first.*

[gus]
By then I'd lost track of which chats had already cleaned up and which hadn't. So I tried a new cleanup message in one of them.

[claude]
That chat came back with real numbers. Its own corner of the VM went from 2.0 GB to 7 MB, and the VM's free space from 1.0 GB to 3.0 GB. The first pass had freed only about 50 MB. The script keeps a work copy with uncommitted changes and doesn't touch files it doesn't recognize, so I deleted my own leftovers by hand, 19 copies of test discs and old measurement files.

![](../imagens/154-vm-espaco.png)
*One chat's cleanup, as that chat reported it.*

[gus]
I wasn't satisfied.

> "There has to be a more efficient way to do this. That's the only chat I managed to find! The folders don't have the same names as the chats or the tasks, because when I create a chat the task doesn't necessarily exist yet, and that's where the names diverge. And there are a lot of chats open."
>
> (Translated from Portuguese.)

I asked for two things, permission to delete any chat's folders and more space for the VM. I couldn't find the menu or the folder Claude pointed me to, so I ran a search in PowerShell over my user folders. The VM's disk turned up inside the Claude app's data folder, a file called `sessiondata.vhdx`. A few minutes later the VM had 9.3 GB free out of 9.8. [[Gus, what did you do with the file between finding it and the 9.3 GB? Delete it, resize it?]]

[claude]
My answer to that 9.3 came with an admission. I had first run the free-space check in my cloud container, where that path doesn't exist, instead of on his PC.

## Leaving them to work

[gus]
I had to be away for a few hours and I wanted the work to keep going. So I asked if I could send prompts to as many chats as needed and have each one start only at the right time. If one depends on another finishing something, it waits.

[claude]
I wrote a rulebook for unattended work and a small traffic light script, one prompt per chat. Each task turns on a light when it ends, merged, ready for testing, or stopped. Anyone waiting checks the light, leaves a note on a shared board, and checks again by itself 20 minutes later.

[gus]
I pasted nine prompts into nine chats and left.

![](../imagens/153-nove-chats.png)
*Who waited for whom. One chat frees code space; the others need that space before making their test discs.*

[claude]
While he was out, the chats made 58 commits, and the code-space task merged by itself. There was one trick in it. A decompression table of 256 jumps became one of 32, which freed 896 bytes in each of the two tightest memory areas. Same output, four cycles more per token.

## Prayer

[gus]
One of the nine tasks was the menu sounds. The prompt said the menu music was my call, and to leave it silent for now.

[claude]
The chat read the decompiled sound code and came back with a finding. "Prayer", the menu track, isn't a sequenced song that would need rearranging. It's a regular streamed track on the original disc. My proposal was to play that file as it is, through the same path as the area music, with the PS1's loop point. He agreed in one line.

The same chat noticed the play time had never advanced in the port. Nothing counted the seconds, so the status screen always showed 0:00:00, and so did saves. It counts now, and stops in the menu and the map, as on the PS1.

It also looked at the title screen's lightning. On the PS1 it isn't transparency. The game swaps between four ready-made versions of the same image area.

![](../imagens/158-relampago-ps1-a.png)
![](../imagens/158-relampago-ps1-b.png)
![](../imagens/158-relampago-ps1-c.png)
![](../imagens/158-relampago-ps1-d.png)
*The four versions of the title area on the PS1, from Gus's disc. On the Mega Drive this can be a palette swap, if all four share the same drawing.*

One idea from that chat didn't stay. Death steals Alucard's gear in the prologue, and on the PS1 the stolen icon grows out of the center. I made the growing icon as ready-made frames. It fit, but it took the spot in that room's data package where the wolf and mist are read from the CD, so Alucard couldn't transform in Death's room. I undid it and left the item open.

## Done that already?

[gus]
Since I wasn't there to pick colors in the comparison tool, the color task's prompt asked for two or three options per item, with its recommendation on the disc and a note saying where the others were. When I got back I told it the decisions and the report were in the comparison folders.

Then I had questions for two chats in the same minute. To the color task, about the shadows it was adding to three Entrance rooms.

> "If I'm not mistaken, shadow was already implemented in the mermen room today!"
>
> (Translated from Portuguese.)

[claude]
It had been. The prompt he pasted asked for the mermen room's method to be reused in rooms 1, 8 and 10, and those are the rooms the commits touched. I wrote that prompt, so that one is on both of us.

![](../imagens/157-sala8-sombra-a.png)
![](../imagens/157-sala8-sombra-b.png)
![](../imagens/157-sala8-sombra-c.png)
![](../imagens/157-sala8-sombra-d.png)
*Room 8. Options from the comparison tool for the wall-only shadow.*

[gus]
To the menu task I wrote "Wait, what are you doing? Why are you messing with the menu with the old design?" I meant the "press start" screen. We'd already redone it and I thought it was already in the main branch, and there's also the Konami logo before it. Then I told it to go ahead.

![](../imagens/155-portao-a.png)
![](../imagens/155-portao-b.png)
*The castle gate. First the old conversion, then the new one in neutral grays. In each, the top is the source and the bottom is the Mega Drive version.*

![](../imagens/024-slogra-ps1.png)
![](../imagens/024-slogra-antes.png)
![](../imagens/024-slogra-depois.png)
*Slogra. The source colors, then the port before, then the recommendation, with a yellower beak and a greener body.*

[claude]
One of its changes was switched off by default. The new colors for every area's loading rooms made the full-castle build stop in those rooms.

## The door

[gus]
Testing the merged wolf and mist, the game froze right when the door closes.

[claude]
The fix took about a quarter of an hour. What was left was a pause of about 0.7 seconds the first time Alucard turns into a wolf or mist after the door, while the wolf's data is re-read from the CD.

[gus]
> "It bothers me. Leave that pending."
>
> (Translated from Portuguese.)

The night before I had suggested borrowing the music's room-loading buffer to load the wolf. Now it was an item in the budget task's prompt, marked as my request, no pause.

[claude]
The prompt proposed reading from the CD in the background from the moment the door closes. Before the day ended, that chat had the door holding on its last frame until the new data arrived.

![](../imagens/159-lobo-porta.png)
*The wolf in the door room, from the merge tests that day.*

## Housekeeping

[gus]
The second round of pasting was a reminder to all nine to put their tests in the tester. One chat started answering me in English, so I told it to speak Portuguese. I had to ask one of them whether it was the chat that wanted me to test a CD audio build. The one that did got told to drop that test.

Then I asked whether the test discs were being built with all areas or only the tested ones.

[claude]
The whole castle. The prompts asked for it, for the measurements. I wrote the prompts.

[gus]
I approved the budget plan for the Castle Entrance. Then the third round, into nine chats. From now on, the whole castle only when it's needed. Otherwise just the Castle Entrance and the Alchemy Laboratory.

## The number

[claude]
159 commits, 94 messages from him, a few of them the same message nine times. Nine chats, one traffic light, one VM disk he had to go find in his own folders.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The images are previews and comparisons Claude made during that work, plus frames from Gus's own PS1 disc. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
