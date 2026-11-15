[Início](PT-BR-Start) · [English](EN-Profiles) · [Português (Brasil)](PT-BR-Profiles)

# Ajuste verificações com perfis

Nesta página:

- [Objetivo](#objetivo)
- [Pré-requisitos](#pré-requisitos)
- [Passos](#passos)
- [Resultados esperados](#resultados-esperados)
- [Solução de problemas](#solução-de-problemas)
- [Próximos passos](#próximos-passos)
- [Capturas de tela](#capturas-de-tela)
- [Referência de comandos](#referência-de-comandos)

## Objetivo

Alterar o comportamento da revisão de forma deliberada e validar antes de executar ferramentas ou modelos.

## Pré-requisitos

Um projeto e a política desejada. A política do repositório fica em `.rio/profiles/default.yaml`; padrões pessoais ficam em `profiles/` no diretório de configuração do usuário. Credenciais e limites da máquina pertencem à [configuração pessoal](PT-BR-Configuration).

## Passos

```sh
rio profile list
rio profile show rio/base
rio profile show strict --raw
rio profile validate
```

O padrão é escolhido no repositório, depois no diretório pessoal e, por fim, em `rio/base`. Perfis nomeados são buscados no repositório/diretório pessoal/integrados; caminhos explícitos também funcionam. `rio review --profile strict` seleciona um perfil nomeado.

### Exija ferramentas essenciais

Salve como `.rio/profiles/default.yaml`:

```yaml
version: 1
name: strict
extends: rio/base
fail_on:
  required_checks: [typecheck, lint]
```

Valide com `rio profile validate`. Ferramentas obrigatórias ausentes passam a afetar a política, em vez de serem apenas verificações opcionais ignoradas.

### Desative cobertura em um fluxo local pequeno

Mapas são combinados, mas **listas substituem toda a lista herdada**. Este pipeline local completo mantém intencionalmente apenas prepare/checks/graph/report:

```yaml
version: 1
name: local-quick
extends: rio/base
steps:
  - id: prepare
    uses: rio/prepare
    with: {exclude: ['generated/**']}
  - id: checks
    uses: rio/checks
    needs: [prepare]
    with: {coverage: false}
  - id: graph
    uses: rio/graph
    needs: [prepare]
  - id: report
    uses: rio/report
    needs: [checks, graph]
```

Para um perfil hospedado, parta das etapas resolvidas e preserve as etapas de modelos/verificação desejadas. Não copie somente checks supondo que as demais continuarão presentes.

## Resultados esperados

`rio profile show` mostra a herança aplicada e as versões dos módulos fixadas. A validação retorna 0 quando válida e 2 com caminhos YAML nos erros. Ela pode avisar que etapas de modelos serão adiadas localmente sem rejeitar um perfil válido.

`fail_on.incomplete: false` muda a política de saída por análise incompleta; `suppress` aceita caminho/regra/ID exato; `publish` controla never/ask/auto. A postura ajusta evidência/severidade/quantidade dos agentes: critical-only, balanced ou thorough. [Limites](PT-BR-Budgets) controla recursos; a [referência de módulos](PT-BR-Modules) explica opções de etapas. Os campos gerados do schema documentam as chaves suportadas.

## Solução de problemas

Módulos desconhecidos, ciclos em `extends` ou `needs` e opções inválidas impedem a validação. Listas substituem, mapas vazios preservam os valores do pai e caminhos relativos de pais são resolvidos a partir do arquivo que os declara. Examine o YAML resolvido antes de executar. Suprimir remove achados da política; não corrige o código.

## Próximos passos

[Consulte módulos e campos](PT-BR-Modules), [defina limites de modelos](PT-BR-Budgets) ou [use propostas de supressão](PT-BR-Suppressions).


## Capturas de tela

![Examine o perfil base resolvido antes de substituir etapas.](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/cli-profile.png)

Examine o perfil base resolvido antes de substituir etapas. Dados demonstrativos; captura da CLI/renderizador TUI atual. [Transcrição textual](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/cli-profile.txt).

<!-- commands:start -->

## Referência de comandos

### `rio profile`

| Argumento | Significado | Padrão / valores |
| --- | --- | --- |
| `--help` | Mostra sintaxe e opções do comando. | `—` |
### `rio profile list`

| Argumento | Significado | Padrão / valores |
| --- | --- | --- |
| `--help` | Mostra sintaxe e opções do comando. | `—` |
### `rio profile show`

| Argumento | Significado | Padrão / valores |
| --- | --- | --- |
| `<reference>` | Nome/caminho do perfil; validate sem argumento usa o padrão. | `—` |
| `--raw` | Mostra perfil original sem resolver herança. | `false` |
| `--help` | Mostra sintaxe e opções do comando. | `—` |
### `rio profile validate`

| Argumento | Significado | Padrão / valores |
| --- | --- | --- |
| `<reference>` | Nome/caminho do perfil; validate sem argumento usa o padrão. | `—` |
| `--help` | Mostra sintaxe e opções do comando. | `—` |

<!-- commands:end -->

---
Rio `0.1.0` · Fonte `c773cde4e53c931250ee6fd115db2f0f331bb662` · docs `287451a683fe`. Descreve esta revisão do código; veja a disponibilidade em Início.
