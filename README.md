# Atividade1
Projeto: Plataforma Web para ONGs - Entrega Experiência Prática I
Contexto e Relevância
O terceiro setor brasileiro representa uma força econômica e social significativa, movimentando mais de
R$ 15 bilhões
anuais e empregando aproximadamente 3 milhões de pessoas. Segundo dados do IBGE, existem mais
de 820 mil organizações da
sociedade civil no país, sendo que apenas 30% possuem presença digital adequada.
Essa realidade apresenta uma oportunidade única para aplicar conhecimentos de desenvolvimento
front-end em um contexto
socialmente relevante. Muitas ONGs enfrentam limitações orçamentárias e técnicas que impedem o
desenvolvimento de
plataformas digitais profissionais.
Objetivos
Objetivo Geral: Desenvolver uma plataforma web completa e profissional que permita a ONGs gerenciar
suas atividades,
divulgar projetos, captar recursos e engajar voluntários.
Objetivos Específicos:
• Aplicar fundamentos de HTML5;
• Implementar leiautes responsivos com CSS3;
• Desenvolver funcionalidades interativas com JavaScript;
• Integrar versionamento, acessibilidade e infraestrutura web;
• Simular ambiente profissional com metodologias ágeis;
• Produzir documentação técnica profissional.
Visão Geral da Plataforma e Funcionalidades
Perfis de usuários: Administrador, Voluntário, Doador, Visitante.
Funcionalidades principais: Área institucional, Gestão de projetos, Engajamento de voluntários, Captação
de recursos,
Comunicação e transparência.
Requisitos técnicos: Responsividade, desempenho, acessibilidade (WCAG 2.1 AA), segurança (HTTPS),
SEO.
Especificações Técnicas Obrigatórias
Páginas obrigatórias: index.html, projetos.html, cadastro.html.
Formulário em cadastro.html com campos: Nome Completo, e-mail, CPF, telefone, Data de Nascimento,
Endereço, CEP, Cidade
e Estado.
Validação nativa HTML5; agrupamento lógico; máscaras de input para CPF, telefone e CEP
(implementadas em JavaScript).
Ao menos 3 páginas com estrutura semântica completa e imagens em cada página.
Estrutura de Pastas (sugerida)
/projeto-ongs/
■■ index.html
■■ projetos.html
■■ cadastro.html
■■ css/
■ ■■ styles.css
■■ js/
■ ■■ scripts.js
■■ assets/
■■ img/ (imagens otimizadas em multiples formatos)
■■ docs/ (relatórios, PDF)
Código Fonte - index.html
<!doctype html>
<html lang="pt-BR">
<head>
 <meta charset="utf-8">
 <meta name="viewport" content="width=device-width,initial-scale=1">
 <title>ONG Exemplo - Início</title>
 <meta name="description" content="ONG Exemplo - missão, projetos e como ajudar.">
 <link rel="stylesheet" href="css/styles.css">
</head>
<body>
 <header class="site-header" role="banner">
 <div class="container">
 <h1>ONG Exemplo</h1>
 <nav role="navigation" aria-label="Menu principal">
 <ul>
 <li><a href="index.html">Início</a></li>
 <li><a href="projetos.html">Projetos</a></li>
 <li><a href="cadastro.html">Cadastro</a></li>
 </ul>
 </nav>
 </div>
 </header>
 <main role="main" class="container">
 <article aria-labelledby="missao-title">
 <h2 id="missao-title">Missão</h2>
 <p>Nossa missão é promover impacto social por meio de projetos comunitários e educação.</p>
 </article>
 <section aria-labelledby="projetos-destaque">
 <h2 id="projetos-destaque">Projetos em Destaque</h2>
 <ul class="cards">
 <li class="card"><img src="assets/img/projeto1.jpg" alt="Foto do projeto 1"><h3>Projeto A</h3><p <li class="card"><img src="assets/img/projeto2.jpg" alt="Foto do projeto 2"><h3>Projeto B</h3><p </ul>
 </section>
 <aside aria-labelledby="contato-info" class="contato">
 <h2 id="contato-info">Contato</h2>
 <address>
 Rua Exemplo, 123<br>
 Cidade - Estado<br>
 <a href="mailto:contato@ongexemplo.org">contato@ongexemplo.org</a>
 </address>
 </aside>
 </main>
 <footer role="contentinfo">
 <div class="container">
 <p>&copy; 2025 ONG Exemplo. Transparência e impacto.</p>
 </div>
 </footer>
 <script src="js/scripts.js"></script>
</body>
</html>
Código Fonte - projetos.html
<!doctype html>
<html lang="pt-BR">
<head>
 <meta charset="utf-8">
 <meta name="viewport" content="width=device-width,initial-scale=1">
 <title>Projetos - ONG Exemplo</title>
 <link rel="stylesheet" href="css/styles.css">
</head>
<body>
 <header class="site-header">
 <div class="container">
 <h1>ONG Exemplo</h1>
 <nav aria-label="Menu principal">
 <ul>
 <li><a href="index.html">Início</a></li>
 <li><a href="projetos.html">Projetos</a></li>
 <li><a href="cadastro.html">Cadastro</a></li>
 </ul>
 </nav>
 </div>
 </header>
 <main class="container" role="main">
 <h2>Projetos Sociais</h2>
 <section aria-labelledby="lista-projetos">
 <h3 id="lista-projetos">Lista de Projetos</h3>
 <article class="projeto">
 <h4>Projeto A</h4>
 <p>Objetivos, público atendido, indicadores de impacto.</p>
 </article>
 <article class="projeto">
 <h4>Projeto B</h4>
 <p>Objetivos, público atendido, indicadores de impacto.</p>
 </article>
 </section>
 <section aria-labelledby="voluntariado">
 <h3 id="voluntariado">Voluntariado</h3>
 <p>Como se candidatar: acesso à página de cadastro e instruções.</p>
 <a href="cadastro.html" class="button">Candidate-se</a>
 </section>
 </main>
 <footer role="contentinfo">
 <div class="container">
 <p>&copy; 2025 ONG Exemplo.</p>
 </div>
 </footer>
 <script src="js/scripts.js"></script>
</body>
</html>
Código Fonte - cadastro.html
<!doctype html>
<html lang="pt-BR">
<head>
 <meta charset="utf-8">
 <meta name="viewport" content="width=device-width,initial-scale=1">
 <title>Cadastro de Voluntário - ONG Exemplo</title>
 <link rel="stylesheet" href="css/styles.css">
</head>
<body>
 <header class="site-header">
 <div class="container">
 <h1>Cadastro de Voluntário</h1>
 <nav aria-label="Menu">
 <ul>
 <li><a href="index.html">Início</a></li>
 <li><a href="projetos.html">Projetos</a></li>
 <li><a href="cadastro.html">Cadastro</a></li>
 </ul>
 </nav>
 </div>
 </header>
 <main class="container">
 <h2>Formulário de Cadastro</h2>
 <form id="form-cadastro" action="#" method="post" novalidate>
 <fieldset>
 <legend>Dados Pessoais</legend>
 <label for="nome">Nome Completo</label>
 <input id="nome" name="nome" type="text" required>
 <label for="email">E■mail</label>
 <input id="email" name="email" type="email" required>
 <label for="cpf">CPF</label>
 <input id="cpf" name="cpf" type="text" inputmode="numeric" pattern="\d{3}\.\d{3}\.\d{3}-\d{2}" r <label for="telefone">Telefone</label>
 <input id="telefone" name="telefone" type="tel" inputmode="tel" required placeholder="(00) 00000 <label for="data_nasc">Data de Nascimento</label>
 <input id="data_nasc" name="data_nasc" type="date" required>
 <label for="cep">CEP</label>
 <input id="cep" name="cep" type="text" inputmode="numeric" required placeholder="00000-000">
 </fieldset>
 <fieldset>
 <legend>Endereço</legend>
 <label for="endereco">Endereço</label>
 <input id="endereco" name="endereco" type="text" required>
 <label for="cidade">Cidade</label>
 <input id="cidade" name="cidade" type="text" required>
 <label for="estado">Estado</label>
 <select id="estado" name="estado" required>
 <option value="">Selecione</option>
 <option>SP</option>
 <option>RJ</option>
 <option>MG</option>
 </select>
 </fieldset>
 <button type="submit">Enviar cadastro</button>
 </form>
 </main>
 <script src="js/scripts.js"></script>
</body>
</html>
styles.css
/* styles.css - exemplo básico responsivo e acessível */
:root{
 --max-width:1100px;
 --gap:1rem;
 --bg:#ffffff;
 --text:#111827;
}
*{box-sizing:border-box}
body{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial; color:var(--text); marg.container{max-width:var(--max-width); margin:0 auto; padding:1rem;}
.site-header{background:#0b5; padding:1rem 0;}
.site-header h1{margin:0;}
nav ul{list-style:none; padding:0; display:flex; gap:1rem; margin:0;}
.cards{display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:1rem; padding:0; list.card img{width:100%; height:auto; display:block;}
form label{display:block; margin-top:0.5rem;}
input,select,button{display:block; width:100%; padding:0.5rem; margin-top:0.25rem;}
button{margin-top:1rem;}
@media(min-width:700px){
 .site-header .container{display:flex; align-items:center; justify-content:space-between;}
}
scripts.js
// scripts.js - máscara simples e validação adicional
document.addEventListener('DOMContentLoaded', function(){
 // Máscara CPF
 function mask(o, f){
 setTimeout(function(){
 var v = o.value.replace(/\D/g,'');
 if(f === 'cpf') o.value = v.replace(/(\d{3})(\d{3})(\d{3})(\d{2})/, '$1.$2.$3-$4').substr(0,14);
 if(f === 'telefone') o.value = v.replace(/(\d{2})(\d{5})(\d{4})/, '($1) $2-$3').substr(0,15);
 if(f === 'cep') o.value = v.replace(/(\d{5})(\d{3})/, '$1-$2').substr(0,9);
 }, 1);
 }
 var cpf = document.getElementById('cpf');
 if(cpf) cpf.addEventListener('input', function(){ mask(this,'cpf'); });
 var tel = document.getElementById('telefone');
 if(tel) tel.addEventListener('input', function(){ mask(this,'telefone'); });
 var cep = document.getElementById('cep');
 if(cep) cep.addEventListener('input', function(){ mask(this,'cep'); });
 // Validação do formulário (exemplo simples)
 var form = document.getElementById('form-cadastro');
 if(form){
 form.addEventListener('submit', function(e){
 if(!form.checkValidity()){
 e.preventDefault();
 alert('Por favor, preencha todos os campos obrigatórios corretamente.');
 }
 });
 }
});
