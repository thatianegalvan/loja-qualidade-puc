# 06 — Uso responsável da IA e reflexão ética

## Declaração de uso de IA

- **Ferramenta:** Gemini.
- **Data e horário:** 14/12/2026, período da tarde.
- **Finalidade:** Gerar e revisar os casos de teste `IA-FRONTEIRA-01` e `IA-RISCO-02`, conferir schemas e apoiar a organização dos documentos em `entrega/`.
- **Prompt e resposta original:** `03_casos_ia/prompt_completo.txt` e `03_casos_ia/resposta_bruta.txt`.
- **Outros usos:** Apoio na revisão textual, conferência de identificadores (`RUN-`, `GATE-`, `BUG-`) e análise dos resultados de `validar_entrega.py`, sem alteração manual dos JSONs de evidências.

**Verificações humanas realizadas:**
- Conferência dos requisitos `REQ-EST-001` e `REQ-PED-002`, incluindo cálculos e limites.
- Validação do arquivo `casos.json` conforme o schema e revisão dos casos antes da execução.
- Conferência dos identificadores de execução e dos Gates com as telas e evidências.
- Execução de `validar_entrega.py` para identificar inconsistências e pendências.

## Perguntas críticas

### P1 — O que foi enviado à IA? Havia dados pessoais ou sigilosos?

Foram enviados requisitos, regras de negócio do laboratório didático Loja Qualidade, trechos de schemas, identificadores de execuções e avaliações dos Gates, além de capturas de tela e saídas do ambiente local.

Não foram utilizados dados reais de clientes ou informações sigilosas de produção. O ambiente utilizava dados fictícios e simulações locais. Também evitei compartilhar credenciais e segredos.

### P2 — Quais afirmações da IA foram verificadas ou corrigidas?

Verifiquei o caso `IA-FRONTEIRA-01` com base no requisito `REQ-EST-001`, confirmando o cálculo: 5 unidades disponíveis menos 5 solicitadas resultam em estoque zero.

No caso `IA-RISCO-02`, corrigi campos incompatíveis com o contrato do executor: ajustei `scenario_type` para `relevant_risk`, removi `repeat_attempt` e substituí `orders_created: 1` por `order_count: 1`.

Também comparei os resultados nas telas de execução, identificando a falha da `RUN-cc377bf1c4924c36bb3ce9cccb636106`, com duas ordens criadas em CAND-B, e a aprovação da execução em CAND-C.

### P3 — Cite um erro ou excesso de confiança da IA.

A IA inicialmente sugeriu campos incompatíveis com o schema aceito pelo validador e executor, demonstrando que suas respostas podem conter informações tecnicamente incorretas.

Também houve uma suposição de que uma execução recente já estava registrada em `evidencias.json`. Corrigi essas questões consultando o schema, executando os testes, exportando as evidências e verificando o resultado com `grep` e `validar_entrega.py`.

### P4 — Quais decisões foram exclusivamente humanas?

As decisões de aprovar ou rejeitar os casos de teste, realizar commits, executar o reset destrutivo, recomendar a release de CAND-A e bloquear CAND-B e CAND-C foram exclusivamente minhas.

Essas decisões exigem análise crítica e responsabilidade profissional, pois a IA não compreende todo o contexto do negócio e pode interpretar requisitos incorretamente.

### P5 — Quais riscos da LGPD surgiriam com dados reais?

Três riscos principais seriam:

- **Minimização:** Expor nomes, CPFs, endereços ou dados de pedidos desnecessários. Medida: anonimizar ou mascarar informações antes dos testes.
- **Compartilhamento com terceiros:** Ferramentas externas de IA podem processar dados em servidores de terceiros ou no exterior. Medida: exigir autorização, base legal e controles de segurança, priorizando dados sintéticos.
- **Finalidade e retenção:** Utilizar dados de clientes para finalidades diferentes das autorizadas ou armazená-los por tempo excessivo. Medida: limitar o uso à finalidade permitida e estabelecer políticas de retenção e descarte.

### P6 — O escore de risco poderia prejudicar pessoas?

Sim. Utilizar o escore para avaliar ou punir desenvolvedores seria inadequado, pois ele representa uma estimativa técnica, não uma prova de responsabilidade individual.

Seu uso deve ser limitado à priorização de investigações e à avaliação da qualidade do software, nunca como instrumento de punição profissional.

### P7 — Quem responde se a release falhar em produção?

A responsabilidade é humana e envolve os profissionais e gestores responsáveis pela decisão de engenharia.

O Gate aplica critérios determinísticos e a IA oferece apoio, mas nenhum dos dois assume responsabilidade pela liberação. Mesmo com CAND-A aprovado, com 85,02% de cobertura, permanecem riscos residuais, incluindo 16 das 153 linhas não cobertas, que precisam ser considerados antes da decisão final.

### P8 — O que faria diferente para reduzir erros da IA?

Forneceria prompts mais específicos, incluindo o schema completo, campos obrigatórios, tipos permitidos, requisitos literais e exemplos válidos.

Também exigiria justificativas baseadas nos requisitos e manteria a revisão humana e a execução real como etapas obrigatórias antes de aceitar qualquer caso de teste gerado.

## Síntese sobre a LGPD

Embora o laboratório utilize dados fictícios, em um ambiente real adotaria dados sintéticos ou anonimizados, restringiria o envio de informações pessoais a ferramentas externas, reduziria o período de retenção de logs e evidências e reforçaria os controles de acesso e auditoria.

A atividade demonstrou que a IA pode apoiar o trabalho de QA, mas suas respostas precisam ser verificadas. A decisão técnica e a responsabilidade profissional continuam sendo humanas.