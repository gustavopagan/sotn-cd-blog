# Relatório do post 040 (rain)

Arquivo: `/home/claude/blogrepo/posts/040-rain.md` (continua `status: draft`).

## O que mudou

- Título "From Vectorman's snow to our rain" (33 caracteres) virou "Snow to rain". Seções encurtadas: "A cheap blizzard", "The moving plane", "Into the game" (era "The front", que ele talvez não entendesse). Excerpt reescrito pelo motivo dele (o jogo não fica lento), sem o "costs almost nothing".
- Todas as horas de relógio saíram dos trechos GUS (8:33, 10:36, "Around 2 a.m.") e a do trecho CLAUDE (12:24 a.m., que não era o fato).
- Corrigido um fato: o rascunho dizia que ele "pôs no testador" e "pediu a ele como é feito". Pelo histórico, ele pediu ao Claude para ver como era feito, apontou a ROM, e pediu ao Claude que pusesse o jogo no testador; ele achou a fase. A legenda "cartridge dump" virou "Gus's ROM" (o registro só diz ROM).
- Ordem refeita: chuva atrás (mockup do Claude), depois o pedido dele de pôr na frente com a resposta 3, depois o mockup na frente. Respingo v1 logo depois de "mostre os sprites primeiro", v2 logo depois da correção dele.
- Na parte da forte: entrou como citação a fala literal das 08:47 ("a cor não deu certo... precisa ser uma cor mais clara"), que não é [resumo]. Cada vídeo logo depois da frase dele.
- Trechos CLAUDE: entrou o erro de diagnóstico do assert da porta (com o fato, sem desculpa), a provocação curta depois da resposta 4 ("I drew a splash for a drop I never measured...") e uma linha final de que a forte cinza custava o mesmo que a média. "Drawing processor" virou "main processor, the one that draws".
- Nenhuma fala [resumo] foi como citação `>`; as do resumo aparecem só parafraseadas. As citações literais usadas são as respostas da entrevista (seção 6, 12:40) e a fala das 08:47. O "raster" ficou na fala dele e o CLAUDE explica a diferença em uma frase, como ele aprovou (21/11 12:44, "ótimo!").

## Perguntas de intenção para o Gus

1. 21/11, 10:36, "vamos com a média, mesmo". O que pesou para ficar a média em vez da forte em cinza claro? A resposta 5 da entrevista explica a cor, não a densidade. Deixei `[[Gus, ...]]` no texto.
2. 20/11 à noite [resumo, sem hora], "isso vai ser um post do blog sim!". O "sim" sugere que o Claude perguntou antes; o texto diz "When Claude asked about a blog post, I said yes." Confere?
3. 20/11 [resumo], "o jogo vectorman 1 tem um efeito super forte de neve e o jogo não diminui a velocidade.. consegue ver como é feito?". O texto diz "I asked Claude to find out how it's made. My ROM was in the folder." Quer citar de onde veio a ROM (dump do seu cartucho ou não)? O rascunho antigo dizia "cartridge dump" e eu tirei.
4. 21/11 [resumo], "estou indo dormir, pode prosseguir com o roadmap todo.. como ja disse, quero a da frente mesmo". O "como já disse" se refere ao pedido "ah coloque a chuva em cima de tudo" do mockup, certo? O texto trata assim ("I said again").

## Imagens

Todas novas, prefixo 040, tiradas de `C:\SOTN CD\_claude\blog\pauta\obs-vectorman-2026-11-20\individuais\`. Cada uma aberta e conferida contra a legenda.

- `04_vectorman_nevasca_1s.mp4` -> `040-vectorman-nevasca.mp4` (reduzido de 3x para 2x, 640x448, NEAREST, repetido 3 vezes, 60 qps; 6,7 MB)
- `02_vectorman_plano_A_cenario.png` -> `040-vectorman-plano-a.png`
- `03_vectorman_plano_B_neve.png` -> `040-vectorman-plano-b.png`
- `08_chuva_fina_esparsa.mp4` -> `040-chuva-fina-mockup.mp4`
- `16a_plano_B_na_VRAM.mp4` -> `040-plano-b-vram.mp4` (cortada a faixa de cima com o texto "PLANO B na VRAM... HSCROLL... VSCROLL")
- `16b_tela.mp4` -> `040-plano-tela.mp4` (cortada a faixa "TELA (256x224)...")
- `18b_no3_sala0_chuva_media_atras.mp4` -> `040-chuva-atras-mockup.mp4`
- `22b_no3_sala0_chuva_na_frente.mp4` -> `040-chuva-frente-mockup.mp4`
- `26_respingo_anim.mp4` -> `040-respingo-v1.mp4` (só a metade esquerda, sem os rótulos "normal" e "espelhado"; o original tinha 24 quadros e ficou em laço)
- `28_respingo_v2_goticulas_anim.mp4` -> `040-respingo-v2.mp4`
- `32_no1_sala4_chuva_no_port_gpgx.mp4` -> `040-outer-wall-chuva.mp4`
- `33b_chuva_na_frente_1a_versao_q1800.png` -> `040-ceu-corte.png`
- `34b_ceu_espelhado_q1800.png` -> `040-ceu-espelhado.png`
- `35a_no3_sala0_principal.mp4` -> `040-sala0-sem-chuva.mp4`
- `35b_no3_sala0_chuva_na_frente_e_respingos.mp4` -> `040-sala0-chuva-media.mp4`
- `36_no3_sala0_respingos_no_port_zoom4x.mp4` -> `040-respingos-zoom.mp4`
- `39_no3_sala0_chuva_forte_cores_da_outer_wall.mp4` -> `040-forte-cores-outer-wall.mp4`
- `40_no3_sala0_chuva_forte_cinza_claro.mp4` -> `040-forte-cinza-claro.mp4`

Os antigos `301` a `314` do rascunho (montagens e telas estáticas, com prefixo de outro número) não são mais usados pelo post e não foram apagados.

Fora da regra ou pendente:

- Falta o fecho PS1 contra Mega CD final, lado a lado, no mesmo ponto. Não há captura do PS1 da primeira sala da Castle Entrance com chuva e warg na pauta nem em `public/img`. Precisa capturar o PS1 no mesmo ponto do roteiro `anda.txt` (quadro equivalente ao 2450, Alucard diante do warg) e uma tela do disco final de `30-principal`. Como o efeito mora no cenário, não cabe fundo preto aqui.
- O diagrama do plano (`040-plano-b-vram`, `040-plano-tela`) ainda tem as letras A a D dentro dos blocos. É diagrama do Claude que já existia; ficou.
- `040-ceu-espelhado.png` vem do disco 889954ae: o céu é o da d89d3a71, mas os respingos já são os finais (ressalva do `LEIA-ME` da pauta). No quadro 1800 isso quase não aparece.
- Datas dos mockups: o histórico põe os mockups na "madrugada de 21/11", mas eles são anteriores à abertura da frente (21/11 00:24) e posteriores à soma da `obs-vectorman` (20/11 21:44). Escrevi "Night of November 20". Conferir.

## Afirmações não conferidas

- "where the PlayStation keeps its rain" (chuva no plano de trás na sala 0 do PS1): o histórico só diz que o mockup foi "chuva média atrás".
- A sala 13 da NO1 "saía do grupo junto com os inimigos" (D800/D801): copiado do histórico, sem ver o código.
- Custos: +0,2 ponto do principal (NO1 sala 4), 2,3 pontos dos respingos, forte cinza com custo igual ao da média.
- O erro do assert da porta (texto do LEVEL UP passou a caber, objetos +2 KB, a porta perdeu um setor): copiado do histórico.
- "Vectorman (1995)", 28 tiles, 7 px por quadro, uma escrita na VSRAM: do histórico, sem reabrir o testador.

## Pasta do post

Pauta: `C:\SOTN CD\_claude\blog\pauta\obs-vectorman-2026-11-20\`.
