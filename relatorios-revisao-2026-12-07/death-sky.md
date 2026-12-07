# Relatório: 033-death-sky ("The sky that spins")

## O que mudou

- Imagens: os APNGs 232 a 236 do rascunho e o GIF da ponte saíram. Entraram os MP4 individuais por estágio da revisão de 22/11 (60 quadros/s, 2x sem filtro, sem rótulo), cada um logo depois da frase que fala dele, com a data na legenda. O post termina com PS1 e port de hoje lado a lado (duas telas).
- Trechos GUS sem nenhuma hora de relógio ("at 7:15 p.m." saiu; a seção abre pelo motivo, a fala de 1/11 19:15 "queria ver se teria como fazer utilizando o hardware").
- Correções de fato contra as falas:
  - 23/10 13:54: a fala é "continuar com a sua sugestão do chip de rotação e escala do próprio mega cd.. porque não estamos usando ele ainda? isso não poderia estar sendo utilizado para os sprites com rotação?". O rascunho fazia parecer que o chip era ideia dele e que a pergunta era sobre a ponte. Agora diz que era sugestão do Claude e que a pergunta era sobre os sprites que giram.
  - O tremor da ponte foi pedido dele (21/10 22:48, "consegue tremer o sprite da ponte enquanto ela vai fechando?"), e não só aprovado. Corrigido no trecho CLAUDE. O mesmo trecho agora cita o "não" de 23/10 (inimigos com quadros girados no build, DR1, resumo do histórico).
  - Mega Turrican: "conseguem fazer rotação ou pelo menos simular", sem o "I'd seen" que o rascunho inventava.
  - A citação de 1/11 19:33 ganhou o fim da fala ("va pausando ao longo do caminho pra ir me mostrando como está ficando").
  - Em "Blue, not black" entrou o print do PS1 que ele mandou às 00:43 para conferir a posição, antes do print azul das 01:46.
  - 23:19, "está muito tremido nas bordas.. fica evidente demais! tem como melhorar?": ele pediu melhora; o rascunho dizia "we dropped it". Agora diz que ele pediu e a rolagem por linha saiu.
- Trecho CLAUDE "He approved it at 2:02 a.m." virou "that night". A hora não era o fato; os doze minutos ficam.
- Respostas 1 a 4 (20/11 16:45) já estavam quase literais nos trechos GUS. Mantidas, com um ajuste leve de redação na 2.

## Perguntas de intenção para o Gus

1. 23/10 13:54, "agora sugiro continuar com a sua sugestão do chip de rotação e escala do próprio mega cd..": que sugestão do Claude era essa? Antes disso, o registro só mostra o Claude dizendo não ao chip em 21/10 (D101). Se o Claude citou o chip como opção e descartou na mesma resposta, o texto "go ahead with its own suggestion" fica. Se não, como ele chegou ao chip?
2. 1/11 23:25, "vamos com 15 e pode prosseguir com a névoa": o texto diz que o Claude ofereceu 30 ou 15. O registro só mostra o commit de 30 por segundo (23:22) e a escolha dele. O 15 foi oferecido pelo Claude ou foi ideia dele?
3. 1/11 22:41, "https://plutiedev.com/rotating-sprites dá pra fazer uma variação disso ou é grande demais?": ele levou essa referência. Quer que entre no post? O que o Claude respondeu não está no registro.
4. Resposta 4 (20/11 16:45), "reparei que a versão de saturn também não gira 100% smooth": ele quer uma captura do redemoinho do Saturn no post? Seria a pendência de imagem já anotada em `morte-perguntas.md`. Hoje não há captura.

## Imagens

Trocadas ou criadas (todas em `public/img/`):
- `assets/mp4/ps1-redemoinho.mp4` -> `033-ceu-ps1.mp4` (substitui `232-ceu-ps1.png`; usado na abertura e no par final)
- `assets/mp4/md-2210-21h-ceu-parado.mp4` -> `033-ceu-2210-parado.mp4` (novo: o céu parado, depois da frase "standing still")
- `assets/mp4/md-0211-0402-redemoinho-azul-textura.mp4` -> `033-ceu-0211-azul-textura.mp4` (substitui `234-ceu-0102-azul-textura.png`)
- `assets/mp4/md-0211-0455-redemoinho-azul-vdp.mp4` -> `033-ceu-0211-azul-fundo.mp4` (substitui `235-ceu-0155-azul-vdp.png`)
- `assets/mp4/md-0211-0455-saida-branco.mp4` -> `033-ceu-0211-saida-branco.mp4` (substitui `236-ceu-saida-branco.png`). Conferido: vai até o branco com o redemoinho visível.
- `assets/mp4/md-hoje-redemoinho.mp4` -> `033-ceu-md-hoje.mp4` (substitui `233-ceu-md.png`, agora no par final)
- `033-ponte-2110.mp4` (novo, feito por mim): o `52-ponte-prologo.gif` do dia 4 a partir do quadro 84 (a ponte), sem a corrida na floresta e com as três linhas do HUD de depuração cortadas no alto (512x344), passado a MP4 de 60/s com os tempos do GIF. Substitui o GIF no post. Motivos: o GIF tinha números de depuração dentro do quadro e era quase todo floresta. A cadência de origem é a do GIF (60 ms por quadro), não 60 quadros reais.
- Reaproveitado: `47-rotacao-custo.png` (diagrama do Claude do dia 4, com a conta errada de 26 ms). Agora a legenda diz que a barra vermelha veio da conta errada.

Conferidas uma a uma, pelo quadro do meio e por quadros extraídos do MP4 da saída: mostram o que a legenda diz.

Ainda fora da regra:
- `033-ponte-2110.mp4` não é captura nova de 60 quadros. Se houver o disco de 21/10, vale recapturar.
- O par final mostra a cena com cenário e balões, não fundo preto. O efeito mora no cenário, então ficou assim.
- Os `232` a `236` continuam em `public/img/` (não apago arquivo). O post não usa mais.
- A seção "15 a second" não tem mídia: não existe disco nem captura dos estágios de 1/11 (linhas dobradas, 30/s, névoa). O m1102a (primeiro corte, 00:12) não compila.

## Afirmações que não consegui conferir

- "65 polygons" e "only goes away at the peak of the white flash" (resumo da decomp no histórico, sem fonte aberta aqui).
- "For the first two weeks the port showed that sky standing still": a primeira captura do céu parado é de 22/10. Não sei quando a cena entrou.
- Números da seção "15 a second" (256x128 não cabia, 256x64, um quarto por quadro, a cada 4 quadros) e "6.75 cycles", "27 cycles": vêm do histórico (resumo dos relatórios e da D171). Não abri os relatórios.
- "17% slower" (D695, resumo: gerações de ~240 para ~200) e os "three old bugs" de 19/11.
- Horas dos discos: o histórico dá 01:02 e 01:55 (Brasília) para e36a54da e bb5589dd; os nomes dos MP4 na revisão dizem 04h02 e 04h55. Provavelmente UTC contra Brasília. As legendas agora dizem "November 2" e "53 minutes later", o que vale nos dois casos.
- "approved it that night, ... main build twelve minutes later": 02:02 "aprovado", 02:14 soma a044ab61 (histórico).

## Pasta da pauta

`C:\SOTN CD\_claude\blog\pauta\morte-1-ceu-asic\`
