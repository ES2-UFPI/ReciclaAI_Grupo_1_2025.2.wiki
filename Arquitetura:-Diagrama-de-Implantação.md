## Diagrama de Implantação

[IMAGEM DIAGRAMA DE IMPLANTAÇÃO]

- Caminhos pra evolução da arquitetura

- Implantação com escalamento vertical
- possibilidade de Implantação de escalamento horizontal com load balancer
- Possibilidade de Microsserviços 
- Bounded Contexts : DDD

A **Aplicação Web (cliente)**, que é executada no navegador do usuário, se comunicará com o servidor (**API REST**) através de requisições `HTTPS` seguras. Este servidor de aplicação está implantado em um serviço de Web Service na plataforma **Render.com** e irá comunicar-se com o banco de dados via `TCP/IP`, que por sua vez está hospedado em um serviço de banco de dados separado na mesma plataforma.

Essa separação em três camadas distintas (cliente, servidor de aplicação e banco de dados) garante um baixo acoplamento. Assim, alterações no cliente (front-end), no servidor de aplicação (back-end) ou no banco de dados não afetam diretamente as outras camadas, desde que as interfaces de comunicação (a API REST e o contrato de dados) sejam mantidas.

Dentro da arquitetura do cliente (aplicação React), existe uma camada que atua como uma **Fachada (Facade)** para o acesso à API. Essa camada, localizada no diretório `services/`, encapsula toda a lógica de comunicação HTTP. Os componentes de visualização não fazem chamadas de rede diretamente; em vez disso, eles invocam funções dessa fachada. Essa subdivisão permite que alterações na API (como a mudança de um endpoint) afetem apenas a fachada, mantendo a integridade dos componentes visuais, desde que as interfaces entre eles sejam preservadas.