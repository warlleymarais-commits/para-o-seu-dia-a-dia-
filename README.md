[Dia Fácil a dia.html](https://github.com/user-attachments/files/36343586/Dia.Facil.a.dia.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>Dia Fácil</title>
<meta name="claude:search" content="Dia Fácil é um site gratuito em português com ferramentas rápidas para o dia a dia: álcool ou gasolina, cálculo de desconto e porcentagem, divisão de conta com gorjeta, gerador de senhas e lista de tarefas. Visual limpo em azul e amarelo, feito para celular e computador, parecido com um canivete suíço de calculadoras.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f2f5fa;--card:#fff;--ink:#14213d;--dim:#5d6b85;--line:#d7deea;--acc:#1d4ed8;--accink:#fff;--sun:#ffc933;--ok:#0f7a4a;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0d1424;--card:#16203a;--ink:#eaf0ff;--dim:#9aa8c7;--line:#2a3757;--acc:#6b95ff;--accink:#0d1424;--sun:#ffc933;--ok:#4ade9a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0d1424;--card:#16203a;--ink:#eaf0ff;--dim:#9aa8c7;--line:#2a3757;--acc:#6b95ff;--accink:#0d1424;--sun:#ffc933;--ok:#4ade9a;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'Sora',system-ui,-apple-system,'Segoe UI',sans-serif;line-height:1.5}
header{padding:32px 20px 8px;max-width:760px;margin:0 auto}
h1{margin:0;font-size:clamp(34px,8vw,52px);letter-spacing:-.03em;font-weight:800}
h1 i{font-style:normal;background:var(--sun);color:#14213d;padding:0 .2em;border-radius:.2em}
header p{margin:6px 0 0;color:var(--dim)}
main{max-width:760px;margin:0 auto;padding:16px 20px 60px}
nav{display:flex;gap:8px;overflow-x:auto;padding-bottom:8px;margin-bottom:12px}
nav button{flex:0 0 auto;font:inherit;font-size:15px;font-weight:600;padding:10px 16px;border-radius:12px;border:1.5px solid var(--line);background:var(--card);color:var(--ink);cursor:pointer}
nav button[aria-selected="true"]{background:var(--acc);color:var(--accink);border-color:var(--acc)}
button:focus-visible,input:focus-visible{outline:3px solid var(--sun);outline-offset:2px}
section{background:var(--card);border:1.5px solid var(--line);border-radius:18px;padding:22px}
h2{margin:0 0 4px;font-size:22px}
.sub{margin:0 0 18px;color:var(--dim);font-size:15px}
label{display:block;font-size:14px;font-weight:600;margin:12px 0 6px}
input[type=text],input[type=number]{width:100%;font:inherit;font-size:18px;padding:12px 14px;border-radius:12px;border:1.5px solid var(--line);background:var(--bg);color:var(--ink)}
.row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.out{margin-top:20px;padding:16px;border-radius:14px;background:var(--bg);border:1.5px dashed var(--line)}
.big{font-size:clamp(26px,6vw,36px);font-weight:800;color:var(--ok);letter-spacing:-.02em}
.out small{display:block;color:var(--dim);font-size:14px;margin-top:2px}
.btn{font:inherit;font-weight:700;padding:12px 20px;border-radius:12px;border:0;background:var(--acc);color:var(--accink);cursor:pointer;margin-top:14px}
.btn.alt{background:var(--sun);color:#14213d}
.chk{display:flex;gap:18px;flex-wrap:wrap;margin-top:12px}.chk label{display:flex;gap:8px;align-items:center;margin:0;font-weight:500}
.pass{font-family:ui-monospace,Menlo,Consolas,monospace;font-size:20px;word-break:break-all}
ul{list-style:none;margin:16px 0 0;padding:0}
li{display:flex;align-items:center;gap:10px;padding:12px 0;border-bottom:1px solid var(--line)}
li span{flex:1}li.done span{text-decoration:line-through;color:var(--dim)}
li button{font:inherit;border:0;background:none;color:var(--dim);font-size:20px;cursor:pointer;padding:4px 8px}
.add{display:flex;gap:10px}.add .btn{margin-top:0}
.hide{display:none}
footer{text-align:center;color:var(--dim);font-size:13px;padding:0 20px 30px}
</style>
</head>
<body>
<header><h1>Dia <i>Fácil</i></h1><p>Ferramentas rápidas para as contas e tarefas do dia a dia.</p></header>
<main>
<nav role="tablist" id="tabs"></nav>

<section id="p0"><h2>Álcool ou gasolina?</h2><p class="sub">Compara os preços e diz qual compensa mais no seu carro.</p>
<div class="row"><div><label for="al">Preço do álcool (R$)</label><input type="text" id="al" inputmode="decimal" placeholder="3,89"></div>
<div><label for="ga">Preço da gasolina (R$)</label><input type="text" id="ga" inputmode="decimal" placeholder="5,79"></div></div>
<div class="out" id="o0">Preencha os dois preços.</div></section>

<section id="p1" class="hide"><h2>Desconto e porcentagem</h2><p class="sub">Descubra o preço final e quanto você economiza.</p>
<div class="row"><div><label for="pr">Preço (R$)</label><input type="text" id="pr" inputmode="decimal" placeholder="249,90"></div>
<div><label for="dc">Desconto (%)</label><input type="text" id="dc" inputmode="decimal" placeholder="15"></div></div>
<div class="out" id="o1">Preencha o preço e o desconto.</div></section>

<section id="p2" class="hide"><h2>Dividir a conta</h2><p class="sub">Divide o total entre todos, com gorjeta se quiser.</p>
<div class="row"><div><label for="tt">Total da conta (R$)</label><input type="text" id="tt" inputmode="decimal" placeholder="186,00"></div>
<div><label for="pe">Pessoas</label><input type="number" id="pe" min="1" value="4"></div></div>
<label for="tp">Gorjeta (%)</label><input type="number" id="tp" min="0" value="10">
<div class="out" id="o2">Preencha o total da conta.</div></section>

<section id="p3" class="hide"><h2>Gerador de senha</h2><p class="sub">Cria uma senha forte direto no seu aparelho. Nada é enviado para a internet.</p>
<label for="ln">Tamanho: <b id="lv">16</b></label><input type="range" id="ln" min="8" max="32" value="16" style="width:100%">
<div class="chk"><label><input type="checkbox" id="cu" checked> Maiúsculas</label><label><input type="checkbox" id="cn" checked> Números</label><label><input type="checkbox" id="cs" checked> Símbolos</label></div>
<div class="out"><div class="pass" id="pw">—</div></div>
<button class="btn" id="gen">Gerar outra</button> <button class="btn alt" id="cp">Copiar</button></section>

<section id="p4" class="hide"><h2>Lista de tarefas</h2><p class="sub">Anote o que precisa fazer. Fica salvo neste aparelho.</p>
<div class="add"><input type="text" id="tk" placeholder="Ex.: pagar a conta de luz" aria-label="Nova tarefa"><button class="btn" id="ad">Adicionar</button></div>
<ul id="tl"></ul></section>
</main>
<footer>Os cálculos são estimativas para ajudar no dia a dia.</footer>
<script>
const $=id=>document.getElementById(id);
const num=v=>parseFloat(String(v).replace(/\./g,'').replace(',','.'))||0;
const brl=n=>n.toLocaleString('pt-BR',{style:'currency',currency:'BRL'});
const names=['Combustível','Desconto','Dividir conta','Senha','Tarefas'];
const tabs=$('tabs');
names.forEach((n,i)=>{const b=document.createElement('button');b.textContent=n;b.setAttribute('role','tab');b.onclick=()=>show(i);tabs.appendChild(b)});
function show(i){names.forEach((_,k)=>{$('p'+k).classList.toggle('hide',k!==i);tabs.children[k].setAttribute('aria-selected',k===i)})}
show(0);
function fuel(){const a=num($('al').value),g=num($('ga').value),o=$('o0');
if(!a||!g){o.textContent='Preencha os dois preços.';return}
const r=a/g,w=r<=0.7;
o.innerHTML='<div class="big">'+(w?'Abasteça com álcool':'Abasteça com gasolina')+'</div><small>O álcool custa '+(r*100).toFixed(0)+'% do preço da gasolina. Abaixo de 70% o álcool costuma compensar.</small>'}
['al','ga'].forEach(i=>$(i).oninput=fuel);
function disc(){const p=num($('pr').value),d=num($('dc').value),o=$('o1');
if(!p||!d){o.textContent='Preencha o preço e o desconto.';return}
const e=p*d/100;o.innerHTML='<div class="big">'+brl(p-e)+'</div><small>Você economiza '+brl(e)+'.</small>'}
['pr','dc'].forEach(i=>$(i).oninput=disc);
function split(){const t=num($('tt').value),n=Math.max(1,parseInt($('pe').value)||1),g=num($('tp').value),o=$('o2');
if(!t){o.textContent='Preencha o total da conta.';return}
const tot=t*(1+g/100);o.innerHTML='<div class="big">'+brl(tot/n)+' por pessoa</div><small>Total com gorjeta: '+brl(tot)+'.</small>'}
['tt','pe','tp'].forEach(i=>$(i).oninput=split);
function pass(){const L=+$('ln').value;$('lv').textContent=L;
let set='abcdefghijkmnopqrstuvwxyz';if($('cu').checked)set+='ABCDEFGHJKLMNPQRSTUVWXYZ';if($('cn').checked)set+='23456789';if($('cs').checked)set+='!@#$%&*?-_';
const a=new Uint32Array(L);crypto.getRandomValues(a);$('pw').textContent=Array.from(a,x=>set[x%set.length]).join('')}
['ln','cu','cn','cs'].forEach(i=>$(i).oninput=pass);$('gen').onclick=pass;pass();
$('cp').onclick=async()=>{try{await navigator.clipboard.writeText($('pw').textContent);$('cp').textContent='Copiada!'}catch(e){$('cp').textContent='Selecione e copie'}setTimeout(()=>$('cp').textContent='Copiar',1600)};
let tasks=[];try{tasks=JSON.parse(localStorage.getItem('df_tasks')||'[]')}catch(e){}
function save(){try{localStorage.setItem('df_tasks',JSON.stringify(tasks))}catch(e){}}
function render(){const ul=$('tl');ul.innerHTML='';
if(!tasks.length){ul.innerHTML='<li><span>Nenhuma tarefa ainda. Escreva a primeira acima.</span></li>';return}
tasks.forEach((t,i)=>{const li=document.createElement('li');if(t.d)li.className='done';
const c=document.createElement('input');c.type='checkbox';c.checked=t.d;c.setAttribute('aria-label','Concluir');c.onchange=()=>{t.d=c.checked;save();render()};
const s=document.createElement('span');s.textContent=t.t;
const x=document.createElement('button');x.textContent='×';x.setAttribute('aria-label','Apagar tarefa');x.onclick=()=>{tasks.splice(i,1);save();render()};
li.append(c,s,x);ul.appendChild(li)})}
function addT(){const v=$('tk').value.trim();if(!v)return;tasks.push({t:v,d:false});$('tk').value='';save();render()}
$('ad').onclick=addT;$('tk').onkeydown=e=>{if(e.key==='Enter')addT()};render();
</script>
</body>
</html>
