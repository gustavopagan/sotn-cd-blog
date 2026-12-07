# Relatório: 112-alchemy-colors (Alchemy Laboratory · 1)

## O que foi feito

Post novo, `posts/112-alchemy-colors.md`, status draft, título "Ten rounds of purple", kicker "Alchemy Laboratory · 1", badge "AL1". Frontmatter no formato do 041. Fontes: pautas `nz0-cor-2026-11-24`, `nz0-cor-inimigos-2026-11-25` (historico, indice, POST-DA-AREA) e `tiles-classes-2026-11-29`, mais `falas-por-dia.md` de 22/10 (22:07 e 22:10) para a abertura "cenário primeiro".

Seções: Scenery first, The phone comparator, Rounds one to four, Shadow on the back, Same assets, A middle ground, Test done, The enemies, The scrambled room, A tile slider. Os trechos CLAUDE contam os erros e as hipóteses que não se confirmaram: a pedra salmão da rodada 4, a franja de 7.588 px da sombra, a opção 1 da rodada 9 sem a trava da parede, a culpa posta na frente das cores dos inimigos e depois no pontilhado (sala 16) e a hipótese de que o retiling ganharia (NO3 sala 7). Duas notas `[[Gus, ...]]` no texto, que correspondem às perguntas 1 e 2. Rodapé igual ao do dia 5 (os trechos GUS foram rascunhados pelo Claude, não são texto dele).

## Perguntas de intenção para o Gus

1. 2026-11-24 00:35: "essa sala está a melhor com esses assets até agora.. não dá pra passar a paleta dela pras salas 17, 10 e 7 pra usar da mesma forma nos assets repetidos?" Às 00:53, na rodada 10, você ficou com a paleta de cada sala também nas 7, 10, 17 e 18, e não com a cópia da 18. Por quê? (O texto tem a nota `[[Gus, ...]]` nesse ponto.)
2. 2026-11-24, 09:12 a 09:27 (registro do Claude, sem fala sua): o comparador dos inimigos mostrava até 6 versões de cada um. Qual versão você escolheu, para o Blood Skeleton e para os outros, e o que decidiu a escolha? (Nota `[[Gus, ...]]` na seção The enemies.)
3. 2026-11-20 a 22, rodadas 1 a 4 (só em resumo no histórico): "a b9 está ótima aqui.. não dá pra generalizar essa paleta pro alchemy lab o máximo possível?" e "a sombra tem que afetar o pilar". O parágrafo GUS da seção "Rounds one to four" saiu desse resumo (paredes amareladas, menos opções, sombra no fundo, pilar incrível na sala 10). Confere com o que aconteceu?
4. 2026-11-24 23:42: "talvez, fazer o \"merge\" de tiles parecidos seja um passo indispensavel no roadmap de trabalho de cada área". Essa ideia veio da sala 16 ou de algo que você já sabia sobre jogos de Mega Drive? Se já sabia, o texto tem que dizer isso (perfil, regra 3.2).
5. 2026-11-29 00:10: "estou pensando aqui que talvez seja bom tentarmos economizar mais tiles no geral". O que te fez pensar nisso naquele dia? O texto hoje só diz "I was thinking it might be good".
6. 2026-11-29 12:11: "vou deixar tudo em aberto em uma primeira passada pra ver o efeito". O registro termina com o retiling perdendo. O que você decidiu depois (a ferramenta continuou, a junção do build ficou)? O post termina sem desfecho para isso.
7. 2026-11-24 23:50: "como a música continua tocando enquanto carrega?" Ficou fora do post. Quer essa conversa (os tiles já estão na Word RAM, sem leitura do CD) na parte 2?
8. 2026-10-22 22:07: "compensa fazermos os cenários primeiro, certo?" e 22:10: "vamos precisar otimizar as paletas e desenhos dos cenários também e isso vai influenciar nas cores disponíveis". Abri o post com isso ("Back in October I had already decided..."). Está certo ligar essa decisão à Alchemy Lab?

## Imagens

Criadas em `public/img/` (todas novas, prefixo 112):

- `nz0-cor-2026-11-24/assets/sala07-ps1-antes-depois.png` (tríptico) recortado em três: painel 1 -> `112-sala07-ps1.png`, painel 2 -> `112-sala07-conversao-antiga.png`, painel 3 -> `112-sala07-final.png`
- `nz0-cor-2026-11-24/assets/sala18-ps1-antes-depois.png` (tríptico) recortado: painel 1 -> `112-sala18-ps1.png`, painel 3 -> `112-sala18-final.png`
- `sala07-r1-prop.png` -> `112-sala07-r1-proposta.png`
- `sala07-r4-B9f.png` -> `112-sala07-r4-mapa-sala17.png`
- `sala07-r5-B9fps.png` -> `112-sala07-r5-sombra-fundo.png`
- `sala07-r7-B9fpP.png` -> `112-sala07-r7-parede-presa.png`
- `sala07-r8-B9a.png` -> `112-sala07-r8-paleta-unica.png`
- `jogo-tzc1-sala-do-fogo.png` -> `112-jogo-sala-do-fogo.png`
- `etapa3_r1_blood_skeleton_versoes.png` (folha de quadros 6 x 18) recortada no primeiro quadro de cada linha, ampliada 3x NEAREST: linha 1 (PS1) -> `112-blood-skeleton-ps1.png`, linha 2 -> `112-blood-skeleton-md-a.png`, linha 5 -> `112-blood-skeleton-md-b.png` (as duas versões que mais diferem entre si)
- `nz0-cor-inimigos-2026-11-25/assets/sala16-ps1.png` -> `112-sala16-ps1.png`; `sala16-metodo-antigo-762.png` -> `112-sala16-juncao-antiga.png`; `sala16-metodo-novo-762.png` -> `112-sala16-juncao-nova.png`
- `tiles-classes-2026-11-29/assets/no3_07_ps1.png` -> `112-no3-sala07-ps1.png`; `no3_07_metodo_atual_forca60_874_tiles.png` -> `112-no3-sala07-juncao-874.png`; `no3_07_retiling_blocos_tudo_aberto_forca60_871_tiles.png` -> `112-no3-sala07-retiling-871.png`

Todas foram abertas e conferidas com a legenda. No retiling dá para ver as duas estátuas dos nichos sumindo, e o texto diz isso.

Fora da regra ou a decidir:
- Os recortes do Blood Skeleton vêm de uma folha em que os quadros se sobrepõem: sobram pedaços do quadro vizinho na borda. A diferença entre as versões é pequena no tamanho do celular. Melhor seria uma captura de cada versão no jogo, ou um MP4 andando.
- `112-sala07-ps1.png` aparece duas vezes (abertura e comparação final).
- As salas inteiras (sala 16, NO3 sala 7) e os painéis das rodadas são montagens do conversor e do comparador, não capturas de emulador. O rodapé fala em "screenshots and GIFs come from rebuilding the port's code", o que vale aqui só em parte.
- Nenhum MP4: o assunto é cor parada e as pautas não têm vídeo das rodadas.
- Já existia `public/img/112-premios-meus.png`, de outra sessão, com o mesmo prefixo 112. Não mexi nele.
- Não usei os mosaicos `sheet0-2.png`, `sala16-quatro-versoes-sala-inteira.png` nem as capturas de emulador costuradas da sala 16.

## Afirmações que não consegui conferir

- "Each room had its palette computed from its own pixels, so the same wall came out in a different purple next to a red pillar": explicação minha a partir da fala dele e das decisões D910/D911; o histórico não tem a explicação do Claude.
- "The old merge replaced tiles with tiles that had already been replaced" e "The new one measures every swap against the PlayStation tile": o histórico só diz "deriva em cadeia" e "método novo".
- Por que o teto da sala 16 caiu de 1.202 (TZC1) para 1.178 (TZI1): não está no registro; o texto só diz "on the earlier disc".
- "Error score": a unidade e a régua do erro não estão descritas na pauta.
- "About 20 in the whole castle don't [fit]" e "only three rooms merge with loss": números do histórico, não conferidos no log do build.
- "two to five candidate palettes" por rodada: contado pelo `indice.md` (2 a 5 painéis por rodada, sem contar o PS1).
- "The memory that was really tight was somewhere else": a pauta cita a NO3 sala 2 com 314 bytes livres na memória dos grupos; deixei vago.
- A contagem 1.646 (prévia) contra 1.747 (build) da NO3 sala 7 ficou fora do texto, marcada [CONFIRMAR] na pauta.
- A pedra salmão da rodada 4: o histórico diz que a primeira tentativa foi descartada; a imagem da rodada 4 usada no post é a versão seguinte, e a legenda não diz que é a salmão.
