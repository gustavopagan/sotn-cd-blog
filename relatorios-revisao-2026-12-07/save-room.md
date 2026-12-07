# Relatório: save-room (posts/111-save-room.md)

## O que foi feito

- Post novo, `status: draft`, frontmatter no formato do 041 (título "A coffin on film", kicker "Save room", badge "SV", slug save-room).
- Um post só, juntando as três pautas (caixao-filme, dialogo-save, save-cartucho). Seções: Why a movie, The room first, Edges behind him, The crystal, The explosion, The dialog boxes, Two memories, A golden coffin, Twice the pictures, Continue, Side by side.
- Tamanho: ~2.850 palavras, acima do maior post atual (dia 3, ~2.440). Não reparti; cortei o TCF10 (três defeitos do cristal e a parada de 17 quadros) e o Data select de verdade (D1252). Se o Gus achar longo, o ponto natural de corte é antes de "## The dialog boxes": parte 1 o filme (por que, sala, arestas, cristal, explosão, Continue, ritmo), parte 2 caixas, memórias e caixão dourado.
- Trechos GUS montados das respostas literais do `perguntas.md` (1, 2, 4 e 5 quase literais) e das falas do `historico.md`, sem hora de relógio. Space Bruce não citado; nada do Pigsy; o caixão 3D antigo aparece só como "the way it was, it looked really bad", da fala de 23/11, sem descrição nem imagem.
- Os trechos GUS da seção "Two memories" vêm do resumo do histórico da save-cartucho, não de fala literal.

## Perguntas de intenção para o Gus

1. 2026-11-23 15:32, "quero fazer o caixão funcionar, nem que ele não seja feito com 3d de fato.." e resposta de 2026-12-02 22:36, "Tenho pensando nas caracteristicas proiminentes do Mega CD...". O histórico mostra que o filme foi proposta do Claude; o post diz que você aceitou porque já pensava no FMV como recurso do Mega CD. Está certo assim, ou a ideia do filme já era sua antes da proposta?
2. 2026-11-24 00:56, "a parte central onde aparece o indice 15, tente usar pontilhado pra mesclar melhor". O post diz "where index 15 showed up". Quer explicar o que era o índice 15 (a cor mais clara da faixa de luz?) ou deixar assim?
3. 2026-11-24 00:59, "salve esse editor de cenários como uma ferramenta padrão... o nome é esse mesmo". Quer que o post dê o nome do editor?
4. 2026-11-27 (dialogo-save) e o arquivo `mockup_usuario_placa_save.png`: a legenda diz "Gus's mockup". O mockup com a placa "Save" foi seu? E o "Mockup" da comparação com o jogo (Select the slot com os ícones) também?
5. Resposta de 2026-12-03 00:20 sobre liberar a memória do Alucard durante o save: "como estavamos com a memória apertada...". Ela entrou literal no trecho GUS, mas o registro não diz se a ideia foi usada no código. Foi? Se foi, o trecho CLAUDE ganha uma frase.
6. 2026-11-30 23:37, "o que precisa ser feito, de fato, é uma revisão do funcionamento do menu inicial... os menus precisam funcionar e influenciar de fato nas memórias". Tirei essa parte (File select, cópia, apagar) para o post não crescer. Quer de volta aqui, ou num post do menu?
7. 2026-11-30 15:09, o evento do HP baixo no caixão 2D da Castle Keep ("let me sleep" e as três batidas). Ficou fora porque o tema era o filme, o diálogo e o cartucho. Quer uma seção aqui ou um post próprio?
8. 2026-11-25 21:28, "boa ideia, foi o que o space bruce sugeriu.. fazer a explosão em sprites". Não citei (a explosão acabou no plano, não em sprites). Quer a menção?

## Imagens e vídeos (todos novos, prefixo `111-sv-`; já existia `111-premios-claude.png`, por isso o `-sv-`)

Recortados de folhas e vídeos lado a lado (uma tela por arquivo, sem rótulo dentro):
- `caixao-filme/assets/ps1_seis_momentos_3x.png` -> `111-sv-ps1-cristal.png` (painel 1) e `111-sv-ps1-caixao.png` (painel 4)
- `caixao-filme/assets/sala_save_no_build_antes_depois_np3.png` -> `111-sv-sala-antes.png`, `111-sv-sala-depois.png`
- `caixao-filme/assets/erro-ps1-caixao-normal-x-dourado.png` -> `111-sv-ps1-caixao-normal.png`, `111-sv-ps1-caixao-dourado.png` (q345, 2x)
- `caixao-filme/assets/menu_b1007_vs_mockup.png` -> `111-sv-mockup-slot.png`, `111-sv-jogo-slot.png`, `111-sv-yesno-antes.png` (b1006), `111-sv-yesno-depois.png` (b1007)
- `caixao-filme/assets/tcf28_caixao_some_com_caixa_cartucho.png` -> `111-sv-tcf28-caixao.png`, `111-sv-tcf28-sem-caixao.png` (painéis 11 e 12, 2x)
- `caixao-filme/assets/save-normal-ps1-x-10fps-x-20fps.mp4` -> `111-sv-salvar-ps1.mp4`, `111-sv-salvar-10fps.mp4` (b1017), `111-sv-salvar-20fps.mp4` (b1018, D1254)
- `caixao-filme/assets/erro-sequencia-ps1-x-port.mp4` -> `111-sv-erro-ps1.mp4`, `111-sv-erro-port.mp4`
- `caixao-filme/assets/continue-ps1-x-port-b1021.mp4` -> `111-sv-continue-ps1.mp4`, `111-sv-continue-port.mp4`
- `caixao-filme/assets/d1132_sequencia_final_memoria_interna.apng` -> `111-sv-sequencia-final.mp4` (800 quadros, 60 por segundo, 2x)
- `save-cartucho/assets/mockup_tsc1_gpgx.png` -> `111-sv-cartucho-escolhido.png` (painel "cartucho escolhido", recorte de 220 linhas)

Copiados sem mudança (ou ampliados 2x com NEAREST):
- `dialogo-save/assets/hoje_save_game_no_aviso.png` -> `111-sv-dialogo-antigo.png`
- `dialogo-save/assets/mockup_usuario_placa_save.png` -> `111-sv-mockup-placa.png`
- `save-cartucho/assets/tsc3_cartucho_data_saved.png` -> `111-sv-cartucho-data-saved.png`
- `save-cartucho/assets/tsc3_sem_cartucho_memory_not_found.png` -> `111-sv-sem-cartucho.png`

Fora da regra ou a conferir:
- Os vídeos do PS1 vêm com as faixas pretas de cima (tela de 240 linhas); o Mega CD tem 224. Não cortei para não perder o HUD.
- O vídeo final lado a lado usa o port de 2 de dezembro (b1018), não o último disco (b1028, depois do B-925). A imagem é a mesma; o ritmo de quadros pulados não.
- No vídeo "salvar" o PS1 e o port estão alinhados no Sim, e o port chega ao "Data saved." antes do PS1. Vale conferir se isso incomoda no fim do post.
- As capturas do cartucho (28/11) ainda têm o caixão 2D na sala; a legenda diz isso.
- Não usei folhas de quadros, o editor de cenários (tem texto da interface na tela) nem as APNG grandes do cristal (11 a 16 MB). Se quiser o cristal parado com a batida, o `cristal_pulso_b982.apng` vira MP4.

## Afirmações que não consegui conferir (vêm do histórico, sem o código)

- 18 arestas; 10 a 12 atrás do Alucard; 60 de 66 quadros; até 52 px.
- Cristal na hora: sub a 145%, depois 7,6 imagens por segundo e sub p95 82%.
- Laço do cristal: 34 s, 3 voltas, 16 batidas, 683 imagens, 1,1 MB.
- Leitor: 60 setores por segundo contra 75 do drive; ~16 quadros de busca; ~22 quadros por parada; 217 de 808 quadros; 992 imagens; teto 96 e depois 88 tiles; 9,9 para 11,9 e 5,3 para 9,8 imagens por segundo.
- Pulados de 9 para 14 e depois 6,5 por 1.000; 182 tiles na abertura do menu em 4 quadros; ~300 células por imagem.
- Caixas: 12 sprites e 336 px, depois 9 e 184; corte de 55,5 para 0 por 1.000.
- Cartucho: "SOTNYAVE00"; 61 blocos livres; correção de +2 bytes no IPX.
- Se o filme final usa de fato as linhas pela metade (o truque do Sonic 3D Blast). O simulador usou; a D1254 no histórico fala só de uma imagem a cada 3 quadros e do teto de tiles. O post diz só que o simulador usou.
- "Between November 24 and December 2, the tests for this front reached number 44" (TCF1 em 24/11, TCF44 em 2/12; não conferi se todos os números foram desta frente).
