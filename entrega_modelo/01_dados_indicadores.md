# 01 — Dados e indicadores

Limite sugerido: 900 palavras. Cite o identificador `DATA-...` da sua preparação de dados (tela *Dados*).

## 1. Problemas encontrados nos dados brutos e decisão de tratamento

Identificador da preparação: DATA-e57dcec83619430790e425261ff6edc1

| Problema | Onde observei (tela ou arquivo) | Quantidade | Decisão (preservar, corrigir, marcar) e justificativa |
|---|---|---|---|
| Duplicate record ids | Tela Dados / `data/raw` (1.000 obs., seed 20260615) | 10 (1,00%) | Corrigir/remover duplicidades por ID na preparação determinística para evitar dupla contagem em análises agregadas. |
| Missing churn | Tela Dados / `data/raw` | 12 (1,20%) | Corrigir por imputação determinística pela mediana do próprio módulo, preservando o registo bruto sem enviesar por valores extremos. |
| Inconsistent defect links | Tela Dados / `data/raw` | 6 (0,60%) | Marcar e preservar sem inventar vínculos, mantendo rastreabilidade para auditoria sem fabricar rótulos. |
| Declared fixes without test | Tela Dados / `data/raw` | 41 (4,10%) | Preservar e marcar para análise crítica: declarar correção no histórico não equivale a correção verificada por teste. |

## 2. As quatro leituras do módulo atribuído

Módulo: Estoque · Janela: versões 1 a 20. Informe o valor nos dados **brutos** e nos **tratados** quando houver diferença, e como calculou (tela, planilha ou código).

### Leitura 1 — Churn

- Valor bruto: conforme registo bruto em `data/raw` (imputação de 12 ausentes pela mediana do módulo na preparação `DATA-e57dcec83619430790e425261ff6edc1`) · Valor tratado: 3305 na tela Métricas (`estoque`, versões 1 a 20)
- O que significa: soma de linhas adicionadas e removidas no código do módulo `estoque` nas versões 1 a 20, sem dupla contagem do mesmo `change_id`; mede volume de alteração de código.
- O que NÃO significa: não significa perda de clientes ("churn" de utilizadores/contratos) nem comprova por si só presença ou ausência de defeitos funcionais.

### Leitura 2 — Frequência de mudanças

- Valor: 67 na tela Métricas (`estoque`, versões 1 a 20)
- O que significa: quantidade de commits distintos associados ao módulo `estoque` dentro da janela das versões 1 a 20.
- O que NÃO significa: não mede volume de linhas alteradas nem severidade ou impacto de negócio de cada alteração.

### Leitura 3 — Defeitos

- Valor: 3 na tela Métricas (`estoque`, versões 1 a 20)
- O que significa: contagem de rótulos sintéticos de defeito registados no módulo `estoque` na janela analisada.
- O que NÃO significa: não é densidade de defeitos (não está normalizada por tamanho ou volume de código/mudanças) e não esgota eventuais falhas ainda não rotuladas ou não testadas.

### Leitura 4 — Correção declarada × correção verificada

- Declaradas: conforme histórico/registos do módulo `estoque` (com 41 registos globais de correção declarada sem teste nos dados brutos) · Verificadas: registos com comprovação de verificação por teste
- O que significa: separa alterações que apenas declaram correção de defeito daquelas que possuem verificação objetiva por caso de teste.
- O que NÃO significa: uma mensagem ou declaração de "fix" não significa que o defeito foi efetivamente resolvido ou coberto por testes.

## 3. Como as leituras se relacionam sem se confundirem

Um churn elevado (`3305`) e uma frequência alta (`67` commits) no módulo `estoque` nas versões 1 a 20 indicam intensa atividade de manutenção ou evolução no código, o que pode aumentar a superfície de regressão e justificar maior atenção de teste. Contudo, essas métricas não provam causalidade direta sobre os `3` defeitos registados nem substituem a verificação funcional dos requisitos do módulo (`REQ-EST-001` e `REQ-PED-002`). Da mesma forma, uma correção declarada sem teste não equivale a correção verificada, e o escore predito (`0,978` no modelo `risk-logreg-v1`) funciona como sinal estatístico de priorização, nunca como prova isolada de falha.
```[cite: 15, 16, 17, 20]

*(Dica: se quiseres confirmar o número exato de linhas do módulo `estoque` nos dois CSVs em `data/raw` para colocar no campo **Valor bruto** da Leitura 1, podes ver diretamente na tela **Dados** ou contar no terminal com `grep -c "estoque" data/raw/module_versions.csv`.)*[cite: 16, 19]

Assim que gravares o `01_dados_indicadores.md`, fizeres o *commit* no Git e atualizares a linha da **Etapa 2** no `00_identificacao.md`, avisa para passarmos à **Etapa 3 (Modelo de risco / `02_modelo_risco.md`)**!