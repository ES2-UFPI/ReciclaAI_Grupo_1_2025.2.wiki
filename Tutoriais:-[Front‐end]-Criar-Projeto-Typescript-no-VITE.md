## Vídeo

Clique na imagem para ser redirecionado para o vídeo completo do Tutorial no YouTube.

[![Assista ao vídeo](https://img.youtube.com/vi/M9YvuDeRyuE/hqdefault.jpg)](https://www.youtube.com/watch?v=M9YvuDeRyuE)

### **Pré-requisitos**

Antes de começar, certifique-se de que você tem o seguinte instalado em sua máquina:

  * **Node.js** (versão 16+ recomendado)
  * **npm** (ou outro gerenciador de pacotes como yarn ou pnpm)

-----

### **Passo 1: Criar o Projeto com Vite**

Primeiro, vamos criar a estrutura inicial do projeto usando o Vite com o template para React e TypeScript.

1.  **Execute o comando de criação no seu terminal:**

    ```bash
    npm create vite@latest recicle-ai -- --template react-ts
    ```

2.  **Acesse a pasta do projeto e instale as dependências iniciais:**

    ```bash
    cd recicle-ai
    npm install
    ```

Ao final deste passo, você terá um projeto Vite funcional com a seguinte estrutura básica:

```
recicle-ai/
├── public/
├── src/
│   ├── App.tsx
│   └── main.tsx
├── index.html
├── tsconfig.json
├── vite.config.ts
└── package.json
```

-----

### **Passo 2: Instalar e Configurar o Tailwind CSS**

Agora, vamos adicionar o Tailwind CSS ao projeto para facilitar a estilização.

1.  **Instale as dependências do Tailwind:**

    ```bash
    npm install -D tailwindcss@3.4.1 postcss autoprefixer
    ```

2.  **Crie os arquivos de configuração do Tailwind:**

    ```bash
    npx tailwindcss init -p
    ```

    *Isso criará os arquivos `tailwind.config.js` e `postcss.config.js`.*

3.  **Configure os caminhos no `tailwind.config.js`:**
    Abra o arquivo `tailwind.config.js` e adicione os caminhos para que o Tailwind saiba quais arquivos monitorar para gerar as classes de CSS.

    ```javascript
    /** @type {import('tailwindcss').Config} */
    export default {
      content: [
        "./index.html",
        "./src/**/*.{js,ts,jsx,tsx}",
      ],
      theme: {
        extend: {},
      },
      plugins: [],
    }
    ```

4.  **Adicione as diretivas do Tailwind ao CSS principal:**
    Substitua todo o conteúdo do arquivo `src/index.css` pelas diretivas do Tailwind:

    ```css
    @tailwind base;
    @tailwind components;
    @tailwind utilities;
    ```

5.  **Importe o CSS no ponto de entrada da aplicação:**
    Verifique se o arquivo `src/main.tsx` está importando o `index.css`. Ele já deve estar assim por padrão, mas é bom confirmar:

    ```tsx
    import React from 'react'
    import ReactDOM from 'react-dom/client'
    import App from './App.tsx'
    import './index.css' // Importação do Tailwind

    ReactDOM.createRoot(document.getElementById('root')!).render(
      <React.StrictMode>
        <App />
      </React.StrictMode>,
    )
    ```

-----

### **Passo 3: Criar a Página Estática "Recicle AI"**

Com o projeto e o Tailwind configurados, vamos substituir o conteúdo padrão por uma landing page bonita e responsiva.

1.  **Substitua o conteúdo do arquivo `src/App.tsx`:**
    Copie e cole o código abaixo, que contém a estrutura completa da página com as classes do Tailwind.

    ```tsx
    import React from 'react';

    function App() {
      return (
        <div className="min-h-screen bg-green-50 text-gray-800 font-sans">
          <header className="bg-green-600 text-white py-6 shadow-md">
            <div className="container mx-auto px-4 flex justify-between items-center">
              <h1 className="text-2xl font-bold">Recicle AI</h1>
              <nav>
                <ul className="flex space-x-6 text-sm">
                  <li><a href="#sobre" className="hover:underline">Sobre</a></li>
                  <li><a href="#locais" className="hover:underline">Locais</a></li>
                  <li><a href="#contato" className="hover:underline">Contato</a></li>
                </ul>
              </nav>
            </div>
          </header>

          <section className="py-16 text-center bg-white">
            <div className="container mx-auto px-4">
              <h2 className="text-4xl font-bold mb-4">Agenciamento de Locais para Reciclagem</h2>
              <p className="text-lg max-w-2xl mx-auto text-gray-600">
                Encontre, cadastre e conecte pontos de coleta de recicláveis com inteligência artificial. Tornando o mundo mais verde, um local por vez.
              </p>
              <button className="mt-8 px-6 py-3 bg-green-600 text-white rounded hover:bg-green-700 transition">
                Conheça mais
              </button>
            </div>
          </section>

          <section id="sobre" className="py-16 bg-green-100">
            <div className="container mx-auto px-4 text-center">
              <h3 className="text-3xl font-semibold mb-4">Sobre o Projeto</h3>
              <p className="text-gray-700 max-w-3xl mx-auto">
                O Recicle AI é uma plataforma inovadora que usa inteligência artificial para otimizar o agenciamento e gerenciamento de locais de reciclagem.
                Criamos uma ponte entre cidadãos conscientes e pontos de coleta, promovendo a sustentabilidade nas cidades.
              </p>
            </div>
          </section>

          <section id="locais" className="py-16 bg-white">
            <div className="container mx-auto px-4">
              <h3 className="text-3xl font-semibold text-center mb-8">Principais Locais</h3>
              <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
                {[
                  { nome: 'Eco Ponto Central', cidade: 'São Paulo', bairro: 'Centro' },
                  { nome: 'Recicla+ Zona Leste', cidade: 'São Paulo', bairro: 'Itaquera' },
                  { nome: 'Green Point', cidade: 'Curitiba', bairro: 'Batel' },
                ].map((local, index) => (
                  <div key={index} className="bg-green-50 border border-green-200 p-6 rounded shadow-sm hover:shadow-md transition">
                    <h4 className="text-xl font-bold mb-2">{local.nome}</h4>
                    <p className="text-sm text-gray-600">{local.bairro} - {local.cidade}</p>
                  </div>
                ))}
              </div>
            </div>
          </section>

          <section id="contato" className="py-16 bg-green-100">
            <div className="container mx-auto px-4 text-center">
              <h3 className="text-3xl font-semibold mb-4">Fale Conosco</h3>
              <p className="text-gray-700 mb-6">
                Tem um ponto de coleta ou deseja se tornar parceiro do projeto? Entre em contato.
              </p>
              <button className="px-6 py-3 bg-green-600 text-white rounded hover:bg-green-700 transition">
                Entrar em Contato
              </button>
            </div>
          </section>

          <footer className="bg-green-700 text-white text-center py-4">
            <p className="text-sm">&copy; 2025 Recicle AI. Todos os direitos reservados.</p>
          </footer>
        </div>
      );
    }

    export default App;
    ```

-----

### **Passo 4: Executar e Visualizar o Resultado**

Agora que tudo está configurado, inicie o servidor de desenvolvimento para ver a página no ar.

1.  **Execute o comando:**

    ```bash
    npm run dev
    ```

2.  **Acesse o link no seu navegador:**
    O terminal mostrará a URL, que normalmente é **http://localhost:5173**.

Você verá uma landing page elegante e responsiva com as seguintes seções:

  * Cabeçalho com navegação
  * Seção principal ("Hero")
  * Seção "Sobre o Projeto"
  * Lista de locais de exemplo
  * Seção de contato
  * Rodapé