[Início](PT-BR-Start) · [English](EN-Reference) · **Português (Brasil)**

# Referência de comandos e configurações

Nesta página:

- [Consultas frequentes](#consultas-frequentes)
- [Arquivos de configuração](#arquivos-de-configuração)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Códigos de saída](#códigos-de-saída)
- [Consulta de comandos](#consulta-de-comandos)
- [Tabelas completas dos schemas](#tabelas-completas-dos-schemas)
- [Referência de comandos](#referência-de-comandos)

Consulte um comando, arquivo, ajuste ou código de saída específico. Para um passo a passo, use [Guias](PT-BR-Guides). Abra **Todas as opções dos comandos** no guia indicado para ver a tabela completa de argumentos gerada pelo parser.

## Consultas frequentes

| Encontre | Referência |
| --- | --- |
| Seleção da revisão: árvore de trabalho, arquivos preparados, branch ou PR | [Comandos de revisão](PT-BR-Review#referência-de-comandos) |
| Atalhos de teclado e telas interativas | [Interface do terminal](PT-BR-Tui) |
| Achados, evidências, resultados incompletos, códigos de saída e exportação | [Resultados](PT-BR-Results) |
| Herança de perfis, padrões e substituição de listas | [Perfis](PT-BR-Profiles) |
| Ajustes da máquina, variáveis de ambiente e precedência | [Configuração](PT-BR-Configuration) |
| Rotas de modelos, verificação e limites de recursos | [Provedores](PT-BR-Providers) · [Limites](PT-BR-Budgets) |
| Etapas, módulos, adaptadores e todos os campos dos schemas | [Referência de módulos e schemas](PT-BR-Modules) |
| Documentação local para agentes e envelopes JSON | [Documentação embutida](PT-BR-Docs) |

## Arquivos de configuração

| Arquivo ou local | Finalidade | Detalhes |
| --- | --- | --- |
| `.rio/profiles/default.yaml` | Política do repositório e etapas padrão | [Perfis](PT-BR-Profiles) |
| `.rio/profiles/NAME.yaml` | Perfil nomeado do repositório | [Perfis](PT-BR-Profiles) |
| Diretório pessoal: `config.toml`, `profiles/` | Endpoint, cache, limites da máquina e perfis pessoais | [Caminhos e precedência](PT-BR-Configuration) |
| `.rio/qa.yaml` | Inicialização da aplicação, personas e navegador | [Configuração QA](PT-BR-Qa) |
| YAML de jornadas e `REVIEW.md` | Jornadas de usuários e orientações do projeto | [Jornadas](PT-BR-Qa-Journeys) |
| Contratos de dados iniciais e fixtures | Dados sintéticos e fixtures de serviços/arquivos | [Dados e fixtures](PT-BR-Qa-Seeds) |
| `.rio/cache` | Cache padrão do repositório; não é configuração pessoal | [Cache e privacidade](PT-BR-Cache) |

## Variáveis de ambiente

| Grupo | Chaves | Detalhes |
| --- | --- | --- |
| Configuração da máquina | `RIO_CONFIG_DIR`, `XDG_CONFIG_HOME`, `RIO_ENDPOINT_URL`, `RIO_PARALLELISM`, `RIO_OUTPUT_LIMIT` | [Configuração](PT-BR-Configuration) |
| Cache | `RIO_CACHE_DIR`, `RIO_CACHE_MAX_AGE`, `RIO_CACHE_MAX_SIZE`, `RIO_CACHE_RETAIN_RAW_OUTPUT` | [Configuração](PT-BR-Configuration) · [Cache](PT-BR-Cache) |
| Terminal | `RIO_TUI`, `RIO_ASCII`, `NO_COLOR` | [Interface do terminal](PT-BR-Tui) |
| Instalação | `RIO_VERSION`, `RIO_INSTALL_DIR`, `RIO_DOWNLOAD_BASE` | [Instalação](PT-BR-Installation) |
| Credenciais | `RIO_API_TOKEN`, chaves de provedores e segredos do runner | [Conexão e implantação](PT-BR-Hosting) · [Provedores](PT-BR-Providers). Forneça segredos de forma privada. |

## Códigos de saída

Os códigos dependem do comando. Uma saída diferente de zero na revisão pode indicar achados ou verificações incompletas; `doctor` usa outros códigos, e a publicação pode falhar após uma revisão aprovada. Veja a [tabela por comando](PT-BR-Results). Para `rio docs`, consulte o [contrato de consulta e erros](PT-BR-Docs).

<!-- command-index:start -->

## Consulta de comandos

| Comando | Guia / opções |
| --- | --- |
| `rio` | [Referência de comandos e configurações](PT-BR-Reference#rio) |
| `rio docs` | [Dê documentação ao agente pela CLI](PT-BR-Docs#rio-docs) |
| `rio review` | [Sua primeira revisão local](PT-BR-Review#rio-review) |
| `rio qa` | [Sua primeira execução de QA no navegador](PT-BR-Qa#rio-qa) |
| `rio qa init` | [Sua primeira execução de QA no navegador](PT-BR-Qa#rio-qa-init) |
| `rio qa validate` | [Sua primeira execução de QA no navegador](PT-BR-Qa#rio-qa-validate) |
| `rio qa list` | [Sua primeira execução de QA no navegador](PT-BR-Qa#rio-qa-list) |
| `rio qa show` | [Sua primeira execução de QA no navegador](PT-BR-Qa#rio-qa-show) |
| `rio qa fixtures` | [Prepare dados sintéticos e serviços simulados](PT-BR-Qa-Seeds#rio-qa-fixtures) |
| `rio qa fixtures status` | [Prepare dados sintéticos e serviços simulados](PT-BR-Qa-Seeds#rio-qa-fixtures-status) |
| `rio qa rules` | [Sua primeira execução de QA no navegador](PT-BR-Qa#rio-qa-rules) |
| `rio qa seed` | [Prepare dados sintéticos e serviços simulados](PT-BR-Qa-Seeds#rio-qa-seed) |
| `rio qa seed build` | [Prepare dados sintéticos e serviços simulados](PT-BR-Qa-Seeds#rio-qa-seed-build) |
| `rio qa seed export` | [Prepare dados sintéticos e serviços simulados](PT-BR-Qa-Seeds#rio-qa-seed-export) |
| `rio qa seed prune` | [Prepare dados sintéticos e serviços simulados](PT-BR-Qa-Seeds#rio-qa-seed-prune) |
| `rio qa seed status` | [Prepare dados sintéticos e serviços simulados](PT-BR-Qa-Seeds#rio-qa-seed-status) |
| `rio qa evidence` | [Examine evidências de QA e recomendações de UX](PT-BR-Qa-Evidence#rio-qa-evidence) |
| `rio qa evidence prune` | [Examine evidências de QA e recomendações de UX](PT-BR-Qa-Evidence#rio-qa-evidence-prune) |
| `rio qa sync` | [Mantenha jornadas e orientações dos responsáveis](PT-BR-Qa-Journeys#rio-qa-sync) |
| `rio profile` | [Ajuste verificações com perfis](PT-BR-Profiles#rio-profile) |
| `rio profile list` | [Ajuste verificações com perfis](PT-BR-Profiles#rio-profile-list) |
| `rio profile show` | [Ajuste verificações com perfis](PT-BR-Profiles#rio-profile-show) |
| `rio profile validate` | [Ajuste verificações com perfis](PT-BR-Profiles#rio-profile-validate) |
| `rio doctor` | [Diagnostique ferramentas e preparação](PT-BR-Doctor#rio-doctor) |
| `rio init` | [Adicione revisão por IA: conecte ou implante](PT-BR-Hosting#rio-init) |
| `rio deploy` | [Adicione revisão por IA: conecte ou implante](PT-BR-Hosting#rio-deploy) |
| `rio feedback` | [Responda aos achados e acompanhe o histórico](PT-BR-Feedback#rio-feedback) |
| `rio findings` | [Responda aos achados e acompanhe o histórico](PT-BR-Feedback#rio-findings) |
| `rio suppressions` | [Aplique ou recuse propostas de supressão](PT-BR-Suppressions#rio-suppressions) |
| `rio suppressions list` | [Aplique ou recuse propostas de supressão](PT-BR-Suppressions#rio-suppressions-list) |
| `rio suppressions apply` | [Aplique ou recuse propostas de supressão](PT-BR-Suppressions#rio-suppressions-apply) |
| `rio suppressions decline` | [Aplique ou recuse propostas de supressão](PT-BR-Suppressions#rio-suppressions-decline) |
| `rio eval` | [Avalie o Rio com casos rotulados](PT-BR-Evaluation#rio-eval) |
| `rio eval noise` | [Avalie o Rio com casos rotulados](PT-BR-Evaluation#rio-eval-noise) |
| `rio eval import-incident` | [Avalie o Rio com casos rotulados](PT-BR-Evaluation#rio-eval-import-incident) |

<!-- command-index:end -->

<!-- schema-topics:start -->

## Tabelas completas dos schemas

- [Campos de perfil](PT-BR-Modules#campos-de-perfil)
- [Campos do ambiente QA](PT-BR-Modules#campos-do-ambiente-qa)
- [Campos de jornada](PT-BR-Modules#campos-de-jornada)
- [Campos de dados iniciais](PT-BR-Modules#campos-de-dados-iniciais)
- [Campos de fixtures](PT-BR-Modules#campos-de-fixtures)

<details>
<summary>Páginas compactas de consulta anteriores</summary>

Os endereços existentes continuam disponíveis. Prefira as tabelas completas acima para leitura; agentes podem consultar seções pequenas com `rio docs`.

- [profile-fields-1](PT-BR-Profile-Fields-1)
- [profile-fields-2](PT-BR-Profile-Fields-2)
- [qa-config-fields-1](PT-BR-Qa-Config-Fields-1)
- [qa-journey-fields-1](PT-BR-Qa-Journey-Fields-1)
- [qa-seed-fields-1](PT-BR-Qa-Seed-Fields-1)
- [qa-fixtures-fields-1](PT-BR-Qa-Fixtures-Fields-1)
- [qa-config-fields-2](PT-BR-Qa-Config-Fields-2)

</details>

<!-- schema-topics:end -->

O comando interno `rio prepare` é exclusivo do runner. Ele não faz parte dos fluxos normais de uso.

<!-- commands:start -->

<details>
<summary>Todas as opções dos comandos</summary>

## Referência de comandos

### `rio`

| Argumento | Significado | Padrão / valores |
| --- | --- | --- |
| `--help` | Mostra sintaxe e opções do comando. | `—` |
| `--version` | Mostra versão, plataforma de destino e commit. | `—` |

</details>

<!-- commands:end -->

---
Documentação para Rio 0.1.0 · [código 1428a76](https://github.com/pixelinfinito/rio/tree/1428a76f4c6557f404d36b9fd5b4748c7a34250f). Confira sua versão com `rio --version`. Docs `f10f49164ba8`.
