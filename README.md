# repositoriopage.obdi
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>OBDI · Repositório de Pesquisa</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@600;700;800&family=Source+Sans+3:ital,wght@0,400;0,600;0,700;1,400&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">

<style>
:root{
  --marinho:#041B2F; --petroleo:#0B2D3F; --nevoa:#17455A;
  --ambar:#FFCB47; --sol:#FFE55F; --creme:#FFEEC4; --papel:#FDFBF5;
  --pos:#2E7D6B; --neg:#E4572E;
  --disp:'Big Shoulders Display',Oswald,'Arial Narrow',sans-serif;
  --corpo:'Source Sans 3','Open Sans',sans-serif;
  --mono:'IBM Plex Mono','Roboto Mono',Consolas,monospace;
}
*{box-sizing:border-box;margin:0;padding:0}
html{-webkit-text-size-adjust:100%}
body{background:var(--marinho);color:var(--creme);font-family:var(--corpo);font-size:16px;line-height:1.55;overflow-x:hidden}
button,input,select,textarea{font-family:inherit;font-size:inherit;color:inherit}
button{cursor:pointer;border:none;background:none}
a{color:var(--ambar)}
:focus-visible{outline:2px solid var(--ambar);outline-offset:3px}
::selection{background:var(--ambar);color:var(--marinho)}

.mono{font-family:var(--mono)}
.eyebrow{font-family:var(--mono);font-weight:600;font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--ambar)}
.eyebrow.mudo{color:var(--creme);opacity:.55}
h1,h2,h3.disp{font-family:var(--disp);text-transform:uppercase;line-height:.95;letter-spacing:-.005em}
.regua{width:76px;height:4px;background:var(--ambar);border-radius:2px}

/* ---------- arco assinatura ---------- */
.arco{position:fixed;pointer-events:none;z-index:0;opacity:.9}
.arco svg{display:block}

/* ---------- topo ---------- */
header.topo{position:sticky;top:0;z-index:40;background:rgba(4,27,47,.92);backdrop-filter:blur(10px);border-bottom:1px solid rgba(255,238,196,.14)}
.topo-in{max-width:1280px;margin:0 auto;padding:14px 24px;display:flex;align-items:center;gap:24px;flex-wrap:wrap}
.marca{display:flex;align-items:baseline;gap:10px;flex:0 0 auto}
.marca b{font-family:var(--disp);font-weight:800;font-size:30px;letter-spacing:.01em;color:var(--papel);line-height:1}
.marca span{font-family:var(--mono);font-size:10px;letter-spacing:.18em;color:var(--ambar);text-transform:uppercase}
nav.abas{display:flex;gap:2px;flex:1 1 auto;overflow-x:auto;scrollbar-width:none}
nav.abas::-webkit-scrollbar{display:none}
nav.abas button{font-family:var(--mono);font-size:11px;font-weight:600;letter-spacing:.14em;text-transform:uppercase;padding:10px 14px;border-radius:999px;color:rgba(255,238,196,.62);white-space:nowrap;transition:.15s}
nav.abas button:hover{color:var(--creme);background:rgba(255,238,196,.06)}
nav.abas button[aria-current="true"]{background:var(--ambar);color:var(--marinho)}
.btn-add{background:var(--ambar);color:var(--marinho);font-family:var(--mono);font-weight:600;font-size:11px;letter-spacing:.14em;text-transform:uppercase;padding:11px 20px;border-radius:999px;transition:.15s}
.btn-add:hover{background:var(--sol)}

main{max-width:1280px;margin:0 auto;padding:48px 24px 96px;position:relative;z-index:1}
.tela{display:none;animation:sobe .35s ease both}
.tela.on{display:block}
@keyframes sobe{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:none}}

/* ---------- cabeçalho de tela ---------- */
.cab{margin-bottom:48px}
.cab h1{font-weight:800;font-size:clamp(38px,7vw,64px);color:var(--papel);margin:8px 0 16px}
.cab h1 em{font-style:normal;color:var(--ambar)}
.cab p{max-width:62ch;color:rgba(255,238,196,.78);font-size:17px}

/* ---------- home ---------- */
.linhas-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:24px;margin-bottom:64px}
.linha-card{position:relative;overflow:hidden;background:var(--petroleo);border:1px solid rgba(255,238,196,.14);border-radius:14px;padding:32px;text-align:left;transition:.18s;min-height:200px;display:flex;flex-direction:column}
.linha-card:hover{transform:translateY(-3px);border-color:var(--ambar)}
.linha-card .num{font-family:var(--mono);font-size:11px;font-weight:600;letter-spacing:.2em;color:var(--ambar)}
.linha-card h3{font-family:var(--disp);font-weight:700;text-transform:uppercase;font-size:29px;line-height:1;margin:12px 0 auto;color:var(--papel)}
.linha-card .cont{display:flex;align-items:baseline;gap:8px;margin-top:24px}
.linha-card .cont b{font-family:var(--disp);font-weight:800;font-size:44px;color:var(--ambar);line-height:1}
.linha-card .cont span{font-family:var(--mono);font-size:10px;letter-spacing:.16em;text-transform:uppercase;opacity:.7}
.linha-card .arco-mini{position:absolute;right:-40px;bottom:-40px;opacity:.5}

.trio{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:24px;margin-bottom:64px}
.stat b{display:block;font-family:var(--disp);font-weight:800;font-size:56px;line-height:1;color:var(--papel)}
.stat.destaque b{color:var(--ambar)}
.stat span{font-family:var(--mono);font-size:10px;letter-spacing:.16em;text-transform:uppercase;opacity:.7;display:block;margin:4px 0 12px}
.stat .regua{opacity:.9}

.duas{display:grid;grid-template-columns:1fr 1fr;gap:24px}
@media(max-width:820px){.duas{grid-template-columns:1fr}}
.bloco{background:var(--petroleo);border:1px solid rgba(255,238,196,.14);border-radius:14px;padding:32px}
.bloco h3.disp{font-family:var(--disp);font-weight:600;font-size:26px;color:var(--papel);margin-bottom:4px}
.bloco .regua{margin:12px 0 24px}

.lista-mini{list-style:none}
.lista-mini li{display:flex;gap:14px;align-items:flex-start;padding:14px 0;border-bottom:1px solid rgba(255,238,196,.1)}
.lista-mini li:last-child{border-bottom:none}
.lista-mini .idx{font-family:var(--mono);font-size:11px;color:var(--ambar);padding-top:3px;flex:0 0 22px}
.lista-mini .tit{font-weight:600;font-size:15px;color:var(--papel);line-height:1.3}
.lista-mini .sub{font-family:var(--mono);font-size:10.5px;letter-spacing:.06em;opacity:.6;margin-top:3px}
.vazio{font-size:14.5px;opacity:.6;font-style:italic;padding:8px 0}

/* ---------- filtros ---------- */
.filtros{display:flex;flex-wrap:wrap;gap:10px;align-items:center;margin-bottom:28px}
.busca{flex:1 1 240px;min-width:200px;position:relative}
.busca input{width:100%;background:var(--petroleo);border:1px solid rgba(255,238,196,.18);border-radius:999px;padding:12px 20px;color:var(--creme)}
.busca input::placeholder{color:rgba(255,238,196,.42)}
select.f{background:var(--petroleo);border:1px solid rgba(255,238,196,.18);border-radius:999px;padding:12px 16px;font-family:var(--mono);font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--creme)}
select.f option{background:var(--marinho)}

/* ---------- acervo ---------- */
.refs{display:grid;gap:16px}
.ref{background:var(--petroleo);border:1px solid rgba(255,238,196,.14);border-radius:14px;padding:24px 28px;display:grid;grid-template-columns:1fr auto;gap:20px;align-items:start;transition:.15s}
.ref:hover{border-color:rgba(255,203,71,.55)}
.ref .meta-top{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-bottom:10px}
.tag{font-family:var(--mono);font-size:9.5px;font-weight:600;letter-spacing:.14em;text-transform:uppercase;padding:5px 11px;border-radius:999px;border:1px solid rgba(255,238,196,.28);color:rgba(255,238,196,.8)}
.tag.linha{background:rgba(255,203,71,.14);border-color:rgba(255,203,71,.5);color:var(--ambar)}
.tag.st{border:none;color:var(--marinho);background:var(--creme)}
.ref h4{font-family:var(--corpo);font-weight:700;font-size:18px;color:var(--papel);line-height:1.3;margin-bottom:6px}
.ref .aut{font-size:14.5px;opacity:.78}
.ref .abnt{font-family:var(--mono);font-size:11px;line-height:1.6;opacity:.62;margin-top:12px;padding-top:12px;border-top:1px solid rgba(255,238,196,.1);word-break:break-word}
.ref .lado{display:flex;flex-direction:column;align-items:flex-end;gap:10px}
.rel{display:flex;gap:3px}
.rel i{width:7px;height:7px;border-radius:50%;background:rgba(255,238,196,.22)}
.rel i.on{background:var(--ambar)}
.acoes{display:flex;gap:6px}
.acoes button{font-family:var(--mono);font-size:10px;letter-spacing:.1em;text-transform:uppercase;padding:7px 12px;border-radius:999px;border:1px solid rgba(255,238,196,.24);color:rgba(255,238,196,.75);transition:.15s}
.acoes button:hover{border-color:var(--ambar);color:var(--ambar)}
.acoes button.del:hover{border-color:var(--neg);color:var(--neg)}
@media(max-width:680px){.ref{grid-template-columns:1fr}.ref .lado{align-items:flex-start}}

/* ---------- estado vazio ---------- */
.nada{text-align:center;padding:80px 24px;border:1px dashed rgba(255,238,196,.24);border-radius:28px}
.nada b{display:block;font-family:var(--disp);font-weight:700;text-transform:uppercase;font-size:32px;color:var(--papel);margin-bottom:10px}
.nada p{opacity:.7;max-width:44ch;margin:0 auto 24px}

/* ---------- painel de cadastro ---------- */
.overlay{position:fixed;inset:0;background:rgba(4,27,47,.72);backdrop-filter:blur(4px);z-index:60;display:none}
.overlay.on{display:block}
.painel{position:fixed;top:0;right:0;bottom:0;width:min(560px,100%);background:var(--papel);color:var(--marinho);z-index:70;transform:translateX(100%);transition:transform .3s cubic-bezier(.4,0,.2,1);overflow-y:auto;padding:40px 40px 64px}
.painel.on{transform:none}
@media(max-width:600px){.painel{padding:28px 22px 56px}}
.painel h2{font-family:var(--disp);font-weight:700;text-transform:uppercase;font-size:38px;color:var(--marinho);margin:6px 0 8px;line-height:.95}
.painel .eyebrow{color:var(--nevoa)}
.painel .fechar{position:absolute;top:22px;right:22px;font-family:var(--mono);font-size:11px;letter-spacing:.12em;color:var(--nevoa);padding:8px 12px;border-radius:999px}
.painel .fechar:hover{background:rgba(4,27,47,.08)}
.campo{margin-top:20px}
.campo label{display:block;font-family:var(--mono);font-size:10px;font-weight:600;letter-spacing:.16em;text-transform:uppercase;color:var(--nevoa);margin-bottom:7px}
.campo input,.campo select,.campo textarea{width:100%;background:#fff;border:1px solid rgba(4,27,47,.2);border-radius:6px;padding:11px 13px;color:var(--marinho)}
.campo textarea{min-height:88px;resize:vertical;line-height:1.5}
.campo input:focus,.campo select:focus,.campo textarea:focus{border-color:var(--ambar);outline:none;box-shadow:0 0 0 3px rgba(255,203,71,.3)}
.linha2{display:grid;grid-template-columns:1fr 1fr;gap:16px}
@media(max-width:480px){.linha2{grid-template-columns:1fr}}
.salvar{width:100%;margin-top:32px;background:var(--marinho);color:var(--papel);font-family:var(--mono);font-weight:600;font-size:12px;letter-spacing:.16em;text-transform:uppercase;padding:16px;border-radius:999px;transition:.15s}
.salvar:hover{background:var(--nevoa)}
.dica{font-size:13px;color:var(--nevoa);margin-top:10px;line-height:1.5}

/* ---------- detalhe da linha ---------- */
.hero-linha{position:relative;overflow:hidden;background:var(--petroleo);border-radius:28px;padding:56px 48px;margin-bottom:40px}
.hero-linha h1{font-size:clamp(34px,6vw,58px);color:var(--papel);max-width:16ch;margin:12px 0 20px}
.hero-linha p{max-width:60ch;opacity:.82}
.hero-linha .arco-bg{position:absolute;right:-80px;top:-80px;opacity:.55}
@media(max-width:600px){.hero-linha{padding:36px 26px}}
.voltar{font-family:var(--mono);font-size:11px;letter-spacing:.14em;text-transform:uppercase;color:var(--ambar);margin-bottom:24px;display:inline-block}

/* ---------- manual ---------- */
.regras{list-style:none;counter-reset:r}
.regras li{counter-increment:r;display:flex;gap:20px;padding:18px 0;border-bottom:1px solid rgba(255,238,196,.12);align-items:baseline}
.regras li::before{content:counter(r,decimal-leading-zero);font-family:var(--mono);font-size:11px;font-weight:600;color:var(--ambar);flex:0 0 24px}
.regras li span{font-size:15.5px;line-height:1.5}
.regras li b{color:var(--papel)}

.taxo{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:24px;margin-top:32px}
.taxo .cx{background:var(--petroleo);border:1px solid rgba(255,238,196,.14);border-radius:14px;padding:28px}
.taxo h4{font-family:var(--disp);font-weight:600;text-transform:uppercase;font-size:22px;color:var(--ambar);margin-bottom:14px;line-height:1.05}
.taxo ul{list-style:none;font-size:14.5px}
.taxo li{padding:5px 0 5px 16px;position:relative;opacity:.85}
.taxo li::before{content:'';position:absolute;left:0;top:13px;width:6px;height:1px;background:var(--ambar)}

.exportar{display:flex;gap:10px;flex-wrap:wrap;margin-top:28px}
.exportar button{border:1px solid var(--ambar);color:var(--ambar);font-family:var(--mono);font-size:11px;letter-spacing:.12em;text-transform:uppercase;padding:13px 22px;border-radius:999px;transition:.15s}
.exportar button:hover{background:var(--ambar);color:var(--marinho)}

/* ---------- toast ---------- */
.toast{position:fixed;left:50%;bottom:32px;transform:translate(-50%,120%);background:var(--ambar);color:var(--marinho);font-family:var(--mono);font-size:11px;font-weight:600;letter-spacing:.12em;text-transform:uppercase;padding:14px 26px;border-radius:999px;z-index:90;transition:transform .3s}
.toast.on{transform:translate(-50%,0)}

footer{border-top:1px solid rgba(255,238,196,.12);padding:28px 24px;text-align:center;font-family:var(--mono);font-size:10.5px;letter-spacing:.14em;text-transform:uppercase;color:rgba(255,238,196,.45)}

@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>

<div class="arco" style="right:-140px;top:-100px" aria-hidden="true">
  <svg width="420" height="420" viewBox="0 0 420 420" fill="none">
    <circle cx="210" cy="210" r="200" stroke="#17455A" stroke-width="26" opacity=".5"/>
    <circle cx="210" cy="210" r="140" stroke="#17455A" stroke-width="26" opacity=".5"/>
    <circle cx="210" cy="210" r="80" stroke="#17455A" stroke-width="26" opacity=".5"/>
    <circle cx="210" cy="210" r="26" fill="#17455A" opacity=".5"/>
  </svg>
</div>

<header class="topo">
  <div class="topo-in">
    <div class="marca"><b>obdi</b><span>repositório</span></div>
    <nav class="abas" id="abas" aria-label="Seções">
      <button data-tela="inicio" aria-current="true">Início</button>
      <button data-tela="acervo">Acervo</button>
      <button data-tela="linhas">Linhas</button>
      <button data-tela="manual">Manual</button>
    </nav>
    <button class="btn-add" id="abrirNovo">+ Cadastrar</button>
  </div>
</header>

<main>
  <!-- INÍCIO -->
  <section class="tela on" id="tela-inicio">
    <div class="cab">
      <span class="eyebrow">Observatório de Direito Internacional · UFRN</span>
      <h1>Central de <em>pesquisa</em></h1>
      <p>Conhecimento compartilhado, pesquisa conectada e produção científica em rede. Cada referência é cadastrada uma vez e aparece em todas as linhas, filtros e painéis a que pertence.</p>
    </div>

    <div class="trio">
      <div class="stat destaque"><b id="s-total">0</b><span>referências no acervo</span><div class="regua"></div></div>
      <div class="stat"><b id="s-lidas">0</b><span>lidas ou fichadas</span><div class="regua"></div></div>
      <div class="stat"><b id="s-fila">0</b><span>na fila de leitura</span><div class="regua"></div></div>
      <div class="stat"><b id="s-fund">0</b><span>referências fundamentais</span><div class="regua"></div></div>
    </div>

    <div style="margin-bottom:20px"><span class="eyebrow mudo">Linhas de pesquisa</span></div>
    <div class="linhas-grid" id="grid-linhas"></div>

    <div class="duas">
      <div class="bloco">
        <h3 class="disp">Adicionados recentemente</h3><div class="regua"></div>
        <ul class="lista-mini" id="recentes"></ul>
      </div>
      <div class="bloco">
        <h3 class="disp">Fila de leitura</h3><div class="regua"></div>
        <ul class="lista-mini" id="paraler"></ul>
      </div>
    </div>
  </section>

  <!-- ACERVO -->
  <section class="tela" id="tela-acervo">
    <div class="cab">
      <span class="eyebrow">Biblioteca de pesquisa</span>
      <h1>O <em>acervo</em></h1>
      <p>Artigos, livros, teses, tratados, jurisprudência e documentos institucionais. Use os filtros em vez de criar listas paralelas.</p>
    </div>
    <div class="filtros">
      <div class="busca"><input id="q" type="search" placeholder="Buscar por título, autor, tema ou palavra-chave…" aria-label="Buscar no acervo"></div>
      <select class="f" id="f-linha" aria-label="Filtrar por linha"><option value="">Todas as linhas</option></select>
      <select class="f" id="f-tipo" aria-label="Filtrar por tipo"><option value="">Todos os tipos</option></select>
      <select class="f" id="f-status" aria-label="Filtrar por status"><option value="">Todos os status</option></select>
      <select class="f" id="f-ord" aria-label="Ordenar"><option value="recente">Mais recentes</option><option value="ano">Por ano</option><option value="rel">Por relevância</option><option value="az">A–Z</option></select>
    </div>
    <div class="refs" id="refs"></div>
  </section>

  <!-- LINHAS -->
  <section class="tela" id="tela-linhas">
    <div id="linhas-indice">
      <div class="cab">
        <span class="eyebrow">Classificação acadêmica macro</span>
        <h1>Linhas de <em>pesquisa</em></h1>
        <p>Cinco eixos organizam todo o acervo. Toda referência pertence a pelo menos uma linha — é ela que conecta bibliografia, projetos e pesquisadores.</p>
      </div>
      <div class="linhas-grid" id="grid-linhas-2"></div>
    </div>
    <div id="linha-detalhe" style="display:none"></div>
  </section>

  <!-- MANUAL -->
  <section class="tela" id="tela-manual">
    <div class="cab">
      <span class="eyebrow">Governança do repositório</span>
      <h1>Como <em>usar</em></h1>
      <p>Dez regras que mantêm o acervo pesquisável depois de mil registros. Elas existem para que ninguém precise lembrar em qual pasta algo foi guardado.</p>
    </div>
    <ol class="regras">
      <li><span><b>Pesquise antes de cadastrar.</b> A busca cobre título, autoria, tema e palavras-chave — duplicata só aparece quando ninguém procurou.</span></li>
      <li><span><b>Não crie tag nova se já existe equivalente.</b> Consulte a taxonomia abaixo antes de inventar um termo.</span></li>
      <li><span><b>Toda referência recebe uma linha.</b> Sem linha, o material some dos painéis.</span></li>
      <li><span><b>Inclua o DOI sempre que houver.</b> Ele é o único identificador que não quebra.</span></li>
      <li><span><b>Prefira link permanente a link temporário.</b> Nada de URL de sessão de biblioteca.</span></li>
      <li><span><b>Não registre Qualis ou indexação sem conferir.</b> Campo em branco é melhor que campo errado.</span></li>
      <li><span><b>Fichamento fica junto da obra</b>, nunca em documento solto.</span></li>
      <li><span><b>"Referência fundamental" exige justificativa</b> no campo de observações.</span></li>
      <li><span><b>Registre a página nas citações diretas.</b> Sem página, a citação não serve para o artigo.</span></li>
      <li><span><b>Não apague registros.</b> Use o status "Arquivado" — o histórico do grupo é dado de pesquisa.</span></li>
    </ol>

    <div style="margin-top:64px"><span class="eyebrow">Taxonomia institucional</span>
      <h2 style="font-family:var(--disp);font-weight:700;font-size:40px;color:var(--papel);margin:8px 0 6px">Linha → tema → palavra-chave</h2>
      <p style="max-width:62ch;opacity:.78">Padronize sempre no termo da esquerda. "Direito do Mar", "Mar" e "Law of the Sea" viram um único tema.</p>
    </div>
    <div class="taxo" id="taxo"></div>

    <div style="margin-top:64px"><span class="eyebrow">Levar para o Notion</span>
      <h2 style="font-family:var(--disp);font-weight:700;font-size:40px;color:var(--papel);margin:8px 0 6px">Exportar acervo</h2>
      <p style="max-width:62ch;opacity:.78">Baixe em CSV e importe direto como database do Notion (Importar → CSV). As colunas já saem com os nomes das propriedades. O JSON serve de backup integral.</p>
    </div>
    <div class="exportar">
      <button id="exp-csv">Baixar CSV</button>
      <button id="exp-json">Baixar JSON</button>
      <button id="imp-json">Carregar JSON</button>
      <input type="file" id="arq-json" accept="application/json,.json" hidden>
    </div>
  </section>
</main>

<footer>Repositório de pesquisa · OBDI · Natal/RN</footer>

<div class="overlay" id="overlay"></div>
<aside class="painel" id="painel" role="dialog" aria-modal="true" aria-label="Cadastrar referência">
  <button class="fechar" id="fechar">Fechar ✕</button>
  <span class="eyebrow">Biblioteca de pesquisa</span>
  <h2 id="painel-titulo">Nova referência</h2>
  <p class="dica">Só o título e a linha são obrigatórios. O resto pode ser completado depois — registro incompleto é melhor que referência perdida.</p>

  <div class="campo"><label for="c-titulo">Título *</label><input id="c-titulo" placeholder="Título do artigo, livro, tese ou documento"></div>
  <div class="campo"><label for="c-autores">Autoria</label><input id="c-autores" placeholder="SOBRENOME, Nome; SOBRENOME, Nome"></div>
  <div class="linha2">
    <div class="campo"><label for="c-ano">Ano</label><input id="c-ano" type="number" inputmode="numeric" placeholder="2025"></div>
    <div class="campo"><label for="c-tipo">Tipo de documento</label><select id="c-tipo"></select></div>
  </div>
  <div class="campo"><label for="c-linha">Linha de pesquisa *</label><select id="c-linha"></select></div>
  <div class="linha2">
    <div class="campo"><label for="c-tema">Tema</label><input id="c-tema" placeholder="Ex.: Governança dos oceanos"></div>
    <div class="campo"><label for="c-idioma">Idioma</label><select id="c-idioma"><option>Português</option><option>Inglês</option><option>Espanhol</option><option>Francês</option><option>Outro</option></select></div>
  </div>
  <div class="campo"><label for="c-chaves">Palavras-chave</label><input id="c-chaves" placeholder="Separe por vírgula"></div>
  <div class="campo"><label for="c-fonte">Periódico, editora ou órgão</label><input id="c-fonte" placeholder="Ex.: Revista de Direito Internacional, v. 21, n. 2"></div>
  <div class="linha2">
    <div class="campo"><label for="c-doi">DOI</label><input id="c-doi" placeholder="10.xxxx/xxxxx"></div>
    <div class="campo"><label for="c-url">Link permanente</label><input id="c-url" placeholder="https://"></div>
  </div>
  <div class="linha2">
    <div class="campo"><label for="c-status">Status de leitura</label><select id="c-status"></select></div>
    <div class="campo"><label for="c-rel">Relevância</label><select id="c-rel">
      <option value="1">1 — complementar</option><option value="2">2 — útil</option><option value="3" selected>3 — relevante</option><option value="4">4 — muito relevante</option><option value="5">5 — fundamental</option>
    </select></div>
  </div>
  <div class="campo"><label for="c-fich">Fichamento e observações</label><textarea id="c-fich" placeholder="Tese central, argumentos, citações com página, como dialoga com nossas pesquisas."></textarea></div>
  <button class="salvar" id="salvar">Salvar no acervo</button>
</aside>

<div class="toast" id="toast"></div>

<script>
const LINHAS=[
 {id:'ddh',n:'Direitos Humanos',full:'Direito Internacional dos Direitos Humanos',d:'Sistema interamericano e universal de proteção, controle de convencionalidade, responsabilidade internacional do Estado e diálogo entre cortes.',temas:['Sistema interamericano','Controle de convencionalidade','Sistema ONU de tratados','Grupos em situação de vulnerabilidade','Empresas e direitos humanos']},
 {id:'dsoc',n:'Direitos Sociais',full:'Direito Internacional dos Direitos Sociais',d:'Trabalho, previdência, saúde e educação sob normas internacionais: OIT, PIDESC, Protocolo de San Salvador e proibição de retrocesso.',temas:['Normas da OIT','PIDESC e exigibilidade','Trabalho decente','Seguridade social internacional','Vedação do retrocesso']},
 {id:'dipriv',n:'Direito Internacional Privado',full:'Direito Internacional Privado',d:'Conflito de leis, cooperação jurídica internacional, contratos internacionais, família transnacional e circulação de decisões.',temas:['Conflito de leis','Cooperação jurídica internacional','Contratos internacionais','Família transnacional','Homologação de sentença estrangeira']},
 {id:'djur',n:'Jurisdição',full:'Direito Internacional e Jurisdição',d:'Competência internacional, arbitragem, imunidades, execução de laudos e a relação entre tribunais internacionais e o Judiciário brasileiro.',temas:['Competência internacional','Arbitragem','Imunidade de jurisdição','Tribunais internacionais','Litígio transnacional']},
 {id:'dmar',n:'Direito do Mar',full:'Direito Internacional do Mar',d:'CNUDM, delimitação de espaços marítimos, portos, pesca, exploração de recursos, justiça azul e governança dos oceanos.',temas:['CNUDM e espaços marítimos','Governança dos oceanos','Pesca e recursos vivos','Direito portuário','Justiça azul e comunidades costeiras','Acordo BBNJ']}
];
const TIPOS=['Artigo científico','Livro','Capítulo de livro','Tese','Dissertação','TCC','Working Paper','Relatório','Tratado internacional','Documento ONU','Documento de organização internacional','Legislação','Jurisprudência nacional','Jurisprudência internacional','Parecer','Policy Paper','Documento institucional','Base estatística','Outro'];
const STATUS=['Para ler','Em leitura','Lido','Fichado','Referência fundamental','Arquivado'];

let dados={refs:[]}, editandoId=null, memoria=false;
const $=s=>document.querySelector(s), $$=s=>[...document.querySelectorAll(s)];
const esc=s=>String(s??'').replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const linhaDe=id=>LINHAS.find(l=>l.id===id)||{n:'—',full:'—'};

function arco(size,cor,op){const r=size/2;return `<svg width="${size}" height="${size}" viewBox="0 0 ${size} ${size}" fill="none" aria-hidden="true"><circle cx="${r}" cy="${r}" r="${r*.92}" stroke="${cor}" stroke-width="${size*.06}" opacity="${op}"/><circle cx="${r}" cy="${r}" r="${r*.64}" stroke="${cor}" stroke-width="${size*.06}" opacity="${op}"/><circle cx="${r}" cy="${r}" r="${r*.36}" stroke="${cor}" stroke-width="${size*.06}" opacity="${op}"/><circle cx="${r}" cy="${r}" r="${r*.12}" fill="${cor}" opacity="${op}"/></svg>`;}

/* ---------- persistência ---------- */
const CHAVE='obdi-repositorio';
async function carregar(){
  try{const r=localStorage.getItem(CHAVE);if(r)dados=JSON.parse(r);}
  catch(e){ /* primeira visita ou navegador sem gravação local */ }
  if(!dados.refs)dados.refs=[];
}
async function salvarTudo(){
  try{localStorage.setItem(CHAVE,JSON.stringify(dados));}
  catch(e){if(!memoria){memoria=true;aviso('Este navegador não está gravando — exporte o JSON');}}
}
function aviso(t){const el=$('#toast');el.textContent=t;el.classList.add('on');clearTimeout(el._t);el._t=setTimeout(()=>el.classList.remove('on'),2600);}

/* ---------- ABNT ---------- */
function abnt(r){
  const p=[];
  if(r.autores)p.push(r.autores.trim().replace(/\.$/,'')+'.');
  if(r.titulo)p.push(r.titulo.trim().replace(/\.$/,'')+'.');
  if(r.fonte)p.push(r.fonte.trim().replace(/\.$/,'')+',');
  if(r.ano)p.push(r.ano+'.');
  if(r.doi)p.push('DOI: '+r.doi+'.');
  else if(r.url)p.push('Disponível em: '+r.url+'.');
  return p.join(' ');
}

/* ---------- render ---------- */
function cardLinha(l,i){
  const n=dados.refs.filter(r=>r.linha===l.id).length;
  return `<button class="linha-card" data-linha="${l.id}">
    <div class="arco-mini">${arco(180,'#17455A',.55)}</div>
    <span class="num">L${String(i+1).padStart(2,'0')}</span>
    <h3>${esc(l.n)}</h3>
    <div class="cont"><b>${n}</b><span>${n===1?'referência':'referências'}</span></div>
  </button>`;
}

function renderHome(){
  const rs=dados.refs;
  $('#s-total').textContent=rs.length;
  $('#s-lidas').textContent=rs.filter(r=>['Lido','Fichado','Referência fundamental'].includes(r.status)).length;
  $('#s-fila').textContent=rs.filter(r=>['Para ler','Em leitura'].includes(r.status)).length;
  $('#s-fund').textContent=rs.filter(r=>r.status==='Referência fundamental'||+r.rel===5).length;
  const html=LINHAS.map(cardLinha).join('');
  $('#grid-linhas').innerHTML=html;$('#grid-linhas-2').innerHTML=html;

  const mini=(arr,vazio)=>arr.length?arr.map((r,i)=>`<li><span class="idx">${String(i+1).padStart(2,'0')}</span><div><div class="tit">${esc(r.titulo)}</div><div class="sub">${esc(linhaDe(r.linha).n)}${r.ano?' · '+esc(r.ano):''} · ${esc(r.status||'Para ler')}</div></div></li>`).join(''):`<p class="vazio">${vazio}</p>`;
  $('#recentes').innerHTML=mini([...dados.refs].reverse().slice(0,5),'Nada aqui ainda. Cadastre a primeira referência do acervo.');
  $('#paraler').innerHTML=mini(dados.refs.filter(r=>['Para ler','Em leitura'].includes(r.status)).slice(0,5),'Fila zerada — nenhuma leitura pendente.');
}

function filtrar(){
  const q=$('#q').value.trim().toLowerCase();
  let out=dados.refs.filter(r=>{
    if($('#f-linha').value&&r.linha!==$('#f-linha').value)return false;
    if($('#f-tipo').value&&r.tipo!==$('#f-tipo').value)return false;
    if($('#f-status').value&&r.status!==$('#f-status').value)return false;
    if(q){const alvo=[r.titulo,r.autores,r.tema,r.chaves,r.fonte].join(' ').toLowerCase();if(!alvo.includes(q))return false;}
    return true;
  });
  const o=$('#f-ord').value;
  if(o==='ano')out.sort((a,b)=>(+b.ano||0)-(+a.ano||0));
  else if(o==='rel')out.sort((a,b)=>(+b.rel||0)-(+a.rel||0));
  else if(o==='az')out.sort((a,b)=>a.titulo.localeCompare(b.titulo,'pt'));
  else out.reverse();
  return out;
}

function cardRef(r){
  const rel=[1,2,3,4,5].map(i=>`<i class="${i<=(+r.rel||0)?'on':''}"></i>`).join('');
  return `<article class="ref">
    <div>
      <div class="meta-top">
        <span class="tag linha">${esc(linhaDe(r.linha).n)}</span>
        ${r.tipo?`<span class="tag">${esc(r.tipo)}</span>`:''}
        ${r.status?`<span class="tag st">${esc(r.status)}</span>`:''}
      </div>
      <h4>${esc(r.titulo)}</h4>
      <div class="aut">${esc(r.autores||'Autoria não informada')}${r.ano?' · '+esc(r.ano):''}${r.tema?' · '+esc(r.tema):''}</div>
      ${abnt(r)?`<div class="abnt">${esc(abnt(r))}</div>`:''}
    </div>
    <div class="lado">
      <div class="rel" title="Relevância ${r.rel||0} de 5">${rel}</div>
      <div class="acoes">
        ${r.url||r.doi?`<a href="${esc(r.url||('https://doi.org/'+r.doi))}" target="_blank" rel="noopener"><button>Abrir</button></a>`:''}
        <button data-ed="${r.id}">Editar</button>
        <button class="del" data-del="${r.id}">Excluir</button>
      </div>
    </div>
  </article>`;
}

function renderAcervo(){
  const out=filtrar();
  $('#refs').innerHTML=out.length?out.map(cardRef).join(''):
    `<div class="nada"><b>Acervo vazio</b><p>${dados.refs.length?'Nenhuma referência corresponde a esses filtros. Ajuste a busca ou limpe os campos.':'Cadastre a primeira referência e ela aparecerá aqui, na linha de pesquisa e nos painéis da Central.'}</p><button class="btn-add" onclick="document.getElementById('abrirNovo').click()">+ Cadastrar referência</button></div>`;
}

function renderLinha(id){
  const l=LINHAS.find(x=>x.id===id);
  const rs=dados.refs.filter(r=>r.linha===id);
  const fund=rs.filter(r=>+r.rel>=4||r.status==='Referência fundamental');
  $('#linhas-indice').style.display='none';
  const el=$('#linha-detalhe');el.style.display='block';
  el.innerHTML=`
   <button class="voltar" id="voltar">← Todas as linhas</button>
   <div class="hero-linha">
     <div class="arco-bg">${arco(300,'#17455A',.55)}</div>
     <span class="eyebrow">Linha de pesquisa</span>
     <h1>${esc(l.full)}</h1>
     <p>${esc(l.d)}</p>
   </div>
   <div class="trio">
     <div class="stat destaque"><b>${rs.length}</b><span>referências</span><div class="regua"></div></div>
     <div class="stat"><b>${fund.length}</b><span>essenciais</span><div class="regua"></div></div>
     <div class="stat"><b>${rs.filter(r=>['Para ler','Em leitura'].includes(r.status)).length}</b><span>a ler</span><div class="regua"></div></div>
   </div>
   <div class="bloco" style="margin-bottom:32px">
     <h3 class="disp">Temas da linha</h3><div class="regua"></div>
     <div style="display:flex;flex-wrap:wrap;gap:8px">${l.temas.map(t=>`<span class="tag">${esc(t)}</span>`).join('')}</div>
   </div>
   <div style="margin-bottom:20px"><span class="eyebrow mudo">Bibliografia da linha</span></div>
   <div class="refs">${rs.length?rs.slice().reverse().map(cardRef).join(''):`<div class="nada"><b>Sem bibliografia</b><p>Nenhuma referência cadastrada nesta linha ainda.</p><button class="btn-add" onclick="document.getElementById('abrirNovo').click()">+ Cadastrar referência</button></div>`}</div>`;
  $('#voltar').onclick=()=>{el.style.display='none';$('#linhas-indice').style.display='block';window.scrollTo({top:0,behavior:'smooth'});};
  window.scrollTo({top:0,behavior:'smooth'});
}

/* ---------- navegação ---------- */
function irPara(t){
  $$('.tela').forEach(s=>s.classList.toggle('on',s.id==='tela-'+t));
  $$('#abas button').forEach(b=>b.setAttribute('aria-current',b.dataset.tela===t));
  if(t==='acervo')renderAcervo();
  if(t==='linhas'){$('#linha-detalhe').style.display='none';$('#linhas-indice').style.display='block';}
  window.scrollTo({top:0});
}
$('#abas').onclick=e=>{const b=e.target.closest('button[data-tela]');if(b)irPara(b.dataset.tela);};

document.addEventListener('click',e=>{
  const lc=e.target.closest('.linha-card');
  if(lc){irPara('linhas');renderLinha(lc.dataset.linha);return;}
  const ed=e.target.closest('[data-ed]');if(ed){abrirPainel(ed.dataset.ed);return;}
  const dl=e.target.closest('[data-del]');
  if(dl){
    const r=dados.refs.find(x=>x.id===dl.dataset.del);
    if(r&&confirm('Excluir "'+r.titulo+'" do acervo?')){
      dados.refs=dados.refs.filter(x=>x.id!==dl.dataset.del);salvarTudo();atualizar();aviso('Referência excluída');
    }
  }
});

/* ---------- painel ---------- */
function abrirPainel(id){
  editandoId=id||null;
  const r=id?dados.refs.find(x=>x.id===id):null;
  $('#painel-titulo').textContent=r?'Editar referência':'Nova referência';
  $('#c-titulo').value=r?.titulo||'';$('#c-autores').value=r?.autores||'';$('#c-ano').value=r?.ano||'';
  $('#c-tipo').value=r?.tipo||'Artigo científico';$('#c-linha').value=r?.linha||LINHAS[0].id;
  $('#c-tema').value=r?.tema||'';$('#c-idioma').value=r?.idioma||'Português';$('#c-chaves').value=r?.chaves||'';
  $('#c-fonte').value=r?.fonte||'';$('#c-doi').value=r?.doi||'';$('#c-url').value=r?.url||'';
  $('#c-status').value=r?.status||'Para ler';$('#c-rel').value=r?.rel||3;$('#c-fich').value=r?.fich||'';
  $('#painel').classList.add('on');$('#overlay').classList.add('on');
  setTimeout(()=>$('#c-titulo').focus(),320);
}
function fecharPainel(){$('#painel').classList.remove('on');$('#overlay').classList.remove('on');}
$('#abrirNovo').onclick=()=>abrirPainel();
$('#fechar').onclick=fecharPainel;$('#overlay').onclick=fecharPainel;
document.addEventListener('keydown',e=>{if(e.key==='Escape')fecharPainel();});

$('#salvar').onclick=async()=>{
  const titulo=$('#c-titulo').value.trim();
  if(!titulo){$('#c-titulo').focus();aviso('O título é obrigatório');return;}
  const obj={
    id:editandoId||('r'+Date.now()),titulo,
    autores:$('#c-autores').value.trim(),ano:$('#c-ano').value.trim(),tipo:$('#c-tipo').value,
    linha:$('#c-linha').value,tema:$('#c-tema').value.trim(),idioma:$('#c-idioma').value,
    chaves:$('#c-chaves').value.trim(),fonte:$('#c-fonte').value.trim(),doi:$('#c-doi').value.trim(),
    url:$('#c-url').value.trim(),status:$('#c-status').value,rel:$('#c-rel').value,fich:$('#c-fich').value.trim(),
    incluido:editandoId?(dados.refs.find(x=>x.id===editandoId)?.incluido||new Date().toISOString().slice(0,10)):new Date().toISOString().slice(0,10)
  };
  if(editandoId)dados.refs=dados.refs.map(r=>r.id===editandoId?obj:r);
  else dados.refs.push(obj);
  await salvarTudo();atualizar();fecharPainel();
  aviso(editandoId?'Referência atualizada':'Referência salva no acervo');
};

/* ---------- exportação ---------- */
function baixar(nome,txt,mime){
  const a=document.createElement('a');
  a.href=URL.createObjectURL(new Blob([txt],{type:mime}));a.download=nome;a.click();URL.revokeObjectURL(a.href);
}
$('#exp-csv').onclick=()=>{
  if(!dados.refs.length)return aviso('Acervo vazio');
  const cols=['Título','Autoria','Ano','Tipo de documento','Linha de pesquisa','Tema','Palavras-chave','Periódico/Editora','DOI','URL','Idioma','Status de leitura','Relevância','Fichamento','Data de inclusão','Citação ABNT'];
  const cel=v=>'"'+String(v??'').replace(/"/g,'""')+'"';
  const linhas=dados.refs.map(r=>[r.titulo,r.autores,r.ano,r.tipo,linhaDe(r.linha).full,r.tema,r.chaves,r.fonte,r.doi,r.url,r.idioma,r.status,r.rel,r.fich,r.incluido,abnt(r)].map(cel).join(','));
  baixar('obdi-acervo.csv','\uFEFF'+cols.map(cel).join(',')+'\n'+linhas.join('\n'),'text/csv;charset=utf-8');
  aviso('CSV baixado');
};
$('#exp-json').onclick=()=>{
  if(!dados.refs.length)return aviso('Acervo vazio');
  baixar('obdi-acervo.json',JSON.stringify(dados,null,2),'application/json');aviso('JSON baixado');
};

$('#imp-json').onclick=()=>$('#arq-json').click();
$('#arq-json').onchange=e=>{
  const f=e.target.files[0];if(!f)return;
  const fr=new FileReader();
  fr.onload=async()=>{
    try{
      const novo=JSON.parse(fr.result);
      if(!novo||!Array.isArray(novo.refs))throw 0;
      const ids=new Set(dados.refs.map(r=>r.id));
      const entram=novo.refs.filter(r=>r&&r.titulo&&!ids.has(r.id));
      dados.refs=dados.refs.concat(entram);
      await salvarTudo();atualizar();
      aviso(entram.length?entram.length+' referências carregadas':'Nada novo neste arquivo');
    }catch(err){aviso('Arquivo inválido — use um JSON exportado daqui');}
    e.target.value='';
  };
  fr.readAsText(f);
};

/* ---------- init ---------- */
function preencherSelects(){
  const opt=(v,t)=>`<option value="${v}">${t}</option>`;
  $('#c-tipo').innerHTML=TIPOS.map(t=>opt(t,t)).join('');
  $('#c-status').innerHTML=STATUS.map(t=>opt(t,t)).join('');
  $('#c-linha').innerHTML=LINHAS.map(l=>opt(l.id,l.full)).join('');
  $('#f-linha').innerHTML+=LINHAS.map(l=>opt(l.id,l.n)).join('');
  $('#f-tipo').innerHTML+=TIPOS.map(t=>opt(t,t)).join('');
  $('#f-status').innerHTML+=STATUS.map(t=>opt(t,t)).join('');
  $('#taxo').innerHTML=LINHAS.map(l=>`<div class="cx"><h4>${esc(l.n)}</h4><ul>${l.temas.map(t=>`<li>${esc(t)}</li>`).join('')}</ul></div>`).join('');
}
function atualizar(){renderHome();renderAcervo();}
['q','f-linha','f-tipo','f-status','f-ord'].forEach(id=>{
  const el=document.getElementById(id);el.addEventListener('input',renderAcervo);el.addEventListener('change',renderAcervo);
});
preencherSelects();
carregar().then(atualizar);
</script>
