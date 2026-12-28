# Ferramentas do projeto

As ferramentas ficam em páginas da barra lateral, no lugar da conversa. Clicar de novo no item, **Esc** ou **✕** volta para ela. Cada ação tem também um comando de barra na caixa de mensagem.

| Página | O que tem |
| --- | --- |
| **Artefatos** | Os arquivos que as conversas deste projeto geraram, com busca, e os seus artefatos do claude.ai |
| **Código** | Git, arquivos, qualidade, outros agentes e pastas |
| **Tarefas** | O que está em andamento, parado ou esperando você |
| **Automações** | As agendadas e os fluxos do projeto |
| **Aprovações** | Os pedidos de todas as conversas do projeto, para responder ali mesmo, e o que espera nos outros |
| **Extensões** | Plugins, regras e skills, sugestões, hooks, memória e memória da equipe |

Fora de um projeto de código aparecem só **Artefatos**, **Automações** e **Aprovações**. **Comandos** está no menu **…** do topo.

**Git**, **Qualidade**, **Pastas** e **Fluxos** usam a conversa aberta.

## Tarefas

`/tasks` mostra o que está em andamento, esperando você, com falha ou agendado, neste e nos outros projetos: conversas, subagentes, propostas, loops, fluxos, planos e automações. Cada linha oferece o que serve para ela: **Abrir**, **Parar**, **Continuar** ou **Rodar agora**.

## Repetir até passar

`/loop corrija o login --until npm test --max 10 --budget 2 --hours 2`

O assistente trabalha, o Lagrange roda a verificação na conversa e, se falhar, devolve a saída para outra tentativa.

- Só o código de saída 0 encerra como **Passou**. Sem verificação, outro modelo confere lendo o projeto; isso não é um teste.
- Os limites padrão são 10 rodadas e 2 horas. O limite em US$ só funciona quando o modelo informa o custo.
- A mesma falha repetida consulta o conselheiro uma vez; se continuar igual, o loop para como **Travado**.
- Se a verificação falha duas vezes por causa do ambiente, como um programa que não existe, o loop para e mostra a linha. Arrume e use **Continuar**, ou peça o conserto com **Corrigir ambiente e continuar** (`/loop resume fix`).
- Uma mensagem sua, **Parar** ou fechar o projeto encerra o loop. Aprovações continuam pedindo você.
- A verificação é um comando seu: roda com o seu usuário e não pede aprovação.

## Fluxos do projeto

Um fluxo é um trabalho que se repete, guardado em `.lagrange/workflows/<nome>.toml` e versionado com o projeto. Abra em **Fluxos** ou com `/flow <nome>`.

Com **Em todos os meus projetos** marcado, ele fica em `~/.lagrange/workflows` e aparece em todos. Um fluxo do projeto com o mesmo nome vale no lugar dele. A liberação de comandos é feita em cada projeto.

```toml
description = "Corrige os textos e roda os testes"
budget = 2.0

[args]
pasta = { help = "Pasta dos textos", default = "docs" }

[[step]]
name = "corrigir"
goal = "Corrija a ortografia em {{pasta}}"
area = "{{pasta}}"

[[step]]
name = "testar"
run = "npm test"
after = ["corrigir"]
```

- Cada passo tem um `goal`, para um agente, um `run`, para um comando, ou um `wait`, para um comando que se repete até passar. Com `area`, o agente edita numa cópia; sem ela, só lê.
- **Ver o que vai rodar** mostra cada passo antes de iniciar. Um arquivo com comandos pede **Liberar estes comandos**; se o arquivo mudar, a pergunta volta.
- Uma edição só entra no projeto com **Conferir edição** e **Aplicar ao projeto**. Os passos seguintes esperam por isso.
- Se o resultado de um agente não passa na conferência, ele recebe um pedido de correção. Depois disso, você escolhe **Repetir**, com uma orientação, ou **Seguir assim**.
- Com `publish` no topo do arquivo, as edições são juntadas numa branch do fluxo e entregues como num [plano](subagentes-e-workflows.md#executar-um-plano-até-o-fim), sem você aplicar cada uma.
- Com `worktrees = false` no topo do arquivo, os passos editam a própria pasta do projeto, um de cada vez. Não há o que aplicar, e funciona sem Git.
- `{{goal}}` é o objetivo que você digita ao iniciar; não precisa declarar. Ele nunca entra num comando.
- Se o arquivo muda com o fluxo em andamento, **Adotar o arquivo editado** vale para os passos que ainda esperam e para os que falharam. Os que já começaram ficam como estão.
- **Limpar cópias das partes** apaga as pastas de trabalho depois da entrega. As branches ficam, e fica também a cópia com algo fora da branch.
- **Linha do tempo** mostra quando cada passo mudou de estado.
- Só o código de saída 0 aprova um comando. O comando roda com o seu usuário.
- Fechar o projeto interrompe o que estava em andamento. Nada recomeça sozinho: os passos interrompidos esperam a sua decisão.

| Chave do passo | Uso |
|---|---|
| `after` | Passos que precisam terminar antes. `"passo@committed"` não espera a revisão dele |
| `wait`, `interval`, `timeout` | Comando que se repete a cada `interval` segundos (30) até passar ou até `timeout` (3600). Não ocupa vaga dos outros |
| `seconds` | Tempo máximo de cada comando do passo |
| `check` | Comando que confere a edição |
| `lint` | Comando rápido que roda antes do `check`. Só conta o que não aparecia antes da edição |
| `hooks` | Lista de comandos que rodam depois da edição, antes do `check` |
| `output`, `schema` | Grava a resposta num arquivo e confere o formato. Outro passo lê com `{{steps.nome.output}}` |
| `each`, `batch` | Repete o passo para cada item de uma lista ou de um arquivo |
| `when` | Só roda se o valor não for vazio ou falso |
| `gate = "ask"` | Quando o passo termina, os seguintes esperam a sua liberação |
| `skills` | Skills que o agente carrega antes de começar |
| `tests` | Testes existentes que o passo pode mudar. Mexer em outro reprova o passo; criar testes é permitido |
| `minutes`, `turns`, `usd` | Limites do passo: até 30 minutos, até 100 turnos e valor em US$ |
| `more` | Arquivo em que o agente propõe novos passos, até `max_parts` |
| `agent`, `model`, `effort` | Quem faz o passo |

| Chave do arquivo | Uso |
|---|---|
| `at_once`, `budget`, `max_parts` | Passos ao mesmo tempo, limite em US$ e máximo de passos |
| `review` | `standard` pede a outro modelo que revise cada edição; `strict` revisa também a segurança |
| `publish` | `none` deixa pronto na branch, `draft` abre um PR em rascunho, `fix` também corrige os checks e `stacked` abre um PR por edição |
| `cleanup = true` | Com `publish`, apaga as cópias das partes no fim |
| `ask` | `auto` não pergunta, `balanced` pergunta o que muda o resultado, `grill` pergunta mais e espera a sua liberação depois de cada passo de agente |

**Parar este passo** interrompe só ele. **Rodar tudo de novo** recomeça do projeto como está agora, com uma orientação sua se quiser. **Execuções anteriores** guarda as últimas, e **Apagar do histórico** tira uma da lista sem mexer em branches nem arquivos.

**Criar modelo** oferece dois começos: ler e revisar módulos, ou **Implementar um pedido, revisar e abrir PR**, em que você só digita o objetivo.

**Pedir ao agente** leva o formato à conversa para o assistente escrever o fluxo. No quadro de **Orquestrar objetivo**, **Salvar como fluxo do projeto** guarda o plano aberto e **Usar um fluxo do projeto** traz um pronto.

## Conferir e pedir opinião

| Comando | O que faz |
|---|---|
| `/review [quick\|standard\|deep]` | Revisa as mudanças. `quick` não confere os achados; `standard` tenta derrubá-los com outro modelo; `deep` usa dois revisores antes disso |
| `/simplify`, `/security-review` | A mesma revisão, voltada a simplificação ou segurança |
| `--fix` em qualquer uma das três | Pede a correção à conversa em seguida: primeiro um teste que falha, depois o conserto. **Corrigir com teste primeiro** faz o mesmo nos achados de uma revisão pronta |
| `/refute <texto ou arquivo>` | Separa afirmações em confirmadas, refutadas e sem prova |
| `/advise <dúvida>` | Pede a opinião de outro modelo |
| `/advisor on\|off` | Liga ou desliga o conselheiro do loop |
| `/ready-check on\|off` | Nesta conversa, quando o agente termina, outro modelo lê o projeto e aponta o que faltou do seu pedido. Se faltar algo, a conversa continua uma única vez |
| `/verify <comando>` | Roda o comando numa cópia do projeto com as mudanças atuais, sem arquivos de segredos |

O segundo modelo é de outra família quando você tem um conectado. Quando não tem, o resultado avisa.

A cópia de `/verify` separa arquivos, não o sistema: o comando roda com o seu usuário. Dependências ignoradas pelo Git, como `node_modules`, não vão para a cópia.

## Comparar soluções

`/fanout 3 <pedido>` ou `/fanout provedor/modelo,provedor/modelo <pedido>` cria de 2 a 5 propostas, cada uma numa worktree a partir do último commit. **Comparar** mostra o diff e **Aplicar esta** leva a escolhida ao projeto, sem commit. A aplicação é recusada se a proposta mudou depois da comparação ou se conflita com o projeto.

## Outros agentes

A aba **Agentes** (`/agent <nome> <pedido>`) dá um pedido ao Gemini (`gemini`), ao Antigravity (`agy`) ou a um programa seu, com a conta que você já usa nele. Ele trabalha numa cópia do projeto; **Comparar** mostra o que mudou e **Aplicar ao projeto** traz, sem commit.

- Ler e mudar arquivos da cópia não pergunta. Comandos, internet e arquivos de fora esperam **Permitir uma vez** ou **Recusar**.
- O programa roda com o seu usuário e as configurações dele. O Lagrange só vê as ações que o agente pede para confirmar.
- O projeto vai para o provedor do agente. Arquivos sensíveis ficam fora da cópia.
- Até 3 trabalham ao mesmo tempo e 10 cópias ficam guardadas até você descartar.

Em **Declarar outro agente**, escreva o programa e os argumentos, um por linha, com `{prompt}` no lugar do pedido e `{model}` no do modelo. Um agente que não fala o protocolo ACP não pergunta antes de agir. Informe só os nomes das variáveis que ele pode ler, nunca os valores.

## Pastas

`/add-dir <caminho>` deixa a conversa ler até 4 pastas além do projeto. Editar ou rodar comandos nelas segue o modo de acesso. A raiz do disco, a sua pasta de usuário e os dados do Lagrange são recusados. Vale a partir da próxima mensagem, só naquela conversa. A aba **Pastas** também tem **Escolher pasta…**, que abre a janela do sistema; soltar uma pasta na caixa de mensagem leva a essa aba.

## Entre conversas

Peça, por exemplo, "pergunte à conversa do login o que ela decidiu". O assistente lista, lê, escreve, renomeia e arquiva outras conversas do mesmo projeto. A mensagem diz de qual conversa veio e espera se a outra estiver ocupada. As ações seguem as [permissões](permissoes.md).

## Git

`/git`, `/commit`, `/branches` e `/pr`.

- **Preparar**, **Retirar** e **Reverter** valem por arquivo. Reverter guarda uma cópia e oferece **Desfazer a última reversão**.
- **Enviar branch** mostra a revisão e pede confirmação. Nunca força.
- **Comparar branches** prevê os arquivos em conflito sem mexer na pasta. **Juntar aqui** cria um merge local; **Pedir para resolver** passa o conflito à conversa.
- Arquivos de segredos ficam ocultos e não são preparados por aqui.
- Hooks do Git do repositório, como `pre-commit`, não rodam nestas ações.

**Pull requests** precisa do `gh` conectado à sua conta. O Lagrange confere cada um a cada 3 minutos, com o projeto aberto, e pede correções à conversa quando um check falha, há conflito ou há comentários: até 3 seguidas e 6 ao todo, ou o número que você escolher. Depois que tudo passa, ele continua olhando até o pull request fechar e só volta a agir se algo falhar. As correções param após 24 horas sem commit novo. **Corrigir agora** pede uma correção na hora. **Autorizar mesclagem** vale só para a revisão mostrada: um commit novo cancela a autorização, e **Retirar autorização** também.

## Extensões

- **Claude Code** (`/import-claude`, `/plugins`): lê `~/.claude` e o projeto, ou um plugin ou marketplace público do GitHub, e mostra o que é compatível. O que você escolhe entra desligado. Valores de variáveis não são copiados, e hooks de plugins não são importados.
- **Sugestões** (`/suggest`): procura uma orientação que você repetiu e propõe uma regra ou skill, com os trechos. O Lagrange também [procura sozinho](memoria-e-skills.md#sugestão-de-regras-e-skills). Só cria o arquivo se você aceitar.
- **Skill desta conversa** (`/skill`): escreve um rascunho com o que esta conversa ensinou, para você revisar antes de criar.
- **Memória da equipe** (`/team-memory`): notas em `.lagrange/memoria.md`, para versionar com o projeto.
- **Hooks** (`/hooks`): comandos seus ao criar uma conversa, terminar uma resposta ou antes e depois de uma ferramenta. Começam desligados e rodam com o seu usuário. Antes de uma ferramenta, o código de saída 2 impede o uso dela. Não altere arquivos que o assistente está editando.
- **Artefatos** (`/artifacts`): busca por título, descrição ou dono, filtra e ordena os seus artefatos do claude.ai e os compartilhados com você. A última lista fica guardada; **Atualizar a lista** consulta de novo. Em **Opções** você traz para o projeto, fixa, duplica como cópia privada, renomeia ou atualiza. Usa o seu Claude Code e consome a sua assinatura. Mudar o de outra pessoa pede uma segunda confirmação; apagar é só no claude.ai.

## Editor

`/edit <arquivo>` abre um arquivo de texto UTF-8 de até 2 MB, com cores, números de linha, localizar e substituir. **Mudanças** mostra o que você ainda não salvou ou, sem isso, a última mudança do arquivo enquanto estava aberto. **Prévia** mostra Markdown. Vários arquivos ficam abertos em abas, e a árvore marca o que mudou desde o último commit.

Quando o agente muda o arquivo aberto, o texto novo aparece sozinho com as linhas marcadas. Se você tem algo não salvo, nada é trocado e salvar por cima é recusado.

## Guia

**Recursos** (`/features`) liga e desliga num só lugar a memória, a revisão diária, as respostas prontas, o conselheiro, os hooks e outros.

`/help` lista os comandos do app e do projeto, com busca pelo que você quer fazer. `/tour` mostra as áreas da janela; **Rever as dicas** traz de volta as que você dispensou.
