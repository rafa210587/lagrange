# ℒ Lagrange

O Lagrange é um assistente de IA para Windows que trabalha nos seus projetos usando modelos abertos e baratos, como DeepSeek, Kimi, GLM e Qwen, pela API do provedor que você escolher. Ele lê e altera arquivos, roda comandos, divide tarefas entre subagentes e opera o navegador, o Blender e o Unity. O que ele pode fazer sozinho e o que precisa da sua aprovação é decidido por você.

Você usa pela janela do app, pelo terminal ou dentro do VS Code, e as três formas compartilham o mesmo projeto, as mesmas conversas e a mesma memória. O assistente roda na sua máquina; só o modelo fica na nuvem do provedor.

O suporte a macOS, com janela nativa, e a Linux, no navegador, está em validação; o controle visual de aplicativos continua só no Windows.

Este repositório guarda só o instalador e as versões publicadas. O código-fonte é privado.

![O Lagrange corrigindo um bug: o pedido, a causa encontrada, o arquivo editado e um subagente revisando os testes](docs/conversa.png)

| No modo padrão, editar arquivos e rodar comandos pede aprovação | Subagentes trabalham em paralelo, e você acompanha cada um |
|---|---|
| ![Cartão pedindo aprovação para rodar npm test, com as opções aprovar uma vez, sempre permitir este comando ou rejeitar](docs/aprovacao.png) | ![Painel lateral com a tarefa, o raciocínio e os arquivos lidos por um subagente](docs/subagentes.png) |

<details><summary>Tema escuro</summary>

![A mesma conversa no tema escuro](docs/conversa-escuro.png)

</details>

As imagens são de um projeto de demonstração e são geradas a cada versão, a partir da própria interface publicada.

## O que ele faz hoje

- **Projetos.** Cada projeto (uma pasta, com ou sem Git, ou um projeto guardado pelo app) tem as suas conversas, memória, regras e consumo. Há também conversas pessoais, fora de qualquer projeto.
- **Subagentes.** Uma conversa pode entregar partes do trabalho a subagentes, que analisam ou editam em paralelo; cada subagente que edita usa a sua própria worktree. Você acompanha cada um e pode abrir a conversa de qualquer subagente.
- **Permissões.** Três modos:
  - **Solicitar aprovação** (padrão): ler o projeto não pede; editar arquivos e rodar comandos viram um cartão para você aprovar.
  - **Aprovar por mim**: edita arquivos do projeto e usa os aplicativos preparados sem pedir. Comandos continuam pedindo.
  - **Acesso completo**: roda também comandos, com o seu usuário do Windows, sem pedir.

  Arquivos de segredos (`.env`, chaves, `.ssh`…) ficam bloqueados para as ferramentas de arquivo em todos os modos. Outras pastas fora do projeto pedem aprovação, menos em **Acesso completo**. Aprovações "sempre" podem ser revistas e revogadas. A política é aplicada pelo código, não pelo prompt.
- **Comandos.** Rodam com o seu usuário, sem isolamento do sistema: um comando aprovado pode ler e alterar o que você pode, inclusive fora do projeto. Leia o cartão antes de aprovar.
- **Worktrees e desfazer.** Cada conversa pode trabalhar numa worktree separada: você revisa o diff e integra quando quiser. Também dá para desfazer a última resposta ou voltar a qualquer mensagem; isso restaura os arquivos que o agente mudou, então uma edição sua feita depois nesses mesmos arquivos também volta.
- **Aplicativos.** O navegador (contido), o Blender e o Unity, preparados pelo próprio app, com cada ação visual autorizada na sessão. Servidores MCP (GitHub, bancos de dados, ferramentas de design…) podem ser conectados por projeto.
- **Qualidade.** Repetir um pedido até um comando passar, com limite de rodadas, gasto e tempo; revisão conferida por outro modelo; comparação de soluções em cópias separadas.
- **Git e pull requests.** Preparar, reverter, commitar e enviar; prever conflitos entre branches; acompanhar pull requests e mesclar uma revisão que você autorizou.
- **Extensões.** Importar skills, agentes, regras, comandos e MCPs do Claude Code; ler plugins públicos nesse formato; rodar comandos seus em eventos.
- **Editor, terminal e preview** na própria janela.
- **Memória e skills.** O que você diz com todas as letras é guardado com um aviso; o que ele deduz espera a sua confirmação. Você edita, exporta, importa e desliga; skills estendem o que ele sabe fazer.
- **Automações agendadas**, com limite de duração e, quando o preço do modelo é conhecido, orçamento definido na criação. Por padrão, só leem o projeto; você pode deixar que abram uma conversa com as aprovações normais. Podem rodar com o app fechado, se você ligar.
- **Custo.** Consumo de tokens e custo por conversa, por modelo e por projeto. O **Limite de custo** do projeto (em **Configurações**) barra a chamada antes de ela acontecer; vem vazio, ou seja, sem teto de gasto até você definir um.
- **Modo plano e imagens** por conversa, **esforço de raciocínio** para todos os projetos (escolhido embaixo da caixa de mensagem), e avisos na área de trabalho quando algo pede a sua atenção com o app em segundo plano.

## Instalar

### macOS (em validação)

Requer macOS 13+, Apple Silicon ou Intel, Node.js 22+ com npm e `uv` (com Homebrew: `brew install node uv`). No Terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/rafa210587/lagrange/main/install.sh -o /tmp/lagrange-install.sh
bash /tmp/lagrange-install.sh
```

Abra `~/Applications/Lagrange.app`. O comando fica em `~/.local/bin/lagrange`; adicione essa pasta ao PATH se necessário. Estado e versões ficam em `~/Library/Application Support/HarnessAI`. A janela é nativa; credenciais usam o Keychain. A assinatura é local, sem notarização Apple; a aceitação interativa ainda está pendente. Para atualizar, encerre os workspaces pelo app, execute o instalador e reabra.

Os comandos do agente rodam com o seu usuário, sem isolamento do sistema, como no Windows. Não requer Claude Code ou conta Anthropic. A validação real em macOS ainda está pendente.

### Linux (em validação)

Requer x64 ou arm64, Node.js 22+ com npm, `uv` e um navegador; com o Chrome, o Chromium ou o Edge, o Lagrange abre numa janela própria. Para guardar chaves de provedores, precisa de um chaveiro do sistema e do `secret-tool` (no Debian e no Ubuntu, `sudo apt install libsecret-tools`). No terminal, use os mesmos dois comandos do macOS.

Abra **Lagrange** no menu de aplicativos. O comando fica em `~/.local/bin/lagrange`; estado e versões ficam em `~/.local/share/HarnessAI`. Para atualizar, encerre os projetos pelo app, execute o instalador e reabra. Automações com o app fechado, a janela de escolher pasta e o controle visual de aplicativos não funcionam no Linux.

### Windows

**[Baixe o LagrangeSetup.exe](https://github.com/rafa210587/lagrange/releases/latest/download/LagrangeSetup.exe)**, abra, escolha o que instalar e clique em **Instalar**.

Ou, no PowerShell (abre a mesma janela):

```powershell
irm https://raw.githubusercontent.com/rafa210587/lagrange/main/install.ps1 | iex
```

A instalação é **só para a sua conta** e **não pede administrador**. Leva poucos minutos e baixa cerca de 200 MB.

Enquanto o instalador não é assinado, o Windows pode mostrar "O Windows protegeu o computador": clique em **Mais informações → Executar assim mesmo**. O comando do PowerShell não passa por esse aviso.

### Escolher o que instalar

O instalador pergunta quais destas partes você quer; pode marcar uma, duas ou as três. O motor do assistente é instalado sempre, e as três usam o mesmo.

| Parte | Maturidade | O que é |
|---|---|---|
| **App do Lagrange** | Beta | A janela com as conversas por projeto, com atalho no Menu Iniciar. É a parte principal e a mais testada: aprovações, revisão de alterações, memória, worktrees, automações agendadas e os aplicativos (navegador, Blender, Unity) |
| **Terminal** | Beta | O comando `lagrange` em qualquer terminal: conversa em tela cheia, `exec` de um turno, sessões, modelo e memória do projeto. Muda com frequência |
| **Extensão do VS Code** | Prévia | O painel **Lagrange** (ℒ) na barra lateral do VS Code, conversando sobre a pasta aberta com a seleção e o arquivo como contexto. Só aparece como opção se o VS Code estiver instalado |

**Beta**: completo e testado, ainda mudando. **Prévia**: funciona, com menos testes. Tudo está na versão 0.1.

Para instalar sem perguntas (por exemplo, num script), diga as partes antes do comando: `$env:LAGRANGE_COMPONENTS = 'app,terminal'` (qualquer combinação de `app`, `terminal` e `vscode`).

Para mudar a escolha depois, rode o instalador de novo e marque o que quiser.

## Como usar

### 1. Pegue uma chave de API

O Lagrange conversa com o modelo que você escolher, pela API do provedor. O padrão é o **DeepSeek**, o único validado em uso real até agora. Os outros provedores abaixo aparecem no catálogo do app e devem funcionar igual, mas ainda não foram testados por nós.

| Provedor | Modelos (exemplos) | Onde criar a chave | Nome no app |
|---|---|---|---|
| **DeepSeek** (padrão, validado) | `deepseek-flash`, `deepseek-v4-pro` | [platform.deepseek.com](https://platform.deepseek.com/api_keys) | `deepseek` |
| Moonshot (Kimi) | `kimi-k3`, `kimi-k2.7-code` | [platform.moonshot.ai](https://platform.moonshot.ai) | `moonshotai` (ou `moonshotai-cn` para a conta da China) |
| Zhipu / Z.AI (GLM) | `glm-5`, `glm-5.3-flash` | [open.bigmodel.cn](https://open.bigmodel.cn) ou [z.ai](https://z.ai) | `zhipuai` ou `zai` |
| Alibaba (Qwen) | `qwen3.7-max`, `qwen-flash` | [Alibaba Cloud Model Studio](https://www.alibabacloud.com/product/modelstudio) | `alibaba` (ou `alibaba-cn`) |
| MiniMax | `MiniMax-M3` | [minimax.io](https://www.minimax.io) | `minimax` |
| SiliconFlow (vários modelos abertos) | Qwen, DeepSeek, Hunyuan e outros | [siliconflow.com](https://www.siliconflow.com) | `siliconflow` |

Qualquer outro provedor com API compatível com a da OpenAI também serve: no app, escolha **OpenAI compatível** e informe a URL e a chave.

**Seus dados:** o que você escreve e o que o assistente lê dos seus arquivos para responder vão para os servidores do provedor escolhido. Escolha o provedor de acordo com o que você pode compartilhar.

### 2. Configure no app

1. Abra o **Lagrange** pelo Menu Iniciar e clique em **Adicionar projeto** (uma pasta sua, ou um projeto novo guardado pelo app).
2. Vá em **Configurações → Modelos**.
3. Procure o provedor pelo nome (por exemplo, `deepseek`) e cole a chave. Ela vale para todos os seus projetos.
4. Marque os modelos que quer usar e clique em **Testar modelos habilitados**; cada um deve responder.
5. Salve. No chat, escolha o modelo embaixo da caixa de mensagem e converse.

A chave fica guardada com a proteção de dados do Windows (DPAPI), só para a sua conta; ela não vai para os arquivos do projeto.

### 3. No terminal

Com a chave configurada no app, na pasta de um projeto:

```powershell
lagrange                                  # conversa em tela cheia (-c continua a última)
lagrange exec "resuma o README"           # uma pergunta e a resposta, sem tela cheia
lagrange model deepseek/deepseek-flash    # o modelo deste projeto (provedor/modelo)
lagrange doctor                           # confere instalação, projeto e modelo
```

Digite `/` dentro da conversa para ver os comandos (`/modelo`, `/plano`, `/revisar`, `/desfazer`…). `lagrange --help` lista o resto.

### 4. No VS Code

Abra uma pasta confiável e clique no ícone **ℒ** na barra lateral (ou **Ctrl+Alt+L**). O painel conversa sobre essa pasta; use o chip do arquivo aberto e da seleção para dar contexto. A extensão usa o modelo e a chave configurados no app.

### 5. Guias

- [Primeiros passos](docs/primeiros-passos.md): projeto, chave e primeira conversa
- [Permissões e aprovações](docs/permissoes.md): os três modos, os comandos e as regras "sempre"
- [Worktrees, revisão, integração e desfazer](docs/worktrees.md)
- [Subagentes](docs/subagentes-e-workflows.md)
- [Ferramentas do projeto](docs/ferramentas-do-projeto.md): qualidade, Git, extensões e editor
- [Automações agendadas](docs/automacoes.md)
- [Memória e skills](docs/memoria-e-skills.md)
- [Servidores MCP por projeto](docs/mcp.md)
- [Aplicativos](docs/aplicativos.md): navegador, Blender, Unity, Aseprite e o controle de aplicativos
- [Custo e limite de custo](docs/custo.md)
- [Terminal e VS Code](docs/terminal-e-vscode.md): todos os comandos e os comandos de barra
- [Solução de problemas](docs/solucao-de-problemas.md): logs, atualização adiada, processos abertos, chave inválida, proxy
- [Atalhos de teclado](docs/atalhos.md)

## Requisitos no Windows

- Windows 11, 64 bits (x64). O Windows 10 deve funcionar, mas ainda não foi validado.
- **Disco:** cerca de 700 MB (uns 450 MB se você já tiver o PowerShell 7); cada atualização guarda mais uns 60 MB, porque a versão anterior fica ao lado.
- **Memória:** cada projeto aberto usa cerca de 1 GB. No máximo três ficam ligados ao mesmo tempo: ao abrir um quarto, o que você usou há mais tempo é suspenso (a não ser que esteja trabalhando) e volta sozinho quando você retorna a ele; um projeto parado por 30 minutos também é suspenso. Recomendado: 16 GB de RAM.
- **Idioma:** a interface é em português.
- Internet durante a instalação e para conversar com o modelo. Redes com proxy ainda não foram testadas.
- Uma chave de API de um provedor de modelo (veja [Como usar](#como-usar)).
- Opcionais: **Git**, para projetos com worktree por conversa; **VS Code**, para a extensão; **Blender** e **Unity**, para operar esses aplicativos.

## O que o instalador Windows faz

1. Baixa, para `%LOCALAPPDATA%\HarnessAI\runtime`, versões fixas de **Node.js**, **uv** e, se não houver um no sistema, **PowerShell 7**. Cada arquivo é conferido pelo SHA-256 antes de ser usado. Nada é instalado no sistema como um todo.
2. Instala o **Python 3.12** pelo uv, também só para a sua conta (na pasta do uv, `%APPDATA%\uv\python`).
3. Baixa a última versão do Lagrange desta página de Releases e confere o SHA-256 publicado ao lado dela (isso detecta um download corrompido, não substitui uma assinatura).
4. Instala o **Microsoft Edge WebView2 Runtime** se ele faltar (já vem no Windows 11).
5. Conforme a sua escolha: cria o atalho no Menu Iniciar; com o **Terminal**, põe no PATH da sua conta o comando `lagrange` e o Node.js e o uv baixados; e instala a extensão no VS Code. O pacote da extensão fica também em `%LOCALAPPDATA%\HarnessAI\bin\lagrange.vsix`.

A instalação só baixa arquivos; nenhum dado seu é enviado. Se algo falhar, o registro completo fica em `%TEMP%\lagrange-setup.log`.

## Atualizar no Windows

Com o app aberto, o Lagrange procura uma versão nova uma vez a cada 12 horas. Quando há uma, aparece um aviso acima da conversa:

- **Atualizar agora** baixa o instalador da nova versão, confere o SHA-256 publicado e o executa com as mesmas partes que você tem. O instalador fecha os projetos abertos, espera as respostas em andamento terminarem, instala e reabre o app.
- **O que mudou** abre a página da versão no navegador.
- **Depois** deixa essa versão de lado; uma mais nova volta a aparecer.

Só sai versão nova quando o programa muda: mudanças só na documentação não geram aviso. Para não procurar, desligue **Configurações → Geral → Procurar atualizações**.

Também dá para atualizar à mão: feche cada projeto aberto em **Arquivo → Fechar projeto** (fechar a janela não basta, o projeto continua ligado em segundo plano por até 30 minutos) e rode o instalador de novo. Nos dois casos, a versão nova fica ao lado da anterior e projetos, conversas, chaves e configurações são mantidos. Se algum projeto ainda estiver ligado, o instalador mantém a versão atual e diz o que falta encerrar.

## Desinstalar no Windows

Depois de instalar uma versão com desinstalador, abra **Configurações → Aplicativos → Aplicativos instalados → Lagrange → Desinstalar**, ou `%LOCALAPPDATA%\HarnessAI\uninstall\LagrangeUninstall.exe`.

O desinstalador aguarda tarefas por até 20 minutos e remove o aplicativo, seus atalhos e o comando do terminal. Conversas, chaves, configurações, projetos, worktrees, runtimes e cache são preservados; não há opção de apagar dados. Se um workspace ou comando ainda estiver aberto, encerre-o pelo app e tente novamente. Registros de encerramento não confirmado exigem a recuperação indicada pelo instalador.

A extensão permanece no VS Code: remova-a em **Extensões → Lagrange → Desinstalar**. Versões anteriores precisam ser atualizadas para obter o desinstalador.

## Onde já foi validado

| Ambiente | O que foi validado |
|---|---|
| Windows 11 Pro 25H2 (build 26200), x64, escala de tela 100% e 150% | Instalação pelo `LagrangeSetup.exe` numa pasta isolada, simulando uma máquina sem Node.js, uv e PowerShell 7 (baixados pelo instalador, sem administrador); a escolha das partes chega ao instalador; o app instalado abre, reabre depois de ser encerrado à força e recupera seleção, rascunho e histórico. Os testes isolados não criam o atalho, não mexem no PATH nem no VS Code |
| Windows 11 Pro 25H2 (build 26200), x64 | O pacote da extensão instala no VS Code (num perfil isolado); os testes automáticos do app, do terminal e da extensão rodam a cada versão, antes da publicação |
| Windows 11 Pro 25H2 (build 26200), x64, com DeepSeek | Uso real do app com o DeepSeek, incluindo operar Blender 4.5 e Unity 6000.5 |
| Windows (GitHub Actions `windows-latest`) | Suíte de aceitação do app em versões anteriores ao pacote público |
| Linux (GitHub Actions `ubuntu-latest`) | Testes do núcleo e da política de segurança; sem aplicativo nativo Linux |

**Ainda não validado:** o atalho, o PATH e a extensão criados por uma instalação real a partir do instalador público; a instalação pelo comando do PowerShell (`install.ps1`), que baixa e roda o mesmo `LagrangeSetup.exe`; os provedores além do DeepSeek; Windows 10; Windows em ARM (não suportado); uma instalação limpa do Windows, sem nada pré-instalado; uma conta sem permissão de administrador; redes com proxy.

Encontrou um problema? Abra uma [issue](https://github.com/rafa210587/lagrange/issues) com o arquivo `%TEMP%\lagrange-setup.log` (instalação) ou os arquivos de `%LOCALAPPDATA%\HarnessAI\logs` (uso).

## Privacidade

O Lagrange não tem telemetria: não envia uso, erros nem estatísticas para ninguém. Conversas, memória, chaves e configurações ficam na sua máquina, nas pastas citadas em [Desinstalar](#desinstalar-no-windows).

O que sai dela:

- para o provedor do modelo que você escolheu: o que você escreve e o que o assistente lê para responder;
- a cotação do dólar no Banco Central (PTAX), para mostrar custos em reais;
- uma consulta, a cada 12 horas, à última versão publicada neste repositório (`api.github.com`), que pode ser desligada em **Configurações → Geral**; e, quando você clica em **Atualizar agora**, o download do instalador;
- quando você usa a função correspondente: o envio de branches e o estado de pull requests, ao seu servidor Git e ao GitHub; os plugins lidos do GitHub; os artefatos do claude.ai, pelo seu Claude Code; as páginas que o navegador abre; a busca na web e a busca de imagens, que enviam o termo buscado ao serviço de busca; os servidores MCP que você conectou; as consultas ao registro de MCP, ao npm e ao PyPI ao propor um MCP novo; e o download, do GitHub, das integrações com Unity e com o controle de aplicativos, na primeira preparação.

## Limitações conhecidas

- Windows x64 é a plataforma validada (no Windows 11). O macOS e o Linux estão em validação.
- O controle visual (ver a tela, clicar, digitar) foi validado no navegador, no Blender e no Unity preparados pelo app.
- Entre os provedores, só o DeepSeek foi validado em uso real.
- O instalador e o desinstalador ainda não têm assinatura digital.
- Cada projeto aberto mantém o seu próprio motor na memória.
- Erros do provedor (chave inválida, limite de uso) aparecem com a mensagem original dele, em inglês.

## Licença

[PolyForm Noncommercial 1.0.0](LICENSE). Em palavras simples: **é grátis para uso pessoal, estudo, pesquisa e organizações sem fins lucrativos**; você pode usar e distribuir cópias sem alteração. **Uso comercial** (numa empresa, para atender clientes, dentro de um produto pago) **exige licença separada**: rafael210587@gmail.com. O texto da licença é o que vale.

O nome vem do **ℒ**, o símbolo do Lagrangiano. "Lagrange" e o símbolo ℒ são marcas de Rafael Meira Gonçalves. DeepSeek, Kimi, GLM, Qwen, VS Code e os demais nomes de produtos e provedores são marcas dos seus respectivos donos; são citados só para compatibilidade, e o Lagrange não tem relação com nenhum deles.
