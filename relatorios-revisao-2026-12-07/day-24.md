# Relatório: day-24 (posts/025-day-twenty-four.md, diário de 2026-11-10)

## O que mudou

- Saiu toda hora de relógio dos trechos GUS (eram umas 20). Os parágrafos abrem pelo motivo ou pelo que ele viu. Nos trechos CLAUDE ficaram só durações ("Nine minutes later", "An hour later") e a hora da legenda da linha do tempo.
- Tirado o que o registro não mostra como pensamento dele: "I woke up", "something I'd been wondering", "a detail I didn't want lost", "the other nine chats" (eram nove abertos, não nove além deste), e a conclusão "Which makes them no cheaper" (foi para a voz do Claude).
- CD-DA: o rascunho dizia que a opção tinha sido "removida" no dia anterior. Pelo registro, ele decidiu retirá-la em 9/11 20:38 ("vamos retirá-lo"), e em 10/11 a soma ainda esperava na fila. Corrigido. A conversa das falas agora segue a ordem real: o Claude disse que o CD-DA fica para as falas da Morte, ele perguntou se valia para os diálogos em geral, depois veio o receio da sincronia e a sugestão. Entrou o provisório do dia seguinte (11/11 22:48, "vamos deixar isso pendente por enquanto, não é urgente").
- Prompt "continue": o trecho CLAUDE agora diz o fato (o prompt começava com "continue") e só afirma que pelo menos um chat voltou a buildar (a ferramentas2, que aparece na fala colada às 15:40).
- Gigantes: "a change he asked for" sobre o movimento mais travado era pedido aumentado. Ele pediu sprites unificados e ciclo fixo; segurar as poses foi escolha do Claude, e o texto agora diz isso.
- Entrou a fala do disco de 5 TB (17:47) no trecho do C:. Saiu a frase solta sobre o dither do menu (16:47), que não tinha ligação com a seção.
- Na seção dos sons, entrou o pedido das capturas em áudio para ouvir (17:23) e um trecho CLAUDE curto em resposta a "parecem samples também".

## Perguntas de intenção para o Gus

1. (pergunta antiga, ainda sem resposta) 10/11, 11:38: "nossa, to reparando que a gente perde muito tempo esperando builds ficarem prontas! como esses testes eram feitos na época lá em 1997?" O que você tinha em mente com a pergunta? Era curiosidade sobre como a Konami testava (kit de desenvolvimento, gravar CD a cada teste), ou já desconfiava que dava para testar sem refazer tudo? E o que você lembra da resposta do Claude? O registro só tem a sua fala seguinte (11:41), e o post não conta o que foi respondido sobre 1997.
2. 10/11, 17:47: "eu tenho um disco de 5tb vazio na maquina, podiamos estar rodando isso nele". O E: para onde você exportou o Linux é esse disco de 5 TB? Se for, o post pode dizer que o WSL foi morar nele (hoje o texto não afirma isso). E a frase está como piada seca; era isso ou era uma sugestão séria?
3. 10/11, 17:52: "esses efeitos do bloodlines parecem samples também". Você notou isso pelo ouvido (som de gravação, não de FM)? O texto hoje só diz "After listening, I noticed something".

## Imagens

- Trocada: `164-gurkha-poses.png` era folha de 12 quadros (contra a regra). Recortada em três telas individuais, ampliadas com NEAREST: `public/img/025-gurkha-pose-a.png` (parado com a espada à frente, linha 1 coluna 1 da folha), `025-gurkha-pose-b.png` (linha 1 coluna 5) e `025-gurkha-pose-c.png` (passo largo com a espada atrás, linha 2 coluna 2). O arquivo 164 não foi apagado. Se o Gus preferir, o certo seria um MP4 do ciclo a 60 quadros por segundo, que não existe na nuvem.
- Conferidas e mantidas: 161 (linha do tempo; os rótulos internos "my messages" e "11:38 a.m." são de diagrama do Claude, que o brief deixa ficar), 162, 163, 165, 166, 167 (diagramas e mockup do Claude), 79-bloodlines-a e b (título e fase 1 de Bloodlines, compatíveis com a legenda genérica).
- Fora da regra: `172-rondo.png` tem um círculo magenta desenhado sobre o Richter (marcação do testador, ao que parece). Não é texto, mas é anotação dentro do quadro. Não encontrei uma versão limpa na nuvem; a pauta no computador do Gus não foi acessada.

## Afirmações que não consegui conferir

- 343 builds da fila com sala inicial definida assim; 4 a 9 minutos por build do zero (o diagrama 162 diz 240 a 540 s); "under a second" para mudar a sala de um disco pronto (a instrução colada às 14:24 fala em ~3 s para refazer INICIO.BIN e ISO na mesma pasta, e não dá tempo para o `inicio.py muda`); arquivo de um setor lido no boot.
- Conversores de formato passando a compartilhar caches entre pastas.
- A página da fila atualiza a cada poucos segundos (o diagrama diz 3 s) e a barra de progresso compara com builds parecidas.
- Blade e Gurkha dividirem uma sala na versão posterior da Castle Entrance; a proposta do Claude de mostrar um gigante por vez (a fala do Claude não está no registro, só a resposta dele); os dois gigantes em ciclo fixo "an hour later"; a descrição da animação do PS1 (poses-chave interpoladas) e do port.
- "Then they cost the same kind of memory ours do" (trecho CLAUDE novo sobre samples, raciocínio geral, não medido).
- 79 commits; o commit das 5:31. As 121 mensagens batem com as falas com hora em `falas/2026-11-10.md`.
- "a capture of Bloodlines from Gus's own cartridge dump" e "saved in the tester a day later" no rodapé e na legenda do Rondo.
