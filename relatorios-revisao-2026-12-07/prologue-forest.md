# Relatório: post 039, prologue-forest

## O que mudou

- O rascunho não seguia a PAUTA.md: era só do Claude ("this one has only one voice"), com o roteiro antigo (`PAUTA-v1-so-claude.md`). Virou colaborativo, com trechos `[gus]` redigidos a partir das falas literais do `historico.md` e trechos `[claude]` que respondem a eles. A frase de abertura agora diz que ele pediu o post só do Claude e acabou participando, sem dizer quando (pergunta 6).
- Segue o roteiro da PAUTA.md por estágio: pedido e PS1, plano e primeira versão, árvores prontas, corujas e som, fim da copa em xadrez, "é a montagem", montagem nova e copa de trás, retoque à mão, alturas, soma. Acrescentada a seção final PS1 contra Mega CD.
- Entraram no texto as partes que o rascunho omitia: a pergunta dele sobre a copa inteira e o "ficou um pouco vazio", a escolha dele da copa mais larga, o "não vi diferença", o motivo literal da volta ("já editei aquele ase") e o problema da transparência que virava preto.
- Horas de relógio: saíram todas dos trechos GUS e dos CLAUDE (nenhuma era o próprio fato).
- Título "Trees in front of the run" (25 caracteres) virou "Trees in front". Seções com até 17 caracteres, sem acento.
- Todas as imagens antigas (prefixos 290 a 300, montagens e lado a lado) saíram do post. Ficaram em `public/img/` sem uso; não apaguei. Nenhum outro post usa essas imagens.
- Rodapé trocado pelo do modelo do dia 5 (com "screenshots and videos").
- Correção de fato: o rascunho dizia que no PS1 as copas de trás andam a 1,75x e os troncos a 1,25x. Pelo histórico, isso era o port (franja e troncos de trás em velocidades diferentes); no PS1 cada copa fica no seu tronco. O texto agora diz isso (ver afirmações a conferir).

## Perguntas de intenção para o Gus (da PAUTA.md, sem resposta; o texto não responde por ele)

1. 21/11 14:17, "não vou mais retocar, então.. é um problema de montagem", e 19:57, "acho que dá pra tentar retocar na mão aquele sprite, vou tentar". O que fez você mudar de ideia nessas cinco horas? A montagem nova não agradou, ou foi outra coisa? (O texto só diz "Later that evening I decided to try retouching that sprite by hand after all.")
2. 21/11 20:09, "não dá pra eu usar aquele mesmo e revertermos o jogo ao estado que estava naquele momento? é que eu já editei aquele ase". A volta foi só para não perder o que você já tinha editado, ou você preferia a montagem antiga no jogo também? (O texto só usa o motivo que você deu.)
3. 21/11, antes das 18:26 (TIF6), "teste feito.. não vi diferença". Foi decepção com o meio-termo, ou confirmação de que não valia a pena? (O texto traz só a frase; o Claude responde com uma provocação curta, "Neither did the processor".)
4. 21/11 22:17, "feito". Os três quadros que você retocou foram escolhidos de propósito, uma árvore de cada altura, ou foram os que você achou mais feios? (O texto diz só "I retouched three frames and sent them over".)
5. 21/11 13:21, "há também um fundo magenta/rosa na copa da arvore.. quero entender isso". O que você achou que era o fundo rosa antes da explicação?
6. 22/11 16:44, "no final das contas acabei participando, então o post vai ser colaborativo". Em que momento você sentiu que o post deixou de ser só do Claude?

Uma a mais, do texto:

7. 20/11 20:32, "arvores em primeiro plano e pássaros voando durante a corrida na introdução.. vamos tentar implementar isso na versão de MCD". O que te fez pedir isso naquela hora? O trecho GUS abre só com o fato ("Ours had neither"); se houve motivo (teste, comparação com o PS1), entra no lugar.

## Imagens e vídeos

Todos novos, prefixo 039, uma tela por arquivo, sem texto dentro, conferidos contra a legenda (abri cada um; dos MP4, um quadro de cada).

Copiados para `public/img/`:
- `assets\separadas\quadros_ps1_arvores_coruja_folhas\..._l1c1.png` -> `039-ps1-arvore.png`
- `...\quadros_ps1_arvores_coruja_folhas\..._l1c5.png` -> `039-ps1-coruja.png` (6x, NEAREST)
- `assets\separadas\previa_plano_inicial_ps1_vs_md\..._l1c1.png` -> `039-previa-ps1.png` (recorte x 700 a 1212 da faixa larga de 2048, para ser visível no celular)
- `...\previa_plano_inicial_ps1_vs_md\..._l2c1.png` -> `039-previa-md.png` (mesmo recorte)
- `assets\telas\if01-primeira-versao\if01-primeira-versao_q2050.png` -> `039-if01-fosso-q2050.png` (2x)
- `assets\mp4\if03-arvores.mp4` -> `039-if03-arvores.mp4`
- `assets\separadas\corujas_paletas_sala_x_alucard\..._l2c1.png` -> `039-coruja-paleta-sala.png` (4x)
- `...\corujas_paletas_sala_x_alucard\..._l3c1.png` -> `039-coruja-paleta-alucard.png` (4x)
- `assets\mp4\if04b-corujas-som.mp4` -> `039-if04b-corujas-som.mp4`
- `assets\separadas\fim_da_copa_gradacao_zoom\..._l1c2.png` -> `039-gradacao-zoom.png`
- `assets\mp4\if05-gradacao.mp4` -> `039-if05-gradacao.mp4`
- `assets\separadas\arvores_ps1_x_md\..._l1c3.png` -> `039-montagem-ps1.png`
- `...\arvores_ps1_x_md\..._l1c4.png` -> `039-montagem-md.png`
- `assets\mp4\if06-d794.mp4` -> `039-if06-d794.mp4`
- `assets\telas\if06-d794\if06-d794_q2230.png` -> `039-if06-d794-q2230.png` (2x)
- `assets\telas\if07-d795\if07-d795_q2230.png` -> `039-if07-d795-q2230.png` (2x)
- `assets\separadas\arvores_retoque_usuario_quadro1\..._l1c1/l2c1/l3c1.png` -> `039-retoque1-antes.png`, `039-retoque1-gus.png`, `039-retoque1-diferenca.png`
- `assets\separadas\arvores_retoque2_conflito\..._l1c1/l2c1/l3c1.png` -> `039-retoque2-quadro1/2/3.png`
- `assets\mp4\if09-retoque-alturas.mp4` -> `039-if09-retoque-alturas.mp4`
- `assets\separadas\comparacao_ps1_antes_depois\..._l1c1.png` -> `039-final-ps1-q1850.png`
- `assets\telas\if09-retoque-alturas\if09-retoque-alturas_q1850.png` -> `039-final-md-q1850.png` (2x)

Referenciados no post e AINDA NÃO copiados (o teto de uns 25 MB acabou nos 5 MP4 acima; copiar antes da prévia):
- `assets\mp4\if01-primeira-versao.mp4` -> `public/img/039-if01-primeira-versao.mp4`
- `assets\mp4\if07-d795.mp4` -> `public/img/039-if07-d795.mp4`
- `assets\mp4\if08-retoque-quadro1.mp4` -> `public/img/039-if08-retoque-quadro1.mp4`

Fora da regra ou com ressalva:
- `if00-antes` e `if02-franja` não entraram como MP4. O "antes" ficou implícito (a primeira tela da frente já é a if01); a franja não tem frase própria no texto. Se o Gus quiser o estágio, `if02-franja.mp4` entra depois da frase da primeira versão.
- O fim do post (PS1 contra Mega CD) usa o PS1 simulado pela decomp sobre o cenário do port, não uma captura do PS1 em emulador, e com cenário em vez de fundo preto (o efeito mora no cenário, como o Stopwatch). No mesmo quadro (1850) as posições dos troncos não coincidem entre os dois; a legenda diz "simulated". Ideal: captura real do PS1 no mesmo ponto.
- `039-retoque1-*` e `039-retoque2-*` são diagnósticos com cores falsas (amarelo e azul; vermelho para a diferença). A ordem das colunas do `arvores_retoque2_conflito` está [CONFIRMAR] no `indice.md`; usei só a coluna 1 ("sem a faixa preta") e não usei a peça "o melhor que um modelo só dava".
- As corujas da paleta estão em fundo roxo escuro (o da composição original).

## Afirmações que não consegui conferir

- "An earlier decision had left them out of the port" (D99, sem data no registro; o rascunho dizia "Back in October" e "for a month", tirados).
- PS1 com duas camadas a 1,75x e 1,25x; o achado da montagem (franja a 1,75x e troncos de trás a 1,25x) atribuído ao port, não ao PS1. Pelo histórico parece ser o port; conferir no `arvores_ps1_ase.py` ou no relatório da frente.
- "a 128-pixel band": o histórico diz "a franja de 128 px", sem dizer se é altura ou largura.
- Números técnicos copiados do histórico sem conferir no código: +18 e +9 pontos do principal; 206, 156, 22 e 12 tiles; 13 sons no quadro seguinte; 22, 124, 219 e 95 tiles; 280 a 368 (e 280 a 370) px por linha; 42,0 para 45,7%; 32/48/64 px e pior linha de 176 px; 1.003 pixels; 21 combinações; 850 e 3.000 pixels; 57 tiles; 632 quadros; 28,7, 5,3 e 30,9 quadros pulados por 1.000.
- "a few more leaves at the bottom of each back crown" é leitura da D795 ("copa de trás mais larga embaixo").
- "three frames" retocados contra "four in all" variantes: o histórico fala em três quadros e em quatro tabelas (o `indice.md` diz "retoque das quatro alturas").
- A fala da gradação começa com "vamos resolver essa pendencia"; o registro não mostra quem levantou a pendência da borda reta. O texto diz só que ela estava aberta.
- 17:31 "a sugestão dele era a primeira" é resumo, não fala literal; o texto diz "I picked the first one".
