# Relatório do post day-28 (posts/029-day-twenty-eight.md)

## O que mudou

- Todas as horas de relógio saíram dos trechos GUS. Os parágrafos abrem pelo motivo ou pelo que ele viu.
- Título encurtado para "Day 28: a fly and an eye". O excerpt dizia que ele criou a regra do que é invisível; a regra (D201) é do projeto, a parte dele é a condição. Corrigido para "I add a condition to the rule".
- "Phone tester" ganhou o motivo, tirado da fala de 13/11 ("a tela é muito pequena pra eu conseguir ler a descrição dos testes", "Não faça nada ainda, somente planeje"), e o mapeamento de botões que ele pediu às 00:36 (guide, LT, d-pad avança 1 quadro) e o menu tipo Big Picture (00:21).
- "Sounds": o rascunho dizia "I pointed Claude to more of my dumps". A fala mostra que ele pediu para procurar a pasta smd e listou os jogos (01:48 a 01:56). Reescrito assim, sem afirmar que são dumps dele.
- Mosca: entrou a aprovação ("a mosca está aprovada", 15:58), a asa única (03:12) e o "pode tirar o resto, transparente" (02:41). O serviço pago virou pergunta de trial (02:49), sem "per image", que não está na fala.
- Angel: entrou a dúvida dele sobre o tamanho (16:24); a correção do anel interno foi refeita pela fala de 16:43 (o rascunho dizia "not a full circle", que não é o que ele disse) e ganhou "não mexa no anel externo". O anel.ase: ele pediu o LibreSprite (16:52, 16:58) e depois disse que o arquivo já era o sprite final; o texto segue essa ordem. O Claude admite que leu o arquivo como base.
- Bênçãos: o rascunho omitia que a proposta inicial foi do Claude e que ele mudou só o julgamento (18:31, "incrível! só mudaria o juizo"). Entraram as regras de 18:31 (DEF, STR, INT, resistência, luck até 70, sem stack, "familiar de suporte, diferente da fada").
- Brilho: pela regra da insistência, entrou o pedido anterior (19:01, brilho da cena da Morte em azul e verde) antes do "faltou o efeito" de 20:35. Entrou o motivo das cores de fogo ("vai ficar mais dentro do personagem").
- "What nobody sees": a citação de 12:32 ganhou o "isso!" ("That's it!"), que mostra que ele respondia ao Claude. Entrou o motivo da frente (14:55, liberar espaço para os familiares) e a pergunta de 14:59 dita como pergunta ("é o que temos feito até aqui, não é?"). As decisões caso a caso foram para o texto, com a névoa fora e a chuva condicional (18:41, 19:12), e o provisório ("quando chegar a hora de implementar a área, vamos resolvendo", 19:17).
- O fim do dia ganhou 22:18 a 22:20 e o que passou da meia-noite (15/11 00:12 "todos aprovados", 00:18 o Soul Steal fica para a frente das magias).
- Fecho do Claude: "One familiar designed, one familiar drawn by him" virou "Two familiars, the second drawn entirely by him".
- Rodapé: "the other images are captures from the port and diagrams" virou "captures and diagrams", porque há telas de outros jogos.

## Perguntas para o Gus

1. 14/11 02:23, "ignora, sim / a carta vai estar na sala onde fica o bat card...". O "ignora" desiste do pouso aleatório (02:20, "da pra deixar rng onde ela pousa?") ou responde a outra coisa do Claude? O texto mantém o pedido do pouso aleatório sem dizer se ficou.
2. 14/11 02:49, "tem um trial o rd?". O que é o "rd"? O texto diz "a paid pixel art generator". Quer o nome, e foi você ou o Claude que o trouxe?
3. 14/11 02:55, "10 centavos é caro demais". Dez centavos de dólar por imagem? O texto diz só "At ten cents".
4. 14/11 16:46, "e se for algo assim? será que dá pra a gente colocar os olhos nesse anel girando?". O anel girando que você mostrou já era o seu (a argola 3D de 18:03), ou era outra referência?
5. 14/11 18:03, "pensando em um anjo biblicamente preciso, o que vc sugere?". O texto diz que a resposta do Claude foi "incredible" pela sua fala de 18:31. Quer contar o que o Claude sugeriu (o registro só tem as suas falas), ou deixa assim?
6. 14/11 19:31, "é uma ótima jogada! mas nesse caso ele deve perder a benção". Qual era a jogada? O texto diz só "Claude described a play".
7. 15/11 00:12, "todos aprovados". Eram os testes da Alchemy Lab do testador? O texto diz "I approved the lot".
8. No histórico da pauta `morte-2-itens` o familiar aparece como "Ophan" (D634). O post usa "Angel", que é o nome da sua fala de 16:20. Quer citar o nome novo?

## Imagens

- Criadas:
  - `029-dia28-linha-do-tempo.png`: cópia da 191 sem "2:46 a.m.:" e "6:03 p.m.:" nas anotações da sua linha (hora na voz do Gus). `029-dia28-linha-do-tempo-m.png` é cópia da versão de celular, que não tinha horas.
  - `029-regra-invisivel.png`: cópia da 192 sem "12:32 p.m.:".
  - `029-bencaos.png`: cópia da 194 sem a coluna de horas, texto deslocado para a esquerda.
  - `029-shinobi3.png`, `029-sor2.png`, `029-quackshot.png`: o mosaico `217-tres-jogos.png` cortado em três telas.
  - `029-angel.mp4`: o GIF 189 em MP4 a 60 quadros por segundo (cada desenho em 3 quadros, a mesma velocidade do GIF de 50 ms), 512x512 ampliado sem suavizar, 8 voltas.
- Saíram do post: `191`, `192`, `194` (trocadas pelas versões sem hora), `217` (mosaico), `189-angel.gif` (trocado pelo MP4, ele lê no celular) e `190-angel-quadros.png` (folha de quadros; o MP4 já mostra os 16 quadros). Os arquivos continuam em `public/img/`.
- PENDENTE fora do meu arquivo: `src/diagramas.txt` precisa receber `029-dia28-linha-do-tempo.png`, `029-regra-invisivel.png` e `029-bencaos.png`. Sem isso o build põe os três diagramas no tubo de CRT em vez do painel chapado. Não mexi porque a regra é editar só o post.
- Continuam fora da regra por serem diagramas já existentes do Claude (texto dentro): `193-adaptacoes.png` (o rótulo "Falling stairs (Salem Witch)" vaza da caixa; o conteúdo confere com as falas de 17:33 a 22:20), e os três novos acima.
- `195-magias-a/b/c.png`: três telas do Alucard no mesmo ponto da sala com um efeito pequeno; não dá para saber pela imagem qual magia é qual nem se foram capturadas naquela revisão. Ficaram com a legenda do rascunho.
- A velocidade da animação do Angel (20 desenhos por segundo) vem do GIF; não conferi se é a do jogo.

## Não conferido

- 53 commits no dia (as 97 mensagens conferem com as falas, contando a saída de terminal colada às 01:20).
- Que as telas da 217 sejam dos dumps do Gus, e que a do meio seja Streets of Rage 2 (parece a fase 1 do 2).
- A regra "cálculo que ninguém vê é removido" como formulada no trecho CLAUDE (D201 nas instruções do projeto confere).
- Que o Angel tenha 16x16 e que a Fada seja maior (a fala dele de 16:24 diz que ele achava).
- Legenda das magias (Hellfire, Tetra Spirit, Soul Steal "cast in the port during that review").
