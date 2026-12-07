# Relatório: 115-warg-death (post novo)

## O que foi feito

Post novo e curto em `posts/115-warg-death.md` (slug `warg-death`, kicker "Enemies", badge "WG", draft), título "The warg howls". Cinco seções: o pisca de antes (ligado ao dia 3 em uma frase), a captura do PS1, o palpite errado e o problema real do anel de poses, a silhueta preta com o erro do disco que travava no boot, e o fecho PS1 contra Mega CD. Trechos GUS saem das falas de 2/11, de 19/11 (histórico da pisca-linhas) e de 24/11 (histórico da morte-warg). Nada foi rodado no build, nada foi para o git.

## Perguntas de intenção para o Gus

1. 2026-11-24 23:34, "morte do warg: precisamos arrumar a animação de morte dele.. hoje o sprite só pisca.. ele deve erguer a cabeça, uivar etc.. capture frame a frame no ps1". O que te fez voltar à morte do warg naquela noite? O texto diz só "When I came back to it". Se houve um motivo (um teste, outra frente), ele abre melhor o trecho.
2. 2026-11-19 14:04, "-arte da morte do warg no ps1 tem um vermelho e depois ele fica preto". O post usa essa fala como o momento em que você percebeu a morte do PS1. Você já sabia que o warg erguia a cabeça antes disso, de jogar o original? Se sabia, o texto tem que dizer que você já sabia.
3. 2026-11-24 23:49, "ver comentario warg, alucard está parado e warg está logo a frente dele". Por que esse ponto (Alucard parado, warg logo à frente)? O post só diz que você deixou o estado salvo.
4. 2026-11-25 20:32, "problema resolvido, pode voltar ao trabalho". Que problema foi resolvido? O registro só mostra a pasta de trabalho apagada às 00:05 e sua pergunta às 00:12. O post cita a fala na voz do Claude sem explicar o que você resolveu.
5. 2026-11-25 20:42, "entra junto, sim". Foi o Claude que propôs trazer a silhueta, ou você que lembrou dela? O post diz que o Claude perguntou.
6. A NO3 0 (primeira sala) ficou sem a silhueta (commit 9d17dfa5). Quem decidiu? Deixei no texto `[[Gus, ...]]`.
7. 2026-11-02, "pode diminuir os pufs de fogo pra no máximo um na tela por vez". O fecho usa essa fala para explicar por que o fogo é menor que o do PS1. Ainda vale como decisão sua para a morte do warg?

## Imagens (todas novas, prefixo 115, nada sobrescrito)

- `lado-ps1-antes-depois.apng.png` (montagem de 3 painéis com rótulo dentro) -> recortada em três telas de 288x272, ampliada 2x com NEAREST, MP4 a 60 qps com a animação repetida 2 vezes:
  - painel PS1 -> `public/img/115-ps1-morte.mp4`
  - painel Mega CD antes -> `public/img/115-mcd-antes.mp4`
  - painel Mega CD depois -> `public/img/115-mcd-depois.mp4`
- Os mesmos painéis PS1 e depois a 1/4 da velocidade (cada quadro 4 vezes, 60 qps) -> `115-ps1-morte-lento.mp4`, `115-mcd-depois-lento.mp4` (fecho lado a lado).
- `morte-warg-critico-sala9.mp4` -> `public/img/115-critico-sala9.mp4` (cópia, com som).
- Não usadas: as folhas de quadros (`*-folha.png`), por regra, e o APNG só do PS1 (o painel do lado-a-lado cobre o mesmo trecho).
- Já existia em `public/img/` um `115-espada-azul.gif` de outro post, com o mesmo prefixo. Não mexi; vale conferir se o número 115 está mesmo livre.

Fora da regra, e por quê:
- O PS1 não está no mesmo ponto do Mega CD. No PS1 a sala está com a luz acesa e o Alucard ataca e pula durante a morte; no Mega CD a sala está escura e o Alucard fica parado. O enquadramento também difere: no "depois" o Alucard fica fora do recorte e o warg encosta na borda direita. A pauta só tem essa captura; o certo é refazer o PS1 com o mesmo estado e a mesma ação.
- O fecho não tem fundo preto: é inimigo na sala, não efeito isolado, e a captura tem cenário. Se o Gus quiser fundo preto, precisa de captura nova.
- `115-critico-sala9.mp4` tem o HUD e o cenário inteiros e golpe crítico forçado pela ferramenta. A legenda diz isso. Data na legenda (27/11) tirada da data do arquivo, não do registro.

## Afirmações que não consegui conferir

- "A morte dura pouco mais de dois segundos" (132 quadros da captura do PS1, 15872 a 16003); o começo e o fim exatos da morte dentro desse trecho não foram conferidos.
- A ordem do que acontece no PS1 (ergue, cabeça para cima, corpo escurece em silhueta preta sob o fogo, some) foi lida a olho nas capturas.
- No vídeo crítico, o "corpo mais escuro" é a silhueta: a olho parece, não está confirmado. A pauta diz que a versão final usa 2 poses e que a "silhueta sai primeiro"; não entendi o que "sai primeiro" quer dizer e deixei fora do texto.
- A explicação do anel de poses ("conjunto rotativo de vagas na memória de vídeo") segue a linha do histórico, sem leitura do código.
- "Logged that as a bug of the build itself" se apoia no B-972; não li o `docs/09`.
- "Um puf de fogo por vez ainda vale": conferido só a olho nas capturas.
- A frase do dia 3 ("o pisca foi escolha minha") vem do post 004 publicado.

Fonte dos fatos: `pauta/morte-warg-2026-11-25/historico.md` e `indice.md`, `pauta/pisca-linhas-2026-11-19/historico.md`, `falas/2026-11-02.md`, `posts/004-day-three.md`, `posts/037-hit-flash.md`.
