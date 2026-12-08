---
title: "Day 7: the coffin, by hand"
kicker: "Day 7 · October 24, 2026"
badge: "8"
slug: "day-7"
excerpt: "I stay up until almost six with the music and a new save coffin, try Gemini, fix the coffin's angle and colors by lunch, and five tasks land in one disc."
status: draft
---

[gus]
This one is a long night. I started just after midnight and kept going until almost six, working on several things at once. The music, the pause menu and the coffin in the save room took most of it. Late in the morning I was back, and the evening went to colors and a tracker.

![](../imagens/76-dia7-linha-do-tempo.png)
*October 24. Blue dots are Gus's messages, red bars are Claude's commits. The block of red after six in the morning is Claude, carrying on alone.*

## Music without gaps

[gus]
I'd been listening to some Sega CD soundtracks and noticed that a few games use its sound chip to play audio files. Could that give us the original soundtrack without the music breaking between rooms? The problem is the track stopping on every room change, even if it starts again from the same spot. Loads are usually short, two seconds at most. Could we have a two-second buffer for the music?

I was specific about what I didn't want. Silence is better than a song stitched together from different pieces. When the drive is done loading the next room, the music has to continue exactly where the buffer stopped.

I wanted to test the stream in the Castle Entrance. But first I asked something else. We hadn't implemented a single sound effect yet, so was it worth doing that before? The dialogues aren't a problem, since they all happen without music. I also asked Claude to search the internet extensively, to see if anyone had explored this or if some game had solved it.

Then the questions came one after another. If the player picks the onboard soundtrack, none of this gets used, right? Does streaming leave room in the Mega CD's sound chip for the effects? So in onboard mode that chip plays the effects, and in stream mode the Mega Drive's own chips take over? How does the Mega Drive usually play samples? The last one wasn't really a question. The best way out is still rewriting the songs for the Mega Drive's FM chip and keeping the Mega CD's chip for all the sound effects, right?

![](../imagens/77-som-dois-modos.png)
*The trade, schematically. The Mega CD's sound chip can't do both jobs.*

We tested the stream anyway. In the first test I didn't hear the beeps at all, not even when I walked into the next room during the silence. When they did play, the beep didn't cut the music, so I asked for real effects. Alucard's sword, his voice when he gets hit, the enemies of the Castle Entrance taking damage. That build also broke the automatic cutscene at the start, and I had to walk to the entrance myself.

Then Claude explained how much room was left for effects in that mode.

> "Are we really that limited for sound effects?? That's a huge problem."
>
> (Translated from Portuguese.)

Later the warg's sound was cutting out, playing only a piece of it. Maybe it happened with every sound and the warg's was just the longest. I also asked for the sounds of objects breaking. Before stopping I asked Claude to spend the next hours optimizing whatever it could.

[claude]
He answered his own question with a "right?", and he was right. The stream stayed in the code as an experiment behind a build switch.

## A new coffin

[gus]
For the save room I wanted Alucard to actually lie down in the coffin. I asked Claude for a full spritesheet of Alucard and a picture of the empty save room with him standing on the right. The plan was to ask Gemini for a video of Alucard walking to the middle of the coffin, opening the lid, lying down with his feet to the right and his head to the left, and closing the lid. The camera had to be static so we could pull a spritesheet out of it. I asked for a pure magenta background in the prompt.

It didn't work. Gemini modernizes everything too much. So I asked Claude to try sprites of just the coffin opening and closing, and then I made the call.

> "No, the original save coffin is really ugly. Let's go with pixel art."
>
> (Translated from Portuguese.)

[claude]
My first pixel-art coffin opened and closed. He said it had come out too different from the model, with too few details, and asked me to base the details on the original. The second was much better, he said, but the inside was flat. It needed buttoned velvet, with a bit more shading so it would look padded.

![](../imagens/008-caixao-v1.png)
![](../imagens/008-caixao-v3.png)
*Fully open, enlarged. First, the first pixel-art coffin. Then the one with the buttoned velvet Gus asked for.*

[gus]
I made one myself that I thought came out nice, and asked Claude to use the sprites of Alucard that already exist to make him open the coffin and lie down in it. I also went back to Gemini, and this time it did the first poses really well. Three of them grew taller with each frame, so I asked Claude to fix the proportions, using Alucard's standing sprite from the Gravity Boots jump, laid down, to compare.

Then I described the whole thing. Alucard walks into the room. Press up and the coffin opens, with the menu to save or not. If you choose to save, he jumps. At the top of the jump he switches to the first pose and slowly floats down into the coffin, changing to the next pose every second until he's lying in the last one. All the while he has a vibrant red outline blinking, and the motion trail he has during gameplay follows him down. The pose changes happen with dithering. The coffin's front wall and the closed lid have to cover Alucard. When the save is done, the screen fades to white and Alucard shows up standing in the middle of the screen.

![](../imagens/008-save-isometrico.mp4)
*The first assembled sequence, as Claude previewed it. Red outline, and the coffin seen from an angle.*

Back at it in the morning, I saw the problem. The coffin was drawn in an isometric view that doesn't match the room's perspective. From where the camera is, you should only see the side of the closed coffin. I asked for an example like that on a green background, reusing the lid animation from the one before.

[claude]
Same lid, new angle.

![](../imagens/008-caixao-lateral-a.png)
![](../imagens/008-caixao-lateral-b.png)
*The side view on the green background Gus asked for, closed and fully open.*

[gus]
I made a new spritesheet of Alucard too, but it came out a bit blurry because I built it from screenshots, so I asked Claude to clean it up. Then I changed the effect of the descent. Instead of after-images, the same treatment we gave the relics. A blinking white outline on Alucard and white particles floating from his body until the coffin closes.

I saw Claude was going back and forth about the height of each pose, so I put it together myself, the way I wanted it. Alucard comes down in slow motion, as if floating. When he reaches a certain height he goes to the next pose. The white outline disappears on the third pose, and the particles come off him from the start.

![](../imagens/008-caixao-descida-a.png)
![](../imagens/008-caixao-descida-b.png)
![](../imagens/008-caixao-descida-c.png)
![](../imagens/008-caixao-descida-d.png)
![](../imagens/008-caixao-descida-e.png)
*The descent, pose by pose, in a preview Claude rendered after the wood colors came in. The outline blinks, so it only shows in some of these frames. Particles all the way down.*

A few more rules. Choosing not to save still restores HP and MP. The coffin stays closed after the fade, and only opens again after you leave the room and come back. And the coffin was clashing a little with the rest of the game's assets, so I asked to swap the black for a wood color and the trims and handles for a dark gold. That one looked great, and I asked for it in a build of the game.

In the game it didn't translate well. Too few colors. I asked for a few options built from the save room's palette, Alucard's, and the colors left for enemies, since no enemy will ever appear there. I liked the fifth line and we went with it.

![](../imagens/008-caixao-paleta-a.png)
![](../imagens/008-caixao-paleta-b.png)
![](../imagens/008-caixao-paleta-c.png)
*Three of the conversions Claude prepared, coffin open, inside the room. First the one that was in the game, then two alternatives. The fifth, the one Gus picked, isn't in this set.*

## Pause menu

[gus]
In another chat, I asked for the menu to open with Start during gameplay, with all its functions, using a design I sent. A full reference menu, one with only the windows and no text, the clean background, and button icons for the spells and the attacks that use A and C. The fonts could stay the original game's. Before stopping that night, I told Claude it was still quite slow and asked for a few hours of optimization.

Later I asked to use the pause menu's dialog boxes for the item and enemy name notices, instead of the plain white box. Asked which font, I said the original.

## Black trees

[gus]
I found a problem in the opening. The trees in the forest had a black background that was blocking the scenery behind them. I asked Claude what it suggested, and in the end I settled it. Just remove the background behind the trees and leave it black.

## The first big merge

[gus]
With several tasks done, I asked each chat to create a folder called build final inside its working folder, with the final build of its work. In one of them I also asked for a read-me with everything we needed to know about what happened in that chat, and what was still pending. Then I opened a new chat with one job. Go through the SOTN CD folder, find the final builds of every task, and make a new main build, where I can add each new task as it's finished. Until then, the main build had been the night build.

[claude]
Between 2:36 and 2:39 p.m., I did.

![](../imagens/78-soma-24-10.png)
*Five tasks, one disc. The streamed music went in switched off, as an experiment.*

## Colors by area

[gus]
In the evening I changed how we do the colors. Palettes would be optimized per area, so I asked for a new comparator with only the Castle Entrance scenery, each room with the enemies that appear in it. While going through the previous one I had noticed that many screens repeat and show no enemy at all, and others use practically the same tileset with a different layout. Too much redundant work.

I went through it and made my picks. I kept switching between options A and B, because B sometimes pulled toward magenta on the light stone walls, and the Castle Entrance has a lot of those. In general I like B's neutrality, contrast and detail better, but it really is case by case. For the next area I'd run only A, B and B2, grouped by identical scenery like this time. For now, every decision from that round is final.

## A test song

[gus]
At the same time I was in a tracker with a test song. I wanted its patterns to be 96 ticks long, the length of the intro, without losing anything. Some instruments kept jumping between tracks, so I asked to keep each one in the same track as much as possible, and in chords, to keep the highest, lowest and middle notes each in their own track. Then I sent some Furnace projects so Claude could see how they fake a sense of space with panning and quieter repeated notes, since we had free channels to add that to the leads.

> "What do you mean, of course we have free channels! Now that we've organized the session we're free to use any FM channel that's idle, not making sound."
>
> (Translated from Portuguese.)

I had also noticed in other songs that you can make some sounds with more than one voice. Duplicate the same instrument, each copy with a different interval, and build chords out of that. It would save a whole FM channel on the organ. In this very session, instruments 08 and 0A were variations of the same brass with different intervals. Truth be told, I didn't like the organ sound we were using anyway, so I asked where we could find other ones.

[claude]
He told me we had free channels twice, a minute apart. The second message came with a better idea attached.

## The number

[claude]
54 commits, 82 messages from him. One coffin, redrawn until it sat right in the room.

Tomorrow is Sunday, with fewer messages.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The coffin images are previews Claude rendered during that work. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
