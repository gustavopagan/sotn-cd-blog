# Relatório: death-items (posts/034-death-items.md)

## O que mudou

- Todas as imagens trocadas pelas versões individuais da revisão de 22/11 (pedido dele, 22/11 16:46): um MP4 por estágio a 60 quadros/s e os 8 quadros do brilho em arquivos separados (eram uma tira de 8 quadros costurados, `243-brilho-desenhado-por-gus.png`).
- Trechos GUS sem nenhuma hora de relógio; abrem pelo motivo. Respostas 5, 6 e 7 e o complemento da 5 (20/11 19:17) entram quase literais. O complemento saiu da voz do Claude e foi para a do Gus.
- Nova seção "Super Emeralds" (resposta 5 + as capturas do Sonic 3 & Knuckles que ele pediu). Provocação do Claude ali ("fluorescent tube").
- Pedido de 31/10 corrigido: eram dois itens numerados, não três, e faltava "os itens piscam em branco quando a coluna aparece e somem um por vez junto com ela".
- "Mas o movimento estava certo" (não está na fala) trocado pelo que ele disse: "o estilo é o da foto anexada", com nota `[[Gus, ...]]` sobre a foto.
- "melhorou bastante!" de 11:57 entra; o vídeo da soma de 1/11 entra depois do pedido de diminuir o feixe e a cauda (o commit bb3aa231 não tem disco próprio; a soma a05d3ca0 é o primeiro disco com ele).
- Números conferidos contra o histórico e ajustados: "de 311 a 608 para 19 a 34" (o rascunho dizia "entre 20 e 35", e uma partida deu 19).
- "The request, the reference, the glow and everything that came next were his" virou "The request, the reference and the glow were his" (o vapor de 3 pontos, depois, foi decisão do Claude).
- Seções novas "Still on the list" (D387, o ícone crescendo que não coube; estava no roteiro e faltava) e "Side by side" (fecho PS1 x Mega CD final). Título "The pieces that went missing" (28 caracteres) virou "Missing pieces".
- O post abre só com o PS1; o par PS1 e port de hoje foi para o fim.

## Perguntas de intenção para o Gus

1. 1/11 01:40, "mas o estilo é o da foto anexada": que foto era? Ela não ficou guardada. Se você ainda tiver, ela entra no post (há uma nota `[[Gus, ...]]` no texto).
2. 20/11 18:26, "a rom do s3&k está na pasta": é dump do seu cartucho? O rascunho dizia "from Gus's own cartridge dump", o que o registro não mostra. A legenda agora não diz de onde é a ROM.
3. 20/11 02:25, "aprovado, pode seguir": o aprovado cobre o vapor de 3 pontos vermelhos por item (decisão do Claude)? A resposta 7 explica de onde veio o vapor, mas não diz se 3 pontos servem.
4. 14/11 19:01, "julgamento: sim! pode usar o brilho que leva os itens do alucard na cutscene da morte só que com cores azul/verde..": o "sim!" responde a uma proposta do Claude para o julgamento do Ophan, ou a ideia de reaproveitar o brilho foi sua? O texto diz que você pediu o brilho; não diz de quem foi a ideia.
5. 20/11 19:17, complemento da resposta 5: o texto diz "When Claude showed me the recording, that was exactly what I had been thinking". Foi vendo a gravação no testador que você disse isso? O histórico registra a gravação e depois a fala, mas não diz o que você estava vendo.

## Imagens

Trazidas de `C:\SOTN CD\_claude\blog\pauta\morte-2-itens\assets\` (origem -> nome em public/img):

- `mp4/ps1-itens.mp4` -> `034-itens-ps1.mp4` (abertura e fecho)
- `mp4/md-hoje-itens.mp4` -> `034-itens-md.mp4` (fecho)
- `mp4/md-2210-21h-itens-icones.mp4` -> `034-itens-2210-icones.mp4`
- `mp4/md-0111-0041-itens-coluna.mp4` -> `034-itens-0041-coluna.mp4`
- `mp4/referencia-do-usuario-feixe-rubro.mp4` -> `034-feixe-rubro-referencia.mp4`
- `mp4/md-0111-0143-itens-feixe-referencia.mp4` -> `034-itens-0143-feixe.mp4`
- `quadros/brilho-desenhado-pelo-usuario-q1..q8.png` -> `034-brilho-gus-q1..q8.png` (grupo de 8 telas)
- `mp4/md-0111-0227-itens-brilho-gas.mp4` -> `034-itens-0227-gas.mp4`
- `mp4/md-0111-1051-itens-brilho-tamanho.mp4` -> `034-itens-1051-tamanho.mp4`
- `mp4/md-0111-2026-itens-soma.mp4` -> `034-itens-0111-soma.mp4` (novo no post; o "20:26" do nome é UTC, a soma é 17:26 de Brasília)
- `mp4/md-2011-itens-antes.mp4` -> `034-itens-antes-2011.mp4`
- `mp4/md-2011-itens-depois.mp4` -> `034-itens-depois-2011.mp4`
- `mp4/s3k-argola-entrada.mp4` -> `034-s3k-argola.mp4`
- `mp4/s3k-feixes-super-emeralds.mp4` -> `034-s3k-feixes.mp4`

Cada vídeo foi conferido quadro a quadro contra a legenda. Legenda do Sonic corrigida: a captura começa no clarão da argola (o Sonic não aparece pulando nela) e mostra a chegada no santuário por uma coluna de luz; no segundo vídeo os feixes descem nos pedestais em quadros alternados (pisca a 30 Hz), por isso o arquivo precisa ser o MP4 a 60, não GIF.

Os antigos `237` a `249` (APNG/GIF/PNG) não são mais usados por este post e não foram apagados.

Fora da regra, e por quê:
- O fecho PS1 x Mega CD não tem fundo preto: o efeito mora na cena (Alucard, Morte e itens na sala), e a pauta não tem captura sem cenário. Os dois são o mesmo momento (itens saindo), mas começam em pontos escolhidos à mão, porque os dois jogos andam em tempos diferentes (`lado.sh`).
- A referência "Feixe Rubro" é uma animação de navegador a 30 quadros/s convertida para MP4 a 60 (quadros repetidos); não é quadro de jogo.
- O MP4 do PS1 tem 512x480 e o do port 512x448 (240 e 224 linhas nativas); as molduras ficam com alturas um pouco diferentes.
- Sem captura do julgamento do Ophan (seção "Borrowed by an angel" sem imagem; estava pendente no roteiro).
- Os vídeos estão na velocidade do jogo; não há versão lenta na pauta para o detalhe do brilho.

## Afirmações que não consegui conferir

- "All of that is drawn with polygons that the Mega Drive doesn't have" (o PS1 desenha a saída dos itens com primitivas; o histórico fala de "a primitiva sobe esticada", sem detalhe).
- "On November 19 I noticed pieces of Death... going missing" está no histórico só como resumo do prompt da frente, não como fala literal.
- A medida do primeiro erro ("test mode that gives the drawing processor four times the time per frame") e "around nine" pontos de vapor antes: vêm do resumo do histórico, não conferi no código.
- "Mushroom Hill" como lugar da primeira argola especial é a memória dele (resposta 5), mantida como fala dele.
- Os dois MP4 de 20/11 (antes e depois) são do build `PERFMAIN=1`/D699 só, não do disco de teste com D695 a D698 (mesmo desenho do efeito, segundo o índice da pauta).
