# Relatório: day-13 (posts/014-day-thirteen.md, diário de 2026-10-30)

## O que mudou

- Todas as horas de relógio saíram dos trechos GUS (eram oito). O trecho CLAUDE também ficou sem hora.
- A abertura agora começa pelo motivo da mudança: o notebook é fraco e a VM batia no limite (fala de 29/10 22:47).
- Corrigido: "sent every open chat the same message" não batia com o registro. O que houve foi o pedido de relatório aos três chats pausados (00:39) e o aviso da troca nos chats novos do desktop (00:41, 00:46, 00:54). A mensagem de 00:37/00:38 tem cara de prompt preparado (veio com "[NOME DA PASTA]") e não é citada como fala dele.
- Corrigido: "That evening I installed WSL" estava errado. O WSL2 foi instalado de madrugada (00:52), e o Debian às 21:57, depois da pergunta sobre os recursos. O texto agora diz isso na voz do Claude.
- Tirado o "drive in a drawer" da legenda, porque gaveta não aparece no registro.
- Entraram trechos novos, todos conferidos nas falas: o chat do desktop que lia os arquivos mas não rodava comandos (resposta colada às 01:33) e as tentativas dele nas configurações (01:23 a 02:02); a conferência pedida por ele às 22:31 e o achado do `git worktree prune` feito por outro chat (resposta colada às 22:36); o erro do `autostart.ps1`, que imprimiu "registrada e iniciada" embaixo de dois erros (22:40); e o teste de música do fim do dia (23:15), que justifica o "almost no game".
- Uma provocação do Claude ("More tabs, more of me...").
- Legenda da linha do tempo: o trabalho no desktop foi de madrugada, entre 00:29 e 02:11, então "The morning" virou "The early hours".
- A madrugada de 31/10 ficou de fora porque o dia 14 já começa por ela.

## Perguntas para o Gus

1. 30/10 21:11 e 21:31, "como eu aumento a quantidade de memória e threads alocados pra VM?", e 21:59, "calma, você me entendeu mal, eu quero dar mais recursos pra SUA vm". O texto diz que o Claude respondeu sobre o WSL do seu desktop e que você rodou os comandos por orientação dele. As respostas do Claude não estão no registro. Foi isso mesmo?
2. 30/10 22:04, "se isso for tornar nosso trabalho mais rápido, sim". O que era o "isso": reiniciar o app, mexer na configuração ou usar o WSL para os builds? O texto não diz quem propôs a fila. Se foi o Claude, dá para escrever isso.
3. 30/10 22:41, "fechei, sim / tudo feito". Depois do erro do `autostart.ps1` (22:40), a tarefa agendada chegou a ser registrada naquela noite? O dia 14 mostra que ela existia no dia 31.
4. 30/10 22:31, "eu acho que a desktop já foi somada por outro chat, confira antes de continuar". O que te fez desconfiar? Na resposta colada às 22:36, quem soma é o próprio chat de migração. O texto ficou só com "I suspected".
5. 30/10 23:00, "precisamos pesar as consequencias disso". A que isso se refere? Ficou fora do texto.
6. 30/10 21:45, "eu uso o abrir_cue no meu computador, no windows.. já o claude usava um gpgx na vm que eu nunca vi pessoalmente". Quer essa frase no post? Ela não entrou.

## Imagens

- Nenhuma imagem foi criada ou trocada. As três que o post usa são diagramas do Claude que já existiam: `108-dia13-linha-do-tempo.png`, `109-fila.png` e `110-mudanca.png`. Abri as três, e elas mostram o que as legendas dizem.
- Fora da regra do prefixo: as três começam com 108, 109 e 110, e não com 014. Como já existiam, não renomeei.
- O 108 tem texto dentro do quadro (título, rótulos e horários). Como é diagrama, pode ficar. Nele, "12:37 a.m.: 'I switched computers'" aparece como mensagem do Gus. A fala foi enviada por ele, mas o texto tem cara de prompt preparado (pergunta 1 do tema acima).
- O 110 diz "Machine names as they appear in my messages", na voz do Gus, dentro de um diagrama do Claude. É um detalhe pequeno, e deixei.
- O 109 traz "A whole build took 136 seconds there", que não consegui conferir.

## O que não consegui conferir

- "19 commits" e "50 messages": no arquivo de falas de 30/10 há 58 entradas com hora. Elas incluem respostas do Claude coladas (01:33 e 22:36), "(approval answered)" e dois prompts colados às 22:51. O 50 deve vir de outra contagem.
- "Every disc in this blog's GIFs went through that queue": tirei do texto porque não deu para conferir.
- "136 seconds" do build completo, no diagrama 109.
- "Full builds stopped competing with my own work for memory": é a lógica da D137, sem medida no registro.
- O Debian com 14 processadores e 31 GB vem da saída colada (21:58). O desktop é um i9-9900KF com 48 GB (fala de 29/10 22:47). Não conferi por que o WSL mostra 14.
- Nota de privacidade: às 21:58 o Gus colou usuário e senha do Debian. Nada disso entrou no post.
