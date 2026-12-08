---
title: "Day 15: Alucard without a cape"
kicker: "Day 15 · November 1, 2026"
badge: "16"
slug: "day-15"
excerpt: "The title and the first menu get their Mega Drive versions, the save screen gets three slots for now, the castle map stops taking eight seconds to open, and I spend the evening in LibreSprite redrawing Alucard without his cape."
status: draft
---

[gus]
This was a day of previews. Before Claude built anything that changed how the game looks, I wanted to see it and give the OK.

![](../imagens/016-dia15-linha-do-tempo.png)
*November 1. Claude kept committing for a few hours after Gus went to bed. Gus answered from the phone at night and from the PC in the afternoon.*

## The title in 256

[claude]
The PlayStation's title screen is 512 pixels wide. The port runs at 256, so I drew versions for the narrower screen.

[gus]
For the start screen and the first menu, I asked for previews before anything went into a build. I also asked to swap the first menu's background for the one from the pause menu, the wall with the vines. On that menu, I asked to drop the "Select your destiny" sign and keep the options in their original position and size. Of the title versions, I approved the one at 256 by 224.

![](../imagens/116-titulo-ps1-x-md-a.png)
![](../imagens/116-titulo-ps1-x-md-b.png)
*First the PlayStation title, then the version Gus approved for the port, at 256 x 224, shown at the same pixel size.*

![](../imagens/117-menu-ps1-x-md-a.png)
![](../imagens/117-menu-ps1-x-md-b.png)
*First the PlayStation's first menu, then the port's, on the vine-covered wall of the pause menu, without the "Select your destiny" sign.*

Then I went to bed and left Claude working through the night on the menu's submenus. For the load screen, one save for now. Inside it, the center panel shows the save's progress. Relics and key items like the Golden Ring, the Silver Ring and the Holy Glasses, level, map percentage and name.

In the morning, the title opened slightly stretched sideways in the emulator, unlike the preview Claude had shown me, and I asked to fix the aspect. Then I figured out what was bothering me about the layout. Keep a margin between the content and the edges of the screen, and align things to each other. The left edge of "File select" should line up with the left edge of the D-pad and A button glyphs, and "File delete" should sit as far from the right edge as the A glyph sits from the left. I could only judge by what I saw on screen, though. The objects might have transparent pixels, so taking me too literally could make it worse.

It got much better. One last request before closing that task. Each button glyph had to line up with its text. The Start glyph sat a little higher than the word "Decide".

## How many saves?

[gus]
Back in the save task, I asked Claude how many slots it thought would be reasonable. Then I decided. Three for now, laid out like a reference I had sent. The other column is for a RAM expansion cartridge, which can hold all the slots, but for now it's only a placeholder. It looked very good, with one correction. The save name had to be in all caps.

![](../imagens/016-tres-saves-a.png)
![](../imagens/016-tres-saves-b.png)
![](../imagens/016-tres-saves-c.png)
![](../imagens/016-tres-saves-d.png)
*The save screen with three slots, captured by Claude. Loading, copying, the prompt before erasing, and the erased slot. Internal memory on the left, the cartridge column on the right, still a placeholder. The name is still in lowercase here, before Gus's correction.*

## Light like a gas

[gus]
In the scene with Death, each of Alucard's items is taken by one of the lights and thrown up by a beam. I had made a rough animation just to give Claude the idea, too slow and not pixel art, and attached a picture for the style. The first beam came out too hard. It should be organic, like a gas that thins the higher it goes, and I sent sprites for the glow over the item.

In the morning I asked for a smaller glow, the size of the item. The item didn't need to fly up in white either. It just vanishes under the glow, on the frame where the glow covers it the most. Then the gas beam and its tail had to shrink in the same proportion. After that it was incredible.

## A dissolving HUD

[gus]
My last point for that scene. When a cutscene starts, the HUD fades out with a dither, and it fades back in with a dither when the scene ends. Later I told Claude where it really ends. After the screen flashes white, so that's where the HUD comes back.

## Shadows on stone

[gus]
The colors of the Castle Entrance had a checkerboard dither. Overall the effect did what I expected, but zoomed in, the checkerboard really bothered me. I didn't think checkerboard worked in general, and asked Claude for another suggestion.

Then I had an idea of my own. In the rooms where we had used the shadow mode in the background, we gained a lot of detail. I asked for a version of the comparison that used it in every background, with the scenery palette and the fixed colors.

> "It got INFINITELY better! That's the standard technique from now on!"
>
> (Translated from Portuguese.)

I kept the current colors, because I prefer them, and asked for the shadow mode on the stone wall where Alucard walks. The background with the purple sky I wanted to edit myself. What bothered me there was the posterization, so I asked for dithering only where one color turns into the next. That smoothed it, and I went with that version, without the shadow.

[claude]
So the checkerboard he gave up on in the afternoon was back by the evening. Only where two colors meet, and this time he picked it.

## The castle map

[gus]
On the map, the position marker was too big. It needed to be the exact outline of the cell Alucard is in, in an eye-catching color from the fixed palette.

Then pressing Mode darkened the screen and nothing showed up, and pressing Mode or Start again did nothing. It froze again, in both places I tried it. A debug screen I could send would have been nice. I saved a state right after pressing Mode instead.

[claude]
At that point the map took about eight seconds to open. He agreed it was unacceptable.

![](../imagens/119-mapa.png)
*The minimap from the map task that day, over the first rooms of the castle. The white rectangle is the position marker.*

[gus]
Once it was working, it was correct and functional, and it loaded line by line from top to bottom. Much better than the eight seconds, but I asked whether it could appear instantly. Later the load time was fine, and I noticed something else. If the darkening behind the map was the shadow mode, it was leaving rough edges around the map, and we should darken the background some other way. And instead of loading in the background, the lines could appear one after another with a dither. That might look cool.

## Capeless Alucard

[gus]
Since every cape now has its own full Alucard sprite sheet, I wanted to customize their designs, each one in its own task. I started with the Twilight Cloak and asked for a LibreSprite file to edit frame by frame. Then I changed plans. The Twilight Cloak is his starting cape and the most iconic one in the game, so it stays as it is. The first one would be the Cloth Cape, the first cape you find.

Without a cape, though, Alucard has holes where the cape used to be. I asked whether Claude could reproduce his sprite sheet without it, filling in what's left empty after deleting the cape pixels. We have references, too. Parts of his body that are hidden when he stands still show up in other sprites, so I asked for a preview of him standing without a cape, built from those.

It looked nice, except for the shoulder. I asked for the sheet without a cape as it was in the game, so I could work on it in LibreSprite.

[[Gus, se quiser mostrar os quadros 1 e 19 que você editou, a imagem entra aqui]]

I edited frames 1 and 19, two very similar poses. I removed the cape and drew the gold accents better, since they are more exposed without it. I swapped color 6 for #6d4824 and used colors 3, 4 and 6 for the gold. At least that was the intention. I might have used a PSX color by accident.

[claude]
That #6d4824 was my answer to his earlier question, the closest color to #7b4a18 among the Mega Drive's 512.

[gus]
Later I had fixed frames 19 to 25, and I asked Claude to extend that to other frames. Compare the originals with my versions, go by probability, and keep in mind what each part of the clothes is, like in the model I'm drawing inspiration from.

[claude]
It didn't stay inside the lines. He caught me changing pixels outside the cape area and set a rule. I can only touch the pixels that belong to the cape, the ones the original game gives the cape's own colors. I pointed out a catch with that rule, and he had already thought of it. The cape's shade can vary from frame to frame, which puts light colors like his hair at risk. Before any more of that, he asked me for key frames to draw by hand, the top of each movement or its most complex frame.

## 30 or 60?

[gus]
In the room with the lower ceiling, the warg's sprite didn't even show up, and when it did, it froze. The game runs at 60 frames per second today, so I asked what would happen at 30.

One of Claude's proposals was letting the game skip frames whenever it needs to. That worried me. A situation could demand a big jump very suddenly, and you'd see the jolt on screen. If we went that way, it should skip at most one frame at a time. Some games, like Ranger X, run at 30 with continuous action, so maybe 30 isn't that bad.

In the evening it was time to pick one. 60, 30 or skipping, thinking of everything still ahead, scenery, sprites, effects like flicker, dither and raster, big enemies and complex bosses. Between 30 and skipping, I prefer 30, because the eye gets used to it once. 30 doesn't bother me, and it's a price I can pay to run this game, but only if the gain is real. Then the perfect scenario would be converting everything to 30 and 15 instead of 60 and 30, the logic included. I asked whether that gain was real, and whether running the collision checks half as often could make Alucard pass through floors and walls.

> "Let's try. At this point in the game, at the beginning, now is the time. Later will be too late."
>
> (Translated from Portuguese.)

I asked for a new task for it, fully parallel to the rest, converting the main build we had.

## The number

[claude]
177 commits, 113 messages from him. One cape kept as it was, and eight frames of Alucard without a cape, redrawn by hand.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The images are previews and emulator captures Claude made during that work. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
