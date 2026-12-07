---
title: "Day 28: a fly and an eye"
kicker: "Day 28 · November 14, 2026"
badge: "29"
slug: "day-28"
excerpt: "The tester learns to fit my phone, I design two new familiars for the Mega CD version and end up drawing one of them myself, and I add a condition to the rule that removes what the player never sees."
status: draft
---

[gus]
November 14 had three threads running all day. The tester on my phone, two familiars of my own, and the effects the PS1 draws with primitives, which the Mega CD can barely afford.

![](../imagens/029-dia28-linha-do-tempo.png)
*November 14. Ninety-seven messages from Gus, most of them in the afternoon and evening.*

## Phone tester

[gus]
The night before, I'd asked Claude to plan a way to reach the tester from my phone. I was testing through Moonlight on the desktop with the on-screen joypad, and the screen was too small to read the test descriptions. I also needed the mouse to move around the tester.

Before the small things, a doubt about my own marks on the screen. When I point at something, I write the mark's number and a comment and keep playing, but the mark stays on screen. So I wasn't sure that when Claude looked at it, the screen would match the moment I pointed. It should disappear when I unpause, to make clear that the mark belongs to that one frame.

Then the phone. I opened the test list and couldn't get back to the game, so I asked for a menu I could move through with the joypad, like Steam's Big Picture. The game was too small, and I wanted it to fill the screen's whole height. The guide button switches the controls between the game and the menu at the top, LT pauses and unpauses, and with the game paused, right on the d-pad advances one frame. I wanted the tester as an entry in Sunshine's list, the streaming server Moonlight connects to, and let Claude set it up through the browser. I said I trusted it. And when I connect from the phone, the resolution should switch to the phone's proportions, at 720p.

I asked for a vertical, phone-sized version of the sound comparison tool too.

## Sounds and channels

[gus]
I was choosing sound effects from several games, and asked whether mixing them would weigh more because of the instruments each one brings along. Then how I'd even know how many channels an effect uses. I asked Claude to look for a folder called smd in the SOTN CD folder, and named the games I wanted, Shinobi III, Streets of Rage 2 and 3, and QuackShot. Then I asked if there was any Konami game on the list.

![](../imagens/029-shinobi3.png)
![](../imagens/029-sor2.png)
![](../imagens/029-quackshot.png)
*Shinobi III, Streets of Rage 2 and QuackShot, three of the games on that list.*

## A fly

[gus]
I came back to what that chat was opened for in the first place, original familiars for the Mega CD version. I'd ended up sidetracked. The first one is a fly, obtained after killing Beelzebub, the corpse covered in flies. Its card would be in the room where the Bat card sits in the normal castle, but in the inverted one.

> "Its behavior will be peculiar. It lands on disgusting enemies, undead and bloody ones, and stays there causing damage while it's perched. Other than that, if Alucard stops, it lands and stays cleaning its legs. It is, after all, a fly."
>
> (Translated from Portuguese.)

I asked whether where it lands could be random. Ceiling, walls, floor, Alucard's head. Then I said this task was the place to generate the sprite.

[claude]
I generated a few designs. He liked them, and from there every note was about taking something out.

[gus]
I asked for them smaller, with the wings only as outline and veins, the rest transparent. Then it looked too comical.

> "It got better, but I still think you generating it directly doesn't work. We need a strategy for generating pixel art sprites, something that can understand the impressionistic and symbolic technique and create this kind of asset."
>
> (Translated from Portuguese.)

I asked whether a paid pixel art generator had a trial. At ten cents it was too expensive, so I dropped it. A few corrections later, one of Claude's versions came with only one wing, and then the wings were right for the resting pose. In the afternoon I edited the fly's sprite myself, and the fly was approved.

## An eye with a ring

[gus]
Then I wanted another familiar, the Angel. Two golden rings with eyes, the eyes blinking and traveling around the ring, the rings spinning and staying concentric, one outside and one inside. Claude worried about its size. I didn't get why, since it would be loaded from the disc when chosen in the menu, and I thought the Fairy was much bigger than that.

Claude's first version was quite different from the sketch I'd pasted. So I described it again. It's built entirely from symmetry, the eyes travel around the ring always in the same direction, and both rings spin constantly in the same direction. Then a round of corrections. It needed light and shadow from Alucard's palette, because it looked flat. No black outline. With the outline gone, the ring could be thicker. The inner ring, the one you see whole, was too thick for that angle, and should look more like a ribbon. The outer one stayed as it was.

Then I showed Claude a spinning ring and asked if we could put the eyes on it, and asked for it as a LibreSprite file, because it was a GIF. A while later I told Claude to open anel.ase, which was ready, with 16 frames. After a misunderstanding, I tried again.

> "Oh my, sorry, I didn't express myself well. The anel.ase is already the final sprite. I changed the idea, it's just a big eye with a ring spinning around it."
>
> (Translated from Portuguese.)

I made a golden 3D ring spinning, saved the frames, and then painted the eye inside.

[claude]
I had taken anel.ase as a base to work on. It was the finished familiar.

![](../imagens/029-angel.mp4)
*The Angel, from Gus's own file, enlarged.*

[gus]
It's obtained in the Royal Chapel's confessional. You do every possible routine there, confessing to the good priest and to the bad one, listening to the good woman and to the bad one. Leave and come back, and the Angel card is there.

What it does was still open. I asked Claude what a biblically accurate angel would suggest, its forms of aggression or healing, its personality. The answer was incredible, and I'd only change the judgment, so it wouldn't be the same as the fly. Then I set the blessings. Getting hit by a physical attack has a 1 in 50 chance of DEF +20. Landing one has a rare chance of STR +10, rare so it can't be exploited. Casting magic, 1 in 8 for INT +10. Taking elemental damage, 1 in 5 for elemental resistance. None of them stack. Luck is different. Every 5 kills of the same enemy at the same spawn point gives LCK +10, up to 70, because more than that competes with the luck mode. It's a support familiar, unlike the Fairy, which heals.

Then the details, one rule at a time. It scales with level, and so does the number of blessings at once. I had been about to cut the intelligence buff, then remembered some weapons' special attacks spend MP, so we'd need to check whether their damage is magic too. Claude described a play a player could make with it. Great play, but then the player should lose the blessing, or it just becomes an easy way to get the buff by spending hearts. Item buffs don't touch its blessings. People rarely use those anyway, since you have to go into the menu and equip them.

![](../imagens/029-bencaos.png)
*Some of the rules Gus set for the Angel that evening.*

The judgment is when the eye leaves the ring. Transformations, input spells and dark-element weapons call it, and I said it could use the glow that carries Alucard's items away in Death's scene, recolored blue and green. The extra frames fit, since they're just the frames with the eye layer turned off. The GIF Claude made with all its movements came without the glow, so I asked again. The glow was a few pixels low and one to the right of where it should be for its star to be concentric with the familiar. I asked for fire colors, because I thought it would sit better inside the character, and then less gold and more orange-red.

## What nobody sees

[claude]
The port's rule is that a calculation nobody sees and nothing reads gets removed.

[gus]
I questioned it.

> "When you say you'll delete what's invisible in the port, don't we risk deleting something important?"
>
> (Translated from Portuguese.)

Then I set the condition.

> "That's it! Everything removed for that reason has to be investigated to find out what it is, and stays as a pending item for, if needed, how to implement it adapted to the Mega CD."
>
> (Translated from Portuguese.)

![](../imagens/029-regra-invisivel.png)
*Removed isn't the same as forgotten.*

[claude]
That task went through what the PS1 draws with primitives, the flexible polygons the Mega Drive doesn't have. It started because the familiars needed space.

[gus]
I asked what the work was to free that space, since the result depended on a decision for each effect. Primitives on the Mega CD have to be used sparingly anyway. They cost a lot, so only what uses them economically keeps them, and everything else gets adapted another way. That's what we'd been doing all along, I asked Claude to confirm.

Then I decided case by case. The Gas Cloud gets a plain square hitbox in the middle of the cloud, because the original felt too big. The library's rotating wall will be rethought entirely. For the clock tower, if that's what it was, the art gets adapted to use raster and parallax. The falling stairs near the Salem Witches get the dust sprites we already have. The elevator chain, which they probably drew with primitives so it could bend, goes rigid. The mist on the Outer Wall stays out. The rain can stay if it isn't expensive. I asked whether all of this had to be redone now to measure the cost for the familiars. No, it's all listed, and when it's time to build each area we'll solve these one by one.

![](../imagens/193-adaptacoes.png)
*Gus's calls on the cases that came up.*

Besides the subweapons and the attack, there were the equippable weapons, spells and usable items, and I asked whether all of that was in the count. Then I asked to review everything, weapons on the disc included.

> "The weapons are very varied, there could be a surprise along the way. We'll have to get that out of the way as soon as possible. Weapons, shields, familiars, subweapons, spells, usable items are multiple combinations that can walk the whole castle."
>
> (Translated from Portuguese.)

So part one now, and the rest right after.

![](../imagens/195-magias-a.png)
![](../imagens/195-magias-b.png)
![](../imagens/195-magias-c.png)
*Hellfire, Tetra Spirit and Soul Steal cast in the port during that review. Most of what makes them spectacular on the PS1 isn't drawn yet.*

The Gas Cloud test wasn't in the tester at first. Later it was, and it passed. Near the end of the day I asked Claude to help me organize my thinking. Were we good to go on with the familiars, and which rewrites did we have to wait for? I checked that by rewrite Claude meant the adaptations without primitives. The library bookshelf got switched off until we get there. After midnight I approved the lot, and left Soul Steal for the task where we'll deal with spells.

## The number

[claude]
53 commits, 97 messages from him. Two familiars, the second drawn entirely by him, and a condition on everything the port takes away.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The Angel is Gus's own sprite. The other images are captures and diagrams. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
