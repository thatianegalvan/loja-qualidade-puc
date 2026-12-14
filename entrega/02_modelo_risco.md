# 02 — Modelo de risco

Modelo: `risk-logreg-v1` (atributos: `churn_lines`, `commit_frequency`, `size_loc`, `previous_defects`; `seed`: `20260615`; `data_cut`: `21`).

## 1. Corte temporal

O modelo `risk-logreg-v1` utiliza corte temporal estrito: treina nas versões `1` a `14`, valida nas versões `15` a `17` e realiza o teste final nas versões `18` a `20` (com `data_cut` em `21`). Os atributos são extraídos no fechamento da versão `v` e o rótulo de defeito é conhecido apenas em `v+1`. Não se embaralha o conjunto de dados porque misturar versões quebraria a ordem cronológica e causaria vazamento de dados (data leakage), permitindo que informações de versões futuras ou do próprio rótulo de `v+1` influenciassem o ajuste de versões anteriores.

## 2. Métricas reportadas

| Conjunto | Matriz de confusão (TN, FP / FN, TP) | Precisão | Recall | F1 |
|---|---|---|---|---|
| Validação | TN=66, FP=42 / FN=15, TP=27 | 0,3913 (`39,13%`) | 0,6429 (`64,29%`) | 0,4865 (`48,65%`) |
| Teste final | TN=75, FP=26 / FN=21, TP=28 | 0,5185 (`51,85%`) | 0,5714 (`57,14%`) | 0,5437 (`54,37%`) |
| Linha de base (classe mais frequente) | TN=101, FP=0 / FN=49, TP=0 | 0,0000 (`0,00%`) | 0,0000 (`0,00%`) | 0,0000 (`0,00%`) |

*(Cada conjunto possui `150` observações: na validação, `27 + 15 = 42` positivos reais e `66 + 42 = 108` negativos; no teste final e na linha de base, `28 + 21 = 49` positivos reais e `75 + 26 = 101` negativos.)*

## 3. Interpretação das métricas

A **precisão** mede a proporção de alertas positivos que se confirmaram (`27/69 = 0,3913` na validação; `28/54 = 0,5185` no teste), refletindo o custo de falsos positivos (`FP=42` e `FP=26`). O **recall** indica a fração de defeitos reais detectados (`27/42 = 0,6429` na validação; `28/49 = 0,5714` no teste), expondo os falsos negativos (`FN=15` e `FN=21`) que passaram sem alerta. O **F1** equilibra precisão e recall (`0,4865` na validação; `0,5437` no teste). A linha de base sempre prevê a classe majoritária (negativa: `TN=101`, `FN=49`, `FP=0`, `TP=0`), resultando em precisão e recall iguais a `0,0000` por não acertar nenhum caso positivo (`TP=0`). Os números do teste final não foram usados para ajustar hiperparâmetros nem candidatos demonstrativos para preservar uma avaliação imparcial de generalização.

## 4. Escores dos candidatos: estimativa, não certeza nem culpa

| Candidato | Módulos alterados | Escore(s) | Acima do limiar 0,80? |
|---|---|---|---|
| CAND-A | `cupons`, `carrinho` | `cupons=0.091647`; `carrinho=0.091647` | Não (`< 0,80`) |
| CAND-B | `cupons`, `carrinho`, `estoque`, `checkout` | `0.978231` (nos 4 módulos) | Sim (`>= 0,80`) |
| CAND-C | `checkout` | `checkout=0.999724` | Sim (`>= 0,80`) |

Os dados são inteiramente sintéticos e insuficientes para validar uso em produção. O escore não representa uma probabilidade calibrada de falha em produção, e associação estatística não demonstra causalidade. Ele funciona apenas como sinal técnico de priorização no Gate, nunca como certeza absoluta nem como veredito ou avaliação sobre pessoas.