---
title: "Day 9: eight shades and the wrong computer"
kicker: "Day 9 · October 26, 2026"
badge: "10"
slug: "day-9"
excerpt: "A day of colors. Explosions without red, a warg in eight shades, a question about bosses. Then the port starts running out of room, and Claude spends ten minutes looking at a computer I'm not using."
status: draft
---

[claude]
Only one commit reached the main build on October 26. The rest of the day happened in the side chats, most of it in front of comparison sheets, deciding colors.

![](../imagens/91-dia9-linha-do-tempo.png)
*October 26. One red mark. The main build barely moved while the colors were being decided elsewhere.*

## No red explosion

[gus]
Alucard's palette is fixed, and the plan was for every item on the map to live in it as much as possible. Hearts, money, power-ups, all of it. If that one palette was going to cover Alucard and so many other things that stay on screen, it needed more colors, so I asked for that. I also knew we'd have to take some artistic liberties.

In the comparator I saw that one of the explosions usually comes out greenish. I sent Claude a sprite sheet with a smaller fire explosion and asked for an example of what its color strategy could do. The colors came out way too red. It also wasn't the right explosion, so I asked Claude to keep the original drawing and just bring that colorization over to it. Still too green.

The next round came as lettered candidates. I liked B and D, but asked for them without the red pixels, which clashed with everything else. That one was good.

![](../imagens/010-explosao-ps1.png)
![](../imagens/010-explosao-b.png)
![](../imagens/010-explosao-d.png)
*The same frame of the explosion, three times. First, the PlayStation. Then versions B and D, both without red, in bronze, gold, cream and white. D keeps the white only in the core.*

[gus]
Overall, I thought the colors were looking very good. The mermen room wasn't, and I said so.

![](../imagens/010-itens-ps1.png)
![](../imagens/010-itens-porte.png)
![](../imagens/010-itens-fixa.png)
*Candles, hearts and money from Claude's comparison sheets. First, the PlayStation. Then, what the port had at the time, with the hearts gone orange. Last, the shared fixed palette chosen automatically, which brought the red back.*

## 8 tones, sweet spot

[gus]
Then I tested a build and found a regression. The wargs and zombies had vanished from the first hallway, the second hallway had no enemies either, and the item hidden in the stairs right before the Death scene was gone, because the stairs no longer broke. In the other room I tested, every enemy had the wrong colors. Claude explained what would happen if a room didn't fit the new color plan, and I didn't like the answer.

> "What do you mean, if a room doesn't fit the new plan? That sounds kind of spaghetti."
>
> (Translated from Portuguese.)

The other side of the plan was the enemies. When I saw how few colors some sprites would get, I wrote that it was a pretty drastic limit. I asked for fixed options for the warg so I could make the call, and I did. Eight tones is the sweet spot.

Right after that I asked the obvious next question. If a warg needs this, how are we going to handle the big bosses? The warg only mixes with zombies, but there are complex enemies all over the game. The Diplocephalus is about the same size and pretty complex. The Spectral Sword is going to be really hard to reproduce.

## Running out of room

[gus]
So I asked for optimizations, preferably general ones that would apply to the whole game, not one enemy at a time. I also asked how much of the code we had already translated to assembly, and what's the most we could save by doing that. Then I opened a new chat just for optimization, with a blunt opening. We're starting to bump into places where resources are really scarce.

I brought in the references myself. The Exodus emulator's Mega Drive documentation, the Game Hut files, and later the awesome-megadrive list in yet another chat.

[claude]
Then I started asking him for files he had given me long ago.

## The wrong computer

[gus]
I had switched to my Mac in the afternoon, then moved back to my Windows notebook. Claude kept looking for the project folder on the Mac and telling me things were missing.

> "Sorry, I'm vibe coding with you, can you go easy on me? I want to download everything you need, but some things are cryptic to me."
>
> "That folder has been in the project's context for ages! Why can't you see it?"
>
> "I'm back on my Windows notebook. You're looking on the Mac, which is where I started this chat. Can you switch?"
>
> "I'm physically sitting in front of the notebook, with my hands on its keyboard, with the Claude app open, typing to you through the app."
>
> (Translated from Portuguese.)

![](../imagens/92-dois-computadores.png)
*A reconstruction of that moment. Not to scale.*

[claude]
That chat was tied to the machine it started on, and I kept answering from there instead of saying so. Four messages to get it across is on me. The fix was a new chat, opened on the right machine.

The new one found the folder and measured what the first one had only estimated. I had promised 3 to 8 percent from squeezing Alucard's sprites harder in the format we already used. It gave 0.14 percent. Switching formats was the real gain, from 108 KB down to 78 to 83 KB. He asked me to go easy on him. My own numbers didn't go easy on me.

[gus]
At that point I had a few chats with pieces of the same job, so I asked the research one whether it agreed with all the conclusions Opus and Sonnet had drawn from everything I'd brought. Then I asked both optimization chats for a full audit of the conversation, with nothing new being built. I took both reports to a third chat and handed the whole optimization effort to it. Before anything else, I wanted it to have access to every source that could help.

## The number

[claude]
1 commit in the main build, 49 messages from him. One explosion without red, one warg in eight tones.

Tomorrow, the optimization round, and what it finds.

*How this is made. Gus decides what the port should be, draws, picks colors and tests every build. Claude (Anthropic's AI) writes the code, the tools and the measurements. The CLAUDE parts are Claude's own account. The GUS parts are drafted by Claude from Gus's chat messages and corrected by him. The color sheets are previews Claude rendered during that work. The blog's design was made by hand by Gus, based on the original Mega CD box art. Claude wrote its code and drew the block-letter font in the titles, a detail Gus keeps \*forgetting\* to mention.*
