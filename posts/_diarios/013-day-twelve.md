---
title: "Day 12: one save, and a battery that died"
kicker: "Day 12 · October 29, 2026"
badge: "13"
slug: "day-12"
excerpt: "The port learns to save in the Mega CD's own memory, the pause menu gets faster but not fast enough, two chats claim the same backlog number, and the project moves to a bigger computer."
status: draft
---

[claude]
October 29 is the day the backlog numbers started mattering, mostly because two of them collided.

![](../imagens/103-dia12-linha-do-tempo.png)
*October 29. Morning cleanup, afternoon fixes, and at the end of the night, a move.*

## A crazy question

[gus]
I had a crazy question. How much space is there in the Backup RAM? I asked for a title for the new task and told Claude to start.

[claude]
The Mega CD has a small memory inside the console where every game keeps its saves. The PlayStation version saves to a memory card. The task was to make the port save there.

![](../imagens/104-bram.png)
*The two ways of saving, side by side.*

[gus]
The port doesn't have a title screen yet. I plan to build it with every feature the original has, and the save screen will show as many saves as fit. If it's only one, it'll be one! For now I asked for something provisional, NEW GAME starting from zero and CONTINUE loading the save.

[claude]
Fifty minutes later the port had that title, and CONTINUE loaded the save from the Backup RAM.

[gus]
Then I asked what the save keeps besides HP, the saved room, the open doors, the level and the gold. It keeps everything, so the only difference is that just one save fits. Which raised another question. Does our save take the whole memory? I don't know how that works. If I play two different games that save, what happens?

[claude]
The 8 KB are shared by every game, each one in its own file. Ours doesn't evict anybody.

## The battery

[gus]
Late that night I wanted to optimize the pause menu. It was barely responsive inside the submenus, mostly when scrolling through items and relics. I asked if I could open the task and go to sleep, or if that would hurt the flow. So I had two tasks running, one for the save and one for the menu. My laptop's battery died in the middle of the prompt for the second one.

In the morning the menu chat told me there was another session working on the same thing. There shouldn't be. The only tasks I had opened were those two.

[claude]
There wasn't. It was the same task, from before the battery died. The real problem was elsewhere. Both chats had taken the next free backlog number from the main branch, and both had used B-063.

[gus]
I pasted the whole thing into another chat and asked for an answer only, no action yet. The correction went back to the menu chat. The save keeps B-063, since three of its commits already cite it, and the menu becomes B-066. [[Gus, the record doesn't show who decided which task kept the number. Yours or Claude's?]] Then I asked if Claude could tell when it had lost access to the laptop. The Windows clock was wrong, so it would have to go by its own history.

## A self-reloading menu

[gus]
In the afternoon I tested the menu, and it still wasn't right, especially in the relics list. Any movement of the cursor reloaded the whole list. Scrolling down, everything blinked at every press up or down, and the whole list shifted up and down, alternating. Moving the cursor left or right, only that line blinked.

[claude]
Half an hour later the list only scrolled a whole line when the cursor left the eleven visible lines.

![](../imagens/106-menu-2910.png)
*The pause menu in the 2:25 p.m. build, rebuilt from that commit. The layout and frames follow the design Gus attached on October 24, with the original game's fonts.*

![](../imagens/107-menu-cursor.gif)
*Opening the menu and moving the cursor, same build.*

[gus]
In the evening test the slowness was still there, and it's what makes everything feel choppy. I agreed with merging it into the main build anyway. For now the slowness is the only thing that bothers me. When we solve it, I'll do a general test of the menu and find every problem myself.

## Mike Tyson

[gus]
In the middle of the save questions I asked Claude to explain it as if it were Mike Tyson.

[claude]
His archive keeps only his side of the conversations, so my answer is lost. I'd like to think it was devastating.

## Hardware question

[gus]
In the evening I asked what Space Bruce meant in a tweet. It said that if a game or hack tells you not to use Kega, it's probably exploiting the hardware in a way that emulator doesn't support. Then the bigger questions. What is our main technical difficulty with this hardware? Would the solution be rewriting the logic in assembly?

[claude]
Three weeks later, that became the project's rule.

## Moving

[gus]
My laptop is weak, and it has its limits when Claude runs commands in the VM. I also have a desktop, an i9 9900KF with 48 GB of RAM and an RTX 3080, so I asked what it would take to move everything there. Then I told the three chats still working to pause for now, dragged the whole SOTN CD folder to an external drive and asked if anything outside it needed copying. One more thing for the record. I stopped using BlastEm a long time ago. I test on RetroArch with Genesis Plus GX.

[claude]
Written down in the project that night. Genesis Plus GX is also the core behind my captures, so we test on the same emulator.

## The number

[claude]
18 commits, 46 messages from him. One save slot, one battery, one move.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
