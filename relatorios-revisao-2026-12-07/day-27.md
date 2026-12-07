# day-27 (028, 2026-11-13): relatório da revisão

## O que mudou

- Tirei todas as horas de relógio dos trechos GUS. Cada parágrafo abre pelo motivo ou pelo que ele viu. Sobraram duas horas, ambas fora da voz dele: a legenda da linha do tempo (8:24, hora do retorno dele) e o trecho CLAUDE final (soma às 18:52).
- Abertura: o rascunho dizia só "os gigantes estavam somando". A fala das 00:02 diz que a frente "poses inimigos" terminou Blade e Gurkha; o texto agora nomeia os dois. Entrou também o "revise o trabalho desse chat" das 00:10.
- "The spike": o comentário do testador ("What was that spike?...") estava na voz do Gus, mas não aparece em nenhuma fala de 12/11 nem de 13/11. Passei o trecho para a voz do Claude, que é quem leu o arquivo do comentário.
- "I asked the obvious question" saiu (pensamento dele que o registro não mostra). Ficou só o pedido literal: não mexer em nada, só responder.
- "What's still missing" virou "Still missing" e passou a dizer "on my mind" (a fala é "o que está na minha cabeça"). Entraram os itens da opção 1 como ele listou (familiares, magias, efeitos, armas e escudos).
- Capa: entraram o RTX 3080 e o "me disseram que quanto menor a resolução, mais barato", ditos na fala dele. "On November 4" virou "back in early November": a data é a do relatório que ele citou, não necessariamente a da tentativa. Na história do LS100, o "My doubt was wrong" virou "I was wrong" logo depois de ele pedir o original.
- Vídeo: o título "Video without bleed" virou "Wine, not blood". Entraram a fuga do character sheet (16:38) e o sumiço do Drácula quando o vidro quebrou (17:20). O "plain wine" ganhou o "não deu certo" da fala das 17:17.
- Celular: o título "Phone, properly" virou "Tests on the phone". O "nothing built yet" virou "for now only a plan, nothing built".
- Trecho CLAUDE final: acrescentei uma frase que puxa o dia 28 (ele já testava pelo celular às 00:13 de 14/11).

## Perguntas para o Gus

1. 13/11 13:05, "não foi de propósito / os ornamentos saem, são uma gola da capa e uma corrente...". O que não foi de propósito? Foi o Claude que perguntou se você tinha tirado os ornamentos de propósito no arquivo do LibreSprite, ou outra coisa? Tirei a frase do texto até você responder.
2. Comentário no testador, "What was that spike? It was quite noticeable in the game." Essa frase não está nas falas de 12/11 nem de 13/11, deve ter vindo direto do arquivo do comentário. A tradução está fiel ao que você escreveu? E foi na noite de 12/11?
3. 13/11 01:20, "ja tentei a remoção da capa com script, não deu certo.. (ver frente capa)". A tentativa foi em 4/11, como diz o nome do relatório (`capas-b120-build-final-2026-11-04.md`), ou começou antes?

## Imagens

- `181-gola.png` era um mosaico de 8 quadros × 4 versões, com os rótulos LS69 a LS201 escritos dentro. Recortei dois quadros em telas individuais (ampliadas 2x com NEAREST e o rótulo pintado com o fundo). Viraram dois grupos de 4:
  - `181-gola.png` (LS72, 4 painéis da primeira linha, à direita) -> `028-gola-ls72-1-original.png`, `028-gola-ls72-2-sem-capa.png`, `028-gola-ls72-3-mascara.png`, `028-gola-ls72-4-gola-dourada.png`
  - `181-gola.png` (LS120, 4 painéis da terceira linha, à direita) -> `028-gola-ls120-1-original.png` ... `-4-gola-dourada.png`
  O `181-gola.png` continua na pasta e não é mais usado pelo post.
- `182-ls100-a/b/c`: conferidas. A legenda dizia só "o original primeiro". A do meio é o original escurecido com os pixels dourados acesos, e agora a legenda diz isso. Conferir se a pipeline gerou a do meio com essa intenção.
- `187-dia27-linha-do-tempo.png`: a legenda dizia "while Gus slept", e o registro não mostra isso (ele esteve no chat da capa até 01:47). Agora diz quando ele voltou.
- `183-pico`, `184-dois-caminhos`, `186-storyboard`, `188-pulados-manha` e `150-moonlight` são diagramas que já existiam. Ficaram como estavam. O `186-storyboard` e o `150-moonlight` são mockups quase vazios: o post fica melhor com um quadro do vídeo do prólogo, se o Gus quiser mostrar um. O `183-pico` e o `184-dois-caminhos` têm título e texto na voz do Gus ("I asked about", "My question at 8:53 a.m.") e uma hora de relógio dentro da imagem. São diagramas antigos, então ficaram, mas vale refazer sem a hora.

## Afirmações não conferidas (código e medidas, mantidas como estavam)

- Morte do Bloody Zombie: cerca de 18 entidades de sangue e 20 peças de desenho, lógica a 184% por 25 quadros. As faíscas de golpe também foram removidas.
- Prateleira de desenhos dos inimigos em anel, canto próprio para os wargs. Ordem de desenho, posição do HUD e busca de pose deixaram de ser recalculadas a cada quadro.
- Colisão do Alucard no recuo: 4 verificações por quadro, cerca de 40% da lógica. Foram 178 comparações quadro a quadro iguais.
- 13 salas da Entrance, 76.000 quadros. Quadros pulados por 1.000 caíram de 19,3 para 2,2, o desenho de 979 para 11 e a lógica de 508 para 64. Na véspera, foram de 17 para 13,7 em 10 salas.
- 66 commits. A soma às 18:52. As 59 mensagens batem com a contagem das falas de 13/11, que inclui o prompt de soma colado às 17:50.
