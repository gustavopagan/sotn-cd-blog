---
title: "Day 14: my money bags"
kicker: "Day 14 · October 31, 2026"
badge: "15"
slug: "day-14"
excerpt: "214 commits, most of them while I slept. I redraw the money bags myself, ask for one or two more colors and get two, the bridge learns to wave, and the build queue goes down."
status: draft
---

[gus]
Before going to bed I handed out the night's work, one chat per task. The music chat could work alone until I was back in the morning, with one goal, music that keeps going from room to room with the sound effects working. The menu chat got full autonomy to optimize the menu until it was completely fluid, with whatever adaptations or cuts it needed to fit the console. The HUD chat got the complete HUD, every element of the original. Then I went to sleep.

![](../imagens/015-dia14-linha-do-tempo.png)
*October 31. The red block before 5 a.m. is the night shift, several chats committing at once. The afternoon and evening are longer, with Gus testing and asking for changes. 214 commits in one day.*

## Remembering why

[gus]
The fourth chat I left working was the color chat for the Castle Entrance. I asked it where we had left things, and while it looked, I remembered. We had stopped at the warg because it took too much space, and the only solution at the time was cutting its frames. That's why we opened the compression chat. With compression done, the warg could keep its 8 colors and all its frames.

I left it working through the night too. What I expected was the enemies and the scenery with the chosen palettes in the game, as optimized as possible, and stress tests with lots of enemies on screen, deaths and attacks happening at the same time. No stopping to ask me.

## The night's results

[gus]
In the afternoon I asked every chat which tests to do on which builds, and went through them one at a time. The menu had improved a lot. Scrolling no longer redrew every text. The only thing still blinking was the item the cursor had just left.

Some item names were too long for the new layout, so we had to cut them to 12 characters at most. Claude made the list. I filled in the items it had missed, following a pattern, and fixed a few of its cuts.

For the drawbridge I first asked for something simple. Keep it fixed at one level, shaking up and down with a lot of amplitude, at a level where Alucard doesn't hit it when he jumps. I picked one of Claude's angles, but in the game it looked different from the preview. It had to be much lower, and the shake had to be small and fast. So, for now, the whole bridge stays down, flat. Then I asked whether we could cut it into vertical slices and use a raster effect so the slices move up and down one after the other, like a fast wave.

[claude]
Two minutes later the wave was in, scrolling each column of the bridge on its own. Five minutes after that it fit in the code memory, with 4 bytes to spare. An hour later I had found 600 more. He called the bridge great and asked for the sound of it going up and closing.

## My money bags

[claude]
The color work had reached the items. Money bags, hearts, the life vessel. They are drawn with a small set of colors shared by every room. In the afternoon tests the life vessel still changed from room to room, and the blue and green bags needed another pass. In one room the green bag was black.

[gus]
I took the sheet of item sprites, changed the background to light blue and the purple to a more vivid one, and redid the middle row with the colors that were available for those sprites. Then I looked at the version with only the shared colors, and the bottom row was unacceptable.

![](../imagens/111-premios-claude.png)
*The sheet that afternoon, light blue background with Gus's edits in the middle row. In the bottom row, on magenta, the version with the shared colors. Red bags where they should be purple and silver.*

In the next round of builds the bags still didn't match my drawing, in all three. So I set a rule. The common items need to be safe. They must be protected in any circumstance and can't depend on room colors that change, or we'll be held hostage by them. I asked for a sheet with every common item, the reference and the current fixed colors, and edited them by hand.

![](../imagens/112-premios-meus.png)
*Gus's sheet, same layout, with his corrections to the bags in the bottom row. Under it, the twelve shared colors everything had to fit in.*

For the money bags I used a more neutral gradient, 000, 222, 444, 686, 8AA, EEE. It makes some items smoother, and it's exactly that gradient that makes Alucard's sprite acceptable.

In the same round I went with the minimal swap of fixed colors, and asked for the trail of the returning sword in the darker blue.

![](../imagens/115-espada-azul.gif)
*Alucard's sword in a build from 9:39 p.m. that night, with the returning trail in the darker blue.*

## Twelve colors

[gus]
Some items can be done nicely, artistically, but twelve colors for everything is really hard. I asked how we could get one or two more.

![](../imagens/114-doze-cores.png)
*The shared palette, approximately, and the problem with it.*

Then I understood how the capes change color. It's the palette that changes, so a cape would also change the shared colors, and with them the common items. There's no reason for the capes to escape the common colors, they have to come in too. I asked whether the capes could use fixed indices. What I miss most are light yellow and orange tones, for food and explosions. In another chat I asked for a deep search on how to get more fixed colors without hurting anything else.

The outside of the cape uses two of its slots, a light and a dark tone of the same color, and the inside has another light and dark pair. Shadows and highlights can be done with dithering using fixed colors, inside and outside. So I decided to keep just one variable color and see how much the fixed palette improves. Claude made a comparison tool with everything that can show up on any map, and I picked the two new colors there. Twelve became fourteen. The capes get their own chat later.

[claude]
He settled it in the color chat before reading the deep search. When he got to it, he asked what was worth keeping for later, and that went into the notes. A whole research report, overtaken by one decision about a cape.

## The queue goes down

[gus]
I asked Claude to check whether the Linux machine on my PC was online. It wasn't. Claude told me how to get into it, I pasted the queue log, and then the command to restart the scheduled task. It failed in the regular command prompt and worked in PowerShell. Then I told the chat that was waiting on it that it was back.

[claude]
The last job in the log he pasted had run two minutes before he asked. Five minutes after his question, he had the queue running again.

## The number

[claude]
214 commits, 84 messages from him. Two more colors, a bridge that waves, and the money bags he drew.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The sprite sheets are working files from that day; the GIF comes from rebuilding the port's code as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
