# Subagentes

Como o assistente divide o trabalho com subagentes e como acompanhar cada um. Para comparar várias soluções do mesmo pedido, veja [Ferramentas do projeto](ferramentas-do-projeto.md#comparar-soluções). Para guardar uma divisão que se repete, use os [fluxos do projeto](ferramentas-do-projeto.md#fluxos-do-projeto).

Em **Orquestrar objetivo**, ao pedir a proposta ao líder, você escolhe se ele pergunta só o que muda o plano, entrevista você até não restar dúvida ou não pergunta nada.

## Executar um plano até o fim

Com o plano pronto em **Orquestrar objetivo**, escolha a revisão e a entrega e clique em **Aprovar e executar**. Os comandos de conferência aparecem antes, porque rodam no seu computador sem outra pergunta.

1. Se há mais de uma parte, outro modelo tenta derrubar o plano, e você decide na aba **Fluxos**.
2. Cada parte trabalha numa cópia e começa quando as que ela espera terminam.
3. No fim, tudo é juntado numa branch do plano e as conferências rodam de novo. A sua pasta não muda. O que não está em commit fica de fora.

| Entrega | O que acontece |
|---|---|
| **Só deixar pronto na branch** | Nada sai do computador |
| **Enviar a branch e abrir um PR em rascunho** | Usa o seu `gh` |
| **PR em rascunho, corrigindo os checks que falharem** | Também pede correções quando um check falha ou há conflito, e continua olhando até o PR fechar |
| **Um PR em rascunho por parte, empilhados** | Um PR para cada parte, na ordem |
| **Trabalhar direto na pasta do projeto, sem cópia nem branch** | As partes rodam uma de cada vez na sua pasta, junto com o que você já mudou. Funciona sem Git |

Você pode dar o **Nome da branch**; sem nome, ele vem do objetivo. O título e a descrição do PR são escritos a partir do que mudou. **Apagar as cópias das partes depois de juntar** libera o espaço no fim.

Na aba **Fluxos**, **Pausar** deixa terminar o que já começou e não começa nada novo até **Continuar**. **Parar fluxo** interrompe também o que está rodando, e **Parar este passo**, só uma parte. **Rodar tudo de novo** refaz o plano com uma orientação sua.

Em cada parte do quadro você também pode pedir que ela espere a sua liberação quando ficar pronta e informar outras conferências, um comando por linha.

A aba **Fluxos** mostra o tempo de cada passo pronto e a sequência mais lenta, que é a que vale dividir para terminar antes.

Para um objetivo que envolve outros projetos, abra **Planejar também em outros projetos** ao pedir a proposta. Cada um ganha a sua conversa e o seu plano, que você aprova lá. No terminal, use [`lagrange plan`](terminal-e-vscode.md#plano-pelo-terminal).

O Lagrange nunca mescla sozinho. O plano precisa do modo nativo: com **Assinaturas** ligado, ele não roda até o fim.

## Quando o assistente delega

O assistente cria subagentes por conta própria, quando a tarefa se divide em partes independentes, ou quando você pede ("use um subagente para revisar os testes"). Cada subagente é de um tipo:

| Tipo | O que pode fazer | Onde trabalha |
|---|---|---|
| **Analisa** | Só lê: escrita e comandos ficam bloqueados | Na pasta do projeto |
| **Edita** | Altera arquivos; não roda comandos | Numa worktree própria, criada a partir do último commit |

- No máximo cinco subagentes trabalham ao mesmo tempo por projeto. Passando disso, o pedido é recusado.
- Um subagente que edita precisa de um projeto Git com pelo menos um commit. Alterações não commitadas do projeto não entram na worktree dele.
- O subagente que edita não grava no seu projeto: tudo o que ele muda fica na worktree dele, e nada de lá entra no projeto sozinho. A conversa principal recebe o resultado e a lista de arquivos alterados.

## Acompanhar

- Na conversa, cada subagente vira uma linha **Subagente · <título>** com o estado e o tempo. Os estados são Começando, Trabalhando, Concluído, Falhou, Parado e Interrompido. A linha tem os botões **Ver trabalho** e **Parar**.
- **Ver trabalho** abre a aba **Subagentes** do painel lateral, com as listas **Em andamento** e **Concluídos**. Ao escolher um subagente, você entra na conversa dele: a **Tarefa** que recebeu, o **Raciocínio**, as ferramentas usadas e a resposta. Também aparecem o modelo e os tokens.
- Um subagente de uma sessão anterior do projeto carrega a conversa sob demanda (**Carregar conversa do subagente**). Isso leva alguns segundos.
- **Limpar concluídos** tira os terminados da lista sem apagar nada.

## Aprovações e perguntas dos subagentes

As aprovações e perguntas de um subagente aparecem na conversa principal, junto às dela, com o título **Subagente «<título>»:**. Você responde ali, e a resposta segue para o subagente.

## Parar e conversar com um subagente

- **Parar** (na linha da conversa ou no painel) cancela um subagente em andamento. Os arquivos que ele já alterou na worktree são mantidos.
- No painel, você pode escrever para um subagente direto da conversa dele:
  - **Adicionar à fila**: enquanto ele trabalha, a mensagem vai depois do trabalho atual. **Enviar agora** a entrega no próximo passo dele, sem interromper. **Cancelar envio** retira uma mensagem da fila.
  - **Enviar mensagem ao subagente**: depois que ele terminou ou falhou, a mensagem começa um novo trabalho. Você pode trocar o modelo e o esforço em **Modelo das próximas mensagens**.
  - A resposta dele não retoma a conversa principal.

## Especialistas

Um especialista é um subagente com instruções, modelo e esforço próprios, definido por projeto. Fica em **Configurações → Especialistas**.

1. Clique em **Novo especialista** e preencha:
   - **Nome**: letras minúsculas, números e hífen.
   - **Quando usar**: o assistente lê isto para decidir quando delegar.
   - **Modelo**: deixe **Herdar da conversa** ou escolha um.
   - **Esforço**.
   - **Instruções**: até 16.000 caracteres.
   - Marque **Somente leitura: nunca recebe tarefas de edição** se ele só deve analisar.
2. Clique em **Salvar especialista**. O arquivo é gravado em `.opencode/agents/<nome>.md`, no projeto.
3. Clique em **Aplicar agora** para que as conversas passem a usá-lo. O motor do projeto reinicia quando estiver ocioso.

Para usar, escreva `@agente:<nome>` no chat, ou deixe o assistente escolher pelo campo **Quando usar**. O modelo e o esforço do especialista só valem quando o assistente não escolhe outros.

As instruções não dão acesso a nada: arquivos, comandos e aplicativos seguem as permissões de sempre.

- Especialistas em `.claude/agents` também aparecem, mas só podem ser duplicados.

## Com Assinaturas

Com **Assinaturas** ligado no topo da conversa, os subagentes rodam no seu Claude Code ou Codex, na sua assinatura. A conversa só coordena.

No Windows, instalar ou atualizar o Lagrange prepara e verifica versões compatíveis dos dois CLIs automaticamente. Para conectar sua conta, abra **Modelos → Assinaturas → Entrar** e conclua o login do próprio serviço no terminal. O Lagrange não lê nem digita suas credenciais.

Um subagente que edita trabalha numa **Linha de trabalho**: uma worktree que só você integra ou descarta. O cartão da linha, no painel do subagente, mostra o estado (Pronta, Um worker está editando, Retida, Integrada ao projeto, Descartada) e os botões:

- **Revisar**: mostra o diff.
- **Integrar**: exige a revisão e um projeto sem alterações não commitadas.
- **Liberar**: devolve ao trabalho uma linha retida.
- **Descartar**: fecha a linha. A worktree continua no disco.

Uma linha fica retida quando o worker parou no meio, quando o efeito de um comando ficou incerto ou quando ele alterou arquivos que instruem agentes ou configuram o Git. Nesses casos, confira antes de liberar.
