Acesse o link de visualização : https://www.canva.com/design/DAGz8UCuS40/b_Tv54FCs319Rs7meP41YA/edit?utm_content=DAGz8UCuS40&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton
<html>
<body>
<!--StartFragment--><h1 data-start="103" data-end="134">Documentação Básica – Postman</h1>
<h2 data-start="136" data-end="156">O que é o Postman</h2>
<p data-start="157" data-end="466">O Postman é uma ferramenta utilizada para testar e documentar APIs (Interfaces de Programação de Aplicações).<br data-start="266" data-end="269">
Ele permite enviar requisições HTTP (como GET, POST, PUT e DELETE) para um servidor e visualizar as respostas.<br data-start="379" data-end="382">
É muito usado por desenvolvedores e testadores para validar o funcionamento de APIs.</p>
<hr data-start="468" data-end="471">
<h2 data-start="473" data-end="499">Como instalar o Postman</h2>
<ol data-start="501" data-end="768">
<li data-start="501" data-end="566">
<p data-start="504" data-end="566">Acesse o site oficial:<br data-start="526" data-end="529">
<a data-start="532" data-end="566" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://www.postman.com/downloads/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="567" data-end="646">
<p data-start="570" data-end="646">Escolha a versão para o seu sistema operacional (Windows, macOS ou Linux).</p>
</li>
<li data-start="647" data-end="678">
<p data-start="650" data-end="678">Faça o download e instale.</p>
</li>
<li data-start="679" data-end="719">
<p data-start="682" data-end="719">Crie uma conta gratuita (opcional).</p>
</li>
<li data-start="720" data-end="768">
<p data-start="723" data-end="768">Abra o programa e comece a criar requisições.</p>
</li>
</ol>
<hr data-start="770" data-end="773">
<h2 data-start="775" data-end="802">Para que serve o Postman</h2>
<ul data-start="804" data-end="1011">
<li data-start="804" data-end="833">
<p data-start="806" data-end="833">Testar endpoints de APIs.</p>
</li>
<li data-start="834" data-end="873">
<p data-start="836" data-end="873">Criar e organizar requisições HTTP.</p>
</li>
<li data-start="874" data-end="919">
<p data-start="876" data-end="919">Validar respostas e status de servidores.</p>
</li>
<li data-start="920" data-end="950">
<p data-start="922" data-end="950">Automatizar testes de API.</p>
</li>
<li data-start="951" data-end="1011">
<p data-start="953" data-end="1011">Documentar e compartilhar APIs com outros desenvolvedores.</p>
</li>
</ul>
<hr data-start="1013" data-end="1016">
<h2 data-start="1018" data-end="1045">Tipos de Requisição HTTP</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Tipo | Função | Exemplo
-- | -- | --
GET | Busca dados do servidor. | GET /usuarios – retorna lista de usuários.
POST | Envia dados para criar um novo recurso. | POST /usuarios – cria um novo usuário.
PUT | Atualiza completamente um recurso. | PUT /usuarios/1 – atualiza o usuário com ID 1.
PATCH | Atualiza parcialmente um recurso. | PATCH /usuarios/1 – altera apenas um campo do usuário.
DELETE | Remove um recurso. | DELETE /usuarios/1 – deleta o usuário com ID 1.

</div></div>
<hr data-start="2761" data-end="2764">
<h2 data-start="2766" data-end="2780">Collections</h2>
<p data-start="2781" data-end="3053">As “Collections” no Postman servem para organizar suas requisições.<br data-start="2848" data-end="2851">
Você pode agrupar todas as requisições de uma API em uma collection e compartilhar com outras pessoas.<br data-start="2953" data-end="2956">
Também é possível exportar uma collection para um arquivo <code data-start="3014" data-end="3021">.json</code> e importar em outro computador.</p>
<hr data-start="3055" data-end="3058">
<h2 data-start="3060" data-end="3074">Dicas Úteis</h2>
<ul data-start="3075" data-end="3319">
<li data-start="3075" data-end="3168">
<p data-start="3077" data-end="3129">Utilize variáveis para evitar repetir informações:</p>
<pre class="overflow-visible!" data-start="3132" data-end="3168"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>{{base_url}}
{{token}}
</span></span></code></div></div></pre>
</li>
<li data-start="3169" data-end="3246">
<p data-start="3171" data-end="3246">Use o campo “Pre-request Script” para preparar dados antes da requisição.</p>
</li>
<li data-start="3247" data-end="3319">
<p data-start="3249" data-end="3319">Use “Tests” para verificar automaticamente se a resposta está correta.</p></li></ul><!--EndFragment-->
</body>
</html>