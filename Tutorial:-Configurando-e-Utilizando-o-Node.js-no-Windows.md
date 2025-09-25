# **Tutorial: Configuração do Node.js no Windows**

Este tutorial é destinado a pessoas que precisam configurar e começar a usar o **Node.js** no Windows.

---

## **1. Pré-requisitos**

Antes de começar, você precisa garantir que os seguintes itens estão instalados no seu sistema:

1. **Sistema Operacional**: Windows 10 ou superior.
2. **Acesso à internet**: Para baixar o Node.js.
3. **Editor de Código**: Recomenda-se o uso do **Visual Studio Code** (VS Code), pois é o que iremos abordar neste tutorial.

---

## **2. Instalando o Node.js no Windows**

Siga os passos abaixo para instalar o Node.js:

### 2.1 Baixar o Node.js

1. Acesse a página oficial de download do Node.js:
   [https://nodejs.org/](https://nodejs.org/)

2. Você verá duas versões do Node.js:

   * **LTS (Long Term Support)**: Versão estável recomendada para a maioria dos projetos.
   * **Current**: Versão mais recente com os recursos mais novos, mas com menor estabilidade.

   Recomenda-se a versão **LTS** para começar.

3. Clique no botão de download para a versão **LTS** para Windows.

### 2.2 Executar o Instalador

1. Após o download, execute o arquivo `.msi` para iniciar o processo de instalação.

2. No assistente de instalação, aceite os termos e condições e continue com as configurações padrão.

   * Certifique-se de marcar a opção **"Add to PATH"** (Adicionar ao PATH) para garantir que você possa executar o Node.js de qualquer lugar no terminal.

3. Clique em **Install** para concluir o processo.

### 2.3 Verificar a Instalação

Para garantir que o Node.js foi instalado corretamente, abra o **Prompt de Comando** ou **PowerShell** e digite os seguintes comandos:

```bash
node -v
npm -v
```

* O comando `node -v` deve retornar a versão do Node.js instalada.
* O comando `npm -v` deve retornar a versão do **NPM** (Node Package Manager), que é instalado junto com o Node.js.

Se ambos os comandos retornarem versões válidas, significa que a instalação foi bem-sucedida.

---

## **3. Configuração Inicial do Projeto**

Agora que você tem o Node.js instalado, vamos criar um projeto simples para verificar se tudo está funcionando.

### 3.1 Criar um Novo Diretório de Projeto

1. Abra o **Prompt de Comando** ou **PowerShell** e navegue até o local onde deseja criar seu projeto.

2. Crie um diretório e navegue até ele:

```bash
mkdir meu-projeto
cd meu-projeto
```

### 3.2 Inicializar o Projeto com o NPM

Execute o seguinte comando para inicializar um novo projeto Node.js:

```bash
npm init -y
```

Este comando cria um arquivo `package.json` com configurações padrão para o seu projeto.

---

## **4. Exemplos Básicos de Uso do Node.js**

Agora que o ambiente está configurado, vamos explorar três exemplos básicos de uso do **Node.js**.

### 4.1 Exemplo 1: Criando um Servidor Web Simples

Um dos casos mais comuns de uso do Node.js é criar um servidor web simples. Vamos usar o módulo `http` do Node.js para isso.

1. Crie um arquivo chamado `server.js` no diretório do projeto.

2. Adicione o seguinte código ao arquivo:

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/plain');
    res.end('Olá, Mundo! Este é um servidor Node.js.');
});

server.listen(3000, () => {
    console.log('Servidor rodando na porta 3000');
});
```

3. Execute o servidor com o seguinte comando:

```bash
node server.js
```

4. Abra o navegador e acesse: [http://localhost:3000/](http://localhost:3000). Você verá a mensagem "Olá, Mundo! Este é um servidor Node.js."

### 4.2 Exemplo 2: Manipulando Arquivos com o Módulo `fs`

Node.js possui um módulo interno chamado `fs` (File System) que permite ler e escrever arquivos.

1. Crie um arquivo chamado `arquivo.js`.

2. Adicione o seguinte código ao arquivo para criar e ler um arquivo de texto:

```javascript
const fs = require('fs');

// Escreve algo em um arquivo
fs.writeFile('exemplo.txt', 'Olá, esse é um exemplo de arquivo!', (err) => {
    if (err) throw err;
    console.log('Arquivo foi criado e salvo!');

    // Lê o arquivo logo após a escrita
    fs.readFile('exemplo.txt', 'utf8', (err, data) => {
        if (err) throw err;
        console.log('Conteúdo do arquivo:');
        console.log(data);
    });
});
```

3. Execute o script com:

```bash
node arquivo.js
```

4. O Node.js criará o arquivo `exemplo.txt` e imprimirá seu conteúdo no console.

### 4.3 Exemplo 3: Instalando e Usando um Pacote Externo com NPM

Vamos instalar um pacote externo chamado **axios** para fazer requisições HTTP.

1. No terminal, execute o seguinte comando para instalar o **axios**:

```bash
npm install axios
```

2. Crie um arquivo chamado `requisição.js` e adicione o seguinte código para fazer uma requisição GET:

```javascript
const axios = require('axios');

// Faz uma requisição para o site JSONPlaceholder
axios.get('https://jsonplaceholder.typicode.com/posts/1')
    .then(response => {
        console.log('Dados recebidos:');
        console.log(response.data);
    })
    .catch(error => {
        console.error('Erro ao fazer a requisição:', error);
    });
```

3. Execute o script com:

```bash
node requisição.js
```

4. O Node.js fará uma requisição HTTP para obter dados de exemplo e imprimirá o resultado no console.

---

## **5. Conclusão**

Agora você já sabe como instalar o Node.js no Windows, configurar um projeto básico e executar exemplos simples. O Node.js é uma ferramenta poderosa para o desenvolvimento de aplicações de servidor, APIs, automação de tarefas e muito mais.

Não se esqueça de explorar a documentação oficial do Node.js para aprender mais sobre os módulos e recursos disponíveis:
[https://nodejs.org/en/docs/](https://nodejs.org/en/docs/)

Se você tiver algum problema ou dúvida, consulte a comunidade ou entre em contato com um colega de equipe.

---

**Boa codificação e bem-vindo ao mundo do Node.js!** 🚀

---

Este tutorial está pronto para ser colocado na **WIKI do GITHUB**. Se precisar de algum ajuste ou adição de mais informações, é só avisar!