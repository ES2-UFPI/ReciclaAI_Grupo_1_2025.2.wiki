-----

# Planejamento das Sprints

### Atalhos
  * [1ª Sprint](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/wiki/Planejamento-das-Sprints#1ª-sprint)
  * [2ª Sprint](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/wiki/Planejamento-das-Sprints#2ª-sprint) 
  * [Histórico de revisões deste documento](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/wiki/Planejamento-das-Sprints#histórico-de-revisões-deste-documento)

-----

### Histórico de revisões deste documento

| Data | Versão | Descrição | Ator |
| :--- | :--- | :--- | :--- |
| 18/10/2025 | 1.0 | Sprint 1: Planejamento das histórias "Agendar Coleta" e "Inventário" | [Zacarias Seriano](https://github.com/zacseriano) |
| 11/11/2025 | 2.0 | Sprint 2: Planejamento das histórias "Criar Disponibilidade de coleta" "Validar Evento de Entrega para Coletor" "Agendar Evento de Beneficiamento como Coletor" "Inventário para Coletor e Receptor" "Criar disponibilidade de Beneficiamento como Receptor" "Validar Evento de Beneficiamento para Receptor" | [Zacarias Seriano](https://github.com/zacseriano) [Leticia Lopes](https://github.com/oliveiraleticialopes) [Emmanuel Mota](https://github.com/EmmanuelMotaGuimarae) [João Lopes](https://github.com/EmmanuelMotaGuimarae) |

-----

# **1ª Sprint**

## **Informações da Sprint**

| Descrição | Valor |
| :--- | :--- |
| **Data de Início** | 09/10/2025 |
| **Data de Término** | 23/11/2025 |
| **Total de Pontos** | A definir |
| **Duração** | 14 dias |
| **Líder da Sprint** | *João Lopes* |

## **Papéis**

| Papel | Nome(s) |
| :--- | :--- |
| **Product Owner (PO)** | [Zacarias Seriano](https://github.com/zacseriano) |
| **Scrum Master** | [Zacarias Seriano](https://github.com/zacseriano) |
| **Desenvolvedor(a) Back-end**| [João Lopes](https://github.com/JoaoLopes42), [Leticia Lopes](https://github.com/oliveiraleticialopes), [Emmanuel Mota](https://github.com/EmmanuelMotaGuimaraes)|
| **Desenvolvedor(a) Front-end**| [Zacarias Seriano](https://github.com/zacseriano) |

## **Histórias Planejadas da Sprint**

O foco principal desta Sprint é construir duas funcionalidades chave: o fluxo completo para um Produtor agendar uma coleta dentro de um evento de um Coletor e a criação de um sistema de inventário para o Beneficiador (Receptor) gerenciar os materiais recebidos.

| Backlog Item | Atividade | Issue | Pontos | Responsável | Finalizada |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Agendar Coleta como Produtor** | `[FRONTEND]` Tela de Listagem de Eventos de Coleta por Bairro | [#39](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/39) | 5 | [Zacarias Seriano](https://github.com/zacseriano) | ✅ |
| **Agendar Coleta como Produtor** | `[FRONTEND]` Tela de Preenchimento de Itens da Coleta | [#40](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/40) | 8 | [Zacarias Seriano](https://github.com/zacseriano) | ✅ |
| **Agendar Coleta como Produtor** | `[BACKEND]` Endpoint para Listagem de Eventos de Coleta por Bairro | [#41](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/41) | 5 | [Emmanuel Mota](https://github.com/EmmanuelMotaGuimaraes) | ✅ |
| **Agendar Coleta como Produtor** | `[BACKEND]` Endpoint para Produtor Agendar Coleta em um Evento | [#42](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/42) | 8 | [Leticia Lopes](https://github.com/oliveiraleticialopes) | ☐ |
| **Agendar Coleta como Produtor** | `[INTEGRATION]` Integrar Fluxo de Agendamento de Coleta | [#43](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/43) | 5 | Equipe Full-stack | ☐ |
| **Inventário para Produtor** | `[FRONTEND]` Tela de Visualização de Inventário | [#44](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/44) | 5 | [Zacarias Seriano](https://github.com/zacseriano) | ✅ |
| **Inventário para Produtor** | `[FRONTEND]` Tela de Adição de Item no Inventário | [#45](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/45) | 8 | [Zacarias Seriano](https://github.com/zacseriano) | ✅ |
| **Inventário para Produtor** | `[BACKEND]` Endpoint para Visualizar o Inventário | [#46](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/46) | 5 | [João Lopes](https://github.com/JoaoLopes42) | ☐ |
| **Inventário para Produtor** | `[BACKEND]` Endpoint para Adicionar Item no Inventário | [#47](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/47) | 5 | [Emmanuel Mota](https://github.com/EmmanuelMotaGuimaraes) | ✅ |
| **Inventário para Produtor** | `[INTEGRATION]` Integrar Tela de Inventário com API | [#48](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/48) | 5 | Equipe Full-stack | ☐ |


## **Sprint Review**

### **Planejado**

O objetivo da Sprint era desenvolver as funcionalidades de ponta a ponta para **"Agendar Coleta como Produtor"** e **"Inventário para Produtor"**. Isso incluía a criação das interfaces no front-end, o desenvolvimento dos endpoints necessários no back-end e a integração final entre as duas camadas.

### **Implementado**

A equipe concluiu com sucesso todo o desenvolvimento das interfaces de front-end planejadas. O resultado são protótipos de alta fidelidade, testados visualmente e prontos para a integração com o back-end.

### **Itens Concluídos:**

* **Agendar Coleta como Produtor:**
    * **[#39](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/39) `[FRONTEND]` Tela de Listagem de Eventos de Coleta por Bairro:** Criada a tela que permite ao Produtor buscar por eventos e visualizar os resultados.
    * **[#40](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/40) `[FRONTEND]` Tela de Preenchimento de Itens da Coleta:** Desenvolvida a tela onde o Produtor informa os materiais para agendamento.

* **Inventário para Produtor:**
    * **[#44](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/44) `[FRONTEND]` Tela de Visualização de Inventário:** Criada a tela de consulta para o Produtor visualizar seu estoque.
    * **[#45](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/45) `[FRONTEND]` Tela de Adição de Item no Inventário:** Desenvolvida a interface para o Produtor adicionar novos itens ao inventário.
    * **[#47](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/47) `[BACKEND]` Endpoint para Adicionar Item no Inventário**

### **Itens Não Concluídos**

#### Em Andamento
* **[#41](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/41) `[BACKEND]` Endpoint para Listagem de Eventos de Coleta por Bairro**
    * **Progresso:** *Endpoint criado mas ainda sem sucesso na tratativa de dados*

* **[#42](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/42) `[BACKEND]` Endpoint para Produtor Agendar Coleta em um Evento**
    * **Progresso:** *Endpoint criado mas ainda sem sucesso na tratativa de dados*

#### Não Iniciados
As seguintes tarefas não foram iniciadas, principalmente por dependerem da conclusão de outras atividades de back-end.
* **[#43](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/43) `[INTEGRATION]` Integrar Fluxo de Agendamento de Coleta**

* **[#48](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/48) `[INTEGRATION]` Integrar Tela de Inventário com API**

* **[#46](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/46) `[BACKEND]` Endpoint para Visualizar o Inventário**

Todos os itens não concluídos serão reavaliados e repriorizados no planejamento da próxima Sprint.

## Avaliação de Desempenho

| Membro | Desempenho | Avaliação |
| :--- | :--- | :---: |
| [Zacarias Seriano](https://github.com/zacseriano) | Executou com êxito suas atividades. | 1.0 |
| [Emmanuel Mota](https://github.com/EmmanuelMotaGuimaraes) | Executou com êxito suas atividades. | 1.0 |
| [João Lopes](https://github.com/JoaoLopes42) | Executou com êxito suas atividades. | 1.0 |
| [Leticia Lopes](https://github.com/oliveiraleticialopes) | Executou com êxito suas atividades. | 1.0 |

# **Período Pós-Sprint 1 (23 a 27 de Outubro de 2025)**

A versão `0.1.1` do **RecicleAI** foi construída durante o período **pós-Sprint 1 (23 a 27 de Outubro de 2025)**, com o objetivo de consolidar e finalizar todas as tarefas pendentes identificadas durante o review da Sprint anterior.
Esta etapa teve como foco principal **garantir a estabilidade e coerência entre o front-end e o back-end**, bem como **corrigir inconsistências visuais** e **preparar o sistema para as próximas entregas**.

Com isso, a plataforma alcança sua **primeira versão funcional e integrada**, permitindo o fluxo completo do perfil **Produtor**, desde o gerenciamento de inventário até o agendamento de coletas.

Durante este período, foram realizadas diversas atividades técnicas e de refinamento que resultaram na **release `v0.1.1`**, conforme os objetivos estabelecidos no encerramento da Sprint 1.

## **1. Integração do Front-End com o Back-End**

* Conclusão dos endpoints de **listagem e agendamento de coletas** (`#41` e `#42`), conectando-os às telas do Produtor.
* Integração das telas de **Inventário** com os serviços de API (`#46` e `#47`), permitindo a visualização e adição de materiais em tempo real.
* Implementação da **integração inicial completa** do fluxo de agendamento de coleta (`#43`), com testes de comunicação entre as camadas.

## **2. Correções e Ajustes Visuais**

* Refinamento da **tela de listagem de eventos de coleta**, aprimorando espaçamentos, fontes e ícones.
* Ajuste do **formulário de preenchimento de itens da coleta**, garantindo compatibilidade com dados reais da API.
* Melhoria na **tela de inventário** e no **modal de adição de item**, com feedback visual após a operação de inclusão.
* Correção de erros de layout e inconsistências de cores em dispositivos móveis.

## **3. Padronização e Otimização do Código**

* Organização da estrutura de componentes do front-end para facilitar manutenção e futuras expansões.
* Padronização de botões, formulários e modais, aplicando boas práticas de design de interface.
* Atualização de ícones representando os tipos de materiais recicláveis: **Garrafa de Vidro**, **Garrafa PET**, **Latinha de Alumínio** e **Papelão**, agora usados em todas as telas de inventário e coleta.

## **4. Documentação e Consolidação**

* Criação do **milestone “Sprint 1 - Conclusão e Release 0.1.1”**, registrando todas as issues concluídas neste ciclo.
* Atualização das descrições de issues e das notas de release no repositório do GitHub.
* Inclusão das telas atualizadas no **protótipo público**, refletindo fielmente o estado atual do sistema.


---

## **Itens Concluídos na Release 0.1.1**

| Issue                                                                 | Descrição                                    | Status |
| :-------------------------------------------------------------------- | :------------------------------------------- | :----: |
| [#41](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/41) | Endpoint de listagem de eventos de coleta    |    ✅   |
| [#42](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/42) | Endpoint de agendamento de coleta            |    ✅   |
| [#43](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/43) | Integração do fluxo de agendamento de coleta |    ✅   |
| [#46](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/46) | Endpoint de visualização de inventário       |    ✅   |
| [#47](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/47) | Endpoint de adição de item ao inventário     |    ✅   |
| [#48](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/48) | Integração inicial entre telas e endpoints   |    ✅   |

---

## **Status de Desenvolvimento e Limitações**

* **Integração Concluída:** O fluxo completo do Produtor agora está funcional, com comunicação entre as camadas de front-end e back-end.
* **Fluxos Estáveis:** As telas de inventário e agendamento operam de forma consistente e integrada.
* **Correções Aplicadas:** Bugs visuais e lógicos identificados na Sprint 1 foram resolvidos.
* **Limitação:** O módulo do **Coletor** ainda não foi iniciado e será abordado na próxima sprint.

---

Perfeito 👌 — abaixo está a **documentação completa da Sprint Review e Sprint Retrospective** no mesmo **padrão formal e coeso** do seu *Planejamento das Sprints* e das *Notas de Release*.

O texto já está pronto para ser adicionado à **Wiki do GitHub**, na mesma base do arquivo do planejamento. Ele inclui o **encerramento da Sprint 1** (com o que foi planejado, implementado, e os aprendizados pós-Sprint), mantendo a linguagem técnica e colaborativa esperada num documento de Scrum.

---

# 🧩 **Encerramento da Sprint 1 (15 a 27 de Outubro de 2025)**

## **Sprint Review**

**O que foi planejado?**
Durante a Sprint 1, o principal objetivo foi **estruturar o fluxo de funcionalidades do perfil Produtor** dentro da aplicação RecicleAI, criando a base de telas no front-end e os primeiros endpoints no back-end.
As metas planejadas foram:

1. Desenvolver o fluxo visual completo para **Agendamento de Coleta**.
2. Implementar as telas de **Inventário do Produtor**.
3. Iniciar o desenvolvimento dos serviços de **API REST** correspondentes às telas criadas.
4. Entregar o primeiro protótipo funcional hospedado no ambiente online do Render.

**O que foi implementado?**
A equipe conseguiu concluir integralmente o escopo planejado para o front-end, com todas as telas do fluxo do Produtor finalizadas e publicadas no ambiente online. No back-end, foi concluído o primeiro endpoint funcional de inventário.
As principais entregas foram:

* **[#39]** Tela de Listagem de Eventos de Coleta por Bairro
* **[#40]** Tela de Preenchimento de Itens da Coleta
* **[#44]** Tela de Visualização de Inventário
* **[#45]** Tela/Modal de Adição de Item no Inventário
* **[#47]** Endpoint de Adição de Item no Inventário (`POST /api/inventario/produtor`)

Além disso, foi gerada a **release `v0.1.0`**, que representou a primeira demonstração pública das interfaces da aplicação.

---

## **Período Pós-Sprint 1 (23 a 27 de Outubro de 2025)**

Após o encerramento da Sprint 1, foi aberto um período técnico de estabilização e refinamento, com o propósito de **corrigir pendências, realizar integrações e revisar o layout** das telas desenvolvidas.
Esse período resultou na **release `v0.1.1`**, que consolidou todas as entregas pendentes, conectando o front-end e o back-end pela primeira vez e corrigindo inconsistências visuais.

As atividades incluíram:

* Integração dos endpoints de **inventário** e **agendamento de coleta**.
* Revisão visual e responsividade das telas de Produtor.
* Correção de bugs de estado e atualização dinâmica de componentes.
* Criação e conclusão do **milestone “Sprint 1 - Conclusão e Release 0.1.1”**.

Essa etapa marcou o encerramento oficial das entregas da Sprint 1 e estabeleceu uma base sólida para o início da **Sprint 2**.

---

## **Sprint Retrospective**

> “Independente do que descobrirmos, entendemos e verdadeiramente acreditamos que todos fizeram o melhor trabalho que puderam, dados o que sabiam no momento, suas competências e habilidades, os recursos disponíveis, e a situação que se apresentou.”
> — *Kerth, 2001*

## **Problemas Identificados**

1. **Tempo de Integração Subestimado:**
   A equipe enfrentou desafios no tempo necessário para conectar o front-end ao back-end, especialmente por se tratar do primeiro endpoint funcional da aplicação.
   O esforço de comunicação entre as camadas exigiu revisões de arquitetura e testes adicionais.

2. **Falta de Padronização Inicial dos Componentes:**
   No início da Sprint, cada tela foi construída de forma independente, o que gerou inconsistências visuais e necessidade de refatoração durante o período pós-Sprint.

3. **Sincronização de Atividades:**
   Em alguns momentos, o desenvolvimento front-end e back-end avançaram em ritmos diferentes, dificultando testes integrados no início da sprint.

4. **Comunicação Assíncrona Limitada:**
   Alguns gargalos surgiram devido à ausência de feedback rápido entre as tarefas relacionadas (ex.: integração de endpoints em desenvolvimento).

---

## **Ações Planejadas (Melhorias para Próximas Sprints)**

1. **Planejamento Técnico Detalhado para Integrações:**
   Criar uma etapa específica de *sync técnico* entre os responsáveis pelo front-end e back-end antes do início da sprint, prevendo as interfaces e contratos da API.

2. **Padronização de Componentes:**
   Definir um guia de componentes reutilizáveis e estilos visuais para manter consistência entre telas.
   Essa padronização será implementada no início da **Sprint 2**.

3. **Adoção de Reuniões Rápidas Diárias (Checkpoints):**
   Implementar curtas reuniões assíncronas (ou via canal de texto) para acompanhar o progresso e antecipar dependências.

4. **Revisão Contínua de Documentação:**
   Atualizar o Wiki do projeto ao final de cada sprint, documentando as decisões e lições aprendidas.

5. **Integração Gradual e Testes Incrementais:**
   A cada nova feature, priorizar testes parciais de integração para evitar acúmulo de problemas no final da sprint.

---

## **Síntese da Retrospectiva**

A **Sprint 1** foi bem-sucedida em seus objetivos principais: entregou a base funcional e visual do sistema, estruturou a comunicação inicial com o back-end e garantiu uma primeira versão pública estável.
Os problemas encontrados foram essencialmente **técnicos e processuais**, e as ações planejadas visam **melhorar a fluidez do trabalho e a previsibilidade das entregas** nas próximas sprints.

O time encerra este ciclo com um **aprendizado prático valioso** sobre integração, divisão de tarefas e padronização, e entra na **Sprint 2** com processos mais maduros e foco em escalabilidade.

---
# **2ª Sprint**

## **Informações da Sprint**

| Descrição           | Valor         |
| :------------------ | :------------ |
| **Data de Início**  | 06/11/2025    |
| **Data de Término** | 20/11/2025    |
| **Total de Pontos** | **52 pontos** |
| **Duração**         | 14 dias       |
| **Líder da Sprint** | *Zacarias*    |

---

## **Papéis**

| Papel                          | Nome(s)                                                                                                                                                           |
| :----------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Product Owner (PO)**         | [Emmanuel Mota](https://github.com/EmmanuelMotaGuimaraes)                                                                                                         |
| **Scrum Master**               | [Leticia Lopes](https://github.com/oliveiraleticialopes)                                                                                                          |
| **Desenvolvedor(a) Back-end**  | [João Lopes](https://github.com/JoaoLopes42), [Leticia Lopes](https://github.com/oliveiraleticialopes), [Emmanuel Mota](https://github.com/EmmanuelMotaGuimaraes) |
| **Desenvolvedor(a) Front-end** | [Zacarias Seriano](https://github.com/zacseriano)                                                                                                                 |

---

## **Histórias Planejadas da Sprint**

O foco principal desta Sprint é construir todas as funcionalidades do perfil **Coletor**, focando na **coleta dos itens, validação e entrega para o beneficiador (receptor)**.

| Backlog Item                                              | Atividade                                                                   | Issue                                                                 | Pontos | Responsável                                               | Finalizada |
| :-------------------------------------------------------- | :-------------------------------------------------------------------------- | :-------------------------------------------------------------------- | :----- | :-------------------------------------------------------- | :--------: |
| **Criar Disponibilidade de Coleta como Coletor**          | `[FRONTEND]` Criar tela de Criação/Listagem de Disponibilidade de Coleta    | [#60](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/60) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Criar Disponibilidade de Coleta como Coletor**          | `[FRONTEND]` Criar tela do Menu: Coletas Recebidas                          | [#61](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/61) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Criar Disponibilidade de Coleta como Coletor**          | `[BACKEND]` Criar endpoint POST de criar entidade Coleta                    | [#62](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/62) | **2**  | [Emmanuel Mota](https://github.com/EmmanuelMotaGuimaraes) |      ✅     |
| **Criar Disponibilidade de Coleta como Coletor**          | `[BACKEND]` Criar Endpoint de Listagem de Coleta por Coletor                | [#63](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/63) | **2**  | [João Lopes](https://github.com/JoaoLopes42)              |      ✅     |
| **Criar Disponibilidade de Coleta como Coletor**          | `[BACKEND]` Criar endpoint de listagem de EventoColeta Agendada por Coletor | [#64](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/64) | **2**  | [Leticia Lopes](https://github.com/oliveiraleticialopes)  |      ✅     |
| **Criar Disponibilidade de Coleta como Coletor**          | `[INTEGRATION]` Integrar Telas e Backend da História                        | [#65](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/65) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Validar Evento de Entrega para Coletor**                | `[BACKEND]` Criar endpoint PUT para atualizar Evento Coleta                 | [#68](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/68) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Validar Evento de Entrega para Coletor**                | `[FRONTEND]` Criar Tela de Confirmação de Evento Coleta                     | [#70](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/70) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Validar Evento de Entrega para Coletor**                | `[INTEGRATION]` Integrar o Fluxo completo de Validação de Entrega           | [#71](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/71) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Inventário para Coletor e Receptor**                    | `[FRONTEND]` Fazer o Frontend buscar o ID do Usuário Logado                 | [#72](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/72) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Criar disponibilidade de Beneficiamento como Receptor** | `[FRONTEND]` Criar estruturas da nova entidade Beneficiamento               | [#73](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/73) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Criar disponibilidade de Beneficiamento como Receptor** | `[BACKEND]` Tela de Listagem para Beneficiamento por Receptor               | [#74](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/74) | **2**  | [João Lopes](https://github.com/JoaoLopes42)              |      ✅     |
| **Criar disponibilidade de Beneficiamento como Receptor** | `[BACKEND]` Criar Endpoint POST de criação de Beneficiamento                | [#75](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/75) | **2**  | [Emmanuel Mota](https://github.com/EmmanuelMotaGuimaraes) |      ✅     |
| **Criar disponibilidade de Beneficiamento como Receptor** | `[FRONTEND]` Tela de Listagem de Beneficiamento                             | [#76](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/76) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Criar disponibilidade de Beneficiamento como Receptor** | `[FRONTEND]` Tela de Criação de Beneficiamento                              | [#77](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/77) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Criar disponibilidade de Beneficiamento como Receptor** | `[BUG]` Erro de Cors na API            | [#78](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/78) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Agendar Evento de Beneficiamento como Coletor**         | `[BACKEND]` Criar endpoint de Listagem de EventoBeneficiamento por Bairro   | [#79](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/79) | **2**  | [Leticia Lopes](https://github.com/oliveiraleticialopes)  |      ✅     |
| **Agendar Evento de Beneficiamento como Coletor**         | `[BACKEND]` Criar endpoint para preencher os itens do EventoBeneficiamento  | [#80](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/80) | **2**  | [Emmanuel Mota](https://github.com/EmmanuelMotaGuimaraes) |      ✅     |
| **Agendar Evento de Beneficiamento como Coletor**         | `[FRONTEND]` Tela para listagem de EventoBeneficiamento por Bairro          | [#81](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/81) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Agendar Evento de Beneficiamento como Coletor**         | `[FRONTEND]` Tela de Preenchimento de Itens do EventoBeneficiamento         | [#82](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/82) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Agendar Evento de Beneficiamento como Coletor**         | `[BUG]` API do Backend com o Secret errado               | [#83](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/83) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)                                 |      ✅     |
| **Validar Evento de Beneficiamento para Receptor**         | `[BACKEND]` Criar Endpoint PUT para atualizar Evento Beneficiamento               | [#84](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/84) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Validar Evento de Beneficiamento para Receptor**         |`[FRONTEND]`Criar tela de confirmação de Evento Beneficiamento               | [#85](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/85) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Validar Evento de Beneficiamento para Receptor**         | `[INTEGRATION]` Integrar o Fluxo Completo de Validar Evento Beneficiamento               | [#86](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/86) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Criar disponibilidade de Beneficiamento como Receptor**         | `[BACKEND]` Criação da nova modelagem para EventoBeneficiamento               | [#89](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/89) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Validar Evento de Entrega para Coletor**         | `[BUG]` Ajustar problema no Merge               | [#90](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/90) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Agendar Evento de Beneficiamento como Coletor**         | `[BACKEND]` Criação da nova modelagem para EventoBeneficiamento               | [#96](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/96) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Inventário para Coletor e Receptor**         | `[BACKEND]` Separação de Perfis de Usuário               | [#99](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/99) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Criar disponibilidade de Beneficiamento como Receptor**         | `[INTEGRATION]` Integrar API e Telas              | [#105](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/105) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Agendar Evento de Beneficiamento como Coletor**         | `[INTEGRATION]`Integrar API e Fronts              | [#112](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/112) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Histórico de Coletas**         | `[BACKEND]` Endpoint de Histórico único para todos os perfis              | [#116](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/116) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |
| **Histórico de Coletas**         | `[FRONTEND]` Tela de Histórico               | [#117](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/117) | **2**  | [Zacarias Seriano](https://github.com/zacseriano)         |      ✅     |


### **Sprint Review**
O que foi planejado? Durante a Sprint 2, o principal objetivo foi estruturar o fluxo de funcionalidades do perfil Coletor e Receptor dentro da aplicação RecicleAI, criando a base de telas no front-end e os primeiros endpoints no back-end. As metas planejadas foram:

Desenvolver o fluxo visual completo para Agendamento de Coleta.
Implementar as telas de Inventário do coletor e receptor 
Iniciar o desenvolvimento dos serviços de API REST correspondentes às telas criadas.
Criar Disponibilidade de Coleta como Coletor.
Entregar o primeiro protótipo funcional hospedado no ambiente online do Render.
Valor do inventário (moedas verdes)
### **O que foi implementado?**

[#25] Criar Disponibilidade de Coleta como Coletor
[#35] Validar Evento de Entrega para Coletor
[#10] Inventário para Coletor e Receptor
[#37] Agendar Evento de Beneficiamento como Coletor
[#38] Criar disponibilidade de Beneficiamento como Receptor
[#5] Validar Evento de Beneficiamento para Receptor
[#11] Histórico de Coletas
[#36] Sistemas de Moedas Verdes
Além disso, foi gerada a release v1.0

### **As atividades incluíram:**

Integração dos endpoints de inventário e agendamento de coleta.
Revisão visual e responsividade das telas de coletor e receptor.
Correção de bugs de estado e atualização dinâmica de componentes.
Criação e conclusão do milestone “Sprint 2 - Conclusão e Release 1.0”.
Essa etapa marcou o encerramento oficial das entregas da Sprint 2 

### **Sprint Retrospective**
“Independente do que descobrirmos, entendemos e verdadeiramente acreditamos que todos fizeram o melhor trabalho que puderam, dados o que sabiam no momento, suas competências e habilidades, os recursos disponíveis, e a situação que se apresentou.” — Kerth, 2001

### **Problemas Identificados**
Tempo de Integração Subestimado: A equipe enfrentou desafios no tempo necessário para conectar o front-end ao back-end. O esforço de comunicação entre as camadas exigiu revisões de arquitetura e testes adicionais.

Sincronização de Atividades: Em alguns momentos, o desenvolvimento front-end e back-end avançaram em ritmos diferentes, dificultando a integração.

Comunicação Assíncrona Limitada: Alguns gargalos surgiram devido à ausência de feedback rápido entre as tarefas relacionadas (ex.: integração de endpoints em desenvolvimento).


Adoção de Reuniões Rápidas Diárias (Checkpoints): Implementar curtas reuniões assíncronas (ou via canal de texto) para acompanhar o progresso e antecipar dependências.

Revisão Contínua de Documentação: Atualizar o Wiki do projeto ao final de cada sprint, documentando as decisões e lições aprendidas.

Integração Gradual e Testes Incrementais: A cada nova feature, priorizar testes parciais de integração para evitar acúmulo de problemas no final da sprint.

### **Síntese da Retrospectiva**
A Sprint 2 foi bem-sucedida em seus objetivos principais: entregou a base funcional e visual do sistema, estruturou a comunicação inicial com o back-end e garantiu uma primeira versão pública estável. Os problemas encontrados foram essencialmente técnicos e processuais, e as ações planejadas visam melhorar a fluidez do trabalho e a previsibilidade das entregas nas próximas sprints.

O time encerra este ciclo com um aprendizado prático valioso sobre integração, divisão de tarefas e padronização, e entra na Sprint 2 com processos mais maduros e foco em escalabilidade.

## **Quadro de atividades com testes desenvolvidos**

|       Pessoa        | Task          |
| :------------------ | :------------ |
| **Emmanuel**        | #80           |
| **João Gabriel**    | #74           |
| **Zacarias**        | #36           |
| **Leticia**         | #79           |

## **Quadro de Pontos**

|       Pessoa        | Pontos        |   Tasks     |
| :------------------ | :------------ |:------------|
| **Emmanuel**        | 1.1             | Foram desevolvidos as seguintes tasks: Criar endpoint POST de criar entidade Coleta [#62](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/62) ; Criar Endpoint POST de criação de Beneficiamento [#75](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/75) ; Criar endpoint para preencher os itens do EventoBeneficiamento [#80](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/80)         |
| **João Gabriel**    | 0.7             | Foram desenvolvidas as seguintes tasks: Criar Endpoint de Listagem de Coleta por Coletor [#63](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/63) ; Criar Tela de Listagem para Beneficiamento por Receptor [#74](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/74)              |
| **Zacarias**        | 1.1             | Foram desenvolvidas tasks envolvendo o frontend e a integração entre o frontend e o backend            |
| **Leticia**         | 1.1             | endpoint get e post de edição de coleta            |

## **Padrões de projeto utilizados**

### 1. Padrão Service

O padrão Service é utilizado para encapsular a lógica de negócios. Cada classe representa um serviço específico, como RecompensaColetorService e ReceptorService. Ele atua como uma camada intermediária entre os controladores e os repositórios. Arquivo Exemplo (https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/blob/main/backend/src/main/java/br/ufpi/recicle_ai/controller/receptor/ReceptorController.java)

### 2. Padrão Repository

O padrão Repository é usado para abstrair a lógica de acesso a dados. Cada classe gerencia as operações de persistência, como ReceptorRepository e ProdutorRepository. Arquivo Exemplo (https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/blob/main/backend/src/main/java/br/ufpi/recicle_ai/controller/receptor/ReceptorController.java)

### 3. Padrão DTO

O padrão DTO (Data Transfer Object) é utilizado para transferir dados entre diferentes camadas de uma aplicação, reduzindo o número de chamadas e encapsulando os dados necessários. Arquivo Exemplo (https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/blob/main/backend/src/main/java/br/ufpi/recicle_ai/service/ReceptorService.java)