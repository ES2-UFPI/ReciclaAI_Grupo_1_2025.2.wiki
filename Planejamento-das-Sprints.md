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
| **Inventário para Receptor** | `[FRONTEND]` Tela de Visualização de Inventário | [#44](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/44) | 5 | [Zacarias Seriano](https://github.com/zacseriano) | ✅ |
| **Inventário para Receptor** | `[FRONTEND]` Tela de Adição de Item no Inventário | [#45](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/45) | 8 | [Zacarias Seriano](https://github.com/zacseriano) | ✅ |
| **Inventário para Receptor** | `[BACKEND]` Endpoint para Visualizar o Inventário | [#46](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/46) | 5 | [João Lopes](https://github.com/JoaoLopes42) | ☐ |
| **Inventário para Receptor** | `[BACKEND]` Endpoint para Adicionar Item no Inventário | [#47](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/47) | 5 | Equipe Back-end | ☐ |
| **Inventário para Receptor** | `[INTEGRATION]` Integrar Tela de Inventário com API | [#48](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/48) | 5 | Equipe Full-stack | ☐ |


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

### **Itens Não Concluídos**

#### Em Andamento
* **[#41](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/41) `[BACKEND]` Endpoint para Listagem de Eventos de Coleta por Bairro**
    * **Progresso:** *[Detalhar aqui o ponto em que a tarefa parou.]*

* **[#42](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/42) `[BACKEND]` Endpoint para Produtor Agendar Coleta em um Evento**
    * **Progresso:** *[Detalhar aqui o ponto em que a tarefa parou.]*

* **[#46](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/46) `[BACKEND]` Endpoint para Visualizar o Inventário**
    * **Progresso:** *[Detalhar aqui o ponto em que a tarefa parou.]*

#### Não Iniciados
As seguintes tarefas não foram iniciadas, principalmente por dependerem da conclusão de outras atividades de back-end.
* **[#43](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/43) `[INTEGRATION]` Integrar Fluxo de Agendamento de Coleta**
* **[#47](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/47) `[BACKEND]` Endpoint para Adicionar Item no Inventário**
* **[#48](https://github.com/ES2-UFPI/ReciclaAI_Grupo_1_2025.2/issues/48) `[INTEGRATION]` Integrar Tela de Inventário com API**

Todos os itens não concluídos serão reavaliados e repriorizados no planejamento da próxima Sprint.

## Avaliação de Desempenho

| Membro | Desempenho | Avaliação |
| :--- | :--- | :---: |
| [Zacarias Seriano](https://github.com/zacseriano) | Executou com êxito suas atividades de planejamento e liderança, pode melhorar as suas soft skills para com o resto da equipe | 1.0 |
| [Emmanuel Mota](https://github.com/EmmanuelMotaGuimaraes) | Finalizou sua atividade dentro da Sprint, demonstrou proatividade e compromisso | 1.0 |
| [João Lopes](https://github.com/JoaoLopes42) | Não concluiu sua atividade dentro da Sprint, por momentos demonstrou proatividade mas sem muita atenção e cuidado com os prazos. | 1.0 |
| [Leticia Lopes](https://github.com/oliveiraleticialopes) | Não concluiu sua atividade dentro da Sprint, deixou a desejar na integração e comunicação com o resto da equipe. | 1.0 |



