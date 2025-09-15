## Visão Geral

<img width="1024" height="848" alt="unnamed" src="https://github.com/user-attachments/assets/bb53aca5-9d4c-4ef4-b9ea-dab73fcd20ca" />

O sistema do **RecicleAI** segue o padrão arquitetural em camadas. Neste caso, três camadas conceituais foram adotadas: **Visualização**, **Lógica** e **Dados**.

A **Camada de Visualização** representa a interface com que o cliente da aplicação interagirá. No nosso projeto, ela é implementada pelo front-end em **React** que roda no navegador do usuário. Ela é responsável por exibir os dados da aplicação de forma inteligível e intuitiva, além de receber os eventos acionados pelo usuário e tratá-los adequadamente.

A **Camada da Lógica** é o núcleo do sistema, implementada em nosso back-end com **Spring Boot**. Ela é responsável por executar as regras de negócio da aplicação e verificar a validade das ações que os usuários tentam tomar. Por exemplo, a Camada da Lógica deve verificar se uma determinada coleta já não foi aceita por outro coletor antes de atribuí-la a quem a solicitou.

A **Camada de Dados** interage diretamente com o banco de dados **PostgreSQL**. Em nosso back-end, essa camada é gerenciada pelo **Spring Data JPA** e **Hibernate**, sendo responsável por ler, alterar ou deletar os dados da aplicação de forma segura e consistente.

A comunicação entre as três camadas deverá se dar apenas nas direções indicadas pelo diagrama. Isto é, a Camada de Visualização não pode interagir com a Camada de Dados diretamente; é sempre necessária a intervenção da Camada da Lógica. A razão disso se dá pelo fato de que, por descuido ou até por malícia, um cliente pode tentar alterar os dados da aplicação de forma que as regras desta sejam violadas. Assim, a Camada da Lógica deve primeiro validar qualquer operação antes de passá-la para a Camada de Dados.

Para ilustrar, um exemplo do fluxo no RecicleAI: digamos que um **Coletor** clique no botão **'Aceitar Coleta'** em um ponto disponível no mapa.

1.  A **Camada de Visualização** (front-end) captura o evento e envia os dados do Coletor e da Coleta desejada para a **Camada da Lógica** (API REST no back-end).
2.  A **Camada da Lógica**, por sua vez, verifica as regras de negócio: a coleta ainda está disponível? O usuário tem permissão para realizar a ação?
3.  Em caso afirmativo, ela envia uma requisição para a **Camada de Dados** para que seja registrada a atribuição da coleta no banco de dados.
4.  Após o registro, a **Camada de Dados** comunica à **Camada da Lógica** o sucesso da operação.
5.  Finalmente, a **Lógica** requisita à **Camada de Visualização** que atualize a interface em conformidade com os dados atualizados (como, por exemplo, removendo o ponto do mapa para outros coletores e redirecionando o usuário para a tela de "Coleta Ativa").

### Outros

Para garantir o funcionamento robusto e seguro da aplicação, diversas ferramentas e bibliotecas são utilizadas:

  * **Spring Security:** Framework utilizado no back-end para gerenciar a autenticação e autorização dos usuários. A autenticação padrão é feita via e-mail e senha.
  * **JWT (JSON Web Tokens):** Para proteger a comunicação entre o front-end e o back-end, garantindo que apenas usuários autenticados possam acessar os endpoints da API.
  * **Axios:** Biblioteca utilizada no front-end para realizar as requisições HTTP para a API REST de forma simplificada e robusta.
  * **Tailwind CSS:** Framework de estilização *utility-first* utilizado no front-end para construir a interface de forma rápida e consistente.
  * **React Router:** Biblioteca que gerencia a navegação e as rotas da aplicação no front-end, permitindo uma experiência de página única (SPA).