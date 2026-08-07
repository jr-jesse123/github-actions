# github-actions

Workflows reutilizáveis para os meus repositórios.

## PR Tour (Copilot)

[`.github/workflows/pr-tour.yml`](.github/workflows/pr-tour.yml) gera um
**tour guiado de leitura** de cada pull request — como as mudanças se
conectam (narrativa + diagramas Mermaid) e em que ordem ler os arquivos — e
publica o resultado como comentário no PR.

O tour é produzido pelo skill [`pr-tour`](https://github.com/jr-jesse123/claude-tookit/tree/main/plugins/code-review/skills/pr-tour)
do meu [claude-tookit](https://github.com/jr-jesse123/claude-tookit),
executado pelo **GitHub Copilot CLI** em modo programático. Skills são um
padrão aberto (`SKILL.md`) suportado tanto pelo Copilot quanto pelo Claude
Code, então o mesmo skill funciona nos dois — aqui não é preciso nenhuma
chave de API além do próprio `GITHUB_TOKEN` do workflow: o Copilot CLI
autentica com ele via permissão `copilot-requests: write` e consome premium
requests da assinatura Copilot.

### Como usar em um repositório

1. Copie [`examples/pr-tour-caller.yml`](examples/pr-tour-caller.yml) para
   `.github/workflows/pr-tour.yml` no repositório de destino.
2. Enquanto o `claude-tookit` for **privado**, crie um fine-grained PAT com
   permissão *Contents: read* somente nele e salve como secret
   `PR_TOUR_TOOLKIT_TOKEN` no repositório de destino. (Se o toolkit ficar
   público, o secret pode ser removido do caller.)
3. Abra um PR — o tour aparece como comentário, atualizado a cada execução
   (`gh pr comment --edit-last --create-if-none`).

### Pré-requisito único (feito uma vez, neste repositório)

Como este repositório é privado, os outros repositórios só conseguem chamar
o workflow reutilizável depois de habilitar:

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

**Secret:** `toolkit-token` — token de leitura para baixar o toolkit privado
(opcional se o toolkit for público).

### Controle de custo

Cada execução consome premium requests do Copilot. O caller de exemplo roda
apenas em `opened` e `ready_for_review` (não a cada push), cancela execuções
sobrepostas via `concurrency`, e o input `max-ai-credits` permite impor um
teto por execução. O job tem `timeout-minutes: 20`.
