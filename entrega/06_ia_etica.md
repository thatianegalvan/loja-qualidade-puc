# 06 — Uso responsável da IA e reflexão ética

### Declaração de uso de IA

- **Ferramenta e versão:** Gemini (assistente de IA usado nesta sessão de laboratório).
- **Data e hora do uso:** 14/12/2026 (tarde, durante a execução e consolidação das etapas do laboratório).
- **Para que usei:** gerar e revisar os dois casos de teste adicionais (`IA-FRONTEIRA-01` e `IA-RISCO-02`), conferir schema/revisão humana e apoiar a organização e revisão textual dos entregáveis em `entrega/`.
- **Onde está o prompt completo e a resposta bruta:** `03_casos_ia/prompt_completo.txt` e `03_casos_ia/resposta_bruta.txt`
- **Usei IA em outras partes do trabalho?** Sim: apoio na revisão de estrutura e redação dos documentos em `entrega/` e na conferência de comandos/identificadores (`RUN-`, `GATE-`, `BUG-`) e saídas do `validar_entrega.py` (sem alterar manualmente os JSONs de evidências em `entrega/evidencias/`).
- **Verificações humanas realizadas (lista):**
  - Conferi os requisitos (`REQ-EST-001` e `REQ-PED-002`), fórmulas/contas e limites de fronteira e idempotência.
  - Validei o `03_casos_ia/casos.json` contra o schema esperado e revisei os casos no aplicativo até o estado revisado antes de executar.
  - Cruzei os identificadores `RUN-...` (`RUN-da55fde6cc1848219c0342db8adb3088`, `RUN-90d8fc87f4bd4c928d0a1379dfcb4873`, `RUN-cc377bf1c4924c36bb3ce9cccb636106`, `RUN-f9bf466cbf8640b7a8a7da4595d699c7`, `RUN-74ace97d9b6841cc9090d74c318f5165`, `RUN-298297bb4f614c859b545ad80b356a75`) e `GATE-...` (`GATE-f7c3f5e0a72745228d14b2fb0448210b`, `GATE-8f49bc26a9c24e8b82a067854b57c2a9`, `GATE-57675c0ff0e3463f99a1f7ffa1fac707`, `GATE-8b6fc8783da642ca8e1fa47806a7aaba`) com as telas e com `evidencias.json`.
  - Rodei `.venv/bin/python tools/validar_entrega.py` para checar inconsistências e marcadores pendentes.

## Perguntas críticas

### P1 — O que exatamente você enviou à IA (contexto, dados, requisitos)? Havia algum dado pessoal real ou sigiloso?

Enviei o contexto do laboratório didático (`Loja Qualidade`), os requisitos e regras de negócio relevantes (como limite de estoque em `REQ-EST-001` e idempotência de checkout em `REQ-PED-002`), trechos de esquemas/enunciados, identificadores de execuções (`RUN-...`) e avaliações do Gate (`GATE-...`), além de capturas de tela e saídas de terminal da máquina local (`127.0.0.1:8000` e `loja_qualidade_puc-aluno`). Não havia dado pessoal real de clientes nem dado sigiloso de produção, pois o ambiente opera com dados fictícios e simulações locais; ainda assim, mantive o cuidado de não colar segredos, credenciais ou dados externos sensíveis.

### P2 — Quais afirmações da IA você verificou, como (requisito, conta, execução) e quais descartou ou corrigiu?

Verifiquei o alinhamento de `IA-FRONTEIRA-01` com `REQ-EST-001` e fiz a conta de fronteira (`5` unidades disponíveis e `5` solicitadas -> `5 - 5 = 0` restantes). Em `IA-RISCO-02`, confrontei a proposta inicial com o requisito `REQ-PED-002` e com o contrato do executor: ajustei `scenario_type` para `"relevant_risk"`, removi o campo não suportado `repeat_attempt` de `inputs` e alinhei o esperado para `"order_count": 1` em vez de `orders_created: 1`. Também conferi nas telas de Execuções e Quality Gate os resultados reais (como a falha `Failed` em `RUN-cc377bf1c4924c36bb3ce9cccb636106` com `order_count: 2` em `CAND-B`, contra a aprovação em `RUN-90d8fc87f4bd4c928d0a1379dfcb4873` em `CAND-C`).

### P3 — Cite um erro, omissão ou excesso de confiança da IA nesta atividade (ou explique por que não houve e como verificou isso).

Na geração inicial de `IA-RISCO-02`, houve desalinhamento de schema/campos (`scenario_type`, `repeat_attempt` e `orders_created`) em relação ao contrato aceito pelo validador e executor, além de um momento em que se assumiu que um `RUN-...` recente já estaria no `evidencias.json` antes de rodar `manage.py exportar_evidencias`. Verifiquei ambos confrontando com o schema/validador, executando o caso na aplicação, rodando `exportar_evidencias` e conferindo com `grep` no `evidencias.json` e com `validar_entrega.py`.

### P4 — Que decisões foram exclusivamente suas e por que não poderiam ser delegadas à IA?

Foram decisões exclusivamente humanas: aprovar ou rejeitar o oráculo e as alterações nos casos `IA-FRONTEIRA-01` e `IA-RISCO-02`, decidir quando fazer *commit* no Git ou executar o reset destrutivo (`/restaurar/`), definir a recomendação final de release para `CAND-A` (e bloqueio de `CAND-B` e `CAND-C`) e assumir os riscos residuais. A IA não tem responsabilidade profissional, não conhece o contexto real do negócio fora do texto fornecido e pode errar na interpretação de regras ou limites.

### P5 — Se estes dados fossem reais (clientes, pedidos), que riscos de LGPD surgiriam? Aponte ao menos três (ex.: finalidade, minimização, base legal, compartilhamento com terceiro ou transferência internacional, retenção, direitos do titular) e uma medida para cada.

- **Minimização de dados:** enviar prompts, logs de execução (`RUN-...`) ou artefatos com dados excessivos de clientes (nome, CPF, endereço, e-mail, chaves de pedido) expõe informações desnecessárias. *Medida:* mascarar, anonimizar ou remover campos pessoais antes de qualquer envio ou registro em artefatos de teste.
- **Compartilhamento com terceiro / transferência internacional:** o uso de ferramentas de IA externas pode envolver processamento em servidores de terceiros ou fora do país, configurando compartilhamento/transferência sujeita à LGPD. *Medida:* proibir o envio de dados pessoais reais a modelos externos sem base legal, contrato adequado e aprovação de governança/segurança, usando apenas dados sintéticos ou anonimizados.
- **Finalidade e retenção:** reutilizar dados reais de pedidos/clientes para testes ou manter históricos de execução com dados pessoais por tempo indeterminado desvia da finalidade original e aumenta exposição. *Medida:* restringir estritamente ao propósito de validação autorizada e aplicar políticas de retenção curta e descarte/expurgo automatizado de massas de teste.

### P6 — O escore de risco poderia prejudicar pessoas (por exemplo, se usado para avaliar desenvolvedores)? Qual é o limite ético de uso do escore?

Sim. Se o escore de risco do modelo (como `0.978231` em `CAND-B` ou `checkout=0.999724` em `CAND-C`) fosse usado para punir ou avaliar desempenho individual de desenvolvedores, poderia gerar injustiças, pois o escore é uma estimativa estatística agregada do contexto/candidato e não prova culpa individual nem considera fatores como complexidade do módulo, qualidade dos dados de treino ou escopo dos testes. O limite ético é usar o escore apenas como sinal técnico de priorização de investigação e critério de qualidade de software, nunca como avaliação disciplinar ou punitiva de pessoas.

### P7 — Se a release recomendada falhar em produção, quem responde: a IA, o Gate ou você? Justifique.

Quem responde profissionalmente pela decisão de engenharia sou eu (junto à cadeia de responsabilidade humana do processo, como QA/engenharia/gestão). O Gate é um motor determinístico configurado com regras e limiares (como `80,00%` de cobertura e risco `>= 0,80` na `v1`), e a IA é apenas uma ferramenta de apoio: nenhum dos dois tem responsabilidade moral, legal ou técnica por liberar uma versão. Mesmo com `CAND-A` aprovado em `GATE-f7c3f5e0a72745228d14b2fb0448210b` (`85,02%` de cobertura), há riscos residuais e limitações (como dados fictícios e `16/153` linhas não cobertas) que cabem ao profissional avaliar.

### P8 — O que você faria diferente para reduzir viés e alucinação da IA na geração de casos de teste?

Eu estruturaria o prompt com o contrato exato do schema (campos obrigatórios, tipos e enums permitidos), o texto literal dos requisitos e exemplos válidos de entrada/saída, exigiria que a IA explicitasse a derivação a partir do requisito antes de propor valores e aplicaria uma etapa obrigatória de revisão humana e execução real antes de aceitar qualquer caso — evitando aceitar sugestões genéricas ou campos inventados.

### LGPD — síntese aplicável a dados reais

Mesmo sendo dados fictícios neste laboratório, o raciocínio se aplica integralmente a dados reais porque o fluxo de QA, logs de execução, relatórios e prompts manipula estruturas equivalentes a pedidos, clientes e transações que, em produção, são dados pessoais sujeitos à LGPD. Em um cenário real, eu mudaria o processo para usar exclusivamente dados sintéticos ou anonimizados nos ambientes de teste e IA, bloquear o envio de PII a ferramentas externas, reduzir o tempo de retenção de evidências/logs com dados sensíveis e reforçar o controle de acesso e auditoria sobre os artefatos gerados.