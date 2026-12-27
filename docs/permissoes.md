# Permissões e aprovações

O que o assistente faz sozinho, o que pede a você e o que nunca faz; como responder um cartão de aprovação e como desfazer uma aprovação "sempre".

## Os três modos

O modo vale para o projeto inteiro (cada projeto tem o seu) e começa em **Solicitar aprovação**.

| | **Solicitar aprovação** | **Aprovar por mim** | **Acesso completo** |
|---|---|---|---|
| Ler e buscar arquivos do projeto | sem pedir | sem pedir | sem pedir |
| Criar e editar arquivos do projeto | pede | sem pedir | sem pedir |
| Rodar comandos | pede cada um | pede cada um | sem pedir, menos os [arriscados](#comandos-arriscados) |
| Ações no Blender e no Unity preparados pelo app (consultar a cena não pede) | pede | sem pedir | sem pedir |
| Compilar scripts e rodar testes do Unity | pede | pede | sem pedir |
| Web, depois do primeiro acesso da conversa | pede a cada destino novo | sem pedir | sem pedir |

Os comandos rodam com o seu usuário, sem isolamento do sistema, em qualquer modo: podem acessar a rede e arquivos fora do projeto. Use **Acesso completo** só enquanto acompanha a execução.

O que segue igual em todos os modos, inclusive no **Acesso completo**:

- **Sempre bloqueado**: as ferramentas de arquivo não leem nem escrevem em arquivos sensíveis (`.env*`, exceto `.env.example`; `credentials`, `credentials.json`, `secrets.json`, `service-account.json`; `.pem`, `.key`, `.p12`, `.pfx`; qualquer coisa dentro de `.git`, `.ssh`, `.aws`, `.azure`, `.gnupg` ou `browser-profile`). Ferramentas desconhecidas são recusadas. No modo plano, nada é escrito nem executado.
- **Comandos sempre recusados**: apagar pastas à força no shell (`rm` com `-r` e `-f` juntos) e mostrar um `.env` ou as variáveis de ambiente (`printenv`). O filtro lê o texto do comando; um script pode fazer o mesmo de outro jeito, então confira o que aprova.
- **Sempre pergunta**: o primeiro acesso à web de cada conversa; liberar a janela de outro programa; adicionar um servidor MCP local; ferramentas de MCP ainda não classificadas; chamadas com argumentos acima de 100.000 caracteres. Liberar janela e adicionar MCP não oferecem "sempre".
- **Limites do projeto**: as regras `permissions.deny` e `permissions.ask` de `.claude/settings.json` e `.claude/settings.local.json` da pasta valem para qualquer modelo e qualquer modo; elas só tiram permissão. Você as vê em **Configurações → Projeto → Avançado: regras, hooks e servidores MCP do repositório**.
- O limite de custo do projeto (veja [Custo](custo.md)).

**Fora do projeto**: ler ou editar outra pasta pede aprovação em **Solicitar aprovação** e **Aprovar por mim**. Em **Acesso completo**, não pede.

### Comandos arriscados

Mesmo no **Acesso completo**, estes pedem a sua aprovação:

- apagar pastas com `rm -r`, `Remove-Item -Recurse`, `del /s` ou `rmdir /s`, e formatar ou gravar por cima de discos;
- `git push`, `git reset --hard`, `git clean`, apagar branches à força e usar `--no-verify`;
- mesclar ou marcar como pronto um pull request, e publicar versões, pacotes npm ou imagens Docker;
- mudar ou apagar recursos com `kubectl`, `terraform` ou `aws`, e `drop table`;
- `sudo`, `chmod -R`, `chown -R` e passar a saída de um comando para `sh` ou `bash`;
- ferramentas de MCP que apagam, enviam ou mesclam.

## Onde trocar o modo

- Na caixa de mensagem, no seletor **Modo de aprovação**, ao lado do botão de enviar.
- Em **Configurações → Permissões → Aprovações do projeto**, com **Salvar modo**.
- No terminal, `/modo` (ou `/modo supervisionado`, `/modo projeto`, `/modo completo`).

Escolher **Acesso completo** pede confirmação: **Confirmar acesso completo** na caixa de mensagem, **Ativar Acesso completo** em Configurações, ou digitar `completo` no terminal.

## O cartão de aprovação

O cartão aparece acima da caixa de mensagem. Ele diz o que será feito (o comando, ou os arquivos), **Por que pergunta** e, em **Detalhes da operação**, os argumentos e um hash deles. Um subagente que pede aprovação tem o nome dele no título.

| Botão | Efeito |
|---|---|
| **Aprovar uma vez** | Só esta chamada, com estes argumentos exatos. |
| **Sempre permitir editar este arquivo** | Para criar ou editar arquivo: as próximas edições desse mesmo arquivo do projeto passam sem pedir, qualquer que seja o texto. |
| **Sempre permitir este comando exato** | Para comandos: só a repetição exata do comando. Se o comando chama um script, o script roda de novo mesmo que tenha mudado. |
| **Sempre permitir esta ação neste projeto** | Para as outras ações: só a mesma ação com exatamente os mesmos argumentos. |
| **Rejeitar** | O assistente é avisado e segue sem essa ação. A mesma chamada, repetida na mesma conversa, é rejeitada sem novo cartão. |

Qualquer mudança nos argumentos gera um cartão novo. No terminal e no VS Code as opções são as mesmas (veja [Terminal e VS Code](terminal-e-vscode.md)); liberar uma janela ou adicionar um MCP só é possível na janela do app, e lá fora dá apenas para rejeitar.

## O que você mesmo roda

Verificações, hooks e ações de Git iniciados em [Ferramentas do projeto](ferramentas-do-projeto.md) são comandos seus: rodam com o seu usuário e não passam pelo cartão do assistente.

## Revisar e revogar aprovações "sempre"

- **Configurações → Permissões → Permissões persistentes**: cada regra mostra o tipo (por exemplo, **Alteração de arquivo** ou **Comando no terminal**), o alcance (**Este arquivo** ou **Exatamente os mesmos argumentos**) e a data. **Revogar** apaga uma; **Revogar todas** apaga todas. Revogar não muda o modo.
- No terminal: `/regras` lista as aprovações "sempre" do projeto e revoga a escolhida, ou **Todas**.

As regras são do projeto. Uma conversa em worktree é outro projeto, com aprovações próprias (veja [Worktrees](worktrees.md)).

## O que uma troca revoga

- **Trocar o modo** (ou revogar uma regra): os cartões ainda sem resposta somem, e liberações temporárias, como janelas de outros programas, são revogadas. As regras "sempre" ficam.
- **Trocar o modelo** do projeto: só é aceito com nenhuma conversa respondendo, nenhum subagente trabalhando e nenhuma aprovação pendente; as liberações temporárias são revogadas. As regras "sempre" ficam.
- **Uma atualização do app que muda as regras de segurança** volta o projeto para **Solicitar aprovação** e apaga as regras "sempre" dele.
- **Ligar o modo plano** numa conversa descarta os cartões pendentes dela.
