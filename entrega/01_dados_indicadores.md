# 01 — Dados e indicadores

## 1. Problemas encontrados nos dados brutos e decisão de tratamento

Identificador da preparação: `DATA-e57dcec83619430790e425261ff6edc1`

| Problema | Onde observei (tela ou arquivo) | Quantidade | Decisão (preservar, corrigir, marcar) e justificativa |
|---|---|---|---|
| Registros duplicados por ID (`duplicate_record_ids`) | Tela *Dados* e `entrega/evidencias/evidencias.json` (`DATA-e57dcec83619430790e425261ff6edc1`) | `10` | Corrigir (remover duplicatas por ID): garante unicidade e evita dupla contagem nas análises. |
| Valores de churn ausentes (`missing_churn`) | Tela *Dados* e `entrega/evidencias/evidencias.json` (`DATA-e57dcec83619430790e425261ff6edc1`) | `12` | Corrigir (imputar mediana do próprio módulo): preserva consistência sem introduzir valores arbitrários; rótulos de defeitos ausentes não foram preenchidos sem evidência suficiente. |
| Vínculos de defeitos incoerentes (`inconsistent_defect_links`) e correções declaradas sem teste (`declared_fixes_without_test`) | Tela *Dados* e `entrega/evidencias/evidencias.json` (`DATA-e57dcec83619430790e425261ff6edc1`) | `6` vínculos incoerentes; `41` correções sem teste | Marcar e preservar para auditoria: sinaliza para investigação posterior sem descartar informações potencialmente relevantes. |

## 2. As quatro leituras do módulo atribuído

Módulo: conferir na tela *Dados* / módulo atribuído · Janela: versões 1 a 20. Os valores numéricos exatos de cada leitura para o módulo na janela de versões 1 a 20 devem ser transcritos da tela *Dados* / cálculo local (o JSON exportado registra os totais da preparação `DATA-e57dcec83619430790e425261ff6edc1` e os escores/execuções por candidato).

### Leitura 1 — Churn

- Valor bruto: conferir na tela *Dados* · Valor tratado: imputado pela mediana do módulo em `DATA-e57dcec83619430790e425261ff6edc1` (`12` ausentes tratados)
- O que significa: volume/intensidade de alterações de código no módulo no período/janela analisada.
- O que NÃO significa: não comprova por si só que o módulo tem defeitos nem indica a causa raiz de falhas.

### Leitura 2 — Frequência de mudanças

- Valor: conferir na tela *Dados* (versões 1 a 20)
- O que significa: com que frequência o módulo sofre modificações ao longo da janela observada.
- O que NÃO significa: maior frequência de mudanças não significa necessariamente maior taxa de defeitos ou baixa qualidade.

### Leitura 3 — Defeitos

- Valor: conferir na tela *Dados* / registros de defeitos (rótulos ausentes não preenchidos sem evidência)
- O que significa: ocorrência de defeitos registrados/associados ao módulo no recorte analisado.
- O que NÃO significa: ausência de defeito registrado não garante ausência de falhas latentes ou não cobertas.

### Leitura 4 — Correção declarada × correção verificada

- Declaradas: `5` correções declaradas (`BUG-001` a `BUG-005`) em `CAND-A` e `CAND-C` (`0` em `CAND-B`); `41` sem teste na preparação `DATA-e57dcec83619430790e425261ff6edc1` · Verificadas: `5` verificadas no `GATE-f7c3f5e0a72745228d14b2fb0448210b` (`CAND-A`) e `GATE-57675c0ff0e3463f99a1f7ffa1fac707` (`CAND-C`)
- O que significa: compara o que foi declarado como corrigido com o que foi efetivamente reproduzido e verificado por evidência/teste.
- O que NÃO significa: declarar uma correção não equivale a tê-la verificado ou comprovado no código/testes.

## 3. Como as leituras se relacionam sem se confundirem

Churn alto ou mudanças frequentes indicam atividade intensa em um módulo e ajudam a priorizar onde olhar, mas não provam defeitos nem substituem testes. Um módulo com muito churn pode estar estável se tiver bons testes e poucas falhas, enquanto um módulo com pouco churn pode concentrar falhas críticas ou correções não verificadas. Separar churn, frequência de mudanças, defeitos e correções verificadas evita confundir volume de alteração com qualidade real ou conclusão de correção.