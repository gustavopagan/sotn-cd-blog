# Relatório: transformations (posts 110 e 110b)

## O que mudou

- Post novo, repartido em dois porque o material das cinco pautas passou de 4.700 palavras:
  - `posts/110-transformations.md` ("The mist and the wolf", slug `transformations`, badge TR): névoa em xadrez de fase (29/11), névoa pelo ASIC (29 e 30/11) e lobo nas rampas (30/11 a 2/12). Cerca de 2.900 palavras.
  - `posts/110b-transformations-2.md` ("Changing shape", slug `transformations-2`, badge TR): onda e branco nas transformações (30/11 a 2/12), névoa no X + Z, rabo do lobo e as correções de 3/12. Cerca de 1.800 palavras.
- Os dois com kicker "Alucard", `status: draft`, rodapé do dia 5 sem mudança. O 110 termina apontando para o 110b.
- Trechos GUS tirados só das falas literais dos históricos, sem hora de relógio. Trechos CLAUDE com técnica, medidas e os erros registrados (rotação com sinal errado no mockup, cópia das armas na janela dos overlays, modo de endereço do 68020, comparação errada com o teto de 4 sprites, registrador a menos na pilha, travas da onda presa e da foto do lobo, Makefile).
- Duas provocações do Claude no 110 ("He asked one question and took out half of my design." e "Not that lay."), nenhuma no 110b.
- Cada post tem uma nota `[[Gus, ...]]` no fim: falta a comparação final PS1 contra Mega CD.

## Perguntas de intenção para o Gus

1. 29/11 15:34, "é muito comum a névoa parecer travada sem a troca de pixels.. na verdade, na maior parte do tempo ela aparece fixa pra mim / vamos tentar esse outro método". O histórico não diz qual era o outro método proposto pelo Claude. O texto diz só "the other method Claude had suggested". Você lembra o que era, ou deixamos assim?
2. 29/11 17:18, "as telas de now loading tem efeitos muito incriveis! penso que deveria ser possivel termos bons efeitos para mostrar as 8 direções". Que efeitos das telas de Now Loading você tinha na cabeça? Se houver um que você queira citar, posso pôr a captura dele.
3. 30/11 13:37, "o ripple também não sei se está ok, parece que não traduziu bem pro jogo". Você falava de qual ondulação: a da própria névoa (a que o PS1 faz nela) ou de outra coisa? O texto ficou literal ("I wasn't sure the ripple was right either").
4. 30/11 15:34 e 16:46, "tem como tirar o pisca 30hz? deixar sempre visivel.. se sim, quero ver como fica" e "vamos sem o pisca". O registro não diz por que você preferiu sem o pisca. Quer dizer o motivo?
5. 30/11 17:13, "agora quero arrumar o corpo do lobo que precisa rotacionar em slopes usando asic também". A ideia de usar o ASIC no lobo veio de ver a névoa funcionando? O texto só diz que você queria fazer isso em seguida.
6. 30/11 17:15, "um ripple effect no sprite de alucard [...] um fade in para branco, a troca do sprite no final do fade e o fade out". No PS1 o branco só aparece no fim, como clarão. Você descrevia o que lembrava do PS1 ou era uma versão sua? O texto não diz nenhuma das duas.
7. 1/12 10:53, "aí da tempo do programa conferir se y e z foram pressionados simulataneamente". A névoa é X + Z. Escrevi "both buttons" no lugar de "Y and Z". Confere?
8. 2/12 19:38, "e se ele não ficar branco e tiver so o ripple como a névoa, tem como?". Foi por custo, porque o branco não servia no lobo novo, ou porque você preferiu o visual? Hoje o texto só põe a pergunta depois da explicação do Claude.
9. 3/12 00:58, "nessas transformações o efeito falou ou ficou incompleto". Li "falou" como "falhou". Confere?

## Imagens

Todas são arquivos novos em `public/img/`, com o prefixo `110-tr-`. O prefixo é diferente de `110-` porque já existe um `110-mudanca.png` de outro post. Nada foi sobrescrito. São 28 arquivos, 13 MB. Os MP4 estão a 60 quadros por segundo, ampliados sem suavizar, e os curtos vêm com a animação repetida dentro do vídeo.

Origem (em `C:\SOTN CD\_claude\blog\pauta\`) e nome em `public/img`:
- `nevoa-fase-2026-11-29\assets\nevoa_xadrez_antes_depois.png` (APNG, metade esquerda) -> `110-tr-nevoa-xadrez-antes.mp4`
- o mesmo, metade direita -> `110-tr-nevoa-xadrez-depois.mp4`
- `nevoa-fase-2026-11-29\assets\nevoa_pisca_frestas_subindo_f02393.png` -> `110-tr-nevoa-frestas.png` (3x) e `110-tr-nevoa-frestas-zoom.png` (recorte 80 x 80 a 8x, para as frestas aparecerem)
- `nevoa-asic-2026-11-30\assets\nevoa_pisca_vs_asic_tna1.png` (APNG), metade esquerda sem o rótulo -> `110-tr-nevoa-pisca-celulas.mp4`, metade direita -> `110-tr-nevoa-asic-tna1.mp4`
- `nevoa-asic-2026-11-30\assets\tna2_ponto5_lixo_caixa_de_texto.png` -> `110-tr-nevoa-lixo-caixa.png` (tem a marca magenta do testador, que é sua)
- `nevoa-asic-2026-11-30\assets\nevoa_mock2_sem_pisca.png` (APNG), painel 1 sem o rótulo -> `110-tr-nevoa-mock-hoje.mp4`, painel 4 -> `110-tr-nevoa-mock-gota.mp4`
- `lobo-rampa-2026-11-30\assets\lobo_rampa_45graus_lento4x.mp4`, painéis 1, 2 e 4 sem o rótulo -> `110-tr-lobo-mock-hoje.mp4`, `110-tr-lobo-mock-ps1-partes.mp4`, `110-tr-lobo-mock-cisalhamento.mp4`
- `lobo-rampa-2026-11-30\assets\lobo_rampa_jogo.mp4` -> `110-tr-lobo-escada.mp4`, e `lobo_rampa_jogo_lento4x.mp4` -> `110-tr-lobo-escada-lento.mp4`
- `lobo-rampa-2026-11-30\assets\bug_tronco_ausente.png`, 2ª tela da folha -> `110-tr-lobo-sem-tronco.png`
- `lobo-rampa-2026-11-30\assets\bug_tronco_tiles_errados.png`, 3ª tela da folha -> `110-tr-lobo-tiles-errados.png`
- `transformacao-2026-11-30\assets\transf_morcego_ida_volta.mp4`, colunas 1, 2 e 3 sem o rótulo -> `110-tr-morcego-previa-hoje.mp4`, `110-tr-morcego-previa-onda16.mp4`, `110-tr-morcego-previa-onda8.mp4`
- `transformacao-2026-11-30\assets\ttr1_morcego_hoje_vs_branco.mp4`, metade esquerda -> `110-tr-morcego-console-hoje.mp4`, metade direita -> `110-tr-morcego-console-branco.mp4`
- `transformacao-2026-11-30\assets\ttr2_branco_vs_branco_e_onda.mp4`, metade direita -> `110-tr-morcego-console-onda.mp4`
- `transformacao-2026-11-30\assets\ttr4c_nevoa_onda_presa_vs_corrigida.mp4`, metade esquerda -> `110-tr-nevoa-onda-presa.mp4`, metade direita -> `110-tr-nevoa-onda-corrigida.mp4`
- `transformacao-2026-11-30\assets\ttr7c_lobo_pisca_vs_branco_onda.mp4`, metade esquerda -> `110-tr-lobo-transicao-pisca.mp4`, metade direita -> `110-tr-lobo-transicao-branco.mp4`
- `transformacao-2026-11-30\assets\ttr9_lobo_partes_sem_vs_com_onda.mp4`, metade direita -> `110-tr-lobo-transicao-onda.mp4`
- `transformacao2-2026-12-03\assets\transformacoes_todas_transformacao2_98e89196.mp4`, sem a faixa do rótulo -> `110-tr-todas-final.mp4`

Fora da regra, ou com ressalva:
- Os dois posts terminam sem a comparação PS1 contra Mega CD, porque nenhuma pauta tem captura do PS1 no mesmo ponto. Isso ficou numa nota `[[Gus, ...]]`.
- O "PS1 (partes)" do lobo não é captura do PS1. É o lobo remontado das partes pela fórmula do `wolfForm.c`, e a legenda diz isso. A "onda do PS1 (16 px)" também é o efeito refeito por cima da gravação do console, e a legenda diz "preview".
- Os vídeos de prévia do morcego têm uma pausa cinza no meio, entre a ida e a volta. É da pauta, e a legenda avisa.
- O vídeo final é o da pauta. O Alucard está na borda esquerda da sala, e a névoa sai em parte pela borda do quadro. Por isso descartei um recorte só da névoa final para o 110. A névoa aparece dourada nesse disco, e não sei se é a Gas Cloud ligada no disco de teste.
- Os mockups da névoa estão a 30 quadros por segundo de animação, como foram feitos, com cada quadro repetido duas vezes no MP4 de 60.
- Não fiz capas (`-capa.jpg`). Alguns vídeos começam num quadro vazio.
- Deixei fora as folhas de quadros: `mockup_v1/v2`, `tlr*`, `tfn1*`, `2nb_s`, `2lb_s`, `nevoa_mock2_folha` e `nevoa_gota_tons_antes_depois`. Nesta última, não deu para saber qual fileira é o antes.

## Afirmações que não consegui conferir

- O dourado da névoa nas telas de 29/11 seria a Gas Cloud: o índice diz isso só da captura do `nevoa_pisca_vs_asic_tna1`, e a legenda das frestas supõe o mesmo disco.
- "The skipped frames are still an open item": é o B-1262. O histórico não registra o fechamento, só que os 3 bancos do tronco baixaram as tremidas pela metade.
- "fixed for good by letting each frame of the legs load on its own": é a minha leitura de "quadros soltos (D1265)", que o histórico não explica.
- "The room where it didn't fit now loads a different package in the wolf's place" vem do item 184 ("sala 0 sem o prólogo (PORTA.PAK no lugar do lobo, D271)"), que está resumido demais para eu ter certeza do sentido.
- "Room 9 of the Castle Entrance": é a sala 9 da NO3. "Royal Chapel": é o grupo DAI 2.
- O rodapé fala em "screenshots and GIFs" refeitos do código. Aqui são capturas dos discos de teste e mockups do Claude. Mantive o rodapé porque o brief manda deixá-lo como no modelo.
- As medidas (porcentagens do sub, quadros pulados, bytes) foram copiadas dos históricos, sem conferir no repositório do port.
