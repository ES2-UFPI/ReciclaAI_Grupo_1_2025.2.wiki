## Diagrama de Implantação

<img width="1000" height="1000" alt="mermaid-diagram-2025-09-22-221007" src="https://github.com/user-attachments/assets/55683122-a2f3-4714-8ded-0ebb38c7e953" />

### **Visão Geral da Implementação e Evolução**

A arquitetura da aplicação foi projetada sobre uma base sólida que permite não apenas a operação eficiente no estado atual, mas também uma evolução clara e planejada para o futuro. A estratégia de implementação e os caminhos de evolução são guiados pelos seguintes princípios:

* **Implantação com Escalamento Vertical:** A abordagem inicial de implantação na plataforma Render.com utiliza o escalamento vertical, onde a capacidade do servidor de aplicação e do banco de dados pode ser aumentada (adicionando mais CPU/RAM) conforme a demanda cresce. Esta é uma estratégia eficaz e de baixo custo para as fases iniciais e de crescimento moderado do projeto.

* **Design Orientado a Domínio (Bounded Contexts - DDD):** Internamente, a aplicação monolítica é estruturada com uma forte separação de responsabilidades baseada nos princípios do Domain-Driven Design. Os diferentes domínios (ex: Gestão de Usuários, Processo de Coleta, Processo de Entrega) são isolados em seus próprios contextos delimitados (*Bounded Contexts*) dentro da base de código, garantindo baixo acoplamento interno.

* **Possibilidade de Escalamento Horizontal (Futuro):** A arquitetura está preparada para uma futura transição para o escalamento horizontal. Quando a demanda exigir, será possível implantar múltiplas instâncias do servidor de aplicação, gerenciadas por um *Load Balancer* para distribuir o tráfego, garantindo alta disponibilidade e performance.

* **Possibilidade de Microsserviços (Futuro):** A organização interna em *Bounded Contexts* serve como um roteiro natural para uma eventual migração para uma arquitetura de Microsserviços. Caso um domínio específico do sistema cresça em complexidade ou exija escalabilidade independente, ele poderá ser extraído do monólito e reimplantado como um serviço autônomo sem grande impacto no restante da aplicação.

### **Descrição da Implementação Atual**

A Aplicação Web (cliente), que é executada no navegador do usuário, se comunicará com o servidor (API REST) através de requisições HTTPS seguras. Este servidor de aplicação está implantado em um serviço de Web Service na plataforma Render.com e irá comunicar-se com o banco de dados via TCP/IP, que por sua vez está hospedado em um serviço de banco de dados separado na mesma plataforma.

Essa separação em três camadas distintas (cliente, servidor de aplicação e banco de dados) garante um baixo acoplamento. Assim, alterações no cliente (front-end), no servidor de aplicação (back-end) ou no banco de dados não afetam diretamente as outras camadas, desde que as interfaces de comunicação (a API REST e o contrato de dados) sejam mantidas.

Dentro da arquitetura do cliente (aplicação React), existe uma camada que atua como uma Fachada (Facade) para o acesso à API. Essa camada, localizada no diretório `services/`, encapsula toda a lógica de comunicação HTTP. Os componentes de visualização não fazem chamadas de rede diretamente; em vez disso, eles invocam funções dessa fachada. Essa subdivisão permite que alterações na API (como a mudança de um endpoint) afetem apenas a fachada, mantendo a integridade dos componentes visuais, desde que as interfaces entre eles sejam preservadas.