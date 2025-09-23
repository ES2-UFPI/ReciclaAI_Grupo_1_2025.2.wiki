## Criar Projeto no VITE

<html><body>
<!--StartFragment--><html><head></head><body><p>Para criar um projeto com <strong>Vite</strong> e <strong>TypeScript</strong>, você pode seguir os passos abaixo. Esse processo é simples e rápido.</p>
<hr>
<h3>✅ Pré-requisitos</h3>
<ul>
<li>
<p><strong>Node.js</strong> (versão 14.18+, 16+ recomendado)</p>
</li>
<li>
<p><strong>npm</strong> ou <strong>yarn</strong> ou <strong>pnpm</strong></p>
</li>
</ul>
<hr>
<h3>🚀 Passo a passo para criar o projeto</h3>
<h4>1. Criar o projeto com Vite</h4>
<p>Execute o comando abaixo no terminal:</p>
<pre><code class="language-bash">npm create vite@latest nome-do-projeto -- --template react-ts
</code></pre>
<blockquote>
<p>Substitua <code>nome-do-projeto</code> pelo nome que quiser dar ao seu projeto.</p>
</blockquote>
<p>Se quiser usar outro gerenciador de pacotes:</p>
<pre><code class="language-bash"># Com yarn
yarn create vite nome-do-projeto --template react-ts

# Com pnpm
pnpm create vite nome-do-projeto -- --template react-ts
</code></pre>
<hr>
<h4>2. Instalar as dependências</h4>
<pre><code class="language-bash">cd nome-do-projeto
npm install
</code></pre>
<hr>
<h4>3. Iniciar o servidor de desenvolvimento</h4>
<pre><code class="language-bash">npm run dev
</code></pre>
<blockquote>
<p>Isso irá iniciar o servidor local (normalmente em <a href="http://localhost:5173">http://localhost:5173</a>)</p>
</blockquote>
<hr>
<h3>🛠️ Estrutura do projeto</h3>
<p>Depois da criação, a estrutura básica do projeto será assim:</p>
<pre><code>nome-do-projeto/
├── public/
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   └── ...
├── index.html
├── tsconfig.json
├── vite.config.ts
├── package.json
└── ...
</code></pre>