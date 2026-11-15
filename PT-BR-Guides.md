[Início](PT-BR-Start) · [Referência](PT-BR-Reference) · [English](EN-Guides) · **Português (Brasil)**

# Guias por tarefa

Nesta página:

- [Comece](#comece)
- [Configure](#configure)
- [Hospede e colabore](#hospede-e-colabore)
- [QA no navegador](#qa-no-navegador)
- [Opere e automatize](#opere-e-automatize)

Escolha uma tarefa e siga seus pré-requisitos e próximos passos.

## Comece

- [Instale, atualize e remova o Rio](PT-BR-Installation) — Preparação local: instale, verifique, atualize ou remova o Rio.
- [Sua primeira revisão local](PT-BR-Review) — Local: escolha alterações e faça a primeira revisão sem conta.
- [Diagnostique ferramentas e preparação](PT-BR-Doctor) — Diagnóstico local e do endpoint, quando configurado.
- [Entenda achados e relatórios](PT-BR-Results) — Todos os fluxos: interprete evidências, verificações incompletas e códigos de saída.
- [Use o terminal interativo](PT-BR-Tui) — Controles do terminal para selecionar, examinar e exportar resultados.

## Configure

- [Ajuste verificações com perfis](PT-BR-Profiles) — Configuração local: selecione verificações, herança e política de falha.
- [Configure sua máquina](PT-BR-Configuration) — Ajustes da máquina, variáveis de ambiente e precedência.
- [Etapas, regras, adaptadores e campos](PT-BR-Modules) — Referência: módulos do pipeline, adaptadores e tabelas completas dos schemas.
- [Ajuste profundidade, tempo e uso de modelos](PT-BR-Budgets) — Revisão por IA: controle profundidade, verificação e limites dos modelos.
- [Escolha provedores e rotas de modelos](PT-BR-Providers) — Exige endpoint: configure credenciais de provedores e rotas de modelos.

## Hospede e colabore

- [Adicione revisão por IA: conecte ou implante](PT-BR-Hosting) — Preparação de IA: conecte o endpoint da equipe ou implante na sua conta.
- [Revise pull requests com a equipe](PT-BR-Github) — Exige endpoint + App: revise PRs automaticamente ou pela CLI.
- [Responda aos achados e acompanhe o histórico](PT-BR-Feedback) — Exige endpoint: registre respostas e acompanhe achados entre rodadas.
- [Aplique ou recuse propostas de supressão](PT-BR-Suppressions) — Exige endpoint: revise propostas antes de alterar a política do repositório.
- [Revise segurança com evidências](PT-BR-Security) — IA hospedada: selecione catálogos de segurança e interprete níveis de evidência.
- [Use o conselho independente](PT-BR-Council) — IA hospedada opcional: configure fornecedores independentes e leia resultados parciais.

## QA no navegador

- [Sua primeira execução de QA no navegador](PT-BR-Qa) — Exige Linux com Docker + acesso a modelo: prepare e execute jornadas no navegador.
- [Mantenha jornadas e orientações dos responsáveis](PT-BR-Qa-Journeys) — QA: escreva, valide e sincronize jornadas e orientações.
- [Prepare dados sintéticos e serviços simulados](PT-BR-Qa-Seeds) — QA: crie dados sintéticos e restaure serviços/arquivos isolados.
- [Examine evidências de QA e recomendações de UX](PT-BR-Qa-Evidence) — QA: examine capturas, DOM, traces e estado da verificação.

## Opere e automatize

- [Use o Rio em CI e análise de código](PT-BR-Ci) — Automação: escolha formatos, política de saída e envio de análise de código.
- [Entenda dados, cache e modo offline](PT-BR-Cache) — Todos os fluxos: entenda os dados armazenados e os limites do modo offline.
- [Dê documentação ao agente pela CLI](PT-BR-Docs) — Sempre offline: forneça respostas pequenas e compatíveis com a versão pelo executável.
- [Avalie o Rio com casos rotulados](PT-BR-Evaluation) — Contribuidores: execute avaliações rotuladas e entenda critérios de qualidade pendentes.
- [Solução de problemas e perguntas frequentes](PT-BR-Troubleshooting) — Encontre o sintoma, execute um diagnóstico e escolha uma correção.
- [Glossário](PT-BR-Glossary) — Entenda perfis, endpoints, achados, evidências e outros termos.
- [Mantenha e publique a documentação](PT-BR-Maintenance) — Contribuidores: edite, traduza, valide, capture e publique a documentação.

Tabelas de opções são geradas pelo parser da CLI em cada guia responsável. Campos de schemas e módulos ficam em [Módulos](PT-BR-Modules). O comando interno `rio prepare` é exclusivo do runner, não um comando comum de usuário.

---
Documentação para Rio 0.1.0 · [código 1428a76](https://github.com/pixelinfinito/rio/tree/1428a76f4c6557f404d36b9fd5b4748c7a34250f). Confira sua versão com `rio --version`. Docs `f10f49164ba8`.
