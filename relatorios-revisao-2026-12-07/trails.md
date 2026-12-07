# Relatório do post 041 (trails)

## O que mudou

- Título "Shadows that stay where they were born" (38 caracteres) virou "Trails that stay put". Seções encurtadas: "What the PS1 does", "The old trail"; nova seção final "Side by side" (PS1 contra Mega CD).
- Todas as horas de relógio saíram dos trechos GUS (1:19, 2:04, 8:39, 1:29, 2:04 p.m.). Nos trechos CLAUDE, "At 1:47 a.m." virou "Twenty-eight minutes after his message" (a hora é o fato: quanto levou); "3 a.m." e "3:29 p.m." viraram "That night's version" e "the same afternoon".
- A citação de abertura ganhou o trecho que faltava da fala de 01:19 (revisar a cor contra o PS1 e o uso nas subarmas) e o aviso de tradução. As outras duas citações também ganharam o aviso.
- Grays: o pedido de 08:39 ficou mais perto da fala (a primeira imagem só com xadrez, perdendo as cores vibrantes a cada imagem) e entrou a sugestão dele do contorno e do plano livre, que estava na mesma mensagem e fora do rascunho.
- CLAUDE: entrou a pergunta "borda de cada sombra ou ponta do rastro?" com a resposta dele; o primeiro mockup agora diz o que o histórico diz (três cinzas e o contorno), em vez de "quatro opções lado a lado com painel de marcas", que é o v3.
- A provocação do post: o primeiro teste do TRA2 não abriu porque ele rodou antes do fim do build ("I can write the code. I can't make him wait for it.").
- "The old trail under the new one": a fala dele de 21/11 ("nos 3 exemplos ainda há rastros...") passou a dizer "In all three examples", como na fala.
- Rodapé: os trechos GUS são as respostas dele às 4 perguntas, traduzidas, unidas a falas do chat; vídeos gravados dos discos e dos mockups.

## Perguntas para o Gus

1. 21/11, sem hora no histórico (entre o envio dos mockups v1 e o v2): "nos 3 exemplos ainda há rastros do alucard acompanhando o sprite dele horizontalmente em vez de ficarem travados mo cenário.. analise frame a frame os videos que me mandou". O mockup v1 tinha quatro opções (A1, A2, A3 e contorno). Os "3 exemplos" eram os três cinzas, ou o contorno ficou fora porque você já não o considerava? O texto diz "In all three examples".
2. 21/11 08:39: "talvez o que a gente possa fazer é uma opção que o rastro do alucard só dezenha o contorno". O post não diz por que o contorno saiu do mockup final (o v3 mostra A1, A2, A3 e um painel de marcas). Foi decisão sua? Se foi, quer uma frase sobre isso no trecho GUS?
3. 21/11 13:29: "ficou ótimo! vamos com a2". O registro não diz por que A2 e não A1 ou A3. Quer acrescentar o motivo?

## Imagens

Todas novas, em `public/img/`, uma tela por arquivo, sem texto dentro. MP4 a 60 quadros por segundo, H.264, animação repetida dentro do vídeo (2x, ou 3x no A2 no jogo).

- `pauta/assets/ps1-rastro-np3s2-marcas.png` (APNG, lado direito, marcado) -> `041-ps1-marcas.mp4` (512x480)
- `pauta/assets/ps1-rastro-np3s2-marcas.png` (APNG, lado esquerdo, limpo) -> `041-ps1.mp4` (512x480)
- `public/img/316-port-antes-depois.png` (APNG costurado com "before"/"after" escritos) -> `041-port-antes.mp4` e `041-port-depois.mp4` (cortado em duas telas, faixa do rótulo removida, 2x NEAREST). Mudou de lugar no texto: o "depois" é o build ee135c01 (rolagem + primeira trama azul), então foi para depois da frase do disco TRA1, e a legenda diz isso.
- `pauta/assets/rampas-candidatas-vs-ps1.png` (folha com 9 rampas x 5 poses + PS1) -> `041-ps1-rastro-azul.png`, só a metade do PS1, reduzida a 1/2 em NEAREST. A folha das 9 rampas saiu: é folha de quadros e cada pose fica minúscula. O texto ainda diz que foram 9 rampas.
- `pauta/assets/mockup-v3-opcoes-60fps.mp4` (4 painéis costurados com rótulos escritos) -> `041-mockup-a1.mp4`, `041-mockup-a2.mp4`, `041-mockup-a3.mp4` (cada painel recortado, 512x432; as 16 linhas de cima com o rótulo foram cortadas, o que tira 8 linhas do topo da tela do jogo, que eram pretas ou do teto). O painel de marcas do v3 não entrou.
- `pauta/assets/mockup-v2-rastro-antigo-misturado-60fps.mp4` e `mockup-v3-opcoes-60fps.mp4`, quadro 100, painel A2 -> `041-mockup-com-antigo.png` e `041-mockup-sem-antigo.png`. Quadro escolhido pela maior diferença entre v2 e v3; no v2 a sombra antiga empilhada cobre o zumbi. Substituem `318-fundo-v2-v3.png` (grade 3x2).
- `pauta/assets/port-a2-zoom.png` (grade 4x2), terceira linha -> `041-a2-zoom-1.png` e `041-a2-zoom-2.png`. Substituem `320-port-a2-zoom.png`.
- `public/img/319-port-a2-jogo.png` (APNG) -> `041-a2-jogo.mp4` (2x), usado no par final.
- `315` a `321` continuam em `public/img/` (não apaguei), mas o post não usa mais nenhum.

Fora da regra, e por quê:
- Par final PS1 contra Mega CD: não tem fundo preto. As capturas existentes são com cenário, e refazer sem fundo pede o emulador e os builds, que não tenho aqui. Também não estão no mesmo quadro: são a mesma sala (NP3, sala 2), corridas diferentes. Precisa de uma captura nova com fundo preto e o PS1 no mesmo ponto.
- Não há versão lenta (4x) dos mockups no post. A pauta tem `mockup-v3-opcoes-quarto-velocidade.mp4` (costurado); se quiser, dá para recortar igual.

## Afirmações que não consegui conferir

- "456 shadows checked drifted ... before the fix, and none did after": o histórico diz "456 de 456 movidas antes, 0 depois", que pode significar o contrário (movidas pelo passo de rolagem). Conferir no `fixo.py`.
- "299 of 840 frames" com a sombra antiga: o MP4 do v2 tem 420 quadros; os 840 podem ser outra contagem.
- "Two consecutive frames" no zoom do A2: o índice não diz quais quadros são; a linha usada parece um par.
- "nine color ramps", "six copies", "adds the scroll", "the four youngest ages ... aren't drawn", "632 logic frames": vêm do histórico, não conferi no código.
- "second room of the castle entrance": o índice diz NP3 sala 2; NP3 é a variante da entrada [CONFIRMAR o nome que o blog usa].
