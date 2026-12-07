# Relatório: day-20 (posts/021-day-twenty.md, diário de 2026-11-06)

## O que mudou

- Todas as horas de relógio saíram dos trechos GUS; cada parágrafo abre pelo motivo ou pelo que ele viu.
- "The tester" ganhou o que faltava no rascunho: o pedido da ferramenta de testes na hora de dormir (02:11), o redesenho em fila de manhã (10:55), o toggle e os outros medidores (11:03) e o pedido de prévia e edição do HUD com o LibreSprite em camadas (15:21 a 15:23). Saiu o "It worked" (não está no registro) e o "first comment": às 11:58 ele conta que já tinha usado o comentário de verdade ("agua merman") antes do "ver comentario teste de comentario" das 12:04.
- "A narrower HUD": entrou o motivo do orbe (trocar os números grandes por líquido, 15:34), as camadas do moldura.ase (bolhas, metade, piscar no dano) e os GIFs pedidos (19:23). "I had redrawn the frame myself" virou "I narrowed it" (a fala é "estreitei bastante"). "I noticed the new HUD cost more" virou o pedido literal de otimizar de volta aos números anteriores.
- "The title": entraram os seis itens das 18:41, a troca do lilás pelo metálico ciano (19:24 e 19:30), o espelhamento da ponta do C (19:46) e a citação da lava (19:38) traduzida. Fim ajustado: "Or so I thought", porque às 00:39 e 00:40 de 7/11 ele achou que tinha perdido a edição (o dia 21 conta isso). Saiu a frase "That's the screen I wrote about in 'What AI can't do'", que eu não consigo garantir depois da perda.
- Dois trechos CLAUDE novos: a fila do testador como a versão que ficou (confere com a regra atual do projeto, testes do usuário vão para a fila do tools/live) e "The lilac lasted 49 minutes" (18:41 a 19:30). Fechamento com "Tomorrow" apontando para o dia 21.
- Excerpt reescrito sem "first real comment".

## Perguntas para o Gus

1. 2026-11-06 15:34, "estreitei bastante". O texto diz "So I narrowed it. A lot." Foi você que estreitou a moldura na arte, à mão, ou pediu ao Claude? O rascunho dizia que você tinha redesenhado a moldura.
2. 2026-11-06 11:58, "acabei de pedir uma correção em um cenário que salvei com o nome 'agua merman'". O texto trata isso como o primeiro uso real do comentário, antes do "teste de comentario" das 12:04. Confere? O que era a correção na água dos mermen?
3. 2026-11-06 16:10, "ele me deu isso tudo... fiz um outro aqui em outra plataforma também que achei bom". Qual foi a outra plataforma? Vale citar com nome?
4. 2026-11-06 23:56, "pronto, editado e salvo", e 2026-11-07 00:40, "estou com a impressão de que eu não salvei". A tela que aparece em "What AI can't do" (17-logo, 15-titulo) é a refeita depois da perda? Se for, dá para dizer isso aqui ou no dia 21.
5. 2026-11-06 11:12, "desculpe, estou jogando enquanto vc testa, atrapalhei?". Quer que o trecho CLAUDE responda a isso? Não achei no registro o que o Claude respondeu.

## Imagens

- `140-dia20-linha-do-tempo.png` trocada por `021-dia20-linha-do-tempo.png` (e `-m`), refeita com o mesmo gerador e os mesmos horários de `src/ilus_dia20.py`. Na antiga as notas de 12:04 e 18:41 se sobrepunham e as setas apontavam para a hora errada; a nota de 12:04 também dizia "first time", o que a fala das 11:58 desmente. Não mexi em `src/ilus_dia20.py` nem em `src/diagramas.txt` (gerado por script à parte, com o registro de diagramas desviado para /tmp). Se a soma quiser, o `ilus_dia20.py` pode passar a gerar o 021 com as notas `("12:04","12:04 p.m.: \"see comment\"","r"), ("18:41","6:41 p.m.: Bloodlines","l"), ("15:34","3:34 p.m.: I narrowed the HUD","l")`.
- `139-hud-moldura.png` (duas peças costuradas lado a lado) separada em `021-hud-referencia.png` e `021-hud-moldura.png`, mesma escala, mesmo fundo, mesma largura (540 px).
- `135-live-editor.png` continua, mas é a mesma imagem do dia 19. O log embaixo da tela mostra 02:41 de 6/11, então a legenda passou de "that morning" para "early hours of November 6", e diz que as colunas ainda não têm nome. Melhor seria uma captura do testador com os nomes nas colunas ou com a fila de testes; não procurei nas pautas (não há pasta de pauta para o live-editor de 6/11).
- `138-bloodlines-x-titulo-a/b.png` continuam; conferidas (Bloodlines com a faixa vermelha e a lava; título do port com letreiro metálico ciano). A legenda da "a" passou de "from the cartridge" para "from the ROM", que é o que a fala diz. A "b" é a tela de hoje, com "2026 ADAPTATION BY PAGAN.", que é de 7/11; a legenda diz "as it is today".
- `17-logo.png` saiu: é um recorte ampliado da mesma tela da 138-b, já publicado no "What AI can't do", e mostra o estado final, não o de 6/11.
- Todas as imagens novas são PNG estáticos; nada de vídeo neste post.

## Não conferido

- "82 commits" e as horas dos commits na linha do tempo (vêm do `ilus_dia20.py`, não tenho o git do port aqui).
- "55 messages": o arquivo de falas tem 59 entradas; entre elas há um resumo do Claude colado (00:13), dois prompts colados (00:16, 01:52) e um "testes feitos" duplicado. O número 55 bate com a lista do gerador, que inclui os colados.
- Que a 139 (agora 021-hud-*) são os arquivos do HUD "daquele dia" e a escala de cinco vezes.
- O relato do dia 19 de que só um HUD mais estreito resolveria um problema restante (tirado do post 020, não das falas de 6/11).
- Rodapé mantido como no rascunho (igual ao do dia 5 sem a frase "The screenshots and GIFs come from rebuilding...", que aqui não se aplica: as telas são do testador, da ROM do Bloodlines e dos arquivos do HUD).
