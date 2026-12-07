# Relatório: day-12 (posts/013-day-twelve.md), diário de 2026-10-29

## O que mudou

- Saíram todas as horas de relógio dos trechos GUS (eram nove). No CLAUDE, "By 12:29 p.m." e "at 2:25 p.m." viraram duração ("Fifty minutes later", "Half an hour later"); a hora continua só na legenda do build.
- Save: entrou o pedido dele das 11:36 (tela de título provisória com NEW GAME e CONTINUE, plano de fazer a tela completa depois, "se for um só, será um só!"), que antes aparecia só como feito do Claude. "A única diferença é que só cabe um save" era fala dele (14:06) e estava na boca do Claude; voltou para ele, com a pergunta seguinte sobre dois jogos dividindo a memória. A frase do Claude "He wanted the port to save like a real Mega CD game" (intenção sem registro) virou o fato da frente.
- Bateria: entrou o motivo (00:59, menu pouco responsivo nos submenus, "posso abrir a tarefa e ir dormir"), o alarme falso da "outra sessão" e a resposta dele (10:18), e o erro do Claude dito pelo Claude (era a própria frente antes da bateria). A correção de 10:25 deixou de ser "eu mandei a correção" como decisão dele: o registro mostra que ele colou o caso em outro chat pedindo só resposta (10:21) e perguntou onde mandar a correção (10:22). Nota [[Gus...]] no texto.
- Menu: relato das 13:55 completo (lista inteira pisca, desloca alternando, esquerda/direita só a linha) e o teste da noite (21:52: a lentidão é o que deixa tudo truncado, concordou com a soma, teste geral depois), com "For now".
- Tyson e Space Bruce sem hora; o conteúdo do tweet ficou atribuído ao tweet. Provocação do Claude no Tyson ("I'd like to think it was devastating").
- Mudança: entrou o motivo dele (laptop fraco, limites da VM; desktop i9 9900KF, 48 GB, RTX 3080), "pause por enquanto" nos três chats, a pasta no HD externo. "algo que o Claude aparentemente ainda não sabia" saiu (inferência); a frase do core igual passou para a voz do Claude.
- Excerpt: "the pause menu stops reloading itself" virou "gets faster but not fast enough", porque à noite ele ainda reclamou da lentidão.
- Removida a figura 105-tyson.png (ver abaixo).

## Perguntas para o Gus

1. 29/10 10:22, "eu mando essa correção no chat onde isso ocorreu?" e 10:25 "Correção: a B-063 fica com a save-bram...". Quem decidiu que o save ficava com a B-063 e o menu ia para B-066: você ou o Claude do chat de roadmap? (Nota no texto.)
2. 29/10 14:03, "me explique como se você o mike tyson". Explicar o quê? O save, a BRAM, outra coisa? O texto diz só "explain it".
3. 29/10 01:02, "uma pergunta maluca.. quanto espaço tem a bram?". A pergunta veio antes de você decidir salvar na BRAM, ou a frente save-bram (B-042) já existia e a pergunta era o começo dela? O texto diz só que a tarefa era salvar lá.
4. 29/10 19:01, "A solução seria reescrever a lógica em assembly?". Quer contar o que te levou a essa ideia (o tweet, a resposta anterior do Claude)? Hoje o texto só registra a pergunta.

## Imagens

- 105-tyson.png: tirada do post. O texto do balão azul transborda para fora do balão e é um mockup com texto dentro do quadro. Se quiser a piada visual de volta, refazer como 013-tyson.png.
- 107-menu-cursor.gif: continua fora da regra. GIF de 17 quadros a 100 ms (10 por segundo), não MP4 a 60. Mostra o cursor no menu principal (Equip, Spells, Relics, System), não a rolagem da lista de relíquias de que o texto fala. A legenda está correta para o que mostra. O ideal é recapturar o build das 14:25 rolando a lista de relíquias, em MP4 a 60 (ferramentas de captura não estão nesta sessão).
- 103-dia12-linha-do-tempo.png: diagrama do Claude, fica. Tem horas nos rótulos ("1:02 a.m.", "2:03 p.m.", "10:47 p.m.") e "my messages (46)" na voz do Gus. Não fere a regra do texto, mas destoa de "sem horário nos trechos GUS"; decidir se refaz sem as horas.
- 104-bram.png e 106-menu-2910.png: conferidas, mostram o que a legenda diz. 106 mostra a tela principal do menu, não a lista de relíquias.
- Os nomes 103 a 107 não têm o prefixo 013; são arquivos já existentes e não foram renomeados (regra de não apagar nem sobrescrever).
- Nenhuma imagem nova criada.

## Não conferido

- "Fifty minutes later" (título provisório às 12:29) e "Half an hour later" (lista rolando só ao sair das 11 linhas visíveis às 14:25): horas e comportamento vêm do rascunho, não das falas.
- "three of its commits already cite it": vem do texto da correção das 10:25, não dos commits.
- O que o save guarda ("It keeps everything"): é a conclusão dele na fala das 14:06; o conteúdo da resposta do Claude não está no arquivo.
- "The 8 KB are shared by every game, each one in its own file. Ours doesn't evict anybody.": a resposta do Claude à pergunta das 14:06 não está no registro; o tamanho do save do port não foi conferido.
- "Three weeks later, that became the project's rule." (assembly por padrão, D640): data da decisão não conferida; vale checar no docs/01, porque o número alto da D640 sugere que pode ter sido bem mais que três semanas depois.
- "Written down in the project that night" e "Genesis Plus GX is also the core behind my captures": não conferido no registro do projeto.
- "18 commits, 46 messages": o arquivo de falas tem 51 entradas com hora, contando prompts colados, uma duplicada e duas aprovações; não sei a regra usada para chegar a 46. Commits não conferidos.
- Legenda da 106, "design Gus attached on October 24, with the original game's fonts": confere com a fala de 24/10 02:26.
