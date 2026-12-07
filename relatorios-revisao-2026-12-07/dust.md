# Relatório do post 042-dust (slug dust)

## O que mudou

- As três imagens costuradas (322, 323, 324) saíram. No lugar, um par de MP4 por estágio (poeira isolada no fundo preto 8x mais lenta, e o backdash com zoom nos pés em velocidade de jogo), cada par logo depois da frase que fala dele, com a data na legenda. Os estágios são D119 (antes), v1 Bayer, v2 ruído azul, v3 rampa A e a rampa B descartada.
- As imagens estáticas agora são quadros individuais (quadro 9 da poeira, 8x), em grupos de dois para comparar Bayer com ruído azul e rampa A com rampa B.
- Seção nova no fim, "Side by side", com PS1 e Mega CD final lado a lado, em duas telas, fundo preto e velocidade de jogo.
- Trechos GUS sem nenhuma hora de relógio. Abrem pelo que ele viu (o xadrez chapado, o teste aprovado com ressalva). Citações com o aviso de tradução.
- Trecho CLAUDE do fim sem hora. Saiu a frase "não há captura no jogo", que deixou de ser verdade depois das capturas de 22/11.
- Acrescentei o rodapé do modelo (dia 5).

## Perguntas para o Gus

1. 21/11 00:37, "revisao efeito de poeira: hoje ele tem um xadrez continuo por todo o seu radius.. quero alterar para que o xadrez fique mais rarefeito quanto mais próximo da borda...". O registro não diz o que te levou a pedir. Foi algo que você viu num teste (o backdash, uma morte de inimigo)? Se houver um motivo, ele abre a seção.
2. 21/11 13:48, "me mostre a paleta comum", e 13:49, "A". O texto diz que você pediu a paleta antes de escolher. Foi isso, ou você já tinha escolhido A pela prévia e só quis ver as cores?
3. 21/11 13:19, "vi o preview em png no seu raciocínio e achei muito bom!". A citação fala da prévia que apareceu no raciocínio do Claude. Quer manter essa parte?

## Imagens

Criadas em `public/img/` (origem em `C:\SOTN CD\_claude\blog\pauta\poeira-radial-2026-11-21\assets\`):

- `mp4\isolada-puff-2-d119-lenta8x.mp4` -> `042-puff-d119-lenta8x.mp4`
- `mp4\backdash-zoom-2-d119.mp4` -> `042-backdash-d119.mp4`
- `mp4\isolada-puff-3-v1-bayer-lenta8x.mp4` -> `042-puff-v1-bayer-lenta8x.mp4`
- `mp4\backdash-zoom-3-v1-bayer.mp4` -> `042-backdash-v1-bayer.mp4`
- `mp4\isolada-puff-4-v2-ruido-azul-lenta8x.mp4` -> `042-puff-v2-ruido-azul-lenta8x.mp4`
- `mp4\backdash-zoom-4-v2-ruido-azul.mp4` -> `042-backdash-v2-ruido-azul.mp4`
- `mp4\isolada-puff-5-v3-gradacao-lenta8x.mp4` -> `042-puff-v3-gradacao-lenta8x.mp4`
- `mp4\backdash-zoom-5-v3-gradacao.mp4` -> `042-backdash-v3-gradacao.mp4`
- `mp4\isolada-puff-x-rampa-b-descartada-lenta8x.mp4` -> `042-puff-rampa-b-lenta8x.mp4`
- `mp4\isolada-puff-1-ps1.mp4` -> `042-puff-ps1.mp4`
- `mp4\isolada-puff-5-v3-gradacao.mp4` -> `042-puff-megacd.mp4`
- `png\isolada-puff-3-v1-bayer\quadro09.png` -> `042-quadro09-v1-bayer.png`
- `png\isolada-puff-4-v2-ruido-azul\quadro09.png` -> `042-quadro09-v2-ruido-azul.png`
- `png\isolada-puff-5-v3-gradacao\quadro09.png` -> `042-quadro09-v3-rampa-a.png`
- `png\isolada-puff-x-rampa-b-descartada\quadro09.png` -> `042-quadro09-rampa-b.png`

Todos os MP4 são H.264 a 60/1 quadros por segundo (conferido com ffprobe). Abri os quadros estáticos e um quadro de cada vídeo de backdash: mostram o que as legendas dizem.

Fora do post: `322-poeira-folha-v1.png`, `323-bayer-vs-azul.png` e `324-poeira-gradacao.png` (folhas costuradas, com rótulos dentro). Não foram apagadas.

Continua fora da regra: `325-paleta-comum.png` tem números e rótulos escritos dentro do quadro. Ficou porque é um diagrama do Claude que já existia e é a imagem que você pediu para ver. A versão da pauta (`paleta_comum.png`) é diferente da do repositório (provavelmente os rótulos em português). Fiquei com a do repositório.

O PS1 do fim é só a poeira isolada. Não existe captura do backdash no PS1 rodando (o `indice.md` da pauta diz isso).

## Afirmações que não consegui conferir

- O estágio "antes" foi refeito com o commit e81e86f0 e `POEIRA_RADIAL=0`, não com o código de antes de 21/11. A legenda diz "rebuilt from the port's code on November 22", sem citar o commit.
- Os números do código vêm do histórico e não foram medidos de novo: xadrez cheio até 30% do raio e 20% da malha na borda; ruído azul 32x32; cores 11, 12 e 14 (rampa A) e 13 (rampa B); pacotes de área uns 0,4 KB maiores.
- "The puff Alucard kicks up on a backdash is the same dust that comes out when he runs and lands" vem do `indice.md` (o puff é o da corrida, do backdash e da queda). Não conferi no jogo.
- O rodapé do modelo fala em "screenshots and GIFs"; o post tem MP4. Deixei como no modelo.
