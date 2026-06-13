---
name: impacto-metodo
description: Analisa o impacto de alterações em um método — chamadores, callbacks e efeitos no fluxo
disable-model-invocation: true
argument-hint: "@<arquivo> <nome_do_método>"
effort: high
allowed-tools: "Read Grep Glob Bash(git log:*) Bash(git blame:*) Bash(grep:*) Bash(find:*)"
---

# Investigação inicial

Alvo informado: $ARGUMENTS

Extraia do argumento:
- **arquivo**: o caminho após `@` (ex: `app/models/estoque/tanque.rb`)
- **método**: o texto livre após o arquivo (ex: `reservar`)

## Contexto

Execute as buscas abaixo para montar o mapa de dependências antes de analisar:

1. Leia o arquivo completo do método alvo:
   - `Read <arquivo>`

2. Mapeie todos os chamadores diretos do método no codebase:
   - `grep -rn "\.<método>!\|\.<método>\b\|::<Classe>\.<método>" app/ --include="*.rb"`

3. Mapeie chamadores de segundo nível (controllers, services, jobs):
   - `grep -rn "\.<método>\b" app/controllers app/services app/jobs --include="*.rb"`

4. Identifique callbacks nos models chamadores:
   - `grep -n "before_\|after_\|around_" <model_chamador>.rb`

5. Verifique observers existentes:
   - `find app/observers -name "*.rb"`
   - `grep -rn "<Classe>\|<método>" app/observers --include="*.rb"`

6. Verifique cobertura de testes:
   - `find spec -name "<classe>*" -o -name "*<classe>*"`
   - `grep -rn "<método>" spec/ --include="*.rb"`

7. Histórico recente de alterações no arquivo:
   - `git log --oneline -10 -- <arquivo>`

## Tarefa

Com base nas buscas acima, identifique:

1. **Onde o método é chamado** — liste cada ponto de invocação direta com arquivo, linha e contexto
   (dentro de transaction? com rescue? em loop?)

2. **Models que chamam via callback** — verifique se algum `before_save`, `after_create`,
   `after_commit` ou similar desencadeia o método indiretamente

3. **Impactos no fluxo** — para cada chamador, descreva:
   - O que quebra se a assinatura mudar (parâmetros adicionados/removidos)
   - O que quebra se o tipo de exceção levantada mudar
   - O que quebra se o retorno mudar
   - Riscos de atomicidade (updates separados, falta de transaction própria)
   - Falhas silenciosas (bare `rescue`, `update_attributes` sem bang)

4. **Cobertura de testes** — existe spec cobrindo o método? Se não, informe explicitamente.

## Constraints

- Não modifique nenhum arquivo — apenas leia e analise
- Não execute testes — apenas leitura de código e git
- Foque no método exato informado, não em métodos similares
- Se método auxiliar (`rastrear`, `disponivel?`) puder retornar `nil`, inclua esse caminho na análise

## Formato de saída

Devolva exatamente nesta estrutura:

### Fluxo completo de chamada

```
(diagrama em texto mostrando a cadeia: controller → model#método → Classe.método!)
```

### Tabela de impacto

| Arquivo | Linha | Problema | Impacto |
|---|---|---|---|
| link clicável | número | descrição técnica do problema | consequência observável no sistema |

### Cobertura de testes

Uma linha informando se há ou não specs cobrindo o método, com o caminho do arquivo se existir.
