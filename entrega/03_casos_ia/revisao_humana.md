# Revisão humana dos dois casos

### IA-FRONTEIRA-01

- **Requisito e trecho do requisito que fundamenta o esperado:** `REQ-EST-001` — regra de que o estoque não pode ser excedido e as quantidades são inteiras positivas.
- **Como derivei o esperado a partir do requisito (conta ou regra):** para um estoque disponível de `5` unidades e quantidade solicitada de `5` unidades (limite superior exato permitido), a operação na fronteira é aceita (`5 <= 5`) e o saldo restante passa a `5 - 5 = 0` unidades.
- **O que a IA propôs:** caso de fronteira (`boundary`) com operação `check_stock`, `stock: 5`, `quantity: 5` e resultado esperado `accepted: true`, `stock_after: 0`.
- **O que alterei e por quê (ou "nada", com a verificação feita):** nada nos valores numéricos; conferi que a operação `check_stock` e a conta de fronteira (`5 - 5 = 0`) refletem exatamente o limite inclusivo de `REQ-EST-001` sem inventar comportamento não especificado.
- **Revisão do caso executada no aplicativo (vN):** revisado na tela de Casos de teste até o estado `revisado` (`v4`) antes da execução.
- **Execução (RUN-...), candidato e cenário:** `RUN-da55fde6cc1848219c0342db8adb3088` em `CAND-C · CENARIO-BETA@SCENARIO-V1 · LAB-V1` (cobertura da seleção `55,56%`, `95/153` linhas).
- **Esperado × observado:** esperado `{"accepted": true, "stock_after": 0}` × observado `{"accepted": true, "order_id": 1, "status": "confirmed", "subtotal_cents": 50000, "discount_cents": 0, "total_cents": 50000, "payment_result": "approved", "order_count": 1, "stock_after": 0}`.
- **Interpretação do resultado (passou/falhou: o que isso prova e o que não prova):** passou — comprova que o candidato/cenário testado aceita a compra exatamente no limite do estoque disponível (`5` de `5` unidades) e zera o saldo (`stock_after: 0`), mas não prova que outros valores de fronteira (como `6` unidades ou `0`) ou outros candidatos e cenários se comportam da mesma forma.

### IA-RISCO-02

- **Requisito e trecho do requisito que fundamenta o esperado:** `REQ-PED-002` — regra de que uma chave repetida cria um único pedido (idempotência no checkout).
- **Como derivei o esperado a partir do requisito (conta ou regra):** ao repetir o checkout com a mesma `idempotency_key` (`KEY-001`), a regra exige que apenas `1` pedido seja mantido (`order_count: 1`), sem criar um segundo pedido duplicado.
- **O que a IA propôs:** caso de risco (`risk`) com operação `repeat_checkout`, entradas `idempotency_key: "KEY-001"`, `quantity: 1`, `repeat_attempt: true` e esperado `accepted: true`, `orders_created: 1`.
- **O que alterei e por quê (ou "nada", com a verificação feita):** ajustei `scenario_type` para `"relevant_risk"` (valor exigido pelo schema 1.0), removi o campo não suportado `repeat_attempt` de `inputs` e alinhei o esperado para `"order_count": 1` conforme o contrato real do executor e a regra de idempotência de `REQ-PED-002`.
- **Revisão do caso executada no aplicativo (vN):** revisado na tela de Casos de teste até o estado `revisado` (`v1` / `v2`).
- **Execução (RUN-...), candidato e cenário:** `RUN-90d8fc87f4bd4c928d0a1379dfcb4873` em `CAND-C · CENARIO-BETA@SCENARIO-V1 · LAB-V1` (passou) e `RUN-cc377bf1c4924c36bb3ce9cccb636106` em `CAND-B · CENARIO-ALFA@SCENARIO-V1 · LAB-V1` (falhou; cobertura `53,62%`, `92/153` linhas).
- **Esperado × observado:** esperado `{"accepted": true, "order_count": 1}` × observado em `CAND-C`: `{"accepted": true, "order_count": 1, "stock_after": 4, "same_order": true, "created_second": false}`; observado em `CAND-B`: `{"accepted": true, "order_count": 2, "stock_after": 3, "same_order": false, "created_second": true}`.
- **Interpretação do resultado (passou/falhou: o que isso prova e o que não prova):** em `CAND-C` passou (manteve `order_count: 1`, `same_order: true`, `created_second: false`, `stock_after: 4`), mas em `CAND-B` falhou (`order_count: 2`, `same_order: false`, `created_second: true`, `stock_after: 3`), provando que a idempotência varia entre candidatos/cenários e que `CAND-B` cria pedido duplicado com a mesma chave — sem provar comportamento sob concorrência paralela ou em outros cenários não executados.