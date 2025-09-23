## Camada de Visualização

<img width="732" height="552" alt="Camada de Visualização" src="https://github.com/user-attachments/assets/15def2f7-4dd3-4eb9-9377-48fd411c47b5" />

A camada de Visualização é subdividida em três módulos: **Navegação**, **Gestão Pessoal** e **Processos de Reciclagem**. Todos esses módulos ficam contidos dentro de uma **Visualização Principal**, que acompanha o usuário para onde ele for na aplicação, mantendo elementos comuns como cabeçalho e menu.

O módulo de **Navegação** é subdividido nas partes Página Inicial, Mapa de Coletas, Notificações e Mensagens. Essas partes não necessariamente são separadas umas das outras; elas foram assim divididas porque lidam, cada uma, com conceitos particulares que merecem uma especialização maior.

  * A **Página Inicial** serve como um dashboard, apresentando informações relevantes e acesso rápido às principais funcionalidades.
  * O **Mapa de Coletas** é a área central para os Coletores, onde podem visualizar, filtrar e buscar os pontos de coleta disponibilizados pelos Produtores.
  * As partes de **Notificações** e **Mensagens** não constituem páginas completas, mas sim componentes (como abas ou pop-ups) onde o usuário pode ver atualizações de status (ex: "Sua coleta foi aceita") e interagir com outros usuários por meio de mensagens, respectivamente.

O módulo de **Gestão Pessoal** é subdividido nas partes Meu Perfil, Meus Locais e Histórico.

  * A parte de **Meu Perfil** abarca a exibição e edição de informações de conta do usuário e de suas configurações.
  * **Meus Locais** é a seção onde Produtores e Recicladores podem cadastrar e gerenciar seus endereços para coleta e entrega de materiais.
  * **Histórico** é responsável por exibir o registro de todas as coletas e entregas já realizadas pelo usuário.

O módulo de **Processos de Reciclagem** é subdividido em Disponibilizar Coleta, Coleta Ativa e Entrega Ativa.

  * **Disponibilizar Coleta** é a visualização do ponto de vista do Produtor, onde ele pode iniciar o processo cadastrando os materiais e o local para retirada.
  * A **Coleta Ativa** é a visualização compartilhada entre Produtor e Coletor, responsável por acompanhar o andamento de uma coleta em progresso, incluindo a etapa de confirmação por código.
  * A **Entrega Ativa** embarca as visualizações do Coletor e do Reciclador, permitindo o acompanhamento da entrega dos materiais até a sua finalização, que também ocorre via confirmação por código.

Os módulos não se comunicam entre si diretamente, porém partes do mesmo módulo podem interagir umas com as outras sem um intermediário. A comunicação entre módulos diferentes, caso necessário, se dá pelo intermédio da Visualização Principal.

## Camada da Lógica

<img width="1215" height="870" alt="mermaid-diagram-2025-09-22-213154" src="https://github.com/user-attachments/assets/1373af8e-555e-4686-81bc-643fdb87df93" />

No projeto RecicleAI, a **Camada da Lógica** é implementada inteiramente no **back-end**, através da aplicação desenvolvida com **Spring Boot**. Ela é o cérebro do sistema, responsável por executar todas as regras de negócio e orquestrar as operações.

Os módulos conceituais (Autenticação e Usuários, Gestão de Coletas, etc.) correspondem a pacotes Java distintos dentro do back-end, cada um contendo classes de Serviço (`@Service`) que implementam a lógica daquele domínio específico. A camada de Lógica recebe requisições da Camada de Visualização (front-end) através de uma API REST, processa essas requisições, interage com a Camada de Dados para persistir ou recuperar informações e, por fim, retorna uma resposta para o front-end.

## Camada de Dados

<img width="624" height="1011" alt="image" src="https://github.com/user-attachments/assets/884f22ca-fb26-4aaf-993f-488976db5a1b" />

<img width="522" height="880" alt="image" src="https://github.com/user-attachments/assets/707f31ad-3858-485a-bb89-b08eda939c34" />


A **Camada de Dados** também reside exclusivamente no **back-end**. Ela é responsável pela persistência e recuperação de todas as informações da aplicação. É composta por dois elementos principais:

1.  O banco de dados **PostgreSQL**, que armazena os dados de forma relacional.
2.  A camada de acesso a dados implementada com **Spring Data JPA** e **Hibernate**.

Nesta arquitetura, o front-end **nunca** se comunica diretamente com o banco de dados. Toda a interação é intermediada pela Camada da Lógica (a API REST). As classes de Repositório (`@Repository`) dentro do back-end servem como a interface que abstrai as operações de banco de dados (CRUD - Create, Read, Update, Delete).

## Padrões de Projeto

A arquitetura do RecicleAI emprega diversos padrões de projeto para garantir um código organizado, desacoplado e manutenível.

### Padrões do Back-end (Camada de Lógica e Dados)

* **MVC (Model-View-Controller):** A arquitetura do Spring Boot é fortemente baseada neste padrão. Os `@RestController` atuam como *Controllers*, recebendo as requisições. As classes de `@Service` contêm a lógica de negócio, e as entidades JPA (`@Entity`) funcionam como o *Model*. A "View" é a representação dos dados retornada para o front-end, geralmente em formato JSON.
* **Injeção de Dependência (DI):** Padrão central do framework Spring. Ele permite que as dependências de uma classe (como um Serviço que precisa de um Repositório) sejam "injetadas" automaticamente, promovendo baixo acoplamento e facilitando os testes.
* **Repository:** Utilizado pelo Spring Data JPA, este padrão isola a camada de acesso a dados do resto da aplicação, provendo uma interface clara e orientada a objetos para as operações de banco de dados.
* **DTO (Data Transfer Object):** Utilizamos DTOs para transferir dados entre o front-end e o back-end. Este padrão garante que a Camada de Visualização receba apenas as informações necessárias e desacopla a representação da API das entidades internas do banco de dados, funcionando de forma similar ao padrão *Adapter*.

### Padrões do Front-end (Camada de Visualização)

* **State:** Padrão comportamental implementado nativamente pelo **React** através de hooks como `useState`. Ele permite que um componente altere sua aparência e comportamento em resposta a interações do usuário ou a dados recebidos da API, sem precisar recarregar a página.
* **Component Pattern:** A base do React é a construção de interfaces através de componentes reutilizáveis e independentes, que encapsulam sua própria lógica e marcação.

## Detalhes da Implementação

### Diagrama Geral

<img width="1400" height="600" alt="mermaid-diagram-2025-09-22-213331" src="https://github.com/user-attachments/assets/1cd94a45-fc72-4b0c-9a96-b7cfad677a46" />

A aplicação é dividida em três camadas principais que se comunicam de forma linear: a **Camada de Visualização (Front-end)**, a **Camada da Lógica (Back-end)** e a **Camada de Dados (Banco de Dados)**. O front-end (cliente) faz requisições HTTP para a API REST exposta pelo back-end. O back-end processa essas requisições, interage com o banco de dados PostgreSQL e retorna os dados para o front-end, que então os renderiza para o usuário.

*(Nesta seção, insira um diagrama de arquitetura de 3 camadas: Browser (React) -> API REST -> Servidor (Spring Boot) -> Banco de Dados (PostgreSQL))*

### Diagrama da Camada da Lógica (Back-end)

<img width="1717" height="870" alt="mermaid-diagram-2025-09-22-213951" src="https://github.com/user-attachments/assets/83483259-a9f2-478c-9b57-5bb3257bbf0c" />

A lógica é implementada através de classes de Serviço Java. Cada serviço encapsula os casos de uso de seu domínio. Por exemplo, a classe `ColetaService` oferece métodos como `criarNovaColeta()` e `confirmarColeta()`. Esses métodos são chamados pelos `Controllers`, que os expõem como endpoints da API (ex: `POST /api/coletas`).

### Diagrama da Camada de Dados (Back-end)

A camada de dados é implementada pelas interfaces do Spring Data JPA (ex: `ColetaRepository`) que estendem `JpaRepository`. Essas interfaces fornecem métodos para operações CRUD prontas para uso. As entidades, como `Coleta.java`, são classes Java anotadas com `@Entity` que o Hibernate mapeia para as tabelas do banco de dados PostgreSQL.

### Diagrama da Camada de Visualização (Front-end)

A Camada de Visualização é implementada por meio de componentes React. As setas em um diagrama de componentes indicariam que um componente pai contém um ou mais componentes filhos.

* **Visualização Principal:** O componente principal (ex: `App.tsx` ou `Layout.tsx`) renderiza os elementos comuns a todas as páginas, como a barra de navegação superior (`TopBar.tsx`) e o rodapé. A `TopBar.tsx` fornece a navegação principal e contém componentes-filho como `ProfileMenu.tsx`, `NotificationsIcon.tsx` e `MessagesIcon.tsx`.

<img width="624" height="1011" alt="image" src="https://github.com/user-attachments/assets/10cb08a2-7b26-4162-aebe-5ec7ac5db684" />

* **Navegação:** Esta parte conta com os componentes de página principais: `HomePage.tsx` (o dashboard), `MapPage.tsx` (para visualização dos pontos de coleta, utilizando componentes-filho como `CollectionMarker.tsx`) e `HistoryPage.tsx` (para o histórico, usando `HistoryItem.tsx`).

<img width="2613" height="1590" alt="mermaid-diagram-2025-09-22-214140" src="https://github.com/user-attachments/assets/fd162bff-9a18-4932-ba11-b063e25b31f7" />

* **Processos de Reciclagem e Gestão Pessoal:** Esta área abrange os componentes de página que gerenciam os fluxos principais e os dados do usuário.
    * `ProfilePage.tsx`: Para o perfil do usuário.
    * `MyLocationsPage.tsx`: Onde Produtores e Recicladores gerenciam seus locais.
    * `NewColetaPage.tsx`: Formulário para o Produtor disponibilizar uma nova coleta.
    * `ActiveColetaPage.tsx`: Página para acompanhar uma coleta em andamento.
    * `ActiveEntregaPage.tsx`: Página para acompanhar uma entrega em andamento.

<img width="2613" height="1590" alt="mermaid-diagram-2025-09-22-214150" src="https://github.com/user-attachments/assets/94252b69-5add-4c3a-b57b-d0ecde64bebd" />