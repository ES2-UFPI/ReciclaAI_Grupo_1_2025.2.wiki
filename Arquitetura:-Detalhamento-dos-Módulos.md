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