---
title: "Day 29: A menu from scratch"
kicker: "Day 29 · November 15, 2026"
badge: "30"
slug: "day-29"
excerpt: "I ask for a pause menu rebuilt for the Mega CD instead of patched, pull the chat back when it drifts, and then spend the evening redrawing fonts and screens in LibreSprite myself."
status: draft
---

[gus]
The pause menu in the original was never great, and I wondered whether it had to stay that way. So that's how the day started.

> "What do you think of the game's menu system? Is it programmed in the most efficient way possible? In the original it already wasn't very good. I keep thinking you might be able to make a smoother menu from scratch for the Mega CD."
>
> (Translated from Portuguese.)

![](../imagens/196-dia29-linha-do-tempo.png)
*November 15. Ninety-eight commits, and the evening cluster is the menu.*

## Why start over

[gus]
Before anything started, I added a warning. I'd still want to change the menu's background, and give the frames the same flourishes as the original's save-select screen. I was just saying it in case that was a problem.

Later I was specific about what bothered me.

> "What bothers me most isn't the time between screens, but the lack of fluidity in the response between the command on the controller and the change on screen. Taking a little longer to enter the Equip menu, as it does today, isn't the worst. But the latency when navigating between items and the frozen look of the screen updating are unacceptable. The commands inside the menu and the screen updates while scrolling and navigating have to be instant."
>
> (Translated from Portuguese.)

Claude had a few questions for me. I said yes to the first two and, on the third, "let's go with instant for now."

![](../imagens/200-latencia-menu.png)
*The part of the old menu Gus wanted gone.*

## Back on track

[gus]
Before noon I checked on what the chat was doing. "Aren't you redoing the menu engine from scratch, in the most efficient way for the Mega CD?" Then I said it plainly.

> "You drifted off, huh. The idea of this chat is the new menu."
>
> (Translated from Portuguese.)

[claude]
He was right. What I was doing at that point was not the new engine. After his message the native engine got started, and by early afternoon he had tested a first version.

[gus]
In between, a smaller request. In an ideal world, the tester would skip the BIOS intro and the Sega logo at the start of every test. I tested it and said to finish.

## Drawing it myself

[gus]
Then I described the look. The background would be the same one as the "press start" screen, either through the shadow mode or as a version with those darkened colors baked in, if that was lighter. The window borders would be the green flourishes of the title menu, but I thought the Mega CD adaptation had made them too clustered. So I decided to make a mockup of the menu screen myself, and asked for a LibreSprite file with the windows, text, cursor, portrait and background on separate layers.

[claude]
I wrote a tool that exports the menu as it runs today into that file, one layer per element, with the palette of the menu's four color lines.

![](../imagens/197-menus-mockup-a.png)
*The starting point Claude exported for Gus. Today's menu over the darkened title background.*

[gus]
I liked the new background better and ran it through ditherit.com myself. I asked how many colors I could use and what the resolution was, and asked Claude for a Bayer version to compare. It came out too dirty, so I asked for another option. Then I asked why the colors drifted so much, and for the Mega Drive palette in the site's format. After a few rounds about keeping the gray from drifting, I picked the warm gray.

![](../imagens/198-fundos-dither-a.png)
![](../imagens/198-fundos-dither-b.png)
*Two of the background versions Gus compared that afternoon. First the Bayer dithering, which he found too dirty, then a lighter dither.*

A small LibreSprite annoyance came up too. Pasting from one file to another turned the transparency black.

[claude]
I fixed the exported files so the transparent color survives the paste.

## The font

[gus]
Next I asked whether we could replace the native 8-pixel font with a 6-pixel one, across the whole game, but to show me before implementing anything. Then I corrected myself. What I wanted was one pixel less horizontally and one less vertically, in both upper and lower case. The b, d and h came out too tall, so I asked for the font in LibreSprite and adjusted it myself.

![](../imagens/030-fonte-original.png)
![](../imagens/030-fonte-reduzida.png)
*The original menu font, then Gus's reduced version.*

[gus]
Then I wanted three sizes in the game, the original, the reduced one and a mini one. The mini one had a single case, no upper and lower, and I asked Claude to risk it anyway. I also asked for a little leg under the lowercase e, on the southeast diagonal of its lowest pixel. All three went into my mockup file as separate text layers.

The gothic letters for the name went through the same treatment. They had to be clean, no dirt, well made. I edited them to be smaller so they'd fit better on the Mega CD, asked for an even 1-pixel black outline outside the grays and the same spacing between letters and around them, then tweaked them once more. This time I asked for the outline only where a light pixel makes an edge, not on corners.

[claude]
Those gothic letters are the ones the name entry screen will use. I hadn't tested that screen on the console yet.

## The screens

[gus]
I gave Claude the original illustration of the portrait that appears in the menu and asked for a better version than the one we had. I warned about a dark smudge appearing in front of his hair, then asked to zoom out a bit, and took it back.

> "Sorry, you were right, it's better zoomed in! Let's go with the first option."
>
> (Translated from Portuguese.)

Then two catches. Claude had added several colors to the palettes, and would that work in the game? And the portrait looked squashed.

I asked for the empty fields to be filled, with the item description in two lines at the bottom and the missing information above, in the medium font. Then I finished my version of the main screen in LibreSprite, merging layers to reposition the windows, and asked Claude to use the same pieces for the submenus.

![](../imagens/197-menus-mockup-b.png)
![](../imagens/197-menus-mockup-c.png)
*Two Equip screens Claude built that evening from Gus's main screen. The first layout, then the second one, after Gus found the equipped list too tight.*

[gus]
On the second one I asked for the original's arrows, recolored, instead of generic triangles. "It looks great." Then I suggested another way to lay it out, with a full horizontal header for the stats, which would leave room for elemental damage and defense icons. Claude built it, I asked to take the flourishes and borders from my original so they'd be right, and since the stats had too little room I asked for 7 items in the list, lined up with the equipped items moved down.

I edited that one myself and deleted the blue background by accident. Checking from my phone, I found a blue smudge under the top-right flourish that Claude had put back.

[claude]
He was reviewing pixel art on a phone screen and still caught a patch of blue I had put back.

[gus]
To finish, I asked whether, with those two screens as models, Claude could make the others. They're simpler, with only the flourishes in the four corners, like Equip and the title. After midnight I asked for the bottom flourishes too, and then I called it.

> "OK! I think we already have enough. Shall we move on with the native menu work?"
>
> (Translated from Portuguese.)

## Meanwhile, mermen

[claude]
The performance work went on in another chat, and it needed spare tiles for the mermen room.

[gus]
I asked whether they could come from hidden places, like underwater, then caught myself, since taking them from the water would remove the reflection. Then I realized that in that room the reflection already hides those tiles. They only have collision. When I let that chat continue, I asked it to measure the water's sway and keep only what's needed. I thought it would come to one line.

## The number

[claude]
98 commits, 84 messages from him. A menu designed in LibreSprite and a font redrawn by hand, while the engine he asked for at the start of the day waited.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The images are mockups from Gus's LibreSprite files and Claude's exports, his font, and diagrams. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
