# 04 — Cobertura e Quality Gate

## Regras e estados do Gate

Na configuração `v1` do Quality Gate, o limiar mínimo de cobertura é `80,00%` e o limiar de bloqueio por risco é `>= 0,80`, avaliados de forma determinística a partir das evidências registadas no aplicativo (sem sobreposição por justificativa humana ou assistente)[cite: 12, 19, 39].

- **Três estados finais do Gate:**
  - **Aprovado:** quando todas as regras exigidas para o candidato são atendidas conforme os limiares definidos e há evidência válida para sustentá-las[cite: 11, 19].
  - **Bloqueado / reprovado:** quando uma ou mais regras determinantes falham ou bloqueiam o candidato na configuração avaliada[cite: 11, 32, 39].
  - **Pendente / inconclusivo por evidência:** quando faltam evidências necessárias para concluir a avaliação do candidato (ausência de evidência não equivale a aprovação)[cite: 11, 12].
- **Três status de regra:**
  - **Aprovada (`pass`):** a regra foi avaliada com evidência presente e o resultado cumpriu o critério/limiar[cite: 19, 32, 39].
  - **Reprovada (`fail`):** a regra foi avaliada com evidência presente e o resultado violou o critério/limiar[cite: 32, 39].
  - **Ausente:** não existe evidência suficiente registada para avaliar a regra naquele momento[cite: 11, 12].
- **"Não aplicável (`na` / não aplicável):"** indica que a regra não se aplica ao candidato ou contexto avaliado (como quando o candidato não declara correções), diferindo de ter evidência ausente para uma regra aplicável[cite: 11, 32].

## Candidatos

### CAND-A

- Execução completa (RUN-...): `RUN-f9bf466cbf8640b7a8a7da4595d699c7` · Cobertura (linhas cobertas/consideradas e %): `137/153 linhas (85,02%, cobertura full)`[cite: 13]
- Avaliação do Gate (GATE-...) e estado final: `GATE-f7c3f5e0a72745228d14b2fb0448210b` — `APROVADO` (`CONFIGURAÇÃO V1 · 14/12/2026 ÀS 17:04`)[cite: 19]
- Regras determinantes e por quê: todas as regras da configuração `v1` passaram (`pass`) — cobertura em `85,02%` (`137/153` linhas, acima de `80,00%`), `10 de 10` testes obrigatórios aprovados, nenhum defeito crítico aberto, `5` correções declaradas verificadas, risco predito em `0.091647` para cupons e carrinho (`< 0.80`) e evidências íntegras para o candidato e cenário[cite: 13, 19].

### CAND-B

- Execução completa (RUN-...): `RUN-74ace97d9b6841cc9090d74c318f5165` · Cobertura (linhas cobertas/consideradas e %): `130/153 linhas (79,71%, cobertura full)`[cite: 26]
- Avaliação do Gate (GATE-...) e estado final: `GATE-8f49bc26a9c24e8b82a067854b57c2a9` — `BLOQUEADO` (`CONFIGURAÇÃO V1 · 14/12/2026 ÀS 17:11`)[cite: 32]
- Regras determinantes e por quê: bloqueado de forma determinística porque quatro regras falharam (`fail`) — cobertura em `79,71%` (`130/153` linhas, abaixo de `80,00%`), defeito crítico aberto (`BUG-003`), cinco testes obrigatórios reprovados (`T-CUP-EXPIRADO`, `T-CUP-PERCENTUAL`, `T-EST-LIMITE`, `T-PED-IDEMPOTENCIA` e `T-PED-RECALCULO`) e risco predito em `0.978231` (`>= 0.80`) em cupons, carrinho, estoque e checkout — enquanto `Correções declaradas` ficou como não aplicável (`na`) por não haver correções declaradas e `Integridade das evidências` passou (`pass`)[cite: 26, 32].

### CAND-C

- Execução completa (RUN-...): `RUN-298297bb4f614c859b545ad80b356a75` · Cobertura (linhas cobertas/consideradas e %): `137/153 linhas (85,02%, cobertura full)`[cite: 33]
- Avaliação do Gate (GATE-...) e estado final: `GATE-57675c0ff0e3463f99a1f7ffa1fac707` — `BLOQUEADO` (`CONFIGURAÇÃO V1 · 14/12/2026 ÀS 17:14`)[cite: 39]
- Regras determinantes e por quê: apesar de apresentar a mesma cobertura (`85,02%`, `137/153` linhas), `10 de 10` testes obrigatórios aprovados, nenhum defeito crítico aberto, `5` correções declaradas verificadas e evidências íntegras, o candidato foi bloqueado porque a regra de `Risco predito` falhou (`fail`) com `checkout=0.999724`, ultrapassando o limiar de bloqueio `>= 0.80`[cite: 33, 39].

## Cobertura: o que o número diz e o que não diz

O percentual de cobertura medido no laboratório indica apenas quais linhas do escopo considerado/instrumentado foram exercitadas durante a execução da suíte de testes[cite: 13, 18, 26, 33]. Ele difere da cobertura de outras ferramentas (como cobertura de ramificações/decisões, mutação, testes E2E ou cobertura de requisitos/regras de negócio) porque executar uma linha não garante que todas as condições lógicas ou cenários foram testados, nem que o escopo instrumentado cubra todas as camadas do sistema.

Além disso, a cobertura não prova a qualidade do oráculo: um teste pode cobrir linhas e passar sem verificar adequadamente a regra de negócio, limites exatos ou efeitos colaterais. Por isso, o Gate avalia também o risco predito, defeitos críticos, testes obrigatórios, correções declaradas e integridade das evidências — explicando por que `CAND-A` e `CAND-C`, ambos com `85,02%` de cobertura, tiveram resultados opostos (`APROVADO` vs. `BLOQUEADO`)[cite: 19, 33, 39].

## Evidência ausente (etapa 6)

- Avaliação do Gate após o reset (GATE-..., do arquivo `evidencias_pos_reset.json`): `GATE-8b6fc8783da642ca8e1fa47806a7aaba` — `EVIDENCIAS_INSUFICIENTES` (`CONFIGURAÇÃO V1 · 14/12/2026 ÀS 17:25`)[cite: 40]
- Regras com evidência ausente e o que faltava: `Testes obrigatórios` (`missing` — sem execução completa compatível com candidato, cenário e revisão), `Cobertura` (`missing` — cobertura real ausente ou sem denominador), `Correções declaradas` (`missing` — sem comparação pertinente para `BUG-001` a `BUG-005`) e `Integridade das evidências` (`missing` — evidências removidas ou ainda não geradas após o reinício)[cite: 37, 38, 40].
- Diferença entre "ausente" e "não aplicável" e por que ausente nunca equivale a aprovado: "ausente" (`missing`) significa que falta evidência exigida para avaliar uma regra pertinente ao contexto; "não aplicável" (`na`) significa que a regra não se aplica àquele candidato ou cenário (como quando não há correções declaradas). A ausência de evidência nunca equivale a aprovado porque a falta de prova não demonstra conformidade com os critérios do Gate — levando ao estado `EVIDENCIAS_INSUFICIENTES`[cite: 11, 29, 40].
- Ação que supriu a evidência e novo estado: execução da suíte/evidências aplicáveis e nova avaliação do Gate após o reinício, seguida da exportação de `entrega/evidencias/evidencias_pos_reset.json` (com registro do novo estado após a reavaliação)[cite: 11, 37].