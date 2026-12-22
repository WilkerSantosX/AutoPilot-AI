# AutoPilot AI — Dossiê de Hibernação

**Versão:** 0.1 — edição pública do dossiê homologado pelo Product Owner  
**Data de corte:** 21/12/2026 (America/Sao_Paulo)  
**Responsável pela decisão:** Wilker Santos — Founder / Product Owner  
**Status:** Dossiê homologado em conversa pelo PO; publicação documental autorizada, integração à main pendente. Hibernação proposta, sem arquivamento ou exclusão.  
**Arquivo no repositório:** `docs/project-bible/history/hibernation-dossier.md`  
**Repositório:** https://github.com/WilkerSantosX/AutoPilot-AI  
**Workspace operacional:** AutoPilotCar (Trello)  
**Quadro:** AutoPilot — Product & Development (acesso restrito conforme permissões do Trello)

> Este documento preserva a história, as decisões, a baseline técnica e o ponto de continuidade. HIB.01: o PO homologou a minuta v0.1 e autorizou prosseguir com a publicação em branch documental e PR dedicado. Nenhuma implementação, merge, alteração no Trello, arquivamento ou exclusão foi autorizada. A hibernação é uma pausa deliberada, não um encerramento definitivo.

## 1. Resumo executivo

O AutoPilot nasceu como uma startup e como um laboratório de desenvolvimento orientado por IA. Evoluiu de um copiloto conversacional para uma plataforma de **Vehicle Life Intelligence (VLI)**, cujo ativo central é o contexto acumulado ao longo da vida do veículo. A promessa não é apenas lembrar manutenções: é transformar incertezas em decisões compreensíveis e reduzir progressivamente o esforço do motorista.

**Último estado confirmado:** Sprint 3 — Vehicle Care entregue, aprovada e integrada; Sprint 4 — Acompanhamento Vivo com Definition aprovada no Trello, sete missões planejadas e discussão inicial da 04.1 no ChatGPT. Não existe pasta de Sprint 4 na árvore de main consultada, nem branch de Sprint 4 entre as seis retornadas. Não há evidência de contrato 04.1 publicado ou implementação autorizada.

Baseline de hibernação: `main @ c266e1b18397ba441baa66b424a02d7232a7b429` (merge PR #3). O tree desse merge é idêntico ao do head aprovado da Sprint 3, `24e631529c7e98d86ff57d1fb720bcfd7905d6bd`. O MVP é uma SPA estática local-first, funcional segundo os relatórios históricos, não um serviço de IA conectado ou produto comercial validado.

O maior cuidado na retomada não será reescrever código: será preservar as fronteiras de produto, recuperar as fontes de estratégia ainda ausentes e retomar pela missão 04.1, mediante nova autorização.

## 2. Método, cobertura e confiabilidade

Auditoria remota somente leitura, cruzando: metadados, branches, commits, árvore recursiva e PRs do GitHub; quadro e 31 cartões do Trello; documentos de governança, contratos, relatórios e arquivos técnicos selecionados; três documentos históricos de memória disponíveis na Biblioteca; excertos disponíveis das conversas do projeto.

- **Confirmado remotamente:** estado Git, conteúdo consultado, cartões e respectivos registros, existência/ausência de arquivos na árvore analisada.
- **Evidência histórica:** testes, smokes e aprovações registrados em relatórios, PRs e conversas. Não foram reexecutados nesta auditoria.
- **Proposta:** prioridades de retomada, caminho deste dossiê, estratégia de backup e hibernação.
- **Não verificado:** checkout local do proprietário, dados do navegador, implantação atual de GitHub Pages, conteúdo integral de todos os chats, anexos históricos não identificados e eventuais artefatos locais; endpoint de tags indisponível nesta consulta. A lista de releases retornou vazia.
- A árvore remota não equivale a backup de todas as conversas. Não afirmar recuperação completa das fontes estratégicas ou das decisões não versionadas.

## 3. Identidade, visão e princípios de produto

### 3.1 Origem

O kickoff registrou dois objetivos: desenvolver um produto comercial para motoristas e aprender uma forma profissional de trabalhar com IA. A visão inicial incluía informações manuais, texto, voz, OCR, OBD-II e APIs externas, com evolução para telemetria, alertas preventivos e gêmeo digital. A estratégia explicitamente não dependia de OBD-II para validar o MVP.

Stack inicialmente cogitada: FlutterFlow, .NET 8, Supabase/PostgreSQL e OpenAI API. Essas ideias são históricas, não a stack implementada nem decisão automática de migração. Custos e prazos estimados no kickoff também não são compromissos vigentes.

### 3.2 North Star preservada

- Entender, acompanhar e ajudar o usuário ao longo da vida do veículo.
- Democratizar conhecimento automotivo, reduzir ansiedade e oferecer orientação sem inventar certezas.
- Contexto acumulado é mais importante que telas, funcionalidades isoladas ou a IA como fim em si.
- O cockpit deve ser um lugar para retornar. Hero Moment entrega percepção concreta de valor, não efeitos cosméticos.
- “Não sei” é o início de uma jornada; o produto deve permitir estabelecer um marco confiável sem exigir que o motorista conheça o passado.
- Explicar antes de recomendar. Nunca confundir estado de acompanhamento com condição mecânica.
- Honestidade epistemológica: fatos informados, cálculos, estimativas e desconhecimento são categorias diferentes.
- Proatividade progressiva: usuário informa → sistema interpreta; futuramente sistema lembra → usuário confirma; estima → usuário valida; observa → usuário intervém quando necessário. Os últimos estágios são visão, não funcionalidade entregue.
- Hero Moment, valor antes de formulário longo, produto antes de código, experiência antes de funcionalidade, MVP antes de perfeição.

### 3.3 Fronteiras

No MVP integrado não há diagnóstico de defeitos, avaliação real de saúde mecânica, intervalos automaticamente recomendados por fabricantes, previsão de data de vencimento, GPS contínuo, OBD-II, telemetria, notificações push, backend, cloud sync, autenticação, LLM/chatbot, marketplace, indicação de oficinas, biblioteca completa de cuidados ou timeline completa. Não vender tais capacidades como presentes. A futura arquitetura não está congelada pela SPA atual.

## 4. Linha do tempo e evolução — fatos e registros históricos

| Período (local quando conhecido) | Marco | Resultado |
|---|---|---|
| Julho/2026 | Kickoff e Sprint 0 — Product Foundations | Discovery, visão, personas, Product Principles, MVP Canvas, metodologia, organização documental; sem código na Sprint 0. |
| 10/07/2026 | Sprint 1 — Project Ignition | Encerramento histórico com 11/11 entregas; SPA, landing, router, ES Modules, questionário, progresso, Hero Moment e cockpit. Protótipo de experiência. |
| Julho/2026 | Project Bible e Sprint 1.5 — Foundation Freeze | VLI assume identidade estratégica; Project Bible, Engineering Bible, APDL, ADRs, camadas de conhecimento/execução e papéis. Decisão de abordagem enxuta. Foundation Recovery permanece parcial. |
| 12–13/07/2026 | Primeira publicação GitHub e base VehicleProfile | Repositório criado em 13/07 UTC; primeira base persistente local, cadastro, validação e roteamento. |
| 21–24/09/2026 | Realinhamento / retomada | Priorizar fazer o produto acontecer; Codex executa código, Wilker decide prioridades, ChatGPT planeja/revisa. Trello AutoPilotCar criado para acompanhamento; auditoria antes de implementar. |
| 24/09–04/10/2026 | Sprint 2 — Vehicle Profile Foundation | Perfil real substitui veículo fixo e se integra à jornada/cockpit; 6 missões históricas, GOV.01 exercitado e entrega funcional + documental integrada. |
| 04–05/10/2026 | Sprint 3 — Vehicle Care | 7 missões e Sprint Review aprovadas. Memória → interpretação determinística → ação. Merge PR #3 às 22:54 do dia 05/10 local (06/10 UTC). |
| 05–06/10/2026 | Sprint 4 — Acompanhamento Vivo | Definition aprovada e sete missões planejadas no Trello. Conversa da 04.1 iniciada; sem contrato publicado identificado. |
| 21/12/2026 | Auditoria de hibernação | Preservação proposta, sem mudanças nos sistemas de origem. |

Observação de nomenclatura: a base VehicleProfile foi tratada inicialmente como Missão 2.1; no ciclo de retomada a 02.1 passou a estabilizar a referência. O histórico não deve ser reescrito como se ambos fossem o mesmo contrato formal.

## 5. Entregas e rastreabilidade

### Sprint 2 — perfil real e experiência factual

Jornada: landing → cadastro/reutilização do veículo → perguntas → Hero → cockpit. Fabricante, modelo, ano, motorização, combustível, quilometragem inteira >= 0 e apelido opcional. Um perfil local; escolher outro substitui o perfil e reinicia respostas, que são voláteis na sessão. Reload mantém os dados persistidos, não as respostas. Interface sem promessa de diagnóstico real.

| Missão no ciclo retomado | Entrega | Referência |
|---|---|---|
| 02.1 | Estabilizar baseline, upstream e governança | `f753447d`, `d3aef9f6` |
| 02.2 | Reconciliação VehicleProfile vs. MVP | `8f7f124f` |
| 02.3 | Integração do perfil à entrada da jornada | `d87bb203` |
| 02.4 | Cockpit contextual, resolução explícita de conflito quilometragem >= 0 | `470d6f62` contrato; `7267b25a` implementação; `97de2fc1` aceite |
| 02.5 | Validação ponta a ponta, aceitação com ressalvas | `f3197cb5` |
| 02.6 | Auditoria de promessas, prontidão e review do PR | `c7be1b6f`, `75cba64c` |

PR [#1](https://github.com/WilkerSantosX/AutoPilot-AI/pull/1) integrado em `6e81d898b17e1465dc7a159cd5c2310d8894fef5`; PR [#2](https://github.com/WilkerSantosX/AutoPilot-AI/pull/2) fechamento documental integrado em `fdbcf782263b189cd2907c239773dadc7c016c5f`. Review aprovada pelo PO, Trello marca Sprint 2 concluída. Validação histórica: 19 testes PASS; 15/16 cenários de validação 02.5 PASS e V15 FAIL Minor por F01 (favicon 404); sem alegar CI verde. Evidências: `docs/sprints/sprint-02/reports/`.

### Sprint 3 — da memória à orientação

Objetivo: o motorista entender o que o veículo precisa dele agora, com base no contexto conhecido. Ciclo: acompanhar → orientar → agir → registrar → recalcular → acompanhar.

| Missão | Resultado | Commit de referência |
|---|---|---|
| 03.1 — Vehicle Care Foundation | Care Item, Care Event e storage inicial, três famílias | `e2048cd8`, `8c3560e3` |
| 03.2 — Odometer Checkpoints | Leituras explícitas com histórico e vínculo ao veículo | `724cee9a` |
| 03.3 — Care State Engine | Motor puro, referência user e limiar de aproximação | `c36ab359` parcial, `ff38256f` decisão, `4bfa00ad` complemento |
| 03.4 — Care Onboarding | História conhecida ou desconhecida, marco e referência opcionais | `2ac26bf1` |
| 03.5 — Vehicle Care Cockpit | Exibição de estados, evidências, prioridade e ações | `4e12c18d` |
| 03.6 — Care Loop | Registrar fato, recalcular e estabelecer nova referência | `563eecea` |
| 03.7 — MVP Validation & Delivery | Regressão integral, correções mínimas, evidência desktop/mobile | `f516d11a` |

Aprovações consolidadas no PR [#3](https://github.com/WilkerSantosX/AutoPilot-AI/pull/3), gate `SPRINT_03_PRODUCT_REVIEW_APPROVED`; head final `f516d11abfd943bb42b77569e1a7254451cae1bb`. Merge `c266e1b18397ba441baa66b424a02d7232a7b429` confirmado com mesmo tree do head. Review no dia 05/10 local. As missões 03.2, 03.3 e 03.4 não possuem cartões individuais na listagem obtida, mas constam de contratos/relatórios/commits e da aprovação coletiva do PR #3.

**Validação histórica final:** 94 testes PASS, zero falhas/skips/cancelados, oito arquivos de teste, 37 JS/MJS com sintaxe validada, smoke local em dois viewports e auditoria de promessas. A pendência visual da 03.6 foi encerrada pela 03.7. Corrigido preparo de referência retrospectiva inválida (N<=M) antes de produzir plano irrepetível e texto ambíguo sobre histórico (registro disponível, consulta completa não disponível). Sem novas dependências.

### 03.3: decisão de domínio que não deve ser perdida

O Codex parou corretamente quando faltava política aprovada. O PO resolveu a lacuna em contrato: referência pontual explicitamente fornecida pelo usuário, maior que a quilometragem do evento, vinculada ao marco; atenção em breve corresponde aos últimos 10% do intervalo (limiar inteiro = referência menos piso de 10% do intervalo). Exemplo normativo de teste, não recomendação de manutenção: marco 80.000 km, referência 90.000 km: 88.999 em dia, 89.000–89.999 aproximação, 90.000 ou mais atenção necessária. A referência não define ciclos futuros automaticamente. A 04.3 deve reconciliar a nova terminologia com esse contrato existente, nunca reimplementar assumindo semântica nova sem decisão.

## 6. Estado técnico — snapshot remoto

### Git e entrega

- Repo público, não arquivado; default branch main; criado 13/07/2026 UTC; último push registrado 06/10/2026 01:54 UTC.
- 3 PRs fechados/merged; zero issues abertas no snapshot. Nenhum release retornado. Flags de proteção das seis branches retornaram false; não inferir política de acesso além disso. GitHub Pages consta habilitado, mas não se confirmou disponibilidade da publicação.
- A API de listagem retornou 52 commits da main. Não confundir branches históricas preservadas com trabalho pendente de merge.
- Não existe licença declarada nos metadados e não foi localizada licença na árvore main; o caráter público exige cuidado com dados pessoais e estratégia proprietária.

| Branch | HEAD remoto |
|---|---|
| `docs/mission-02.5-draft` | `97de2fc1d326202fd4cf80a4761652697ddd0ac3` |
| `docs/sprint-02-closure` | `9e79aeb23203f44ba040c1f953f58104f917dea5` |
| `feature/sprint-02-vehicle-profile` | `75cba64cac13af79f553ba53455c618e038bd96a` |
| `feature/sprint-02-vehicle-profile-mission-02.5` | `97de2fc1d326202fd4cf80a4761652697ddd0ac3` |
| `feature/sprint-03-vehicle-care` | `f516d11abfd943bb42b77569e1a7254451cae1bb` |
| `main` | `c266e1b18397ba441baa66b424a02d7232a7b429` |

### Arquitetura observada

```text
apps/autopilot-web/
  index.html, app.js, router.js
  components/           AutoCard, FeatureCard, QuestionCard
  data/                 perguntas
  engine/               questionEngine
  screens/              landing, cadastro, perguntas, Hero, cockpit,
                        care onboarding e care loop
  state/                appState
  styles/               tema e CSS das experiências
  vehicle/              modelos, validação, storage, care engine,
                        onboarding, cockpit, loop, checkpoints e testes
docs/
  adr/                  ADRs 0001–0006
  project-bible/        índice + history
  engineering-bible/    padrões e arquitetura
  apdl/                 lifecycle, estados, transições, quality gates
  governance/           GOV.01
  sprints/              sprint-02 e sprint-03 (contratos/relatórios/evidências)
AGENTS.md                regras operacionais de agentes
PROJECT-STATUS.md       estado histórico desatualizado
README.md               estado histórico desatualizado
```

Stack efetiva: HTML, CSS, JavaScript ES Modules, SPA estática, Node `node:test` para testes nativos, sem backend ou novo framework. CDNs visuais existentes. Nenhum package.json na árvore consultada. Entry point `apps/autopilot-web/index.html`; router contém `care-cockpit`, `care-onboarding`, `care-loop` com guardas de perfil e item.

### Dados e contratos estáveis

| Entidade | Persistência / semântica |
|---|---|
| VehicleProfile | `autopilot.vehicle-profile.v1`, schema 1; perfil único e quilometragem de cadastro sem data factual específica de leitura. |
| CareEvent | `autopilot.vehicle-care.v1:<vehicleId>`; evento passado factual, identidade, veículo/item, occurredAt, recordedAt e mileage opcional. |
| OdometerCheckpoint | `autopilot.odometer-checkpoints.v1:<vehicleId>`; leitura explícita e seleção temporal por ocorrência, registro e ID. |
| CareReference | `autopilot.care-references.v1:<vehicleId>`; vinculado a evento/item/veículo; source=user, nextDueMileage, maior que o marco, referência pontual. |
| CareState | Derivado em engine puro, não persistido como nova fonte de verdade. Estados internos up-to-date, due-soon, attention-needed, insufficient-information. |
| Next Action | Orientação contextual, inclusive solicitar informação/fato faltante ou registrar cuidado realizado. |

Famílias iniciais: `engine-oil`, `cooling`, `basic-review`. Prioridade do cockpit: atenção necessária > atenção em breve > informação insuficiente > em dia; empates na ordem CARE_ITEMS. Distância factual em km, nunca previsão temporal.

Integridade: validação de vínculo/IDs, dados corrompidos não equivalem a histórico desconhecido; referência não pode ser inferida, regravação divergente preserva referência existente. Evento retrospectivo permanece no histórico e pode não tornar-se o marco relevante. Registro de cuidado com referência ausente pode gerar insuficiência. Retry idempotente no mesmo plano em sessão; sem atomicidade entre chaves, sem coordenação entre abas, e perda do plano volátil se reload/saída ocorrer após falha parcial. Não limpar dados reais no navegador.

## 7. Governança e conhecimento institucional

**Papéis:** Wilker Founder/PO — estratégia, prioridade, aceite e merge; ChatGPT Chief Architect/Tech Lead/Product Strategist — definição, arquitetura, critérios, revisão; Codex Senior Software Engineer — execução exclusivamente autorizada, testes e relatório.

Precedência conforme AGENTS.md: ADRs > Project Bible > Engineering Bible > APDL > documentos de sprint > código. Conflitos exigem parada e decisão explícita; documentação de sprint pode explicitar exceções autorizadas, não enfraquecer regras silenciosamente.

**GOV.01** (`55403775d1409f4969821987fc9ac211b58ef173`): GitHub transporta contratos, execução, evidência e revisão. Trello controla estado operacional, não substitui fonte documental. No ciclo, PO/Tech Lead acordam missão → Tech Lead publica contrato em branch autorizada → Codex lê regras e valida baseline → implementa/valida apenas Approved → publica relatório e SHA → Tech Lead revisa diretamente no repo → PO aceita/rejeita/corrige → próximo ciclo só com autorização. Merge separado e explicitamente autorizado pelo PO.

Estados: Draft, Approved, Blocked, Completed. Relatório técnico não promove a missão sozinho. Contrato com escopo, baseline, fora de escopo, critérios, validação, regras Git, stop conditions e caminho de relatório. Em caso de bloqueio, registrar evidência, mudanças/push realizados ou não, decisão requerida. Não alterar estrutura, arquitetura, contratos públicos, dependências ou escopo sem autorização. Nunca reescrever história ou fazer merge/alteração direta em main de forma implícita.

ADRs já versionadas:
1. Vehicle Life Intelligence;
2. Project Bible como fonte oficial de estratégia;
3. Layered Knowledge Architecture;
4. Execution Architecture orientada a processo;
5. Role-Based Collaboration;
6. Knowledge as an Operational Asset.

ADR-0007 é intenção pendente segundo PROJECT-STATUS; não existe na árvore. APDL distingue Knowledge Layer (princípios/contexto) e Execution Layer (estados, transições, gates). A hipótese de Workflow Engine determinística e Product Operating System é uma visão estratégica para depois da validação, não escopo aprovado do AutoPilot.

Aprendizados: governança funcionou nas decisões de quilometragem zero e política 03.3; auditoria de promessa deve acompanhar cada sprint; não ocultar ressalvas históricas; teste automatizado, viewport, dispositivo físico e CI são evidências distintas. Preservar conversas por sprint/missão, com gancho para retomada e Sprint Review centrada no produto. Automatização diminui intermediação, não substitui autorização humana.

## 8. Divergências, pendências e riscos

| ID | Achado confirmado / limite | Tratamento proposto |
|---|---|---|
| HIB-01 | README, PROJECT-STATUS e história ainda apontam Sprint 2 ou fechamento pendente. PR #2 e #3 e Trello provam evolução posterior. | Na publicação futura, este dossiê deve funcionar como ponte; atualização de status separada e aprovada. Não adulterar registros históricos. |
| HIB-02 | Foundation Recovery parcial. Índice do Project Bible enumera North Star, Product Vision, Mission, Philosophy, Manifesto, Product Pillars, Product Principles, User Context Profiles e Product Boundaries; árvore contém apenas índice e history. | Recuperar fontes originais de chats e backups; assinalar lacunas e obter aprovação para quaisquer reconstruções. |
| HIB-03 | Relatórios/contratos ainda trazem status histórico Approved/aceite pendente; PR #3 e Trello comprovam aprovação posterior. Faltam cartões individuais 03.2–03.4. | Usar PR/commits como prova histórica, não modificar cartões ou contratos automaticamente. |
| HIB-04 | F01 favicon 404, Minor não bloqueante, V15 FAIL Minor preservado. Não há resolução posterior comprovada. | Verificar em ambiente de retomada; corrigir somente sob escopo aprovado, preservar evidência antiga. |
| HIB-05 | Persistência local por origem/dispositivo; sem transação entre chaves, recuperação entre reloads ou coordenação entre abas. | Backup de dados próprios antes de limpeza; avaliar robustez e política de recuperação em contrato próprio. |
| HIB-06 | Testes e smokes históricos; sem reexecução nesta auditoria, sem aparelho físico/cobertura ampliada ou auditoria completa de acessibilidade; CI não comprovada. | Reexecutar baseline em clone de auditoria, ampliar QA conforme risco e propor CI separadamente. |
| HIB-07 | Débitos históricos Sprint 1: CSS, evolução APDL/design system, Navigation Service, microanimações; estado de cada débito atual não certificado. | Reavaliar valor e necessidade, não reabrir automaticamente. |
| HIB-08 | Sem timeline completa, edição/exclusão avançadas, armazenamento compartilhado ou produto comercial validado. | Não prometer como implementado; decidir por benefício ao MVP. |
| HIB-09 | Repositório público e dados pessoais/local-only fora de controle Git; projeto ChatGPT pode conter decisões não versionadas. | Revisar exposição antes de publicar; exportar conversas/anexos para backup privado. |
| HIB-10 | Sprint 4 pronta para especificação, não para execução; 04.1 não localizada em main/branches consultadas. | Recuperar a discussão da 04.1 e formalizar contrato com PO, preservando baseline e sem começar código. |

## 9. Ponto de retomada — Sprint 4 Acompanhamento Vivo

Definition Trello aprovada pelo PO em 06/10/2026; nenhuma implementação ou merge autorizados por esse cartão. Missão 04.1 discutida em conversa, conteúdo integral não disponível na auditoria. Os cartões representam intenção aprovada de planejamento; não são contrato executável.

Golden Path: veículo acompanhado → atualizar quilometragem → recalcular → mudar estado → atingir referência → próxima ação → registrar cuidado (inclusive retroativo) → nova referência → novo ciclo.

Estados previstos: Em dia, Aproximando-se, Referência atingida, Informação insuficiente. Reconciliar com os IDs e regras existentes da Sprint 3. Hero Moments: (A) atualizar veículo altera acompanhamento; (B) novo cuidado inicia novo ciclo.

| Missão | Objetivo planejado |
|---|---|
| 04.1 — Contrato do Acompanhamento Vivo | Formalizar domínio, estados, invariantes, Golden Path, fronteiras e autorização; antes da implementação. |
| 04.2 — Quilometragem como Estado do Veículo | Atualizar leitura atual do veículo, não de um item; proteger leituras menores/discrepantes sem inventar correções. |
| 04.3 — Motor de Avaliação | Derivar estado de fatos, marco e referência. Reutilizar/reconciliar engine 03.3. |
| 04.4 — Reação do Cockpit | Explicar o que mudou após atualizar leitura; Hero A. |
| 04.5 — Referência Atingida → Próxima Ação | Conduzir a registro sem alegar falha ou risco mecânico. |
| 04.6 — Registro Retroativo e Reinício do Ciclo | Registrar ocorrência real sem sobrescrever leitura atual; nova referência a partir do evento real; Hero B. |
| 04.7 — Validação do Ciclo Vivo e Entrega | Ponta a ponta, bordas, regressão, revisão de promessas, PR e Sprint Review; merge separado. |

Fora do escopo do planejamento Sprint 4: GPS, OBD-II, telemetria, push real, estimativa automática avançada, custos, score/gamificação, edição completa do histórico. O backlog estratégico permanece OBD-II/telemetria, evolução do VLI após MVP e automação ChatGPT ↔ Trello ↔ Codex; GOV.01 entregue não encerra a automação adicional.

## 10. Runbook de retomada (proposta, não executado)

1. Abrir este dossiê e os documentos de referência. Usar repo e quadro originais; conferir acesso e estado atual sem alterar nada.
2. Partindo de clone existente, verificar árvore limpa, branches, upstream e SHA, fazer fetch normal apenas quando autorizado. Se novo clone de auditoria for necessário, preservar baseline em checkout destacado local, sem push. Comparar main atual com o snapshot e interromper diante de divergência relevante. Não restaurar main à força.
3. Ler AGENTS.md, GOV.01, ADRs, Project Bible disponível, Engineering Bible, APDL e contratos/relatórios da Sprint 3. Inventariar lacunas de Foundation Recovery; não inventar conteúdo ausente.
4. Executar os comandos de regressão de leitura/teste em checkout local isolado, com dados sintéticos e origem de navegador separada. Comparar com histórico 94 PASS / 37 arquivos. Registrar ambiente, problemas e resultado; não alegar PASS se não executado.
5. Realizar smoke de landing, cadastro/perfil salvo, perguntas/Hero/cockpit, três cuidados, desconhecimento, referência explícita, reload, loop com/sem referência e evento retrospectivo. Checar console, HTTP e layout desktop/mobile; testar falhas de storage usando adapters/sintéticos. Não apagar dados pessoais.
6. Rever backlog e decisões da 04.1, conferir se planejamentos posteriores surgiram. Elaborar contrato 04.1 em versão Draft, submetê-lo ao PO/Tech Lead. Só após aprovação e autorização de publicação usar a branch de trabalho deliberada.
7. Seguir GOV.01: contrato Approved, Codex, relatório versionado, review, aceite. Não iniciar 04.2 automaticamente; nenhuma implementação ou merge deriva deste dossiê.

Comandos de referência (PowerShell/CMD ou terminal com Git, Node e Python instalados; ajuste de porta permitido):

```sh
git clone https://github.com/WilkerSantosX/AutoPilot-AI.git
cd AutoPilot-AI
git status --short --branch
git log -1 --format=%H
git branch -r
git checkout --detach c266e1b18397ba441baa66b424a02d7232a7b429
node --test apps/autopilot-web/vehicle/*.test.mjs
python -m http.server 18773 --bind 127.0.0.1 --directory apps/autopilot-web
```

Abra http://127.0.0.1:18773/ e confira as rotas `?screen=care-cockpit`, `?screen=care-onboarding`, `?screen=care-loop&item=engine-oil` após cadastrar perfil sintético. Encerrar servidor ao terminar. O checkout destacado é para auditoria do snapshot, não branch de desenvolvimento. Sintaxe em PowerShell: `Get-ChildItem apps/autopilot-web -Recurse -File -Include *.js,*.mjs | ForEach-Object { node --check $_.FullName }`.

### Gancho de retomada para um novo chat

> Vamos retomar o AutoPilot AI a partir do dossiê de hibernação, do repositório WilkerSantosX/AutoPilot-AI e do quadro AutoPilotCar. A baseline preservada é c266e1b18397ba441baa66b424a02d7232a7b429 após a Sprint 3 aprovada e integrada; Sprint 4 Acompanhamento Vivo ficou planejada e a 04.1 em discussão. Confira estado atual, leia AGENTS.md e GOV.01, recupere lacunas do Project Bible e apresente uma auditoria de divergências e plano de retomada. Não implemente, publique, altere Trello ou faça merge sem minha autorização expressa.

## 11. Preservação e homologação da hibernação

Antes de excluir qualquer projeto ChatGPT, caso essa seja uma decisão futura do PO:

- [x] Ler e homologar o dossiê v0.1 (aprovação expressa do PO em conversa).
- [ ] Exportar conversas do ChatGPT em Configurações → Controles de dados → Exportar dados, salvar em local privado, verificar se o conteúdo relevante está presente e legível. Exportação não garante restauração automática de um projeto.
- [ ] Preservar manualmente instruções do projeto, arquivos, anexos, imagens e artefatos críticos; não assumir que todos aparecem no export.
- [ ] Recuperar documentos estratégicos ausentes e arquivar os três documentos históricos da Biblioteca junto de backup privado. Não publicar conversas pessoais na Internet.
- [ ] Realizar backup do repo e do quadro Trello (exportação aplicável), conferindo referências e arquivos. Separadamente, se dados reais importarem, preservar storage de modo privado e seguro, sem misturar origens/dispositivos.
- [x] Publicação documental autorizada em branch dedicada; preservar somente o dossiê sanitizado, sem alterações funcionais. 
- [ ] Revisar PR e obter autorização explícita para merge. Não arquivar repositório nem alterar Trello por inferência.
- [ ] Confirmar que fontes necessárias podem ser consultadas sem depender do projeto atual antes de qualquer exclusão. Preferência prudente: renomear/pausar o projeto até confirmar o backup.

**Registro HIB.01 — Dossiê de Hibernação v0.1:** conteúdo homologado e publicação documental autorizada pelo PO (mensagem: “Aprovado, pode seguir.”). A integração à main requer autorização expressa posterior. A edição pública preserva os fatos e títulos do inventário, omitindo URLs operacionais do Trello e nomes de arquivos privados; a minuta integral permanece em armazenamento privado.

## 12. Inventário operacional do Trello

Snapshot de 31 cartões retornados sem próxima página (listagem incluindo todos os estados); 20 na lista Concluído, 8 em Próximas Missões (1 sprint + 7 missões), 3 no Backlog; todos os cartões retornados estavam não arquivados. A coluna checkbox reflete o campo complete, que nem sempre acompanha a posição na lista — seis marcos históricos da lista Concluído estão sem checkbox. A ausência de cartões nas demais listas não permite inferir ausência de rascunhos ou dados fora da listagem.

| Lista | Cartão (título original) | Checkbox concluído |
|---|---|---|
| 📋 Backlog | 🔌 Telemetria veicular / OBD-II — evolução futura | Não |
| 📋 Backlog | 🧠 Evoluir Vehicle Life Intelligence após o MVP | Não |
| 📋 Backlog | ⚙️ Aumentar automação ChatGPT ↔ Trello ↔ Codex | Não |
| 🎯 Próximas Missões | 🚗 Sprint 04 — Acompanhamento Vivo | Não |
| 🎯 Próximas Missões | 🎯 Missão 04.1 — Contrato do Acompanhamento Vivo | Não |
| 🎯 Próximas Missões | 🎯 Missão 04.2 — Quilometragem como Estado do Veículo | Não |
| 🎯 Próximas Missões | 🎯 Missão 04.3 — Motor de Avaliação do Acompanhamento | Não |
| 🎯 Próximas Missões | 🎯 Missão 04.4 — Reação do Cockpit | Não |
| 🎯 Próximas Missões | 🎯 Missão 04.5 — Referência Atingida → Próxima Ação | Não |
| 🎯 Próximas Missões | 🎯 Missão 04.6 — Registro Retroativo e Reinício do Ciclo | Não |
| 🎯 Próximas Missões | 🎯 Missão 04.7 — Validação do Ciclo Vivo e Entrega | Não |
| ✅ Concluído | ✅ Sprint 03 — Vehicle Care \| Da memória à orientação — Concluída | Sim |
| ✅ Concluído | ✅ Missão 03.7 — MVP Validation & Delivery — Concluída | Sim |
| ✅ Concluído | ✅ Missão 03.6 — Care Loop — Concluída | Sim |
| ✅ Concluído | ✅ Missão 03.5 — Vehicle Care Cockpit — Concluída | Sim |
| ✅ Concluído | ✅ Missão 03.1 — Vehicle Care Foundation — Concluída | Sim |
| ✅ Concluído | ✅ Missão 02.6 — Entrega e fechamento da Sprint 2 — Concluída | Sim |
| ✅ Concluído | ✅ Missão 02.5 — Validação ponta a ponta do MVP — Concluída | Sim |
| ✅ Concluído | ✅ Sprint 02 — Vehicle Profile Foundation — Concluída | Sim |
| ✅ Concluído | 🏁 Fundação do AutoPilot — Sprint 0 | Não |
| ✅ Concluído | 🧭 Missão 02.1 — Estabilizar referência de retomada | Sim |
| ✅ Concluído | 🧭 Experiência MVP — Sprint 1 | Não |
| ✅ Concluído | ✅ Missão 02.4 — Meu cockpit: veículo e respostas reais — Completed | Sim |
| ✅ Concluído | 📚 Project Bible + Foundation Freeze — Sprint 1.5 | Não |
| ✅ Concluído | 🚗 VehicleProfile — Fundação da Sprint 2 | Não |
| ✅ Concluído | 🤖 Modelo operacional ChatGPT + Codex + AGENTS.md | Não |
| ✅ Concluído | 🎯 Realinhamento 2026 — foco em fazer o produto acontecer | Não |
| ✅ Concluído | 🔎 Missão 01 — Auditoria do estado atual do repositório | Sim |
| ✅ Concluído | ✅ Missão 02.2 — Reconciliação do VehicleProfile com o MVP | Sim |
| ✅ Concluído | ✅ Missão 02.3 — VehicleProfile na entrada da jornada | Sim |
| ✅ Concluído | ✅ GOV.01 — Protocolo de handoff pelo GitHub | Sim |

## 13. Índice de fontes para consulta

GitHub, conteúdo fixado no snapshot:
- [Baseline main](https://github.com/WilkerSantosX/AutoPilot-AI/tree/c266e1b18397ba441baa66b424a02d7232a7b429)
- [AGENTS.md](https://github.com/WilkerSantosX/AutoPilot-AI/blob/c266e1b18397ba441baa66b424a02d7232a7b429/AGENTS.md)
- [GOV.01](https://github.com/WilkerSantosX/AutoPilot-AI/blob/c266e1b18397ba441baa66b424a02d7232a7b429/docs/governance/mission-handoff-protocol.md)
- [Project Bible](https://github.com/WilkerSantosX/AutoPilot-AI/tree/c266e1b18397ba441baa66b424a02d7232a7b429/docs/project-bible)
- [Engineering Bible](https://github.com/WilkerSantosX/AutoPilot-AI/tree/c266e1b18397ba441baa66b424a02d7232a7b429/docs/engineering-bible)
- [ADRs](https://github.com/WilkerSantosX/AutoPilot-AI/tree/c266e1b18397ba441baa66b424a02d7232a7b429/docs/adr)
- [APDL](https://github.com/WilkerSantosX/AutoPilot-AI/tree/c266e1b18397ba441baa66b424a02d7232a7b429/docs/apdl)
- [Sprint 2 Review](https://github.com/WilkerSantosX/AutoPilot-AI/blob/c266e1b18397ba441baa66b424a02d7232a7b429/docs/sprints/sprint-02/reports/sprint-02-review.md)
- [Sprint 3 contrato](https://github.com/WilkerSantosX/AutoPilot-AI/blob/c266e1b18397ba441baa66b424a02d7232a7b429/docs/sprints/sprint-03/sprint-contract.md)
- [Política de domínio 03.3](https://github.com/WilkerSantosX/AutoPilot-AI/blob/c266e1b18397ba441baa66b424a02d7232a7b429/docs/sprints/sprint-03/missions/mission-03.3.md)
- [Relatório 03.7](https://github.com/WilkerSantosX/AutoPilot-AI/blob/c266e1b18397ba441baa66b424a02d7232a7b429/docs/sprints/sprint-03/reports/mission-03.7-report.md) e [evidências](https://github.com/WilkerSantosX/AutoPilot-AI/tree/c266e1b18397ba441baa66b424a02d7232a7b429/docs/sprints/sprint-03/reports/mission-03.7-evidence)
- [PR #1](https://github.com/WilkerSantosX/AutoPilot-AI/pull/1), [PR #2](https://github.com/WilkerSantosX/AutoPilot-AI/pull/2), [PR #3](https://github.com/WilkerSantosX/AutoPilot-AI/pull/3).

Histórico original adicional consultado em armazenamento privado: memória do kickoff e reviews das Sprints 0 e 1. Os nomes e referências privadas foram omitidos nesta edição pública.

Conversas disponíveis (excertos): Brainstorming, Sprint 0, Sprint 1 Sessões 1/2, Project Bible, Sprint 1.5 Foundation Freeze, Sprint 2 Planejamento, Realinhamento, Retomada/Auditoria, Execução MVP, Primeiro Vertical Slice, GOV.01 e 02.4, 02.5, 02.6, revisão Sprint 3 e planejamento do acompanhamento, descoberta Sprint 4 e contrato 04.1. Estes excertos ajudam a explicar escolhas, não são transcrições completas.

---

**Conclusão:** o AutoPilot não precisa recomeçar do zero. A memória do veículo, o motor determinístico e o método de engenharia já estão versionados. O próximo passo é recuperar o contexto restante, validar a baseline e decidir se/quando avançar com a 04.1.

**Parecer:** favorável à hibernação documentada, com minuta homologada e preservação privada das fontes que não estão integralmente no GitHub ainda pendente. A auditoria original foi somente leitura; esta publicação acrescenta exclusivamente o dossiê em branch documental.
