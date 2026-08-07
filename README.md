# github-actions

Actions reutilizáveis para os meus repositórios.

## PR Tour (Copilot)

[`pr-tour/action.yml`](pr-tour/action.yml) é uma composite action que gera um
**tour guiado de leitura** de cada pull request — como as mudanças se
conectam (narrativa + diagramas Mermaid) e em que ordem ler os arquivos — e
publica o resultado como comentário no PR.

A separação de responsabilidades:

- **Skill** (fonte única): [`pr-tour`](https://github.com/jr-jesse123/claude-tookit/tree/main/plugins/code-review/skills/pr-tour)
  no [claude-tookit](https://github.com/jr-jesse123/claude-tookit) — o mesmo
  skill que o Claude Code usa localmente via marketplace. Skills são um
  padrão aberto (`SKILL.md`) suportado tanto pelo Claude Code quanto pelo
  GitHub Copilot.
- **Action** (este repo): baixa o skill do toolkit em runtime, instala em
  `.github/skills/` (onde o Copilot descobre skills), executa o **GitHub
  Copilot CLI** em modo programático e comenta no PR.

Não é preciso nenhuma chave de API nem secret: o Copilot CLI autentica com o
próprio `GITHUB_TOKEN` do workflow (permissão `copilot-requests: write`) e
consome premium requests da assinatura Copilot; o toolkit é público.

### Como usar em um repositório

1. Copie [`examples/pr-tour-caller.yml`](examples/pr-tour-caller.yml) para
   `.github/workflows/pr-tour.yml` no repositório de destino.
2. Abra um PR — o tour aparece como comentário, atualizado a cada execução
   (`gh pr comment --edit-last --create-if-none`).

### Pré-requisito único (feito uma vez, neste repositório)

Como este repositório é privado, os outros repositórios só conseguem usar a
action depois de habilitar:

**Settings → Actions → General → Access →
"Accessible from repositories owned by the user"**

### Inputs

| Input | Padrão | Descrição |
| --- | --- | --- |
| `toolkit-repo` | `jr-jesse123/claude-tookit` | Repositório que contém o skill |
| `toolkit-ref` | `main` | Branch/tag/SHA do toolkit |
| `skill-path` | `plugins/code-review/skills/pr-tour` | Caminho do skill dentro do toolkit |
| `language` | `português do Brasil` | Idioma do tour |
| `model` | *(padrão do Copilot)* | Modelo do Copilot CLI |
| `max-ai-credits` | *(sem limite)* | Teto de créditos de IA por execução |

### Controle de custo

Cada execução consome premium requests do Copilot. O caller de exemplo roda
apenas em `opened` e `ready_for_review` (não a cada push), cancela execuções
sobrepostas via `concurrency`, limita o job com `timeout-minutes` e o input
`max-ai-credits` permite impor um teto por execução.
