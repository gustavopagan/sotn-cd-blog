# Relatório: posts/114-screens.md (slug screens)

## O que foi feito

Post novo, `status: draft`, frontmatter no formato do 041 (kicker "Screens", badge "SC"). Um post só com as duas telas: a caixa de notificação (seções The box, Gradients, His frame, Index 6, Phase checker, Beating on X, Side by side) e o Now Loading (Now Loading, A toy, Smoother, The anchor, A demo ROM). Trechos GUS tirados das falas literais dos dois `historico.md`, sem hora de relógio; trechos CLAUDE com a técnica, as medidas e os erros registrados (cor do índice 6 no mockup, buraco de 3 quadros na segunda fase, referência C que saiu da conferência, conferência C contra assembly no disco de teste, teto de 2 KB do módulo, bit 7 invertido do Y). O vídeo "lenta e olho" entra sem texto dentro e a explicação vai na legenda, como ele pediu ("pode tirar as legendas, vou escrever no post"). Rodapé igual ao do dia 5. Nada rodado no build, nada commitado.

## Perguntas de intenção para o Gus

1. 26/11 03:26, "moldura salva / vamos com xadrez fase transparente/cor e moldura nova". O registro não diz o que você mudou ao redesenhar a moldura no LibreSprite nem por quê. O que você corrigiu? (marcado no texto com `[[Gus, ...]]` em "His frame")
2. 25/11 21:26, "fiz os testes! está bom..". A primeira versão (xadrez cor e preto) saiu de uma prévia com liso, xadrez e 75%, e o histórico só diz "escolhido o xadrez". Quem escolheu o xadrez, você ou o Claude? O texto hoje só diz "The first version had a checkerboard of color and black".
3. 26/11 00:53, "ficou com excesso de preto, eu acho..". O excesso de preto era na moldura convertida do PS1 (antes do seu redesenho) ou já na sua versão? O texto põe a fala logo depois das camadas do .ase.
4. 26/11 02:50, "e se o fundo piscar em preto/cor alternando em 30hz? me mostre um mp4". O que te levou a pensar no pisca a 30 Hz (o pisca de outro jogo, o Saturn, a transparência do PS1)? O texto só diz que você perguntou.
5. 26/11 15:37, "parece que tá dando um batimento no vídeo". O vídeo era para um post seu no X? O texto diz "On X, the video looked like it was beating".
6. TE2-4b (só no resumo do chat, sem fala literal): "de uma olhada como é no orignal". De quem foi a ideia da onda no direcional na tela de carregamento, e por que você quis brincar com essa tela? (marcado no texto)
7. 27/11 17:13, "vamos fazer diferente.. essa rom tem vários efeitos diversos de teste..". O post deve nomear a demo (o histórico dá o título e o ano, 2007) e os autores, com link? De onde veio a ROM? Hoje o texto diz só "a ROM with a bunch of test effects". (marcado no texto)
8. 27/11 17:16, "me surpreenda com 3 efeitos novos e malucos (dá pra brincar com o mesmo que constroi a chuva, por exemplo)". Algum dos três novos usa de fato o que constrói a chuva? O registro não diz; o texto não afirma.

## Imagens e vídeos (todos novos em public/img, prefixo 114)

Origem: `C:\SOTN CD\_claude\blog\pauta\<pasta>\assets\`. APNG convertidos para MP4 a 60 quadros por segundo (ampliação NEAREST), recortes sem texto.

- notificacoes `antes_depois_ps1_dm11_novo.png` (costura de 4 telas) -> `114-notif-ps1.png` (tela 1) e `114-notif-port-antes.png` (tela 2)
- notificacoes `mcd_item_turkey_f1930.png` -> `114-notif-xadrez-preto-jogo.png` (recorte da caixa, 2x)
- notificacoes `mcd_item_turkey_gradacao_f1930.png` -> `114-notif-gradacao.png` (recorte da caixa, 2x)
- notificacoes `mcd_fundo_liso_final.png` -> `114-notif-liso.png` (só a caixa do item)
- notificacoes `moldura_ase_camadas.png` -> `114-notif-moldura-ps1.png` e `114-notif-moldura-port.png` (duas camadas, 2x)
- notificacoes `mockup_indice6.png` -> `114-notif-indice6-mockup.png` (linha da versão 1, sem o rótulo)
- notificacoes `indice6_jogo.png` -> `114-notif-indice6-jogo.png`; `cinza11_jogo.png` -> `114-notif-cinza11-jogo.png` (só a caixa do item)
- notificacoes `mockup_xadrez_transparente.mp4` -> `114-notif-mockup-preto.mp4` e `114-notif-mockup-transparente.mp4` (recortes sem o rótulo, 2x)
- notificacoes `xadrez_fase_item_60fps.png` (APNG) -> `114-notif-xadrez-jogo.mp4`
- notificacoes `notificacoes_lenta_e_olho.mp4` (duas faixas empilhadas) -> `114-notif-lenta.mp4` (faixa de cima) e `114-notif-olho.mp4` (faixa de baixo)
- notificacoes `zoom_ps1_contra_mcd.png` (costura) -> `114-notif-final-ps1.png` (caixa do PS1)
- notificacoes `caixa_item_azul.png` (APNG) -> `114-notif-final-mcd.mp4` (repetido 5 vezes)
- now-loading `now-loading-te3-sala23-teleporte.png` -> `114-loading-teleporte.mp4`
- now-loading `now-loading-onda-direcional.png` -> `114-loading-onda.mp4`
- now-loading `now-loading-onda-sentido.png` -> `114-loading-onda-sentido.mp4`
- now-loading `now-loading-esticar.png` -> `114-loading-esticar.mp4`
- now-loading `now-loading-suave.png` -> `114-loading-suave.mp4`
- now-loading `now-loading-onda-presa-base.png` -> `114-loading-onda-base.mp4`
- now-loading `now-loading-efeitos-novos.png` -> `114-loading-efeitos-novos.mp4`

Fora da regra ou faltando:
- PS1 contra Mega CD das notificações: a caixa do PS1 veio do comentário dele no testador, em outra sala e com o Alucard em outro ponto; não há captura do PS1 no mesmo lugar. A do Mega CD é vídeo e a do PS1 é imagem parada.
- Now Loading sem PS1 no fim: não há captura da tela de carregamento do PS1 na pauta (nota `[[Gus, ...]]` no fim do post).
- A versão final de 10 efeitos só existe como folha de quadros (`now-loading-10-efeitos-folha.png`), sem rótulo por linha; não usei. Falta um MP4 do disco `te3-carrega11` com os 10 efeitos, um por arquivo.
- Não usei os mockups de gradação em linhas, de xadrez de 4 linhas e de espaçamento, nem o `mockup_pisca_30hz.mp4`: todos são costuras com rótulo dentro. O texto cita os pedidos sem imagem.
- A moldura redesenhada por ele não tem imagem própria; ela só aparece dentro das capturas finais.

## Afirmações que não consegui conferir

- "transparency in a sprite is color 0" e que a caixa é desenhada com sprites (inferido dos cortes por linha; o histórico não diz).
- Bytes do principal no Now Loading: o histórico diz "terminou com mais espaço livre do que antes da frente (508 contra 616 na principal, 84 na versão anterior)", o que é contraditório (508 é menos que 616). O texto diz só "de 84 para 508".
- Se o B-960 (cortes de 4,4 para 7,2 por 1.000) foi fechado depois; o texto diz que ficou aberto como tarefa própria.
- "Three rounds of mockups in about ten minutes" (21:52 a 22:03) é provocação do Claude contada a partir das horas do histórico.
- A sala 23 da NO3 é a entrada do castelo e o destino é a NZ0 (Alchemy Laboratory), pelo histórico; não conferi a sala no jogo.
