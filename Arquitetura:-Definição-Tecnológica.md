## Definição Tecnológica

Tendo em vista que o projeto **RecicleAI** se trata de uma aplicação web robusta com uma clara separação entre a interface do usuário e a lógica de negócio, as tecnologias foram escolhidas para garantir performance, escalabilidade e manutenibilidade. A arquitetura segue o padrão de **Monolito Modular**, onde o back-end é uma aplicação única, mas internamente organizada em módulos de negócio, e o front-end é uma aplicação de página única (SPA - Single Page Application) independente.

### Front-end

O ambiente de front-end é construído sobre o ecossistema do **Node.js**, que atua como o ambiente de execução para todas as ferramentas de desenvolvimento, gerenciamento de pacotes (via `npm` ou `yarn`) e processos de build.

Para a interface do usuário, a linguagem principal é o **TypeScript**. A escolha pelo TypeScript em vez do JavaScript puro se deu pela sua capacidade de adicionar tipagem estática, o que permite a detecção de erros em tempo de desenvolvimento, melhora a legibilidade do código e facilita a manutenção e refatoração do projeto à medida que ele cresce.

A base da nossa interface é o **React**, uma biblioteca focada na criação de interfaces de usuário componentizadas. O React, em conjunto com o TypeScript, utiliza a sintaxe **TSX**, permitindo a criação de componentes reutilizáveis que encapsulam tanto a estrutura visual quanto seu comportamento, mantendo o código mais organizado e coeso.

As principais ferramentas e bibliotecas do nosso front-end são:

* **Vite:** Foi escolhido como a ferramenta de build e servidor de desenvolvimento local. O Vite oferece uma experiência de desenvolvimento extremamente rápida (Hot Module Replacement - HMR) e otimiza o processo de build para produção, resultando em um empacotamento mais eficiente e performático da aplicação.

* **Tailwind CSS:** Para a estilização, optamos pela abordagem *utility-first* do Tailwind CSS. Em vez de escrever CSS tradicional, construímos interfaces aplicando classes utilitárias diretamente no HTML/TSX. Isso agiliza o desenvolvimento, garante consistência visual em todo o projeto e evita a criação de CSS excessivo e complexo.

* **React Router:** Como o RecicleAI será composto por várias telas e rotas (ex: `/login`, `/coletas`, `/perfil`), utiliza-se esta biblioteca para gerenciar a navegação e o roteamento no lado do cliente. Isso permite que a aplicação se comporte como uma SPA, carregando conteúdo dinamicamente sem a necessidade de recarregar a página inteira, o que resulta em uma experiência de usuário mais fluida e rápida.

### Back-end

No que tange ao back-end, a linguagem escolhida foi o **Java**, em conjunto com o framework **Spring Boot**. Essa escolha se justifica pela robustez, segurança e pelo ecossistema maduro que o Java e o Spring oferecem, sendo ideais para construir a lógica de negócio de uma aplicação como o RecicleAI. O Spring Boot acelera o desenvolvimento ao simplificar a configuração, fornecer um servidor web embutido (Tomcat) e facilitar a integração com outras ferramentas.

Para a persistência de dados, o sistema de gerenciamento de banco de dados escolhido foi o **PostgreSQL**. Ele é conhecido por sua confiabilidade e robustez, sendo ideal para armazenar as informações sobre usuários, coletas e resíduos de forma segura e consistente.

A comunicação entre a aplicação Java e o banco de dados é gerenciada pela camada de persistência composta por **JPA (Java Persistence API)** e **Hibernate**. O Hibernate, como implementação da JPA, atua como um framework de Mapeamento Objeto-Relacional (ORM), que abstrai a complexidade do SQL e permite que os desenvolvedores manipulem os dados utilizando objetos Java, aumentando a produtividade.

### Deploy e Infraestrutura

Para a implantação e hospedagem da aplicação, a plataforma escolhida foi o **Render.com**. A escolha se deu por sua simplicidade, integração com o GitHub e por oferecer um plano gratuito robusto que atende às necessidades do nosso projeto.

A estratégia de deploy no Render é dividida em três serviços distintos, todos interligados:

1.  **Static Site (Front-end):** A aplicação React/Vite é implantada como um site estático. O Render se conecta diretamente ao nosso repositório no GitHub e, a cada `push` na branch principal, ele automaticamente executa o processo de build (`npm run build`) e publica os arquivos estáticos gerados.

2.  **Web Service (Back-end):** A aplicação Spring Boot é implantada como um serviço web. O Render detecta que é um projeto Java/Maven e realiza o build, gerando o artefato `.jar` e iniciando o servidor.

3.  **Database (Banco de Dados):** O PostgreSQL é provisionado como um serviço de banco de dados gerenciado diretamente na plataforma Render. As credenciais de acesso são fornecidas de forma segura para serem usadas pelo serviço de back-end.

Essa abordagem nos proporciona uma **esteira de integração e entrega contínua (CI/CD)** de forma automática e gratuita. Qualquer alteração no código, seja no front-end ou no back-end, é refletida em produção em poucos minutos, sem intervenção manual.