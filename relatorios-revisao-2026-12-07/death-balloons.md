# Relatório: 035-death-balloons (Speech balloons)

## O que mudou

- Os três APNGs (252, 253, 254) saíram e entraram os MP4 individuais por estágio da revisão de 22/11, a 60 quadros/s, cada um logo depois da frase que fala dele, com a data na legenda. O primeiro (balão centrado) agora fica na seção do Comix Zone, depois do Claude contar como fez; o segundo na seção das três regras.
- O post termina com PS1 e Mega CD na mesma fala ("Ah, Alucard. What is your business here?"), duas telas separadas.
- Trechos GUS sem nenhuma hora de relógio (saíram "at 3:08 p.m.", "At 9:40 p.m.", "At 1:46 p.m."). O parágrafo do Comix Zone abre pelo motivo (resposta 8, quase literal) e depois pelo teste que funcionou e a caixa "aos moldes do genesis" da fala de 22/10 15:08.
- As três regras de 22/10 21:27 ficaram mais fiéis: "considere a movimentação do sprite" (o rascunho dizia "seguir o sprite"), o pedido do balão à esquerda da Morte com a ponta à direita, e o meio segundo dito como experimento ("vamos experimentar") que provavelmente vale para todos os diálogos.
- Corrigida uma contradição do rascunho: o texto dizia que o balão aponta para quem escuta e a legenda que aponta para quem fala. Agora o balão se inclina para quem escuta e a ponta fica em quem fala (D114 e o próprio vídeo).
- "Later I told it to use the Comix Zone font" virou "I said the Comix Zone font would do" ("acho que pode ser com a fonte do comix zone mesmo", 17:26, soa resposta a uma pergunta do Claude, não ideia nova).
- "cartridge dump" virou "dump" (o registro só diz "dump").
- "the one with the black border on the left" virou "the one on the left, with the black border" (ver pergunta 2).
- Uma provocação curta do Claude ("For the first try I centered it over the speaker's head") prepara as notas do Gus; o erro do balão que travava o sub continua admitido com o fato.
- Rodapé: "GIFs" virou "videos".

## Perguntas de intenção para o Gus

1. 22/10 15:08, "sabe o que seria legal? balões de diálogo como no comix zone.. se eu te der o dump do comix zone você consegue implementar?". A pergunta 8 de 20/11 perguntava por que esse jogo, e a resposta (20/11 16:45) explica por que não a caixa do PS1, mas não por que Comix Zone. Tem alguma memória ou motivo para esse jogo que deva entrar?
2. 1/11 12:42, "a com a borda preta, da esquerda, está incrivel, pode usar ela". Li como "a da esquerda, a que tem borda preta". Era isso, ou a borda preta ficava do lado esquerdo do balão? As prévias não foram guardadas.
3. 22/10 21:27, "(aliás, alucard deveria estar em cima da plataforma na esquerda nessa cutscene)". Ficou fora do trecho GUS; só a legenda de 1/11 diz que o Alucard já está na plataforma. Quer o comentário no texto?

## Imagens

Trocadas (origem na pauta -> nome em public/img):
- `assets/mp4/md-2210-19h-balao-centrado.mp4` -> `035-md-2210-balao-centrado.mp4` (no lugar de `252-baloes-2210-centrado.png`, APNG)
- `assets/mp4/md-2210-21h-balao-apontando.mp4` -> `035-md-2210-balao-apontando.mp4` (no lugar de `253-baloes-2210-apontando.png`, APNG)
- `assets/mp4/md-0111-2026-balao-janela.mp4` -> `035-md-0111-balao-janela.mp4` (no lugar de `254-baloes-0111-janela.png`, APNG)
- `assets/quadros/ps1-cena-q00500.png` -> `035-ps1-ah-alucard.png` (novo, par final com o PS1)

Mantidas, já são uma tela por arquivo: `250-ps1-caixa-dialogo.png`, `251-comix-zone-balao-a.png`, `251-comix-zone-balao-b.png`, `255-md-balao-hoje.png` (lado Mega CD do par final). Os `quadros/comix-zone-f*` da pauta são a tela de título e a abertura do jogo, sem balão; por isso os 251 continuam.

Conferidas (frames extraídos dos MP4): o de 22/10 19h mostra o balão do Comix Zone centrado no alto, acima da Morte; o de 21h mostra o balão do Alucard à direita da cabeça dele com a ponta à esquerda e, no fim, dois balões sobrepostos (o indice da pauta marca isso como defeito daquele disco [CONFIRMAR se é o que a D114 corrigiu]); está dito na legenda. O de 1/11 mostra o balão escuro de cantos redondos à esquerda da Morte, ponta para ela, Alucard na plataforma.

Fora da regra ou pendente:
- O par final não é "no mesmo ponto" exato: o PS1 está no meio da digitação ("What is you") e a tela do PS1 tem 240 linhas contra 224. É a mesma fala.
- O fundo não é preto nos vídeos e no par final (é cena com cenário, não efeito isolado).
- Sem o MP4 da cena inteira (PS1 12 MB, port 4 MB): não usei.
- O roteiro previa um gráfico dos quadros de atraso por fala e a fonte antes e depois (`fonte_menu.ase`); nenhum dos dois existe na pauta.
- Os 252, 253 e 254 continuam em public/img (não apaguei), agora sem uso neste post.

## Afirmações não conferidas

- Comix Zone capturado "from Gus's dump": a pauta diz "ROM da pasta smd"; não confirma que é o dump dele.
- "picture copies" (MoveImage) e "polygons" para a caixa do PS1 (D102, só pelo histórico).
- Fonte recortada pela letra mais votada; o sub desenha e o principal sobe como sprites (D107, histórico).
- 30 quadros de atraso e o travamento do sub (D114); 1.340 bytes a menos (D161); 41 a 46 quadros antes em 3 de 5 falas, depois 1 a 7; 3 s de limite (commit 1c95ae1e).
- "hitch" para o TCE7: a fala só diz "ocorre na hora de escrever um aviso que ainda não foi carregado, fica bem perceptível", sem dizer o que ocorre.
- B-533 (a Morte perde a metade de baixo com o balão aberto) estava aberto em 15/11; não conferi se continua aberto em 7/12. A tela de hoje (255) mostra a Morte inteira com balão aberto, o que sugere que pode ter sido fechado [CONFIRMAR no docs/09].
