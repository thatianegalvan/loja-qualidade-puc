# 02 — Modelo de risco

Limite sugerido: 600 palavras. Todos os números vêm da tela *Predição* ou de `artifacts/model/metadata.json`.

## 1. Corte temporal

O modelo `risk-logreg-v1` (seed `20260615`) utiliza corte temporal estrito com versões `1–14` para treino, `15–17` para validação e `18–20` para teste final (`n=150` observações na validação e `n=150` no teste final), com atributos disponíveis no fechamento da versão `v` e rótulo conhecido em `v+1`. Não se embaralham os registos aleatoriamente para evitar vazamento temporal e garantir que dados de versões futuras não influenciem o treino ou a avaliação de versões anteriores, preservando a ordem cronológica real da evolução do software.

## 2. Métricas reportadas

| Conjunto | Matriz de confusão (TN, FP / FN, TP) | Precisão | Recall | F1 |
|---|---|---|---|---|
| Validação | 66, 42 / 15, 27 | 0,391 | 0,643 | 0,486 |
| Teste final | 75, 26 / 21, 28 | 0,519 | 0,571 | 0,544 |
| Linha de base (classe mais frequente) | 101, 0 / 49, 0 | 0,000 | 0,000 | 0,000 |

## 3. Interpretação das métricas

No teste final (`18–20`), o modelo atinge precisão de `0,519` (`28` verdadeiros positivos para `26` falsos positivos), recall de `0,571` (`21` falsos negativos para `28` verdadeiros positivos) e F1 de `0,544`, superando a linha de base da classe mais frequente (`0,000` em precisão, recall e F1, pois esta prevê sempre ausência de defeito e deixa passar os `49` casos positivos). A linha de base ter precisão e recall iguais a zero significa que ela não identifica nenhum caso positivo real. Os números do teste final não são usados para ajustar hiperparâmetros nem selecionar candidatos demonstrativos, evitando enviesamento otimista da estimativa final.

## 4. Escores dos candidatos: estimativa, não certeza nem culpa

| Candidato | Módulos alterados | Escore(s) | Acima do limiar 0,80? |
|---|---|---|---|
| CAND-A | CUPONS, CARRINHO (conforme cartões exibidos) | 0,092 | Não |
| CAND-B | CUPONS, CARRINHO, ESTOQUE, CHECKOUT (conforme cartões exibidos) | 0,978231 | Sim |
| CAND-C | CHECKOUT (conforme cartão exibido) | 1,000 | Sim |

O escore do modelo `risk-logreg-v1` (entre `0` e `1`) é calculado a partir de dados sintéticos e não representa uma probabilidade calibrada de falha em produção nem comprova relação causal. Uma pontuação elevada indica apenas maior prioridade de atenção ou inspeção sob a ótica do modelo, nunca certeza absoluta de defeito nem culpa ou julgamento sobre pessoas ou equipas. A decisão de qualidade e de *release* deve sempre combinar estes sinais com evidências de teste, requisitos e análise crítica.