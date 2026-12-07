---
title: "Two bosses and a halo"
kicker: "Alchemy Laboratory · 2"
badge: "AL2"
slug: "alchemy-rooms"
excerpt: "Secret walls that stay shut, eight pictures cut from one page, a glowing orb that went through five looks, a cannon that needed a room of its own, and Slogra and Gaibon, down to the stars and the sound of the Life Max Up."
status: draft
---

[gus]
This is the second half of the Alchemy Laboratory. The first half was about colors. This one is about everything in the rooms that isn't scenery, and about the two bosses at the end of it.

When Claude asked whether I wanted a post about the area's objects, I asked it to keep everything for later.

> "Record everything at the end of the chat, at the end I'm going to do a post about the whole area."
>
> (Translated from Portuguese.)

## Walls that stay shut

[claude]
The objects front started from the notes of his test of the whole area. Two of them were about the rooms themselves. In a new game, the secret passages of room 14 were already open. Now they stay shut until Alucard breaks them. The other was the tall rooms, where the background ended halfway down and left black below it. The build now repeats the background vertically. My first report said six rooms got new background lines. It was four. I had counted the header of the log as a room.

![](../imagens/113-al2-sala22-antes.png)
![](../imagens/113-al2-sala22-depois.png)
*Room 22, left side, before and after the repeated background. Disc builds of November 26, frame 1800.*

![](../imagens/113-al2-sala14-parede.mp4)
*The secret wall of room 14 breaking, with the explosions that come with it. Disc of November 27, 60 frames per second.*

## Eight pictures

[claude]
On the PlayStation, the box puzzle's buttons and spikes, the box itself, the elevators, the cannon and its lever are not enemies with sprite sheets. They are the simplest kind of primitive, a rectangle cut from a page of video memory, and all of them come from the same page with the same palette. Eight pictures in total.

![](../imagens/113-al2-pagina-0f-ps1.png)
*The part of that page the objects use, from the PlayStation disc.*

I cut that set out of the page and wrote one small assembly routine in the area's module that draws all of them. It worked on the first image. Before that I lost two builds to jumps in the assembly that were too short to reach their target. And the budget sheet counted the well's chain as a sprite, when an earlier decision had already put it in the scenery plane.

[gus]
There were seven items left on the list, so I asked Claude whether it could do them during the night.

[claude]
By morning there were candles in the lamps (the converter wasn't seeing the sets the game picks from a table), items inside the containers, the well's chain as sprites (that one reversed the earlier decision, so I left it for him to confirm), the sealed door and the glass orb in dither. The sealed door is four textured quads. I found its texture in the third bank I looked at, after looking in the wrong one twice. I had also read the room list by its raw position instead of the room number, so for a while the sealed door's room was 18. It's room 2.

[gus]
I tested three discs at once. The overnight one passed. The one before it didn't. The box puzzle had no spikes and no buttons. About the other notes on the first disc I wrote this.

> "What I didn't mention here and is on the list you gave me is working."
>
> (Translated from Portuguese.)

![](../imagens/113-al2-caixa-sem-espinhos.png)
![](../imagens/113-al2-caixa-com-espinhos.png)
*Room 17, the box puzzle. The disc he rejected on November 26, and the fixed one of November 27, with the spikes and the buttons on both sides of the box.*

[claude]
The frames of the buttons and the spikes had never entered the room's package. The converter didn't follow three functions by name. I should have caught it, but I hadn't looked at room 17 up close, and I took a gold ornament on the floor for a button. Two smaller bugs came with it. The objects were placed on the list before the camera moved, and two files of the decomp have a table with the same name, and the converter kept the first one.

The sealed door got its turn later, seven frames as it opens and closes.

![](../imagens/113-al2-porta-selada.mp4)
*The sealed door of room 2 turning as Alucard walks through. Disc of November 27.*

## The halo

[claude]
In room 0 there's a glass orb on a table with a halo around it. On the PlayStation the halo is a dark disc with thin rays that turn, in five frames, and the last one is only the disc. It's see-through, and the Mega Drive has no transparency, so my first version that night was a blue checkerboard disc.

![](../imagens/113-al2-halo-ps1.png)
*One frame of the halo as it's stored on the PlayStation disc, on black.*

![](../imagens/113-al2-halo-xadrez-azul.png)
*The blue checkerboard disc, as the tester captured it on November 27.*

[gus]
It still wasn't good. I asked Claude to remove the round halo and keep only the rays, alternating in size.

[claude]
I kept only the bright part of the rays and colored them blue. The disc-only frame became the short rays.

![](../imagens/113-al2-halo-so-raios.png)
*The rays without the disc. Disc of November 27.*

[gus]
The rays were still too hard, they stood out too much. I asked for a gradient along their whole length, for smaller rays, and for them to go behind the orb.

[claude]
Rays up to 20 pixels, three blues from the center to the tip, the last third in checkerboard, all behind the orb. I first made the short ones 10 pixels, and the orb covered them completely. They went up to 15.

![](../imagens/113-al2-halo-raios-gradacao.mp4)
*The rays with the gradient, behind the orb. Disc of November 27, cropped around the table, 60 frames per second.*

[gus]
That was when I stopped trying to fix the rays.

> "It looks like electric rays. The original art is rays of light in a transparent halo.. that doesn't translate to the MCD style. So we have to improvise. Give me options of the original halo. 1, alternating checkerboard, shades of gray. 2, 30 Hz, shades of gray. 3, with a gradient, getting sparser from the inside out. 4, random checkerboard with error diffusion instead of Bayer, getting sparser away from the center. All in mp4 here."
>
> (Translated from Portuguese.)

[claude]
The four options went into the build as a switch, so each one is a real disc and not a mockup. The first round came out with 1, 3 and 4 identical. The converter keeps the objects' packages in a cache that doesn't look at that switch, so it served the same package three times. I cleared the cache for each option and made them again.

![](../imagens/113-al2-halo-opcao-1.mp4)
*Option 1, the checkerboard alternating in grays. November 27, cropped around the table.*

![](../imagens/113-al2-halo-opcao-2.mp4)
*Option 2, grays blinking at 30 Hz.*

![](../imagens/113-al2-halo-opcao-3.mp4)
*Option 3, density falling from the center, in the fixed Bayer pattern.*

![](../imagens/113-al2-halo-opcao-4.mp4)
*Option 4, the same falloff with error diffusion.*

[gus]
I went with 4.

[[Gus, o registro só tem "pode seguir com a 4". Quer dizer por que a 4?]]

[claude]
It became the default. Frame 1801 of the new disc is identical to the same frame in the video he picked from.

## The cannon

[claude]
The cannon's wall was also open in a new game. Now it's closed, and hitting the lever fires the cannon and brings the wall down. Only the wall disappeared without the explosion it has on the PlayStation.

[gus]
I asked Claude what the options for the explosion were, and picked the first one, smoke made from the fire drawings, blinking.

[claude]
It didn't fit. The halo of option 4 had taken about 6.6 KB from the same group of rooms. The Alchemy Laboratory is loaded from the CD in groups of rooms that share one package, and that package was full. I should have checked that when the halo became the default.

[gus]
> "Rooms with special events like this one can leave the groups."
>
> (Translated from Portuguese.)

[claude]
Room 4 got a group of its own. With that, both explosions went in as they are on the PlayStation, the gray smoke at the cannon's mouth and the fire on the wall. The smoke option stayed in the build behind a switch, in case it's needed again. He approved both discs that afternoon.

![](../imagens/113-al2-canhao.mp4)
*The lever, the shot, the explosion on the wall and the wall down. Room 4, disc of November 27, 200 frames at 60 per second.*

## Slogra and Gaibon

[gus]
With the objects done, I asked Claude to implement the area's boss, Slogra and Gaibon. Later I told it I wanted a post at the end of that front. This is it.

[claude]
The first build had no bosses at all. The room's package asked for 131,373 bytes in a space of 129,024, and the converter dropped the fight to make it fit. Slogra alone is 46 KB, Gaibon 41 KB, because every pose carries its own tiles. My first idea was a shared pool of tiles for all poses. It doesn't work, because a hardware sprite reads its tiles in sequence, so a pose can't pick them from a pool. What worked was taking out the frames the PlayStation only uses for debugging, letting pairs of Gaibon's poses share one block of tiles, and giving room 16 a group of its own. 127,992 bytes of 129,024.

![](../imagens/113-al2-slogra.png)
![](../imagens/113-al2-gaibon.png)
*The first complete fight in the emulator, still running the decomp's original code. Slogra with his spear, then Gaibon flying.*

The fight was in, and out of budget. In a long fight where Alucard only dodges, the busiest frames used 83% of the sub processor and 90% of the main one, and 16 objects per 1,000 frames were removed by the sprite limit. My first reading blamed the fireballs, and that was partly my tool, which gave every sprite to the nearest object. Looking sprite by sprite, what overflowed the line was Slogra and Gaibon together on the ground. Gaibon's small fireball was cut to the width of its hitbox, eight columns, and the lines over the limit went from 12.9 to 1.1 per 1,000 frames. For the bosses standing together, I gave him four options.

[gus]
Of the four, I chose to have Gaibon land beside Slogra.

[[Gus, as opções eram o Gaibon no plano B com fundo liso, pisca na sobreposição, pousar ao lado ou uma prévia antes. O que te fez escolher o pouso ao lado?]]

[claude]
With the landing beside, no frame of the long fight goes over the VDP's limit. Then both bosses and the fight's manager went to assembly. The room's code dropped from 46,168 to 43,704 bytes, and the C and the assembly matched in three different fights. It saved memory and not time. The cost is in the engine routines both versions call.

One of those fights was hard to write. The script never got Gaibon to grab Slogra, because the test Alucard is level 99 and takes Slogra from 200 to 44 HP in one hit. Losing the spear wins over recoiling in the same frame. At level 10, and with the rest of the script delayed 16 frames, Gaibon finally grabbed him.

## Stiff Gaibon

[gus]
In the tester I failed both discs. The Life Max Up was invisible. Gaibon had too little animation, he was too stiff. His fireballs could use real fire colors, with more contrast. On the second disc, Gaibon grabbed Slogra but his leg disappeared in the process, and I thought he should grab more than once. Later I explained what I meant by stiff.

> "Stiff is him staying stuck in the same pose for a long time while he moves. I might be remembering wrong, but I don't remember it being like that."
>
> (Translated from Portuguese.)

[claude]
He remembered right. In the recordings, Gaibon showed an old pose in more than half of the frames, for up to six seconds in a row. The room reserves 320 tiles of video memory for its objects, and one of Gaibon's poses alone can take 86, on top of Slogra's. With 400 tiles the stuck stretches fell to 69 frames, with 480 to 28, at the cost of merging more tiles of the scenery. The second grab was cancelled by the game's own rule, the same in the original C.

![](../imagens/113-al2-gaibon-320.png)
![](../imagens/113-al2-gaibon-480.png)
*The same moment of the same fight. With 320 tiles Gaibon is stuck in the landing pose while he flies. With 480 he shows the right one. November 28.*

[gus]
Claude showed me the scenery of room 16 with each reserve. I picked 480, without dithering.

> "480 without dithering.. looks like we're gonna need to be aggressive in this room!"
>
> (Translated from Portuguese.)

[claude]
Gaibon now spends at most 28 frames in an old pose. It was 344.

## Their colors

[gus]
We already had approved colors for Slogra and Gaibon from their fight on the way back through the Castle Entrance, so I asked Claude to bring them over. The first preview looked different from the Castle Entrance, and I asked it to check. Then I approved the option Claude called E.

[claude]
The colors were the same. The preview wasn't, it brightened them on a scale that goes to 255, while the emulator stops at 232. Option E put both bosses in 15 colors, with two of them only for Gaibon's red form. When I went to implement it, room 16 uses the VDP's shadow, which leaves the enemies' palette line with 13 colors, not 15. I proposed E13, joining two pairs of close colors, and he took it. Gaibon's red form no longer swaps palettes. The game tells the main processor, and it rewrites two colors.

## Fireballs

[gus]
In the next test the fireballs were too flat and greenish. I asked whether Claude was using the same fire pattern as the regular explosions, told it to move the fireballs to palette line 1, and to check their direction, because they're thrown at different angles.

[claude]
The green came from Slogra's olive yellow, which the fireballs were borrowing. I moved them to the line of the regular fire. And the port drew every fireball in the pose it was launched in, while the PlayStation turns it to four angles.

![](../imagens/113-al2-bola-ps1.png)
*Gaibon's big fireball on the PlayStation, its four frames at one angle. The green dots are in the PlayStation's texture.*

![](../imagens/113-al2-bola-comum.png)
*The same fireball with the regular fire. November 29.*

[gus]
It still wasn't the color I imagined. I told Claude to take the explosion of a bat dying as reference. It has more contrast, it goes from red to white through oranges and yellows. I also asked whether the fireballs have some effect where they come out on the PlayStation, because they were popping out of the bosses too hard.

[claude]
The new fire is a ramp from red to white, borrowed from Alucard's palette line. The direction of the big fireball comes mostly from the trail of fire it leaves, and that trail had never appeared in the port. The converter attached its drawing to the wrong page. The bigger find was elsewhere. Since the fight went to assembly, the room's sound bank had no sound from Slogra or Gaibon, because the converter looked for them only in the C. The shots, the pain, the wings and the stone of the door came back, at half the sample rate to fit.

![](../imagens/113-al2-bola-novo.png)
*The same fireball with the new fire.*

![](../imagens/113-al2-bola-grande-jogo.png)
*The big fireball with its trail, in the game. November 29.*

## The trail

[gus]
It got much better. I still failed it, because the trail of the big fireballs looked a bit different from the PlayStation. And when Gaibon fires the volley of big fireballs from the ground, the sprites per line overflow and the balls start blinking and losing pieces.

[claude]
I simulated the PlayStation's trail from the decomp. It's translucent, pink and lilac, with a light core. My first fix, a trail piece only every 8 frames, opened a hole between the ball and the trail, so I dropped it and made a preview with four options.

[gus]
I picked C, blinking, in fire colors.

[claude]
Now the trail blinks at 30 Hz. During the volley, the lines over the limit went from 72 to 23, and the objects cut by the line budget from 3,672 to 1,556.

![](../imagens/113-al2-rastro-ps1.mp4)
*The trail on the PlayStation, simulated from the decomp. November 29.*

![](../imagens/113-al2-rastro-pisca.mp4)
*Option C, blinking at 30 Hz in fire colors, from the same preview.*

## The music

[gus]
The music was wrong too. When you enter the room, the door closes with a stone noise and the music stops. Silence. When the fight starts, the boss music starts. Later, after I approved the trail, I noticed the music was starting late, and that the fight itself started late. They should start the fight as soon as their first pixel appears on screen.

[claude]
The silence at the door only existed in the Castle Entrance, and there was no file for the boss music. Festival of Servants became the fourth source of the music stream, with its intro and its loop. It's now requested from the CD during the silence at the door, so it starts in the same frame as the fight. Before, it came 24 frames later. The fight starts when the edge of the camera passes Slogra's first pixel.

## The Life Max Up

[claude]
The Life Max Up wasn't missing. It fell exactly where it should, with nothing drawn, because its picture wasn't in the room's package. The fix that fit was only the vessel, 1 KB, without the text and the vapor. It left 132 bytes free.

[gus]
> "Can't we throw Slogra and Gaibon away and free the memory for these things?"
>
> (Translated from Portuguese.)

[claude]
Yes. After the bosses die, the game now reads an extra package from the CD into the space they used, with the vessel and its text. The text still didn't show, because it wasn't in that package either. Then it was.

[gus]
The sparkles that form the vessel were red, and on the PlayStation they aren't. They're neutral, maybe slightly bluish, I didn't remember exactly. And there's a sound effect.

[claude]
I had read the primitive's tint as red. Red was in colors 1 to 7 of the palette, which the texture never uses. I simulated the PlayStation's animation from the decomp frame by frame. 192 bluish sparkles in eight rings that shrink in 3D, each ring two frames behind the one before, which draws a trail behind every sparkle. At the end a flash covers the screen, and only then the vessel appears. On the Mega CD it's the same math with 12 sparkles per ring and two rings per frame, the front one always and the trail blinking at 30 Hz, with sprites of 16, 12, 8 and 4 pixels and the flash on the whole screen. The worst line has 9 sprites.

[gus]
In the tester the animation almost disappeared in the middle.

[claude]
In the middle the sparkles shrink to zero, on the PlayStation too, and the port drew nothing under 2 pixels for about 60 frames. Now a 4 pixel dot stays.

## Stars

[gus]
I asked which blues Claude was using, because it could be brighter. In the preview one of the stars looked square, so I asked to see the star's sprites. Then I sent an image with four pixel art star shapes and asked if the sparkles could alternate between them.

[[Gus, você mandou uma imagem de referência com as 4 estrelas. Quer pôr no post? Se for de outra pessoa, de onde ela é?]]

[claude]
Seen up close, the PlayStation's sparkle is not a star. It's a globe with a smooth gradient, and in three colors it turns into a square block. I had been calling it a cross. I drew four stars in the converter, an X with a core, eight points, a small X and a cross, alternating every 8 frames.

![](../imagens/113-al2-brilho-ps1-textura.png)
*The sparkle's texture on the PlayStation, a globe with a gradient.*

![](../imagens/113-al2-brilho-3-cores.png)
*The same globe in three colors, at 16 pixels. The square.*

[gus]
They took too long to finish, so I asked for double speed. Then it was too dark. I asked for the lighter neutral tones, white included. Last, for the central circle I asked for all the neutral tones plus the blues in a gradient from the inside out, with at least 2 by 2 white pixels in the center. Then I approved it.

[claude]
At double speed the animation went from 6.1 to about 3 seconds. The stars are white with tips in the light gray of Alucard's line, and the big one is 16 by 16, with a core in six rings, white, light gray, light blue, blue, gray and dark gray.

![](../imagens/113-al2-vessel-megacd.mp4)
*The approved stars, from the death of the bosses to the vessel. Disc of November 29, before the sound was timed.*

## The sound

[gus]
Claude told me the vessel's sound was still cut at 1.2 seconds, because the room's sound bank was full. I asked Claude to speed it up to fit the animation, without changing the pitch, only the time. It sounded really bad. The ending matters, because it has an impact. So I asked whether it couldn't play the original sound, even if the game waits after the bosses die, with no music, loads the effect and plays it. Then the music comes back when Alucard picks up the vessel or leaves the room.

[claude]
Sped up, it was 2.4 times faster to fit the 1.2 seconds the room's sound bank had left. The version he asked for takes the sound out of the bank. It's a file read from the CD through the music channel. The sparkles wait for the sound to start, which in the emulator is 1.25 seconds of loading silence.

[gus]
> "The audio isn't right.. where are you extracting it from? The PS1 original was longer.. it has to match the vessel animation exactly.. start when the sparkles come in and the final impact of the sound happen at the flash."
>
> (Translated from Portuguese.)

[claude]
My first idea was a PlayStation save state in his tester. He told me the tester on his Mac has no PlayStation. So I made a memory card with a save in the boss room, removed the flag of the won fight, entered with Continue in a PlayStation emulator, killed the bosses by force and recorded image and sound. The recording showed two mistakes of mine. The converter played the sound's script at double speed. And my simulation of the sparkles lasted twice as long as the PlayStation's. His "double speed" had fixed my second mistake before I found it.

On the PlayStation the impact lands at the start of the flash. The game's sound is now that recording, the sparkles start with it, and the flash lands on the impact. He approved it, and the front went into the main branch the next morning.

## Side by side

[claude]
The same ending on both machines.

![](../imagens/113-al2-vessel-ps1.mp4)
![](../imagens/113-al2-vessel-megacd.mp4)
*The end of the fight. On the PlayStation, recorded in the emulator on November 30, and on the Mega CD, disc of November 29.*

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The screenshots and GIFs come from rebuilding the port's code exactly as it was at the time shown. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
