# Relatório day-17 (posts/018-day-seventeen.md, diário de 2026-11-03)

## O que mudou

- Todas as horas de relógio saíram dos trechos GUS; os parágrafos abrem pelo motivo ou pelo teste.
- Erro de fato corrigido: o rascunho dizia que às 01:28 ele deu a noite ao chat de assembly. A ordem de "trabalhe sozinho até as 10h" foi no chat motor-objetos (o "enemy chat"); o chat "Reescrever jogo em assembly" só tem a frase de abertura (01:15). O resumo leigo das 11:22 também é do motor-objetos.
- Saiu a frase do warg limitado a 8 cores: foi dita no chat cores-entrance (13:57), sobre paleta, e o rascunho a punha como causa da lentidão do Diplocephalus.
- "The day before" do pulo de quadro virou "Two days earlier": a preocupação é de 01/11 15:23, e no mesmo dia (22:52) ele disse que preferia 30 Hz. Entraram a preferência anterior e o teste do piloto de 02/11 (regra da insistência / conversa anterior).
- A frase de abertura ("Some days the most important thing...") passou para a voz do Claude: o registro não mostra esse pensamento do Gus.
- Entraram, das falas: a colagem das instruções às 11:25; o pedido repetido depois da meia-noite (04/11 00:07, "me explique sempre assim daqui pra frente"); a pergunta sobre os arbustos (13:55); o pedido de 02/11 20:21 sobre menos entidades; o resultado do teste das pernas em dupla e a pergunta sobre Alien Soldier (17:51); as pernas ocultas também juntadas e a "licença poética" (14:00); uma seção curta com os testes de cor da Castle Entrance (14:08, 14:24, 19:40).
- Trechos CLAUDE refeitos para responder aos vizinhos; uma provocação ("Almost thirteen hours between the first time and the second") e a admissão do erro dos ombros/gola sem desculpa.
- Mensagens: 45, não 44 (17:51 tem duas falas, em chats diferentes). Excerpt atualizado.

## Perguntas para o Gus

1. 03/11 01:15, chat "Reescrever jogo em assembly", fala única: "Sobre reescrever o jogo em assembly." O que você queria desse chat naquela noite? Ficou uma nota [[Gus, ...]] no texto.
2. 03/11 14:29, "vamos com o pulo para padrão de jogo". Em 01/11 22:52 você tinha dito "entre 30 ou pulo, prefiro 30 pq o olho acostuma de uma vez!". O que fez você trocar? Foi o "trabalho de pente fino" que você viu no teste de 02/11 12:53? O texto hoje não dá motivo.
3. 03/11 13:57, "eu lembro que em alguma decisão anterior o warg ficou limitado a 8 cores justamente por causa desse problema" (chat cores-entrance). Qual era "esse problema"? Se for a lentidão/sprites, a frase pode voltar na seção das pernas; se for paleta, cabe na seção "Test tables".
4. 03/11 22:20, "o terceiro está faltando parte dos ombros e gola!". O terceiro de quê (terceiro quadro do lote 30 a 66, terceira sequência)? O texto diz só "in one of them".

## Imagens

- Novas (geradas com as funções do `src/ilus.py`, por um script fora do repositório em `/home/claude/blogmat/tmp018/ilus018.py`, sem tocar no `diagramas.txt`):
  - `018-dia17-linha-do-tempo.png` e `-m.png`: refeita. A 127 tinha as três notas sobrepostas e ilegíveis; agora uma nota por linha, sem hora no texto das notas, e a linha diz "Gus's messages (45)".
  - `018-pernas.png`: igual à 129, sem a frase "My proposal..." dentro do quadro (em diagrama do Claude, o "My" lia como se a proposta fosse do Claude) e com "objects" no lugar de "entities". Autoria foi para a legenda.
  - `018-inimigo-no-fundo.png`: igual à 130, sem a frase com "8:51 p.m." e o "because the plane has one depth" (afirmação técnica imprecisa: o VDP tem prioridade por tile).
- Removida do post: `128-resposta-leiga.png` (mockup de chat com a fala dentro da imagem e a hora no título). A fala virou citação traduzida.
- Os arquivos 127 a 130 continuam em `public/img` (não apaguei nada), mas o post não os usa mais.
- Nenhuma captura do jogo no post. Material possível, se ele quiser: o teste das pernas em dupla do Diplocephalus (discos tmo1/tmo2) e os quadros sem capa 30 a 66. Não há pauta desse dia em `blogmat/pauta`.

## Não conferido

- "20 commits" (lista de horários no `src/ilus_dia17.py`; não tenho o git do port aqui).
- A regra do resumo leigo estar nas instruções "to this day": conferido contra as instruções atuais do projeto (seção "Como responder"); não sei em que data entrou.
- "Skipped frames are counted per thousand and reported, and the goal is none in normal play": conferido contra as instruções atuais (D185, item 8 do orçamento), não contra o código.
- O que a opção 3 do Diplocephalus era exatamente (o texto só diz "option 3" e "push it to the background").
