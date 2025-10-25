-----

# Planejamento das Sprints

### Atalhos
  * [1ª Sprint](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/wiki/Planejamento-das-Sprints#1ª-sprint)
  * [Histórico de revisões deste documento](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/wiki/Planejamento-das-Sprints#histórico-de-revisões-deste-documento)

-----

### Histórico de revisões deste documento

| Data | Versão | Descrição | Ator |
| :--- | :--- | :--- | :--- |
| 18/10/2025 | 1.0 | Sprint 1: Planejamento das histórias "Agendar Coleta" e "Inventário" | [Zacarias Seriano](https://github.com/zacseriano) |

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

## **Conclusão**

O período pós-Sprint 1 consolidou a primeira versão estável e funcional do **RecicleAI**, encerrando todas as pendências abertas e marcando a entrega da release `v0.1.1`.
Com a integração concluída e a base visual padronizada, o projeto segue para a **Sprint 2** com foco em expansão de funcionalidades e consolidação da arquitetura.
