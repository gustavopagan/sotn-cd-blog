# Relatório: day-15 (posts/016-day-fifteen.md, dia 2026-11-01)

## O que mudou

- Título encurtado para "Day 15: Alucard without a cape"; excerpt refeito. Títulos de seção cabem no celular ("The title in 256", "30 or 60?").
- Todas as horas saíram dos trechos GUS e do trecho CLAUDE do mapa e da capa (nenhuma era o fato).
- Corrigidas atribuições trocadas no rascunho, conferidas nas falas:
  - "perfeito! melhorou pra caramba!" (12:02) era do menu inicial, não do brilho dos itens. O brilho foi aprovado com "ficou incrivel!! muito bom" (12:34).
  - "ficou INFINITAMENTE melhor!! essa é a técnica padrão" (14:44) era do modo sombra nos cenários (chat cores-entrance), não do HUD com dither. Virou seção própria, "Shadows on stone", com o arco do xadrez (13:56) até o pontilhado só nas transições do céu roxo (19:12, 19:14).
  - "boa, está funcionando muito bem" (19:00) era do mapa, não do Alucard sem capa.
  - "Three days earlier, only one save fit" era falso: o "apenas um save por enquanto" foi na mesma madrugada (02:40).
  - O fundo do menu é a parede com vinhas do menu de pausa (pedido de 01:49), não a parede do título.
  - "The glowing beam above relics" virou o feixe da cena da Morte que leva os itens do Alucard (01:40).
- Acrescentado o que o rascunho não tinha e o registro mostra: o pedido de prévias antes da build (01:57), a tela de load com progresso (02:40), a ressalva dele sobre não levar a descrição de margens ao pé da letra (11:51), o alinhamento dos glifos (12:02), a coluna do cartucho de expansão como placeholder (12:38), o fim real da cena para o HUD voltar (17:14), o mapa (8 s, carga linha a linha, rebarbas do modo sombra, dither sequencial), a dúvida da cor (16:52 e 17:15, com o "posso ter usado alguma cor do psx sem querer"), a regra dos pixels da capa e o pedido de quadros-chave (20:34, 20:49), e a decisão de tentar 30 quadros (15:18, 15:23, 22:52, 23:07, 23:28, com Ranger X, que é a referência que ele citou). O dia 16 continua daí (teste do 30 Hz e quadros 34 a 80), sem repetir.
- Seção "What didn't work" desfeita: cada item foi para a seção do seu assunto.
- Duas provocações do Claude: o xadrez que voltou à noite escolhido por ele, e "It didn't stay inside the lines" na regra da capa.

## Perguntas de intenção para o Gus

1. 2026-11-01 17:19, "travou de novo, testei nos dois.. seria bom se tivesse uma tela de debug nesse emulador". "Nos dois" eram dois emuladores, duas builds ou dois aparelhos? O texto diz "in both places I tried it".
2. 2026-11-01 18:56, "leve em consideração também o que cada parte da roupa é (como no modelo que estou me inspirando pra fazer)". Que modelo era esse? Vale citar no post, com link?
3. 2026-11-01 12:38, "a coluna da esquerda pode ter a mesma altura da referencia, mas apenas 3 slots.. a coluna da esquerda será para o cartucho de expansão de ram". A segunda "esquerda" era "direita"? A captura mostra o cartucho à direita, e o texto diz "the other column". E qual era a referência que você mandou?
4. 2026-11-01 19:36, "pode seguir, 8s é realmente inaceitavel pro gameplay, né?". O texto põe na voz do Claude que o mapa levava uns 8 segundos e que você concordou que era inaceitável. Está certo assim?
5. 2026-11-01 17:08, "eu editei os frames 1 e 19". Quer pôr no post uma imagem desses quadros (ou dos 19 a 25)? Deixei a nota `[[Gus, ...]]` no lugar.

## Imagens

- `121-dia15-linha-do-tempo.png` -> trocada por `016-dia15-linha-do-tempo.png` (e `-m.png`), gerada pelo mesmo `linha_do_tempo` com os mesmos dados de `src/ilus_dia15.py`. A antiga tinha as notas de 12:38 e 17:08 escritas uma em cima da outra. Na nova, a de 12:38 vai para a esquerda; as três notas são as mesmas. PENDENTE PARA A SOMA: acrescentar `016-dia15-linha-do-tempo.png` em `src/diagramas.txt` (não mexi no arquivo compartilhado; sem isso o build põe o diagrama em moldura de CRT).
- `118-tres-saves.png` (montagem de 4 telas com separadores magenta) -> recortada em `016-tres-saves-a.png` a `-d.png`, uma tela por arquivo, ampliada 2x com NEAREST. A montagem já vinha com escala não inteira (~1,17x de 256x224); a nitidez não é a do VDP.
- `120-sem-capa.png` saiu do post. É uma folha de quadros com texto dentro ("sem capa: realce do forro", "A 6/12 (hoje)...") e mostra opções de realce do forro da capa padrão (da escolha de 00:27 na variantes-capas), todas COM capa, não candidatos do Alucard sem capa como a legenda dizia. Não há pauta da frente alucard-sem-capa na nuvem; no lugar ficou a nota para o Gus.
- `116-*` e `117-*`: conferidas, uma tela por arquivo; legenda do 117 corrigida (parede com vinhas do menu de pausa). Não sei se a captura do 117-b é de antes ou depois do ajuste de margens.
- `119-mapa.png`: conferida, mas a legenda antiga dizia "modo sombra" e a imagem não mostra o fundo escurecido; a nova diz só que é o minimapa e que o retângulo branco é o marcador. Não sei se a captura é de antes ou depois do pedido de 14:09 (o retângulo cobre mais de uma célula, o que sugere antes).

## Não conferido

- "The PlayStation's title screen is 512 pixels wide" (a captura do PS1 tem 512x480, coerente).
- 177 commits e 113 mensagens: vêm de `src/ilus_dia15.py`. O arquivo de falas tem 119 entradas com hora, com repetições (14:06, 15:03, 16:50/16:51, 18:56/18:58).
- Que as telas de save foram "captured by Claude" e de que build são.
- "#6d4824 was my answer... the closest color to #7b4a18 among the Mega Drive's 512": a pergunta (16:52) e o uso da cor (17:15) estão nas falas, a resposta do Claude não. A conta bate com os níveis de 3 bits do VDP.
- "I pointed out a catch with that rule": deduzido do "é, pensei nisso" de 20:49.
- "Eight frames redrawn by hand" no fim: contagem de 1, 19 e 20 a 25, pelas falas de 17:08 e 18:56.
