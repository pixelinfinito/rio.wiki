[Início](PT-BR-Start) · [Guias](PT-BR-Guides) · [English](EN-Budgets) · **Português (Brasil)**

# Ajuste profundidade, tempo e uso de modelos

## Objetivo

Escolher a profundidade e limitar recursos sem tratar uma execução incompleta como resultado limpo.

## Pré-requisitos

Presets exigem endpoint online configurado. Inspecione o perfil resolvido e os preços do provedor antes de aumentar limites.

## Passos

Use `rio review --preset standard` para revisão cotidiana equilibrada. Quick seleciona critical-only/fast; Standard, balanced/fast; Deep, thorough/deep. `--deep` é um atalho e conflita com `--preset`. Valores explícitos de evidência/quantidade do perfil mantêm prioridade.

Um perfil pode limitar tempo e tokens:

```yaml
version: 1
name: bounded
extends: rio/base
budget:
  fast:
    wall_time: 5m
    tokens: 100000
    verify_tokens: 20000
    agents_max: 3
```

Salve como perfil, execute `rio profile validate CAMINHO` e inspecione com `rio profile show CAMINHO`. O exemplo muda limites; não adiciona modelos. `verify_tokens` cobre os dois turnos de cada votante; `tokens` é o limite de toda a revisão. `budget.fast.qa`/`budget.deep.qa` controla tempo total/por célula/reexecução, tokens e bytes de evidências. A referência gerada lista os campos exatos.

## Resultados esperados

Relatórios expõem uso, leituras/gravações de cache, origem dos preços e trabalho incompleto. Custo ausente não significa custo zero. Limites são tetos, não estimativas. O schema não possui `cost_usd` no orçamento; controle tempo/tokens/agentes e acompanhe o custo medido.

O perfil QA usa 500.000 tokens de revisão e 60.000 por votante em fast; deep usa 1.000.000 e 120.000. Capturas consomem tokens de visão. Padrões gerais e substituições explícitas podem diferir; consulte `profile show` na versão instalada.

## Solução de problemas

Se o limite acabar, confira etapas/células canceladas antes de aumentá-lo. Pausar a fila local de QA não pausa o relógio. Chamadas falhas com uso desconhecido podem manter reservas. Hipóteses reaproveitadas continuam sendo verificadas; desativar seu cache não desativa todos os caches. O conselho acrescenta membros/rodadas/experimentos com limites próprios.

## Próximos passos

[Escolha provedores](PT-BR-Providers), [ajuste perfis](PT-BR-Profiles) ou [entenda o conselho](PT-BR-Council).

---
Documentação para Rio 0.1.0 · [código 1428a76](https://github.com/pixelinfinito/rio/tree/1428a76f4c6557f404d36b9fd5b4748c7a34250f). Confira sua versão com `rio --version`. Docs `f10f49164ba8`.
