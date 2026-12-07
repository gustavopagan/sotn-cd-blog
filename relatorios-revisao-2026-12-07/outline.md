# Relatório do post 043 (outline)

## O que mudou

- As 7 imagens costuradas (326 a 332) saíram. Entraram 20 MP4 individuais de `assets\estagios`, um por painel ou captura, em grupos de tela, cada grupo logo depois da frase que fala dele e com a data na legenda. Nenhum rótulo dentro do quadro.
- Horas de relógio tiradas dos trechos GUS ("At 1:07 p.m.", "At 5:16 p.m.") e do trecho CLAUDE "At 1:30 p.m. Gus chose B". A escolha da B virou fala dele ("Let's go with B."), já que a decisão muda a aparência do jogo. Ficou só a hora da soma (5:15 a.m. de 22/11), que é o fato (a frente varou a madrugada).
- Toda citação dele ganhou o aviso de tradução.
- Legenda da rodada 1 corrigida: o rascunho dizia que a C passava do limite de sprites por linha; o histórico diz 14 a 15 por linha, "fora" do orçamento, não do limite de 16 do hardware.
- Seção nova "Side by side" no fim: a aprovação das cores (fala dele de 23:08) e PS1 contra Mega CD final, MP cheio e Dark Metamorphosis.
- Trecho CLAUDE em "Spokes" admite o erro ("It was my mockup"); linha curta explicando o "open it" (abrir a frente).
- Rodapé "How this is made" do dia 5 acrescentado (o rascunho não tinha).
- O teste dos discos (GUS) passou a abrir pelo que aconteceu, sem hora.

## Perguntas para o Gus

1. 21/11 13:30, "Vamos com B". O Claude tinha recomendado a D. Por que a B? Deixei `[[Gus, ...]]` no texto.
2. 21/11 17:16, "testes feitos" (TCT1 e TCT2 aprovados sem comentário). O texto diz só "I tested both, and both passed". Quer acrescentar o que achou ao ver o efeito no disco?
3. 21/11 14:15, "desculpe, isso vai para o blog, sim!". Ficou fora do post. Quer que entre?

## Imagens

Trocadas (origem na pauta `assets\estagios` -> `public/img`):

- `01_rodada1_mp_cheio_A_referencia_ps1.mp4` -> `043-rodada1-a-referencia.mp4`
- `01_rodada1_mp_cheio_B_24_pontos_1px.mp4` -> `043-rodada1-b-24-pontos.mp4`
- `01_rodada1_mp_cheio_C_48_pontos_1px.mp4` -> `043-rodada1-c-48-pontos.mp4`
- `01_rodada1_mp_cheio_D_32_pontos_2x2.mp4` -> `043-rodada1-d-32-pontos-2x2.mp4`
- `02_rodada2_mp_cheio_A_referencia_ps1_4_contornos.mp4` -> `043-rodada2-a-referencia.mp4`
- `02_rodada2_mp_cheio_B_4_geracoes_12_pontos.mp4` -> `043-rodada2-b-4x12.mp4`
- `02_rodada2_mp_cheio_C_4_geracoes_16_pontos.mp4` -> `043-rodada2-c-4x16.mp4`
- `02_rodada2_mp_cheio_D_3_geracoes_12_pontos_2x2.mp4` -> `043-rodada2-d-3x12-2x2.mp4`
- `03_rodada3_mp_cheio_referencia_ps1.mp4` -> `043-rodada3-referencia.mp4`
- `03_rodada3_mp_cheio_B_6_geracoes_alternadas.mp4` -> `043-rodada3-b-alternadas.mp4`
- `04_distribuicao_mp_cheio_antes_mesmo_angulo_lento4x.mp4` -> `043-raios-antes-lento4x.mp4`
- `04_distribuicao_mp_cheio_depois_espalhadas_lento4x.mp4` -> `043-raios-depois-lento4x.mp4` (os dois em câmera lenta 4x, porque o assunto é detalhe)
- `05_ps1_dark_metamorphosis_zoom.mp4` -> `043-ps1-dark-metamorphosis.mp4` (usado duas vezes: na seção do PS1 e no lado a lado final)
- `06_mockup_md_raios_dark_metamorphosis.mp4` -> `043-mockup-raios-dark-metamorphosis.mp4`
- `07_port_d820_mp_cheio_zoom.mp4` -> `043-port-primeira-versao-mp.mp4`
- `10_port_correndo_antes_d822_tela.mp4` -> `043-correndo-antes.mp4`
- `10_port_correndo_depois_d822_tela.mp4` -> `043-correndo-depois.mp4` (a tela inteira, porque o recorte `_zoom` corta o Alucard na borda de baixo)
- `05_ps1_mp_cheio_zoom.mp4` -> `043-final-ps1-mp.mp4`
- `09_port_cor_mp_cheio_zoom.mp4` -> `043-final-megacd-mp.mp4`
- `09_port_cor_dark_metamorphosis_zoom.mp4` -> `043-final-megacd-dark-metamorphosis.mp4`

Total de cerca de 5 MB. Todos a 60 quadros por segundo. Conferi um quadro solto de cada estágio contra a legenda.

Os arquivos antigos 326 a 332 continuam em `public/img` (a regra proíbe apagar) e nenhum post os usa mais.

Fora da regra e por quê:
- Lado a lado final: o PS1 está com o cenário (sala do estado `inventario.state`) e o Mega CD em fundo preto na NO3 sala 2. Não é o mesmo ponto nem o mesmo fundo. A escala do recorte bate (128x128 ampliado 4x nos dois). Para cumprir a regra seria preciso capturar o PS1 de novo com o fundo desligado, ou o port no mesmo lugar do PS1.
- Os mockups das rodadas 1 a 3 e da distribuição são a tela inteira 2x, com o Alucard pequeno no canto esquerdo. Num celular os pontos de 1 px podem ficar difíceis de ver. Há versões lentas na pauta, mas não há recorte ampliado desses estágios.
- Nenhum MP4 tem capa (`NOME-capa.jpg`).

## Afirmações não conferidas

Conferi contra o `historico.md` e o `indice.md`. Ficaram como estavam, sem conferência no código:
- "the main processor's 95th percentile went from 84% to 88%" e "26% para 73%, depois 47%" (do histórico, não do código).
- "200 to 380 lines in a frame that has 262", "80 of 187 frames" (histórico).
- "1,096 bytes free", "212 over", "six slots of 25 bytes", "16 bytes free" (histórico).
- "The rings grow 8 units of scale per frame" (histórico).
- Na seção final, "a darker dot proposed for the red": o histórico diz "o ponto escuro do vermelho"; o `indice.md` diz "ponto escuro da cor 8". Não conferi se a cor 8 é o vermelho.
- A cor ciano do MP no port final aparece mais para azul nos quadros soltos; o texto não afirma a cor do port.
