<p align="center">
  <img src="screenshots/00-banner.jpg" alt="Barão Terminal" width="760" />
</p>

# Barão Terminal

**Terminal local-first para Windows e Linux pensado para o fluxo diário com múltiplos shells, agentes de IA em CLI e controle remoto pelo celular.**

Reúne no mesmo ambiente sessões persistentes de terminal, quadro espacial 2D (**Canvas Studio**), orquestração multi-agente com servidor MCP local, workspace IDE com Git/Worktrees, monitoramento de portas/previews, memória por projeto e acesso remoto seguro via QR Code.

> Este repositório é uma **demonstração do produto**. O código-fonte é privado e o Barão Terminal está em evolução ativa.
> As telas abaixo são de um ambiente de demonstração, com dados fictícios.

![Interface principal do Barão Terminal com Split Panes e ambiente Intergaláctico](screenshots/01-terminal-splits.png)

## O que ele faz

**Terminal persistente, blocos estruturados e split panes**
Sessões reais de shell (**PowerShell 7**, **Windows PowerShell**, **Git Bash**, **WSL**, **CMD**, **Bash**, **Zsh**, **Fish**) e agentes em CLI (**Claude Code**, **Codex** e **Antigravity**) continuam vivas em um daemon local mesmo ao recarregar a interface ou minimizar o app para a bandeja.
Cada comando pode ser visualizado em blocos estruturados com pasta, branch Git, duração e código de saída, além de divisão recursiva em painéis (*Split Panes*), *Paste Guard* contra comandos destrutivos e envio de erro de bloco para um agente de IA em 1 clique.

**Paleta de comandos, busca FTS5 e produtividade**
Busca fuzzy em ações, temas, sessões, workflows parametrizados e workspaces salvos, acompanhada de editor de entrada multi-linha com autocomplete contextual, histórico SQLite e busca full-text em saídas anteriores.

![Paleta de comandos com busca fuzzy](screenshots/02-command-palette.png)

**Canvas Studio 2D**
Quadro espacial infinito que opera os mesmos terminais vivos do modo abas (renderização 1:1 sem desfoque), combinados com notas Markdown compartilhadas, cards de preview e diff, cabos SVG que definem permissões reais entre agentes via MCP e formações reutilizáveis (*Partituras*).

![Barão Canvas Studio 2D com terminais vivos, nota Markdown e cabos SVG MCP](screenshots/03-canvas-studio.png)

**Cockpit e orquestração multi-agente**
Acompanhamento centralizado de múltiplos agentes rodando em paralelo, com fila de aprovações pendentes, revisão de eventos, detecção de colisões de arquivos e servidor MCP local para coordenação entre agentes.

![Painel de revisão e aprovações de agentes](screenshots/04-revisao-agentes.png)

Um daemon supervisor monitora a saúde dos workers e identifica automaticamente loops de erro, estagnação ou necessidade de aprovação humana, permitindo interromper e corrigir a rota sem perder o contexto da sessão.

<p align="center">
  <img src="screenshots/05-orquestrador-fluxo.jpg" width="49%" alt="Fluxo do Orquestrador Multi-Agente" />
  <img src="screenshots/06-correcao-de-rota.jpg" width="49%" alt="Detecção de loop e correção de rota" />
</p>

**AI Hub Universal e Memória por Projeto**
Central unificada para configurar hooks de telemetria, acompanhar consumo real de tokens e janela de contexto, sincronizar skills, regras e servidores MCP entre **Claude Code**, **Codex** e **Antigravity**, integrada à **Memória por Projeto (SQLite FTS5)**, ponte confinada com **Obsidian** e **Passar Bastão** em 1 clique entre agentes.

<p align="center">
  <img src="screenshots/07-ai-hub.png" width="49%" alt="AI Hub Universal para Claude Code, Antigravity e Codex" />
  <img src="screenshots/08-memoria-projeto.png" width="49%" alt="Memória por Projeto FTS5 e Segundo Cérebro" />
</p>

**Workspace IDE, Git/PRs, Worktrees e Dev Ports**
Explorador de arquivos sincronizado com a pasta da sessão, editor **CodeMirror 6**, fluxo completo de **Git** (stage, diff unificado e lado a lado, commits, stashes, branches, **Pull Requests** e **Git Worktrees** isoladas), checkpoints ocultos e detecção de portas locais/Docker/WSL2 com preview lado a lado.

![Workspace com Git Source Control, terminal e visualização de Diff](screenshots/09-git-workspace.png)

## Segurança e privacidade

- **100% local-first:** sessões, histórico, blocos, memórias, banco SQLite (WAL/FTS5) e gravações ficam exclusivamente na máquina do usuário.
- **Superfície restrita ao host local:** rotas administrativas, Canvas Studio, AI Hub, Memória, Dev Ports e servidor MCP aceitam apenas `localhost` real.
- **Pareamento por dispositivo:** o acesso remoto usa QR Code descartável de curta validade trocado por token individual salvo apenas como hash SHA-256, com revogação independente por aparelho.
- **Escopos granulares e isolamento:** cada dispositivo recebe permissões específicas (`terminal`, `preview`, `orchestrator`), previews remotos rodam em porta TCP separada e variáveis internas são removidas do ambiente dos terminais filhos.
- **Proteções operacionais:** confirmação explícita no *Paste Guard* para comandos potencialmente destrutivos e redação prévia de segredos em handoffs e snapshots.

## Experiência visual, tema claro e celular

Disponível como app desktop nativo para **Windows (`.exe`)** e **Linux (`.deb`)** com System Tray, atalho global, auto-resume de sessões, 4 modos de trabalho (*Standard*, *Focus*, *Canvas Studio* e *Presentation*), 7 temas configuráveis (incluindo tema claro), 9 ambientes animados e acesso remoto otimizado para celular com barra de composição touch e notificações Push.

![Configurações pesquisáveis e catálogo de ambientes animados](screenshots/10-ambientes-config.png)

<p align="center">
  <img src="screenshots/11-aurora-boreal.png" width="49%" alt="Ambiente Aurora Boreal com Split Panes" />
  <img src="screenshots/12-modo-foco.png" width="49%" alt="Modo Focus com distrações reduzidas" />
</p>

<p align="center">
  <img src="screenshots/13-tema-claro.png" width="62%" alt="Tema claro no Barão Terminal" />
  <img src="screenshots/14-celular.png" width="22%" alt="Versão para celular com barra de toque" />
</p>

## Tecnologias principais

`Tauri v2` · `Rust` · `Vue 3` · `TypeScript` · `Fastify` · `node-pty` · `SQLite (WAL / FTS5)` · `xterm.js` · `CodeMirror 6` · `WebSocket` · `MCP`

## Sobre o projeto

Criado por [Luís Flávio Morais](https://github.com/LuisFlavioRM), desenvolvedor de software focado em backend, mobile, banco de dados e ferramentas para produtividade de engenharia. O Barão Terminal nasceu da necessidade prática de operar múltiplos terminais, worktrees e agentes de IA em um único cockpit local-first. O nome é uma marca pessoal: "Barão" é como meus amigos me chamam e como muitas pessoas também chamam o meu avô.

## Contato

[GitHub](https://github.com/LuisFlavioRM) · [LinkedIn](https://www.linkedin.com/in/luisflaviormorais/) · [lf_reismorais@outlook.com](mailto:lf_reismorais@outlook.com)
