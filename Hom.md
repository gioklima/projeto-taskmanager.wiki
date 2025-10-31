<html>
<body>
<!--StartFragment--><h1 data-start="322" data-end="335">🧭 <strong data-start="327" data-end="335">Home</strong></h1>
<h2 data-start="337" data-end="358">🧩 TaskManager CLI</h2>
<p data-start="360" data-end="537">Bem-vindo(a) à wiki oficial do projeto <strong data-start="399" data-end="418">TaskManager CLI</strong>!<br data-start="419" data-end="422">
Este projeto foi desenvolvido em <strong data-start="455" data-end="465">Python</strong> aplicando práticas da <strong data-start="488" data-end="515">metodologia ágil Kanban</strong>, para as disciplinas:</p>
<ul data-start="539" data-end="627">
<li data-start="539" data-end="587">
<p data-start="541" data-end="587"><strong data-start="541" data-end="585">Processos de Desenvolvimento de Software</strong></p>
</li>
<li data-start="588" data-end="627">
<p data-start="590" data-end="627"><strong data-start="590" data-end="627">Lógica e Linguagem de Programação</strong></p>
</li>
</ul>
<hr data-start="629" data-end="632">
<h3 data-start="634" data-end="653">🎯 <strong data-start="641" data-end="653">Objetivo</strong></h3>
<p data-start="655" data-end="906">O objetivo do <strong data-start="669" data-end="688">TaskManager CLI</strong> é oferecer um <strong data-start="703" data-end="737">gerenciador de tarefas simples</strong> via <strong data-start="742" data-end="768">linha de comando (CLI)</strong>, permitindo ao usuário adicionar, listar, concluir e excluir tarefas, mantendo o controle do progresso de maneira intuitiva e organizada.</p>
<hr data-start="908" data-end="911">
<h3 data-start="913" data-end="950">🧱 <strong data-start="920" data-end="950">Principais Funcionalidades</strong></h3>
<ul data-start="952" data-end="1265">
<li data-start="952" data-end="1020">
<p data-start="954" data-end="1020">Adicionar tarefas com <strong data-start="976" data-end="986">título</strong>, <strong data-start="988" data-end="1001">descrição</strong> e <strong data-start="1004" data-end="1018">prioridade</strong></p>
</li>
<li data-start="1021" data-end="1070">
<p data-start="1023" data-end="1070">Listar todas as tarefas ou filtrar por status</p>
</li>
<li data-start="1071" data-end="1109">
<p data-start="1073" data-end="1109">Marcar tarefas como <strong data-start="1093" data-end="1107">concluídas</strong></p>
</li>
<li data-start="1110" data-end="1145">
<p data-start="1112" data-end="1145"><strong data-start="1112" data-end="1123">Excluir</strong> tarefas indesejadas</p>
</li>
<li data-start="1146" data-end="1200">
<p data-start="1148" data-end="1200"><strong data-start="1148" data-end="1169">Salvar e carregar</strong> dados em um arquivo <strong data-start="1190" data-end="1198">JSON</strong></p>
</li>
<li data-start="1201" data-end="1265">
<p data-start="1203" data-end="1265">Exibir <strong data-start="1210" data-end="1233">estatísticas gerais</strong> (total, pendentes e concluídas)</p>
</li>
</ul>
<hr data-start="1267" data-end="1270">
<h3 data-start="1272" data-end="1306">📜 <strong data-start="1279" data-end="1306">Linguagem e Ferramentas</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Categoria | Ferramenta
-- | --
Linguagem | Python 3.12+
Armazenamento | JSON
Metodologia | Kanban
IDE Sugerida | VSCode / PyCharm
Controle de Versão | Git + GitHub

</div></div>
<hr data-start="1517" data-end="1520">
<h3 data-start="1522" data-end="1553">📂 <strong data-start="1529" data-end="1553">Estrutura do Projeto</strong></h3>
<pre class="overflow-visible!" data-start="1555" data-end="1774"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>taskmanager/
├── main.py         </span><span><span class="hljs-comment"># Interface principal (CLI)</span></span><span>
├── funcoes.py      </span><span><span class="hljs-comment"># Funções de manipulação de tarefas</span></span><span>
├── tasks.json      </span><span><span class="hljs-comment"># Armazena dados das tarefas</span></span><span>
└── README.md       </span><span><span class="hljs-comment"># Documentação do projeto</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1776" data-end="1779">
<h3 data-start="1781" data-end="1809">📚 <strong data-start="1788" data-end="1809">Navegação da Wiki</strong></h3>
<ol data-start="1811" data-end="2131">
<li data-start="1811" data-end="1866">
<p data-start="1814" data-end="1866"><a data-start="1814" data-end="1864" class="decorated-link cursor-pointer" rel="noopener">Visão Geral do Projeto<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1867" data-end="1914">
<p data-start="1870" data-end="1914"><a data-start="1870" data-end="1912" class="decorated-link cursor-pointer" rel="noopener">Metodologia Kanban<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1915" data-end="1976">
<p data-start="1918" data-end="1976"><a data-start="1918" data-end="1974" class="decorated-link cursor-pointer" rel="noopener">Backlogs e Histórias de Usuário<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1977" data-end="2022">
<p data-start="1980" data-end="2022"><a data-start="1980" data-end="2020" class="decorated-link cursor-pointer" rel="noopener">Guia de Uso do Programa<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="2023" data-end="2078">
<p data-start="2026" data-end="2078"><a data-start="2026" data-end="2076" class="decorated-link cursor-pointer" rel="noopener">Código e Estrutura Técnica<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="2079" data-end="2131">
<p data-start="2082" data-end="2131"><a data-start="2082" data-end="2129" class="decorated-link cursor-pointer" rel="noopener">Retrospectiva e Aprendizados</a></p></li></ol><!--EndFragment-->
</body>
</html>