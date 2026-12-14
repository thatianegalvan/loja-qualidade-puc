# 05 — Decisão de release

## Recomendação

| Candidato | Recomendação (liberar / bloquear / liberar com condições) | Evidência principal (ID) |
|---|---|---|
| CAND-A | liberar com condições | `GATE-f7c3f5e0a72745228d14b2fb0448210b` / `RUN-f9bf466cbf8640b7a8a7da4595d699c7` |
| CAND-B | bloquear | `GATE-8f49bc26a9c24e8b82a067854b57c2a9` / `RUN-74ace97d9b6841cc9090d74c318f5165` |
| CAND-C | bloquear | `GATE-57675c0ff0e3463f99a1f7ffa1fac707` / `RUN-298297bb4f614c859b545ad80b356a75` |

**Candidato recomendado para a release (ou "nenhum"):** `CAND-A` (recomendado com condições para validação em ambiente real, por ser o único candidato com avaliação `APROVADO` no Quality Gate `v1`).

## Justificativa baseada em evidências

- **CAND-A:** na avaliação `GATE-f7c3f5e0a72745228d14b2fb0448210b` (configuração `v1`), obteve estado `APROVADO`: execução completa `RUN-f9bf466cbf8640b7a8a7da4595d699c7` (`CENARIO-BETA@SCENARIO-V1`, `LAB-V1`) com `10 de 10` testes obrigatórios aprovados, cobertura de `85,02%` (`137/153` linhas, acima do piso de `80,00%`), `0` defeitos críticos abertos, `5` correções declaradas reproduzidas e verificadas, risco predito em `0.091647` para cupons e carrinho (`< 0.80`) e integridade das evidências aprovada.
- **CAND-B:** na avaliação `GATE-8f49bc26a9c24e8b82a067854b57c2a9`, recebeu estado `BLOQUEADO` por quatro falhas: cobertura em `79,71%` (`130/153` linhas na execução `RUN-74ace97d9b6841cc9090d74c318f5165`, abaixo de `80,00%`), defeito crítico aberto (`BUG-003`), `5` testes obrigatórios reprovados (`T-CUP-EXPIRADO`, `T-CUP-PERCENTUAL`, `T-EST-LIMITE`, `T-PED-IDEMPOTENCIA` e `T-PED-RECALCULO`) e risco predito em `0.978231` (`>= 0.80`) em cupons, carrinho, estoque e checkout. Além disso, o caso adicional `IA-RISCO-02` falhou em `RUN-cc377bf1c4924c36bb3ce9cccb636106` (`order_count: 2`, `created_second: true`).
- **CAND-C:** apesar de alcançar `85,02%` de cobertura (`137/153` linhas) e `10 de 10` obrigatórios aprovados em `RUN-298297bb4f614c859b545ad80b356a75`, bem como passar nos casos adicionais `IA-FRONTEIRA-01` (`RUN-da55fde6cc1848219c0342db8adb3088`) e `IA-RISCO-02` (`RUN-90d8fc87f4bd4c928d0a1379dfcb4873`), recebeu estado `BLOQUEADO` em `GATE-57675c0ff0e3463f99a1f7ffa1fac707` porque o risco predito em `checkout=0.999724` ultrapassou o limiar `>= 0.80`.

## Riscos residuais

- **Trecho não coberto em CAND-A:** na execução `RUN-f9bf466cbf8640b7a8a7da4595d699c7`, `16` das `153` linhas consideradas (`14,98%`) não foram exercitadas, podendo esconder falhas em fluxos alternativos.
- **Comportamento sob cenários distintos:** os resultados de `CAND-A` foram obtidos em `CENARIO-BETA@SCENARIO-V1`; variações de carga, concorrência simultânea na idempotência (`REQ-PED-002`) ou combinações de cupons e estoque não foram testadas exaustivamente.
- **Dependência de evidências vigentes:** após o reinício do ambiente (`GATE-8b6fc8783da642ca8e1fa47806a7aaba`), o estado retornou para `EVIDENCIAS_INSUFICIENTES` (`0/10` executados), mostrando que a aprovação só vale enquanto as evidências compatíveis permanecerem íntegras e atuais.

## Limitações da análise

- **Dados e ambiente sintéticos:** todas as execuções (`RUN-f9bf466cbf8640b7a8a7da4595d699c7`, `RUN-74ace97d9b6841cc9090d74c318f5165`, `RUN-298297bb4f614c859b545ad80b356a75`) operam sobre releases fictícias, banco temporário e sem integração real de pagamento.
- **Escopo da cobertura e casos limitados:** a métrica de `153` linhas mede apenas cobertura de linhas instrumentadas na suíte obrigatória (`10` casos) mais os `2` casos adicionais (`IA-FRONTEIRA-01` e `IA-RISCO-02`), não substituindo cobertura de ramificações, mutação ou testes E2E completos.
- **Natureza estatística do modelo de risco:** os escores (`0.091647` em `CAND-A`, `0.978231` em `CAND-B`, `0.999724` em `CAND-C`) refletem sinais históricos/preditivos e orientam bloqueio preventivo (`>= 0.80`), mas não comprovam causa raiz isolada nem garantem ausência de defeitos onde o escore é baixo.

## Pendências antes de uma release real

- Reexecutar a suíte completa e os casos críticos (`IA-FRONTEIRA-01` e `IA-RISCO-02`) no ambiente pós-reset para eliminar o estado `EVIDENCIAS_INSUFICIENTES` (`GATE-8b6fc8783da642ca8e1fa47806a7aaba`) e revalidar `CAND-A` no servidor.
- Ampliar os testes de integração real com gateway de pagamento, concorrência de pedidos (`REQ-PED-002`) e valores de fronteira além de `stock = 5` (`REQ-EST-001`).
- Reavaliar a recomendação caso surja qualquer defeito crítico (`BUG-...`), falha em caso obrigatório ou elevação do risco predito acima de `0.80` em `CAND-A`.