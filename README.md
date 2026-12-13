
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#090909">
<title>AUTOCHRONO — Collection automobile</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#090909;--panel:#141414;--gold:#c9a66b;--light:#ead2a7;--white:#f5f2eb;--muted:#99948b;--line:#292929}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:80px}
body{margin:0;background:var(--bg);color:var(--white);font-family:'DM Sans',sans-serif}
button,input,select{font:inherit}
button{cursor:pointer}
a{color:inherit;text-decoration:none}
.header{height:78px;padding:0 6%;display:flex;align-items:center;justify-content:space-between;background:#090909f5;border-bottom:1px solid var(--line);position:sticky;top:0;z-index:20}
.logo{font-size:21px;font-weight:700;letter-spacing:3px}
.logo span{color:var(--gold)}
.logo small{display:block;color:var(--muted);font-size:8px;letter-spacing:3px;margin-top:4px}
nav{display:flex;gap:28px}
nav a{font-size:12px;color:#ccc}
nav a:hover{color:var(--gold)}
#favCount{color:var(--gold)}
.menu{display:none;background:none;border:1px solid #444;color:var(--gold);padding:8px}
.hero{min-height:610px;position:relative;display:flex;align-items:center;padding:8%;background:linear-gradient(90deg,#000e,#0005),url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=2000&q=85') center/cover}
.hero:after{content:"";position:absolute;inset:0;background:linear-gradient(0deg,var(--bg),transparent 25%,transparent 80%,#0005)}
.hero-content{position:relative;z-index:1;max-width:620px}
.eyebrow{font-size:10px;letter-spacing:3px;color:var(--gold);font-weight:700}
h1,h2,h3{font-family:'Playfair Display',serif;font-weight:500}
h1{font-size:clamp(55px,9vw,100px);line-height:1;margin:20px 0}
h1 em,h2 em{color:var(--light)}
.hero-content p:not(.eyebrow){color:#ccc;line-height:1.8;max-width:430px;font-size:14px}
.gold-btn{display:inline-block;background:var(--gold);color:#111;padding:16px 22px;margin-top:20px;font-size:11px;font-weight:700;letter-spacing:1px}
.hero-bottom{position:absolute;bottom:25px;left:7%;right:7%;z-index:2;display:flex;justify-content:space-between;font-size:9px;letter-spacing:2px;color:#ccc}
.wrap{width:min(1180px,88%);margin:auto}
.intro{padding:95px 0;display:grid;grid-template-columns:1fr 1fr;gap:50px;align-items:end}
h2{font-size:clamp(38px,5vw,58px);margin:12px 0}
.intro-copy{color:var(--muted);font-size:14px;line-height:1.9}
.catalogue{padding-bottom:100px}
.heading{display:flex;justify-content:space-between;align-items:end;margin-bottom:32px;gap:20px}
.count{color:var(--gold);font-size:12px}
.filters{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:10px}
.filters input,.filters select{width:100%;min-width:0;background:var(--panel);border:1px solid var(--line);color:white;padding:14px;outline:none;font-size:12px}
.filters input:focus,.filters select:focus{border-color:var(--gold)}
.filters option{background:#111}
.tools{display:flex;justify-content:space-between;align-items:center;padding:18px 0;border-bottom:1px solid var(--line);margin-bottom:20px;font-size:9px;letter-spacing:2px;color:var(--muted)}
.reset{background:none;border:0;color:var(--gold);font-size:11px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.card{background:var(--panel);border:1px solid #252525;transition:.3s;overflow:hidden}
.card:hover{transform:translateY(-5px);border-color:#806747}
.photo{height:215px;position:relative;background:#202020}
.photo img{width:100%;height:100%;object-fit:cover;display:block}
.photo .placeholder{height:100%;display:grid;place-items:center;color:#888;font-size:11px;letter-spacing:2px}
.year{position:absolute;bottom:12px;left:12px;background:#000b;padding:6px 9px;color:var(--light);font-size:10px}
.heart{position:absolute;right:12px;top:12px;background:#000b;border:1px solid #888;color:white;width:35px;height:35px;font-size:19px}
.heart.active{color:var(--gold)}
.info{padding:20px}
.brand{font-size:9px;color:var(--gold);letter-spacing:2px;text-transform:uppercase}
.info h3{font-size:24px;margin:7px 0 12px}
.price{font-size:19px;font-weight:700;margin-bottom:17px}
.price small{font-size:9px;color:var(--muted);font-weight:400}
.specs{display:grid;grid-template-columns:repeat(3,1fr);padding:13px 0;border-top:1px solid var(--line);border-bottom:1px solid var(--line);gap:5px}
.specs div{font-size:9px;color:var(--muted)}
.specs strong{display:block;color:white;font-size:13px;margin-bottom:5px}
.actions{display:flex;gap:8px;margin-top:16px}
.actions button{flex:1;background:none;border:1px solid #393939;color:white;padding:11px 5px;font-size:10px}
.actions .details{background:var(--gold);border-color:var(--gold);color:#111;font-weight:700}
.empty{text-align:center;padding:45px;color:var(--muted);font-size:13px;line-height:1.8}
.brands{background:#111;padding:85px 0;border-block:1px solid var(--line)}
.brand-list{display:flex;flex-wrap:wrap;gap:10px;margin-top:30px}
.chip{background:none;border:1px solid #444;color:#ddd;padding:12px 19px;font-size:11px}
.chip:hover,.chip.active{background:var(--gold);color:#111;border-color:var(--gold)}
.compare,.favorites{padding:90px 0}
.description{font-size:13px;color:var(--muted);line-height:1.8}
.compare-area{overflow-x:auto;margin:25px 0}
table{width:100%;border-collapse:collapse;min-width:550px}
td,th{padding:16px;border-bottom:1px solid var(--line);text-align:left;font-size:12px}
th{color:var(--gold)}
td:first-child{color:var(--muted)}
.remove{background:none;border:0;color:#e28b7a}
footer{padding:50px 7%;background:#111;text-align:center;border-top:1px solid var(--line)}
footer p{font-family:'Playfair Display',serif;color:#ccc}
footer small{display:block;color:var(--muted);font-size:10px;line-height:1.8}
.modal{display:none;position:fixed;inset:0;z-index:50;align-items:center;justify-content:center;padding:15px}
.modal.open{display:flex}
.backdrop{position:absolute;inset:0;background:#000d}
.modal-box{position:relative;width:min(800px,100%);max-height:90vh;overflow:auto;background:#141414;border:1px solid #65543c}
.close{position:sticky;top:8px;float:right;margin:8px 8px -45px 0;background:#111;border:1px solid #555;color:white;width:36px;height:36px;font-size:23px;z-index:2}
.modal-img{width:100%;height:300px;object-fit:cover;background:#222}
.modal-info{padding:30px}
.modal-info h2{font-size:38px}
.modal-price{color:var(--light);font-size:24px;margin:12px 0 25px}
.details-grid{display:grid;grid-template-columns:1fr 1fr}
.detail{padding:15px 5px;border-top:1px solid var(--line)}
.detail span{display:block;color:var(--muted);font-size:10px;margin-bottom:7px}
.detail strong{font-size:13px;font-weight:500}
@media(max-width:850px){.grid{grid-template-columns:repeat(2,1fr)}.filters{grid-template-columns:repeat(2,1fr)}}
@media(max-width:600px){
.header{height:70px;padding:0 5%}.logo{font-size:18px}
.menu{display:block}
nav{display:none;position:absolute;top:70px;left:0;right:0;background:#111;padding:20px;flex-direction:column}
nav.open{display:flex}
.hero{min-height:550px;padding:7%}.hero h1{font-size:58px}
.hero-bottom{font-size:7px}
.intro{grid-template-columns:1fr;padding:70px 0;gap:15px}
.grid{grid-template-columns:1fr}.photo{height:235px}
.filters{grid-template-columns:1fr}
.heading{align-items:flex-start;flex-direction:column}
.tools{align-items:flex-start;gap:10px;flex-direction:column}
.modal-img{height:210px}.modal-info{padding:20px}
.modal-info h2{font-size:30px}
}
</style>
</head>
<body>

<header class="header">
<a class="logo" href="#accueil">AUTO<span>CHRONO</span><small>THE AUTOMOTIVE COLLECTION</small></a>
<button class="menu" id="menu">☰</button>
<nav id="nav">
<a href="#catalogue">Catalogue</a>
<a href="#marques">Marques</a>
<a href="#comparateur">Comparateur</a>
<a href="#favoris">Favoris <span id="favCount">0</span></a>
</nav>
</header>

<section class="hero" id="accueil">
<div class="hero-content">
<div class="eyebrow">THE WORLD OF AUTOMOTIVE EXCELLENCE</div>
<h1>L'automobile<br><em>sans limites.</em></h1>
<p>Explorez les constructeurs, les modèles emblématiques et les performances des voitures du monde entier.</p>
<a class="gold-btn" href="#catalogue">EXPLORER LE CATALOGUE ↗</a>
</div>
<div class="hero-bottom"><span>DES CITADINES AUX HYPERCARS</span><span>EST. 2026 — FRANCE</span></div>
</section>

<section class="intro wrap">
<div><div class="eyebrow">L'EXCELLENCE AUTOMOBILE</div><h2>Chaque voiture a<br>son <em>histoire.</em></h2></div>
<p class="intro-copy">Découvrez les prix indicatifs, les motorisations, les performances et les caractéristiques techniques des automobiles du monde entier.</p>
</section>

<section class="catalogue wrap" id="catalogue">
<div class="heading"><div><div class="eyebrow">EXPLOREZ NOTRE SÉLECTION</div><h2>Le catalogue <em>automobile</em></h2></div><span class="count" id="count">0 modèles</span></div>
<div class="filters">
<input id="search" placeholder="Rechercher une voiture ou une marque...">
<select id="brand"><option value="">Toutes les marques</option></select>
<select id="fuel"><option value="">Toutes les motorisations</option><option>Essence</option><option>Diesel</option><option>Hybride</option><option>Hybride rechargeable</option><option>Électrique</option></select>
<select id="price"><option value="">Tous les prix</option><option value="30000">Moins de 30 000 €</option><option value="60000">Moins de 60 000 €</option><option value="100000">Moins de 100 000 €</option><option value="250000">Moins de 250 000 €</option></select>
</div>
<div class="tools"><span>LA COLLECTION AUTOCHRONO</span><button class="reset" id="reset">RÉINITIALISER ↺</button></div>
<div class="grid" id="cars"></div>
<div class="empty" id="noResults" hidden>Aucune voiture ne correspond à cette recherche.</div>
</section>

<section class="brands" id="marques"><div class="wrap"><div class="eyebrow">LES CONSTRUCTEURS</div><h2>Les grandes <em>maisons</em></h2><div class="brand-list" id="brandList"></div></div></section>

<section class="compare wrap" id="comparateur">
<div class="heading"><div><div class="eyebrow">FACE À FACE</div><h2>Le <em>comparateur</em></h2></div><span class="count" id="compareCount">0 / 3 voitures</span></div>
<p class="description">Ajoutez jusqu'à trois modèles depuis le catalogue pour comparer leurs caractéristiques.</p>
<div class="compare-area" id="compareArea"><div class="empty">Votre comparateur est vide.<br>Sélectionnez des voitures dans le catalogue.</div></div>
<button class="reset" id="clearCompare">VIDER LE COMPARATEUR ×</button>
</section>

<section class="favorites wrap" id="favoris">
<div class="eyebrow">VOTRE COLLECTION</div><h2>Mes <em>favoris</em></h2>
<div class="grid" id="favorites"></div>
<div class="empty" id="noFavorites">Vous n'avez pas encore de favoris.</div>
</section>

<footer>
<a class="logo" href="#accueil">AUTO<span>CHRONO</span><small>THE AUTOMOTIVE COLLECTION</small></a>
<p>Un regard sur l'univers automobile.</p>
<small>© 2026 AUTOCHRONO — Projet indépendant à vocation informative.</small>
<small>Prix et caractéristiques indicatifs, variables selon les versions et les marchés.</small>
</footer>

<div class="modal" id="modal">
<div class="backdrop" id="backdrop"></div>
<div class="modal-box">
<button class="close" id="close">×</button>
<div id="modalContent"></div>
</div>
</div>

<script>
const data=[
["BMW","M4 Competition",2025,112000,530,3.5,250,"Essence","3.0 L 6 cylindres en ligne biturbo",650,"Coupé sportif","Automatique 8 rapports"],
["Mercedes-Benz","AMG GT 63",2025,180000,585,3.2,315,"Essence","4.0 L V8 biturbo",800,"Sportive de luxe","Automatique 9 rapports"],
["Porsche","911 Carrera",2025,135000,388,4.1,295,"Essence","3.0 L flat-six biturbo",450,"Coupé sportif","PDK 8 rapports"],
["Ferrari","296 GTB",2025,280000,830,2.9,330,"Hybride rechargeable","3.0 L V6 biturbo + moteur électrique",740,"Supercar","Double embrayage 8 rapports"],
["Lamborghini","Revuelto",2025,500000,1015,2.5,350,"Hybride rechargeable","6.5 L V12 + moteurs électriques",807,"Hypercar","Double embrayage 8 rapports"],
["Audi","RS6 Avant Performance",2025,150000,630,3.4,280,"Essence","4.0 L V8 biturbo",850,"Break sportif","Tiptronic 8 rapports"],
["Tesla","Model 3 Long Range",2025,45000,498,4.4,201,"Électrique","Deux moteurs électriques",493,"Berline électrique","Transmission à rapport unique"],
["Porsche","Taycan Turbo",2025,170000,884,2.7,260,"Électrique","Deux moteurs électriques",890,"Berline sportive","Boîte à 2 rapports arrière"],
["Land Rover","Range Rover Sport D300",2025,105000,300,6.4,218,"Diesel","3.0 L 6 cylindres en ligne turbo",650,"SUV de luxe","Automatique 8 rapports"],
["Toyota","Yaris Hybrid",2025,27000,130,9.2,175,"Hybride","1.5 L 3 cylindres + moteur électrique",185,"Citadine","Transmission e-CVT"],
["Volkswagen","Golf GTI",2025,46000,265,5.9,250,"Essence","2.0 L 4 cylindres turbo",370,"Compacte sportive","DSG 7 rapports"],
["Bugatti","Chiron",2024,3000000,1500,2.4,420,"Essence","8.0 L W16 quadri-turbo",1600,"Hypercar","Double embrayage 7 rapports"],
["Dacia","Sandero",2025,15000,100,10.9,183,"Essence","1.0 L 3 cylindres turbo",160,"Citadine","Manuelle 6 rapports"],
["Renault","Clio E-Tech",2025,26000,145,9.3,180,"Hybride","1.6 L essence + moteurs électriques",250,"Citadine hybride","Automatique multimode"],
["Peugeot","208 Hybrid",2025,26000,145,8.1,210,"Hybride","1.2 L 3 cylindres turbo + électrique",230,"Citadine","Automatique e-DCS6"],
["Ford","Mustang GT",2025,65000,446,4.4,250,"Essence","5.0 L V8 atmosphérique",540,"Coupé sportif","Manuelle 6 rapports"],
["Chevrolet","Corvette Stingray",2025,110000,482,3.5,296,"Essence","6.2 L V8 atmosphérique",613,"Supercar","Double embrayage 8 rapports"],
["Aston Martin","DB12",2025,230000,680,3.6,325,"Essence","4.0 L V8 biturbo",800,"Grand tourisme","Automatique 8 rapports"],
["McLaren","750S",2025,270000,750,2.8,332,"Essence","4.0 L V8 biturbo",800,"Supercar","Double embrayage 7 rapports"],
["Maserati","MC20",2025,240000,630,2.9,325,"Essence","3.0 L V6 biturbo Nettuno",730,"Supercar","Double embrayage 8 rapports"],
["Nissan","GT-R",2024,120000,570,2.8,315,"Essence","3.8 L V6 biturbo",637,"Coupé sportif","Double embrayage 6 rapports"],
["Honda","Civic Type R",2025,58000,329,5.4,275,"Essence","2.0 L 4 cylindres turbo",420,"Compacte sportive","Manuelle 6 rapports"],
["Hyundai","IONIQ 5 N",2025,79000,650,3.4,260,"Électrique","Deux moteurs électriques AWD",770,"SUV sportif électrique","Transmission à rapport unique"],
["Kia","EV6 GT",2025,72000,650,3.5,260,"Électrique","Deux moteurs électriques AWD",770,"SUV électrique sportif","Transmission à rapport unique"],
["Volvo","XC90 Recharge",2025,90000,455,5.4,180,"Hybride rechargeable","2.0 L essence + moteur électrique",709,"SUV familial","Automatique 8 rapports"],
["Subaru","WRX",2025,45000,271,5.5,215,"Essence","2.4 L flat-four turbo",350,"Berline sportive","Manuelle 6 rapports"],
["Alpine","A110 R",2025,115000,300,3.9,285,"Essence","1.8 L 4 cylindres turbo",340,"Coupé léger","Double embrayage 7 rapports"],
["Rolls-Royce","Ghost",2025,350000,571,4.8,250,"Essence","6.75 L V12 biturbo",850,"Berline de luxe","Automatique 8 rapports"],
["Bentley","Continental GT",2025,280000,680,3.7,335,"Hybride rechargeable","4.0 L V8 biturbo hybride",930,"Grand tourisme","Double embrayage 8 rapports"],
["Lexus","LC 500",2025,130000,464,4.7,270,"Essence","5.0 L V8 atmosphérique",540,"Coupé de luxe","Automatique 10 rapports"]
];

const cars=data.map((d,i)=>({
id:i+1,brand:d[0],model:d[1],year:d[2],price:d[3],power:d[4],
accel:d[5],top:d[6],fuel:d[7],engine:d[8],torque:d[9],
type:d[10],gearbox:d[11]
}));

const $=id=>document.getElementById(id);
let favorites=JSON.parse(localStorage.getItem("autoFavorites")||"[]");
let compared=[];
let activeBrand="";

function money(n){return n.toLocaleString("fr-FR")+" €"}
function safe(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}

// Recherche de photos correspondant au modèle sur Wikimedia Commons.
// Les images apparaissent progressivement si Internet est disponible.
const imageCache={};
async function getPhoto(car){
 const key=car.brand+" "+car.model;
 if(imageCache[key])return imageCache[key];
 try{
  const q=encodeURIComponent(key+" automobile car");
  const url=`https://commons.wikimedia.org/w/api.php?action=query&generator=search&gsrsearch=filetype:bitmap ${q}&gsrnamespace=6&gsrlimit=8&prop=imageinfo&iiprop=url&iiurlwidth=700&format=json&origin=*`;
  const r=await fetch(url);
  const j=await r.json();
  const pages=Object.values(j.query?.pages||{});
  const result=pages.find(p=>p.imageinfo?.[0]?.thumburl);
  const photo=result?.imageinfo?.[0]?.thumburl||"";
  imageCache[key]=photo;
  return photo;
 }catch(e){return ""}
}

function loadPhotos(){
 document.querySelectorAll("[data-photo]").forEach(async el=>{
  const id=Number(el.dataset.photo);
  const car=cars.find(c=>c.id===id);
  if(!car)return;
  const src=await getPhoto(car);
  if(!src){
   el.innerHTML='<div class="placeholder">PHOTO INDISPONIBLE</div>';
   return;
  }
  const img=document.createElement("img");
  img.src=src;
  img.alt=car.brand+" "+car.model;
  img.loading="lazy";
  img.onerror=()=>{el.innerHTML='<div class="placeholder">PHOTO INDISPONIBLE</div>'};
  el.replaceChildren(img);
 });
}

function card(car){
 const fav=favorites.includes(car.id);
 return `<article class="card">
 <div class="photo" data-photo="${car.id}"><div class="placeholder">CHARGEMENT PHOTO...</div>
 <span class="year">${car.year}</span>
 <button class="heart ${fav?"active":""}" onclick="toggleFav(${car.id})">${fav?"♥":"♡"}</button>
 </div>
 <div class="info">
 <div class="brand">${safe(car.brand)}</div>
 <h3>${safe(car.model)}</h3>
 <div class="price">${money(car.price)} <small>ENVIRON</small></div>
 <div class="specs">
 <div><strong>${car.power} ch</strong>Puissance</div>
 <div><strong>${car.accel} s</strong>0–100 km/h</div>
 <div><strong>${car.top} km/h</strong>Vitesse max.</div>
 </div>
 <div class="actions">
 <button class="details" onclick="showDetails(${car.id})">FICHE TECHNIQUE</button>
 <button onclick="addCompare(${car.id})">COMPARER +</button>
 </div>
 </div></article>`;
}

function render(){
 const query=$("search").value.toLowerCase().trim();
 const brand=$("brand").value;
 const fuel=$("fuel").value;
 const price=Number($("price").value)||Infinity;

 const filtered=cars.filter(c=>
  (!query||(c.brand+" "+c.model+" "+c.engine+" "+c.type).toLowerCase().includes(query))&&
  (!brand||c.brand===brand)&&(!activeBrand||c.brand===activeBrand)&&
  (!fuel||c.fuel===fuel)&&c.price<price
 );

 $("cars").innerHTML=filtered.map(card).join("");
 $("count").textContent=filtered.length+" modèles";
 $("noResults").hidden=filtered.length>0;
 loadPhotos();
}

function renderBrands(){
 const brands=[...new Set(cars.map(c=>c.brand))].sort();
 $("brand").innerHTML='<option value="">Toutes les marques</option>'+brands.map(b=>`<option>${safe(b)}</option>`).join("");
 $("brandList").innerHTML=brands.map(b=>`<button class="chip ${activeBrand===b?"active":""}" onclick="chooseBrand('${safe(b).replace(/'/g,"\\'")}')">${safe(b)}</button>`).join("");
}
function chooseBrand(b){
 activeBrand=activeBrand===b?"":b;
 $("brand").value=activeBrand;
 renderBrands();render();
 $("catalogue").scrollIntoView({behavior:"smooth"});
}

function toggleFav(id){
 favorites=favorites.includes(id)?favorites.filter(x=>x!==id):[...favorites,id];
 localStorage.setItem("autoFavorites",JSON.stringify(favorites));
 $("favCount").textContent=favorites.length;
 render();renderFavorites();
}
function renderFavorites(){
 const list=cars.filter(c=>favorites.includes(c.id));
 $("favorites").innerHTML=list.map(card).join("");
 $("noFavorites").style.display=list.length?"none":"block";
 loadPhotos();
}

function addCompare(id){
 if(compared.includes(id)){alert("Cette voiture est déjà dans le comparateur.");return}
 if(compared.length>=3){alert("Maximum trois voitures.");return}
 compared.push(id);renderCompare();
}
function renderCompare(){
 const list=compared.map(id=>cars.find(c=>c.id===id)).filter(Boolean);
 $("compareCount").textContent=list.length+" / 3 voitures";
 if(!list.length){
  $("compareArea").innerHTML='<div class="empty">Votre comparateur est vide.<br>Sélectionnez des voitures dans le catalogue.</div>';
  return;
 }
 const rows=[
 ["Marque",c=>c.brand],["Modèle",c=>c.model],["Année",c=>c.year],
 ["Prix indicatif",c=>money(c.price)],["Puissance",c=>c.power+" ch"],
 ["0 à 100 km/h",c=>c.accel+" secondes"],["Vitesse maximale",c=>c.top+" km/h"],
 ["Motorisation",c=>c.engine],["Carburant",c=>c.fuel],
 ["Couple",c=>c.torque+" Nm"],["Type",c=>c.type],["Boîte",c=>c.gearbox]
 ];
 $("compareArea").innerHTML=`<table><thead><tr><th>CARACTÉRISTIQUE</th>${list.map(c=>`<th>${safe(c.brand)} ${safe(c.model)}<br><button class="remove" onclick="removeCompare(${c.id})">Retirer ×</button></th>`).join("")}</tr></thead><tbody>${rows.map(r=>`<tr><td>${r[0]}</td>${list.map(c=>`<td>${safe(r[1](c))}</td>`).join("")}</tr>`).join("")}</tbody></table>`;
}
function removeCompare(id){compared=compared.filter(x=>x!==id);renderCompare()}

function showDetails(id){
 const c=cars.find(x=>x.id===id);
 if(!c)return;
 $("modalContent").innerHTML=`
 <div class="photo modal-img" data-photo="${c.id}"><div class="placeholder">CHARGEMENT PHOTO...</div></div>
 <div class="modal-info">
 <div class="eyebrow">${safe(c.brand)} · ${c.year}</div>
 <h2>${safe(c.model)}</h2>
 <div class="modal-price">${money(c.price)} <small>PRIX INDICATIF</small></div>
 <p class="description">${safe(c.type)} — découvrez les caractéristiques techniques de ce modèle.</p>
 <div class="details-grid">
 ${[
 ["Constructeur",c.brand],["Modèle",c.model],["Année",c.year],
 ["Prix indicatif",money(c.price)],["Puissance",c.power+" chevaux"],
 ["Couple moteur",c.torque+" Nm"],["Accélération 0–100 km/h",c.accel+" secondes"],
 ["Vitesse maximale",c.top+" km/h"],["Carburant",c.fuel],
 ["Type de véhicule",c.type],["Moteur",c.engine],["Boîte de vitesses",c.gearbox]
 ].map(x=>`<div class="detail"><span>${x[0]}</span><strong>${safe(x[1])}</strong></div>`).join("")}
 </div>
 </div>`;
 $("modal").classList.add("open");
 document.body.style.overflow="hidden";
 loadPhotos();
}
function closeModal(){
 $("modal").classList.remove("open");
 document.body.style.overflow="";
}

$("search").addEventListener("input",render);
$("brand").addEventListener("change",()=>{activeBrand="";renderBrands();render()});
$("fuel").addEventListener("change",render);
$("price").addEventListener("change",render);
$("reset").addEventListener("click",()=>{
 $("search").value="";$("brand").value="";$("fuel").value="";$("price").value="";
 activeBrand="";renderBrands();render();
});
$("clearCompare").addEventListener("click",()=>{compared=[];renderCompare()});
$("close").addEventListener("click",closeModal);
$("backdrop").addEventListener("click",closeModal);
$("menu").addEventListener("click",()=>$("nav").classList.toggle("open"));
$("nav").querySelectorAll("a").forEach(a=>a.addEventListener("click",()=>$("nav").classList.remove("open")));
document.addEventListener("keydown",e=>{if(e.key==="Escape")closeModal()});

$("favCount").textContent=favorites.length;
renderBrands();
render();
renderFavorites();
renderCompare();
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#090909">
<title>AUTOCHRONO — Collection automobile</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#090909;--panel:#141414;--gold:#c9a66b;--light:#ead2a7;--white:#f5f2eb;--muted:#99948b;--line:#292929}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:80px}
body{margin:0;background:var(--bg);color:var(--white);font-family:'DM Sans',sans-serif}
button,input,select{font:inherit}
button{cursor:pointer}
a{color:inherit;text-decoration:none}
.header{height:78px;padding:0 6%;display:flex;align-items:center;justify-content:space-between;background:#090909f5;border-bottom:1px solid var(--line);position:sticky;top:0;z-index:20}
.logo{font-size:21px;font-weight:700;letter-spacing:3px}
.logo span{color:var(--gold)}
.logo small{display:block;color:var(--muted);font-size:8px;letter-spacing:3px;margin-top:4px}
nav{display:flex;gap:28px}
nav a{font-size:12px;color:#ccc}
nav a:hover{color:var(--gold)}
#favCount{color:var(--gold)}
.menu{display:none;background:none;border:1px solid #444;color:var(--gold);padding:8px}
.hero{min-height:610px;position:relative;display:flex;align-items:center;padding:8%;background:linear-gradient(90deg,#000e,#0005),url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=2000&q=85') center/cover}
.hero:after{content:"";position:absolute;inset:0;background:linear-gradient(0deg,var(--bg),transparent 25%,transparent 80%,#0005)}
.hero-content{position:relative;z-index:1;max-width:620px}
.eyebrow{font-size:10px;letter-spacing:3px;color:var(--gold);font-weight:700}
h1,h2,h3{font-family:'Playfair Display',serif;font-weight:500}
h1{font-size:clamp(55px,9vw,100px);line-height:1;margin:20px 0}
h1 em,h2 em{color:var(--light)}
.hero-content p:not(.eyebrow){color:#ccc;line-height:1.8;max-width:430px;font-size:14px}
.gold-btn{display:inline-block;background:var(--gold);color:#111;padding:16px 22px;margin-top:20px;font-size:11px;font-weight:700;letter-spacing:1px}
.hero-bottom{position:absolute;bottom:25px;left:7%;right:7%;z-index:2;display:flex;justify-content:space-between;font-size:9px;letter-spacing:2px;color:#ccc}
.wrap{width:min(1180px,88%);margin:auto}
.intro{padding:95px 0;display:grid;grid-template-columns:1fr 1fr;gap:50px;align-items:end}
h2{font-size:clamp(38px,5vw,58px);margin:12px 0}
.intro-copy{color:var(--muted);font-size:14px;line-height:1.9}
.catalogue{padding-bottom:100px}
.heading{display:flex;justify-content:space-between;align-items:end;margin-bottom:32px;gap:20px}
.count{color:var(--gold);font-size:12px}
.filters{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:10px}
.filters input,.filters select{width:100%;min-width:0;background:var(--panel);border:1px solid var(--line);color:white;padding:14px;outline:none;font-size:12px}
.filters input:focus,.filters select:focus{border-color:var(--gold)}
.filters option{background:#111}
.tools{display:flex;justify-content:space-between;align-items:center;padding:18px 0;border-bottom:1px solid var(--line);margin-bottom:20px;font-size:9px;letter-spacing:2px;color:var(--muted)}
.reset{background:none;border:0;color:var(--gold);font-size:11px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.card{background:var(--panel);border:1px solid #252525;transition:.3s;overflow:hidden}
.card:hover{transform:translateY(-5px);border-color:#806747}
.photo{height:215px;position:relative;background:#202020}
.photo img{width:100%;height:100%;object-fit:cover;display:block}
.photo .placeholder{height:100%;display:grid;place-items:center;color:#888;font-size:11px;letter-spacing:2px}
.year{position:absolute;bottom:12px;left:12px;background:#000b;padding:6px 9px;color:var(--light);font-size:10px}
.heart{position:absolute;right:12px;top:12px;background:#000b;border:1px solid #888;color:white;width:35px;height:35px;font-size:19px}
.heart.active{color:var(--gold)}
.info{padding:20px}
.brand{font-size:9px;color:var(--gold);letter-spacing:2px;text-transform:uppercase}
.info h3{font-size:24px;margin:7px 0 12px}
.price{font-size:19px;font-weight:700;margin-bottom:17px}
.price small{font-size:9px;color:var(--muted);font-weight:400}
.specs{display:grid;grid-template-columns:repeat(3,1fr);padding:13px 0;border-top:1px solid var(--line);border-bottom:1px solid var(--line);gap:5px}
.specs div{font-size:9px;color:var(--muted)}
.specs strong{display:block;color:white;font-size:13px;margin-bottom:5px}
.actions{display:flex;gap:8px;margin-top:16px}
.actions button{flex:1;background:none;border:1px solid #393939;color:white;padding:11px 5px;font-size:10px}
.actions .details{background:var(--gold);border-color:var(--gold);color:#111;font-weight:700}
.empty{text-align:center;padding:45px;color:var(--muted);font-size:13px;line-height:1.8}
.brands{background:#111;padding:85px 0;border-block:1px solid var(--line)}
.brand-list{display:flex;flex-wrap:wrap;gap:10px;margin-top:30px}
.chip{background:none;border:1px solid #444;color:#ddd;padding:12px 19px;font-size:11px}
.chip:hover,.chip.active{background:var(--gold);color:#111;border-color:var(--gold)}
.compare,.favorites{padding:90px 0}
.description{font-size:13px;color:var(--muted);line-height:1.8}
.compare-area{overflow-x:auto;margin:25px 0}
table{width:100%;border-collapse:collapse;min-width:550px}
td,th{padding:16px;border-bottom:1px solid var(--line);text-align:left;font-size:12px}
th{color:var(--gold)}
td:first-child{color:var(--muted)}
.remove{background:none;border:0;color:#e28b7a}
footer{padding:50px 7%;background:#111;text-align:center;border-top:1px solid var(--line)}
footer p{font-family:'Playfair Display',serif;color:#ccc}
footer small{display:block;color:var(--muted);font-size:10px;line-height:1.8}
.modal{display:none;position:fixed;inset:0;z-index:50;align-items:center;justify-content:center;padding:15px}
.modal.open{display:flex}
.backdrop{position:absolute;inset:0;background:#000d}
.modal-box{position:relative;width:min(800px,100%);max-height:90vh;overflow:auto;background:#141414;border:1px solid #65543c}
.close{position:sticky;top:8px;float:right;margin:8px 8px -45px 0;background:#111;border:1px solid #555;color:white;width:36px;height:36px;font-size:23px;z-index:2}
.modal-img{width:100%;height:300px;object-fit:cover;background:#222}
.modal-info{padding:30px}
.modal-info h2{font-size:38px}
.modal-price{color:var(--light);font-size:24px;margin:12px 0 25px}
.details-grid{display:grid;grid-template-columns:1fr 1fr}
.detail{padding:15px 5px;border-top:1px solid var(--line)}
.detail span{display:block;color:var(--muted);font-size:10px;margin-bottom:7px}
.detail strong{font-size:13px;font-weight:500}
@media(max-width:850px){.grid{grid-template-columns:repeat(2,1fr)}.filters{grid-template-columns:repeat(2,1fr)}}
@media(max-width:600px){
.header{height:70px;padding:0 5%}.logo{font-size:18px}
.menu{display:block}
nav{display:none;position:absolute;top:70px;left:0;right:0;background:#111;padding:20px;flex-direction:column}
nav.open{display:flex}
.hero{min-height:550px;padding:7%}.hero h1{font-size:58px}
.hero-bottom{font-size:7px}
.intro{grid-template-columns:1fr;padding:70px 0;gap:15px}
.grid{grid-template-columns:1fr}.photo{height:235px}
.filters{grid-template-columns:1fr}
.heading{align-items:flex-start;flex-direction:column}
.tools{align-items:flex-start;gap:10px;flex-direction:column}
.modal-img{height:210px}.modal-info{padding:20px}
.modal-info h2{font-size:30px}
}
</style>
</head>
<body>

<header class="header">
<a class="logo" href="#accueil">AUTO<span>CHRONO</span><small>THE AUTOMOTIVE COLLECTION</small></a>
<button class="menu" id="menu">☰</button>
<nav id="nav">
<a href="#catalogue">Catalogue</a>
<a href="#marques">Marques</a>
<a href="#comparateur">Comparateur</a>
<a href="#favoris">Favoris <span id="favCount">0</span></a>
</nav>
</header>

<section class="hero" id="accueil">
<div class="hero-content">
<div class="eyebrow">THE WORLD OF AUTOMOTIVE EXCELLENCE</div>
<h1>L'automobile<br><em>sans limites.</em></h1>
<p>Explorez les constructeurs, les modèles emblématiques et les performances des voitures du monde entier.</p>
<a class="gold-btn" href="#catalogue">EXPLORER LE CATALOGUE ↗</a>
</div>
<div class="hero-bottom"><span>DES CITADINES AUX HYPERCARS</span><span>EST. 2026 — FRANCE</span></div>
</section>

<section class="intro wrap">
<div><div class="eyebrow">L'EXCELLENCE AUTOMOBILE</div><h2>Chaque voiture a<br>son <em>histoire.</em></h2></div>
<p class="intro-copy">Découvrez les prix indicatifs, les motorisations, les performances et les caractéristiques techniques des automobiles du monde entier.</p>
</section>

<section class="catalogue wrap" id="catalogue">
<div class="heading"><div><div class="eyebrow">EXPLOREZ NOTRE SÉLECTION</div><h2>Le catalogue <em>automobile</em></h2></div><span class="count" id="count">0 modèles</span></div>
<div class="filters">
<input id="search" placeholder="Rechercher une voiture ou une marque...">
<select id="brand"><option value="">Toutes les marques</option></select>
<select id="fuel"><option value="">Toutes les motorisations</option><option>Essence</option><option>Diesel</option><option>Hybride</option><option>Hybride rechargeable</option><option>Électrique</option></select>
<select id="price"><option value="">Tous les prix</option><option value="30000">Moins de 30 000 €</option><option value="60000">Moins de 60 000 €</option><option value="100000">Moins de 100 000 €</option><option value="250000">Moins de 250 000 €</option></select>
</div>
<div class="tools"><span>LA COLLECTION AUTOCHRONO</span><button class="reset" id="reset">RÉINITIALISER ↺</button></div>
<div class="grid" id="cars"></div>
<div class="empty" id="noResults" hidden>Aucune voiture ne correspond à cette recherche.</div>
</section>

<section class="brands" id="marques"><div class="wrap"><div class="eyebrow">LES CONSTRUCTEURS</div><h2>Les grandes <em>maisons</em></h2><div class="brand-list" id="brandList"></div></div></section>

<section class="compare wrap" id="comparateur">
<div class="heading"><div><div class="eyebrow">FACE À FACE</div><h2>Le <em>comparateur</em></h2></div><span class="count" id="compareCount">0 / 3 voitures</span></div>
<p class="description">Ajoutez jusqu'à trois modèles depuis le catalogue pour comparer leurs caractéristiques.</p>
<div class="compare-area" id="compareArea"><div class="empty">Votre comparateur est vide.<br>Sélectionnez des voitures dans le catalogue.</div></div>
<button class="reset" id="clearCompare">VIDER LE COMPARATEUR ×</button>
</section>

<section class="favorites wrap" id="favoris">
<div class="eyebrow">VOTRE COLLECTION</div><h2>Mes <em>favoris</em></h2>
<div class="grid" id="favorites"></div>
<div class="empty" id="noFavorites">Vous n'avez pas encore de favoris.</div>
</section>

<footer>
<a class="logo" href="#accueil">AUTO<span>CHRONO</span><small>THE AUTOMOTIVE COLLECTION</small></a>
<p>Un regard sur l'univers automobile.</p>
<small>© 2026 AUTOCHRONO — Projet indépendant à vocation informative.</small>
<small>Prix et caractéristiques indicatifs, variables selon les versions et les marchés.</small>
</footer>

<div class="modal" id="modal">
<div class="backdrop" id="backdrop"></div>
<div class="modal-box">
<button class="close" id="close">×</button>
<div id="modalContent"></div>
</div>
</div>

<script>
const data=[
["BMW","M4 Competition",2025,112000,530,3.5,250,"Essence","3.0 L 6 cylindres en ligne biturbo",650,"Coupé sportif","Automatique 8 rapports"],
["Mercedes-Benz","AMG GT 63",2025,180000,585,3.2,315,"Essence","4.0 L V8 biturbo",800,"Sportive de luxe","Automatique 9 rapports"],
["Porsche","911 Carrera",2025,135000,388,4.1,295,"Essence","3.0 L flat-six biturbo",450,"Coupé sportif","PDK 8 rapports"],
["Ferrari","296 GTB",2025,280000,830,2.9,330,"Hybride rechargeable","3.0 L V6 biturbo + moteur électrique",740,"Supercar","Double embrayage 8 rapports"],
["Lamborghini","Revuelto",2025,500000,1015,2.5,350,"Hybride rechargeable","6.5 L V12 + moteurs électriques",807,"Hypercar","Double embrayage 8 rapports"],
["Audi","RS6 Avant Performance",2025,150000,630,3.4,280,"Essence","4.0 L V8 biturbo",850,"Break sportif","Tiptronic 8 rapports"],
["Tesla","Model 3 Long Range",2025,45000,498,4.4,201,"Électrique","Deux moteurs électriques",493,"Berline électrique","Transmission à rapport unique"],
["Porsche","Taycan Turbo",2025,170000,884,2.7,260,"Électrique","Deux moteurs électriques",890,"Berline sportive","Boîte à 2 rapports arrière"],
["Land Rover","Range Rover Sport D300",2025,105000,300,6.4,218,"Diesel","3.0 L 6 cylindres en ligne turbo",650,"SUV de luxe","Automatique 8 rapports"],
["Toyota","Yaris Hybrid",2025,27000,130,9.2,175,"Hybride","1.5 L 3 cylindres + moteur électrique",185,"Citadine","Transmission e-CVT"],
["Volkswagen","Golf GTI",2025,46000,265,5.9,250,"Essence","2.0 L 4 cylindres turbo",370,"Compacte sportive","DSG 7 rapports"],
["Bugatti","Chiron",2024,3000000,1500,2.4,420,"Essence","8.0 L W16 quadri-turbo",1600,"Hypercar","Double embrayage 7 rapports"],
["Dacia","Sandero",2025,15000,100,10.9,183,"Essence","1.0 L 3 cylindres turbo",160,"Citadine","Manuelle 6 rapports"],
["Renault","Clio E-Tech",2025,26000,145,9.3,180,"Hybride","1.6 L essence + moteurs électriques",250,"Citadine hybride","Automatique multimode"],
["Peugeot","208 Hybrid",2025,26000,145,8.1,210,"Hybride","1.2 L 3 cylindres turbo + électrique",230,"Citadine","Automatique e-DCS6"],
["Ford","Mustang GT",2025,65000,446,4.4,250,"Essence","5.0 L V8 atmosphérique",540,"Coupé sportif","Manuelle 6 rapports"],
["Chevrolet","Corvette Stingray",2025,110000,482,3.5,296,"Essence","6.2 L V8 atmosphérique",613,"Supercar","Double embrayage 8 rapports"],
["Aston Martin","DB12",2025,230000,680,3.6,325,"Essence","4.0 L V8 biturbo",800,"Grand tourisme","Automatique 8 rapports"],
["McLaren","750S",2025,270000,750,2.8,332,"Essence","4.0 L V8 biturbo",800,"Supercar","Double embrayage 7 rapports"],
["Maserati","MC20",2025,240000,630,2.9,325,"Essence","3.0 L V6 biturbo Nettuno",730,"Supercar","Double embrayage 8 rapports"],
["Nissan","GT-R",2024,120000,570,2.8,315,"Essence","3.8 L V6 biturbo",637,"Coupé sportif","Double embrayage 6 rapports"],
["Honda","Civic Type R",2025,58000,329,5.4,275,"Essence","2.0 L 4 cylindres turbo",420,"Compacte sportive","Manuelle 6 rapports"],
["Hyundai","IONIQ 5 N",2025,79000,650,3.4,260,"Électrique","Deux moteurs électriques AWD",770,"SUV sportif électrique","Transmission à rapport unique"],
["Kia","EV6 GT",2025,72000,650,3.5,260,"Électrique","Deux moteurs électriques AWD",770,"SUV électrique sportif","Transmission à rapport unique"],
["Volvo","XC90 Recharge",2025,90000,455,5.4,180,"Hybride rechargeable","2.0 L essence + moteur électrique",709,"SUV familial","Automatique 8 rapports"],
["Subaru","WRX",2025,45000,271,5.5,215,"Essence","2.4 L flat-four turbo",350,"Berline sportive","Manuelle 6 rapports"],
["Alpine","A110 R",2025,115000,300,3.9,285,"Essence","1.8 L 4 cylindres turbo",340,"Coupé léger","Double embrayage 7 rapports"],
["Rolls-Royce","Ghost",2025,350000,571,4.8,250,"Essence","6.75 L V12 biturbo",850,"Berline de luxe","Automatique 8 rapports"],
["Bentley","Continental GT",2025,280000,680,3.7,335,"Hybride rechargeable","4.0 L V8 biturbo hybride",930,"Grand tourisme","Double embrayage 8 rapports"],
["Lexus","LC 500",2025,130000,464,4.7,270,"Essence","5.0 L V8 atmosphérique",540,"Coupé de luxe","Automatique 10 rapports"]
];

const cars=data.map((d,i)=>({
id:i+1,brand:d[0],model:d[1],year:d[2],price:d[3],power:d[4],
accel:d[5],top:d[6],fuel:d[7],engine:d[8],torque:d[9],
type:d[10],gearbox:d[11]
}));

const $=id=>document.getElementById(id);
let favorites=JSON.parse(localStorage.getItem("autoFavorites")||"[]");
let compared=[];
let activeBrand="";

function money(n){return n.toLocaleString("fr-FR")+" €"}
function safe(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}

// Recherche de photos correspondant au modèle sur Wikimedia Commons.
// Les images apparaissent progressivement si Internet est disponible.
const imageCache={};
async function getPhoto(car){
 const key=car.brand+" "+car.model;
 if(imageCache[key])return imageCache[key];
 try{
  const q=encodeURIComponent(key+" automobile car");
  const url=`https://commons.wikimedia.org/w/api.php?action=query&generator=search&gsrsearch=filetype:bitmap ${q}&gsrnamespace=6&gsrlimit=8&prop=imageinfo&iiprop=url&iiurlwidth=700&format=json&origin=*`;
  const r=await fetch(url);
  const j=await r.json();
  const pages=Object.values(j.query?.pages||{});
  const result=pages.find(p=>p.imageinfo?.[0]?.thumburl);
  const photo=result?.imageinfo?.[0]?.thumburl||"";
  imageCache[key]=photo;
  return photo;
 }catch(e){return ""}
}

function loadPhotos(){
 document.querySelectorAll("[data-photo]").forEach(async el=>{
  const id=Number(el.dataset.photo);
  const car=cars.find(c=>c.id===id);
  if(!car)return;
  const src=await getPhoto(car);
  if(!src){
   el.innerHTML='<div class="placeholder">PHOTO INDISPONIBLE</div>';
   return;
  }
  const img=document.createElement("img");
  img.src=src;
  img.alt=car.brand+" "+car.model;
  img.loading="lazy";
  img.onerror=()=>{el.innerHTML='<div class="placeholder">PHOTO INDISPONIBLE</div>'};
  el.replaceChildren(img);
 });
}

function card(car){
 const fav=favorites.includes(car.id);
 return `<article class="card">
 <div class="photo" data-photo="${car.id}"><div class="placeholder">CHARGEMENT PHOTO...</div>
 <span class="year">${car.year}</span>
 <button class="heart ${fav?"active":""}" onclick="toggleFav(${car.id})">${fav?"♥":"♡"}</button>
 </div>
 <div class="info">
 <div class="brand">${safe(car.brand)}</div>
 <h3>${safe(car.model)}</h3>
 <div class="price">${money(car.price)} <small>ENVIRON</small></div>
 <div class="specs">
 <div><strong>${car.power} ch</strong>Puissance</div>
 <div><strong>${car.accel} s</strong>0–100 km/h</div>
 <div><strong>${car.top} km/h</strong>Vitesse max.</div>
 </div>
 <div class="actions">
 <button class="details" onclick="showDetails(${car.id})">FICHE TECHNIQUE</button>
 <button onclick="addCompare(${car.id})">COMPARER +</button>
 </div>
 </div></article>`;
}

function render(){
 const query=$("search").value.toLowerCase().trim();
 const brand=$("brand").value;
 const fuel=$("fuel").value;
 const price=Number($("price").value)||Infinity;

 const filtered=cars.filter(c=>
  (!query||(c.brand+" "+c.model+" "+c.engine+" "+c.type).toLowerCase().includes(query))&&
  (!brand||c.brand===brand)&&(!activeBrand||c.brand===activeBrand)&&
  (!fuel||c.fuel===fuel)&&c.price<price
 );

 $("cars").innerHTML=filtered.map(card).join("");
 $("count").textContent=filtered.length+" modèles";
 $("noResults").hidden=filtered.length>0;
 loadPhotos();
}

function renderBrands(){
 const brands=[...new Set(cars.map(c=>c.brand))].sort();
 $("brand").innerHTML='<option value="">Toutes les marques</option>'+brands.map(b=>`<option>${safe(b)}</option>`).join("");
 $("brandList").innerHTML=brands.map(b=>`<button class="chip ${activeBrand===b?"active":""}" onclick="chooseBrand('${safe(b).replace(/'/g,"\\'")}')">${safe(b)}</button>`).join("");
}
function chooseBrand(b){
 activeBrand=activeBrand===b?"":b;
 $("brand").value=activeBrand;
 renderBrands();render();
 $("catalogue").scrollIntoView({behavior:"smooth"});
}

function toggleFav(id){
 favorites=favorites.includes(id)?favorites.filter(x=>x!==id):[...favorites,id];
 localStorage.setItem("autoFavorites",JSON.stringify(favorites));
 $("favCount").textContent=favorites.length;
 render();renderFavorites();
}
function renderFavorites(){
 const list=cars.filter(c=>favorites.includes(c.id));
 $("favorites").innerHTML=list.map(card).join("");
 $("noFavorites").style.display=list.length?"none":"block";
 loadPhotos();
}

function addCompare(id){
 if(compared.includes(id)){alert("Cette voiture est déjà dans le comparateur.");return}
 if(compared.length>=3){alert("Maximum trois voitures.");return}
 compared.push(id);renderCompare();
}
function renderCompare(){
 const list=compared.map(id=>cars.find(c=>c.id===id)).filter(Boolean);
 $("compareCount").textContent=list.length+" / 3 voitures";
 if(!list.length){
  $("compareArea").innerHTML='<div class="empty">Votre comparateur est vide.<br>Sélectionnez des voitures dans le catalogue.</div>';
  return;
 }
 const rows=[
 ["Marque",c=>c.brand],["Modèle",c=>c.model],["Année",c=>c.year],
 ["Prix indicatif",c=>money(c.price)],["Puissance",c=>c.power+" ch"],
 ["0 à 100 km/h",c=>c.accel+" secondes"],["Vitesse maximale",c=>c.top+" km/h"],
 ["Motorisation",c=>c.engine],["Carburant",c=>c.fuel],
 ["Couple",c=>c.torque+" Nm"],["Type",c=>c.type],["Boîte",c=>c.gearbox]
 ];
 $("compareArea").innerHTML=`<table><thead><tr><th>CARACTÉRISTIQUE</th>${list.map(c=>`<th>${safe(c.brand)} ${safe(c.model)}<br><button class="remove" onclick="removeCompare(${c.id})">Retirer ×</button></th>`).join("")}</tr></thead><tbody>${rows.map(r=>`<tr><td>${r[0]}</td>${list.map(c=>`<td>${safe(r[1](c))}</td>`).join("")}</tr>`).join("")}</tbody></table>`;
}
function removeCompare(id){compared=compared.filter(x=>x!==id);renderCompare()}

function showDetails(id){
 const c=cars.find(x=>x.id===id);
 if(!c)return;
 $("modalContent").innerHTML=`
 <div class="photo modal-img" data-photo="${c.id}"><div class="placeholder">CHARGEMENT PHOTO...</div></div>
 <div class="modal-info">
 <div class="eyebrow">${safe(c.brand)} · ${c.year}</div>
 <h2>${safe(c.model)}</h2>
 <div class="modal-price">${money(c.price)} <small>PRIX INDICATIF</small></div>
 <p class="description">${safe(c.type)} — découvrez les caractéristiques techniques de ce modèle.</p>
 <div class="details-grid">
 ${[
 ["Constructeur",c.brand],["Modèle",c.model],["Année",c.year],
 ["Prix indicatif",money(c.price)],["Puissance",c.power+" chevaux"],
 ["Couple moteur",c.torque+" Nm"],["Accélération 0–100 km/h",c.accel+" secondes"],
 ["Vitesse maximale",c.top+" km/h"],["Carburant",c.fuel],
 ["Type de véhicule",c.type],["Moteur",c.engine],["Boîte de vitesses",c.gearbox]
 ].map(x=>`<div class="detail"><span>${x[0]}</span><strong>${safe(x[1])}</strong></div>`).join("")}
 </div>
 </div>`;
 $("modal").classList.add("open");
 document.body.style.overflow="hidden";
 loadPhotos();
}
function closeModal(){
 $("modal").classList.remove("open");
 document.body.style.overflow="";
}

$("search").addEventListener("input",render);
$("brand").addEventListener("change",()=>{activeBrand="";renderBrands();render()});
$("fuel").addEventListener("change",render);
$("price").addEventListener("change",render);
$("reset").addEventListener("click",()=>{
 $("search").value="";$("brand").value="";$("fuel").value="";$("price").value="";
 activeBrand="";renderBrands();render();
});
$("clearCompare").addEventListener("click",()=>{compared=[];renderCompare()});
$("close").addEventListener("click",closeModal);
$("backdrop").addEventListener("click",closeModal);
$("menu").addEventListener("click",()=>$("nav").classList.toggle("open"));
$("nav").querySelectorAll("a").forEach(a=>a.addEventListener("click",()=>$("nav").classList.remove("open")));
document.addEventListener("keydown",e=>{if(e.key==="Escape")closeModal()});

$("favCount").textContent=favorites.length;
renderBrands();
render();
renderFavorites();
renderCompare();
</script>
</body>
</html>
