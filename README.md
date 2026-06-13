# kazap-dev-kit

Plugin Claude Code com as ferramentas de desenvolvimento padrão Kazap.

## Componentes

### Skills

| Skill | Comando | Descrição |
|-------|---------|-----------|
| `impacto-metodo` | `/kazap-dev-kit:impacto-metodo` | Mapeia chamadores, callbacks e impactos de uma mudança de método |
| `review-changes` | `/kazap-dev-kit:review-changes` | Revisão em 4 dimensões antes de abrir PR (regra fora do lugar, PII, teste, convenção) |
| `open-pr` | `/kazap-dev-kit:open-pr` | Gera descrição padronizada de PR em PT-BR a partir do diff |

### Hooks

| Hook | Evento | Descrição |
|------|--------|-----------|
| `inject-context.sh` | `SessionStart` | Exibe estado do projeto (branch, arquivos modificados, TODOs/FIXMEs) |
| `validate-bash.sh` | `PreToolUse: Bash` | Bloqueia comandos destrutivos (`rm -rf /`, `git push --force main`, etc.) |
| `secret-scan.sh` | `PreToolUse: Edit\|Write\|MultiEdit` | Bloqueia gravação de secrets (AWS keys, OpenAI, GitHub PAT, Stripe) e CPF em código |
| `format-file.sh` | `PostToolUse: Edit\|Write\|MultiEdit` | Roda `rubocop --autocorrect` no arquivo editado (Ruby only, falha silenciosa) |

## Instalação

### Instalar localmente em um projeto

```bash
cc --plugin-dir /home/brunofaboci/Documentos/kazap/kazap-dev-kit
```

### Instalar para todos os projetos

Copie o diretório para `~/.claude/plugins/`:

```bash
cp -r /home/brunofaboci/Documentos/kazap/kazap-dev-kit ~/.claude/plugins/
```

Depois recarregue no Claude Code:

```
/reload-plugins
```

## Requisitos

- `bundle exec rubocop` disponível no projeto (para o hook `format-file.sh`)
- `git` instalado (para os hooks de contexto e as skills de PR)
- `python3` ou `jq` instalados (para parsing JSON nos hooks — fallback regex puro se ausentes)
