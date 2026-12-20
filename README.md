<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>YARILEAN | Tu tienda online</title>
<style>
:root{--yellow:#ffe600;--ink:#202124;--muted:#667085;--line:#e8e9ed;--bg:#f5f6f8;--white:#fff}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:var(--bg);color:var(--ink)}
.top{background:var(--yellow);padding:17px 5%;display:flex;align-items:center;gap:22px;position:sticky;top:0;z-index:5;box-shadow:0 2px 8px #00000012}
.brand{font-size:27px;font-weight:900;letter-spacing:-1.3px;white-space:nowrap}.brand span{font-weight:400}
.search{display:flex;flex:1;max-width:720px;background:white;border-radius:8px;overflow:hidden;box-shadow:0 1px 3px #0002}
.search input{border:0;outline:0;padding:14px;width:100%;font-size:15px}.search button{border:0;background:white;padding:0 17px;font-size:19px;cursor:pointer}
.cartbtn{border:0;background:#202124;color:white;border-radius:8px;padding:12px 16px;font-weight:700;cursor:pointer;white-space:nowrap}
.subnav{background:#fff;padding:12px 5%;display:flex;gap:22px;overflow:auto;border-bottom:1px solid var(--line);font-size:14px}
.subnav a{color:#555;text-decoration:none;white-space:nowrap}.subnav a:hover{color:#000}
main{max-width:1200px;margin:25px auto;padding:0 20px}
.hero{background:linear-gradient(110deg,#202124,#42464d);border-radius:16px;color:#fff;padding:34px 38px;display:flex;align-items:center;justify-content:space-between;gap:20px;overflow:hidden}
.hero h1{font-size:clamp(28px,4vw,43px);margin:0 0 10px;letter-spacing:-1px}.hero p{color:#e3e3e3;margin:0 0 20px;font-size:16px}.hero strong{color:var(--yellow)}
.hero .cta{background:var(--yellow);color:#171717;border:0;border-radius:8px;padding:13px 18px;font-weight:800;cursor:pointer}
.heroart{font-size:90px;filter:drop-shadow(0 10px 10px #0005)}
.benefits{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin:18px 0 28px}
.benefit{background:#fff;border:1px solid var(--line);border-radius:12px;padding:16px;display:flex;gap:12px;align-items:center}.benefit b{display:block;font-size:14px}.benefit small{color:var(--muted)}
.sectionhead{display:flex;align-items:end;justify-content:space-between;gap:15px;margin:28px 0 15px}.sectionhead h2{margin:0;font-size:23px}.sectionhead p{margin:4px 0 0;color:var(--muted);font-size:13px}
.categories{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:20px}.chip{border:1px solid var(--line);background:#fff;border-radius:30px;padding:10px 15px;cursor:pointer;font-weight:600;color:#444}.chip.active,.chip:hover{background:var(--yellow);border-color:var(--yellow);color:#111}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
.product{background:#fff;border:1px solid var(--line);border-radius:13px;overflow:hidden;transition:transform .15s,box-shadow .15s}.product:hover{transform:translateY(-3px);box-shadow:0 8px 24px #0000000c}
.photo{height:165px;background:#f0f1f3;display:grid;place-items:center;font-size:65px}
.pinfo{padding:14px}.tag{font-size:11px;color:#7a6500;background:#fff4a8;padding:5px 8px;border-radius:20px;font-weight:700}.pname{font-size:15px;margin:11px 0 7px;min-height:36px}.price{font-size:22px;font-weight:800}.old{font-size:12px;color:#98a0aa;text-decoration:line-through;margin-left:6px}.shipping{font-size:12px;color:#16834a;margin:7px 0 12px}.add{width:100%;border:0;background:#202124;color:#fff;padding:11px;border-radius:7px;font-weight:700;cursor:pointer}.add:hover{background:#3d4148}
.empty{grid-column:1/-1;background:#fff;border-radius:12px;padding:35px;text-align:center;color:var(--muted)}
footer{margin-top:45px;background:#202124;color:#fff;padding:28px 5%;text-align:center}footer b{font-size:20px}footer p{color:#c6c8cc;font-size:13px}
.overlay{display:none;position:fixed;inset:0;background:#0007;z-index:10;justify-content:flex-end}.overlay.open{display:flex}.drawer{background:#fff;width:min(420px,100%);height:100%;padding:22px;overflow:auto;box-shadow:-5px 0 20px #0002}.drawerhead{display:flex;justify-content:space-between;align-items:center}.drawerhead h2{margin:0}.close{border:0;background:#eee;border-radius:8px;padding:9px 12px;cursor:pointer}.cartline{display:flex;justify-content:space-between;gap:12px;border-bottom:1px solid var(--line);padding:14px 0;font-size:14px}.qty{display:flex;align-items:center;gap:8px}.qty button{border:1px solid var(--line);background:#fff;border-radius:5px;padding:3px 8px;cursor:pointer}.total{font-size:21px;font-weight:800;display:flex;justify-content:space-between;margin:20px 0}.checkout{width:100%;background:var(--yellow);border:0;padding:14px;border-radius:8px;font-weight:800;cursor:pointer}.note{font-size:12px;color:var(--muted);line-height:1.5}
@media(max-width:850px){.grid{grid-template-columns:repeat(2,1fr)}.heroart{font-size:65px}}
@media(max-width:560px){.top{padding:12px;gap:10px;flex-wrap:wrap}.brand{font-size:23px}.search{order:3;flex-basis:100%;max-width:none}.cartbtn{margin-left:auto;padding:10px 12px}.subnav{padding:11px 13px}.hero{padding:25px 22px}.heroart{font-size:48px}.benefits{grid-template-columns:1fr}.benefit{padding:12px}.grid{gap:10px}.photo{height:125px;font-size:52px}.pinfo{padding:11px}.price{font-size:19px}.sectionhead h2{font-size:20px}}
</style>
</head>
<body>
<header class="top">
  <div class="brand">YARILEAN<span>.</span></div>
  <div class="search"><input id="search" type="search" placeholder="Buscar productos, marcas y más..." aria-label="Buscar productos"><button onclick="renderProducts()" aria-label="Buscar">⌕</button></div>
  <button class="cartbtn" onclick="openCart()">🛒 Carrito (<span id="cartCount">0</span>)</button>
</header>
<nav class="subnav">
  <a href="#productos">☰ Categorías</a><a href="#productos">Ofertas</a><a href="#productos">Más vendidos</a><a href="#beneficios">Ayuda</a><a href="#footer">Contacto</a>
</nav>
<main>
  <section class="hero">
    <div><h1>Todo lo que buscas,<br><strong>en un solo lugar.</strong></h1><p>Descubre productos, encuentra ofertas y arma tu carrito.</p><button class="cta" onclick="document.getElementById('productos').scrollIntoView({behavior:'smooth'})">EXPLORAR PRODUCTOS →</button></div>
    <div class="heroart">🛍️</div>
  </section>
  <section class="benefits" id="beneficios">
    <div class="benefit"><span>🚚</span><div><b>Compra con confianza</b><small>Información clara de cada producto</small></div></div>
    <div class="benefit"><span>💳</span><div><b>Carrito sencillo</b><small>Organiza tus compras fácilmente</small></div></div>
    <div class="benefit"><span>📱</span><div><b>Desde cualquier dispositivo</b><small>Diseño adaptable a celular y PC</small></div></div>
  </section>
  <section id="productos">
    <div class="sectionhead"><div><h2>Explora nuestros productos</h2><p>Encuentra algo que te guste.</p></div></div>
    <div class="categories" id="categories"></div>
    <div class="grid" id="productGrid"></div>
  </section>
</main>
<footer id="footer"><b>YARILEAN</b><p>Tu tienda online · Hecha para descubrir de todo.</p><p>Esta es una demostración: los productos y precios son de ejemplo. Todavía no procesa pagos ni pedidos reales.</p></footer>
<div class="overlay" id="overlay" onclick="if(event.target===this)closeCart()">
 <aside class="drawer">
  <div class="drawerhead"><h2>Tu carrito 🛒</h2><button class="close" onclick="closeCart()">Cerrar ✕</button></div>
  <div id="cartItems"></div>
  <div class="total"><span>Total</span><span id="cartTotal">$0</span></div>
  <button class="checkout" onclick="alert('Esta tienda es una demostración. Para recibir pagos reales hay que configurar un medio de pago y los datos del vendedor.')">Continuar</button>
  <p class="note">El botón de continuar es demostrativo. No se realizará ningún cobro.</p>
 </aside>
</div>
<script>
const products=[
{id:1,name:"Audífonos inalámbricos",cat:"Tecnología",price:15990,old:19990,emoji:"🎧",tag:"OFERTA"},
{id:2,name:"Zapatillas urbanas",cat:"Ropa",price:29990,old:34990,emoji:"👟",tag:"POPULAR"},
{id:3,name:"Smartwatch deportivo",cat:"Tecnología",price:24990,old:0,emoji:"⌚",tag:"NOVEDAD"},
{id:4,name:"Mochila multiuso",cat:"Accesorios",price:18990,old:22990,emoji:"🎒",tag:"OFERTA"},
{id:5,name:"Lámpara de escritorio",cat:"Hogar",price:12990,old:0,emoji:"💡",tag:""},
{id:6,name:"Polerón clásico",cat:"Ropa",price:21990,old:25990,emoji:"🧥",tag:"POPULAR"},
{id:7,name:"Control para videojuegos",cat:"Videojuegos",price:27990,old:0,emoji:"🎮",tag:"NOVEDAD"},
{id:8,name:"Botella reutilizable",cat:"Hogar",price:8990,old:10990,emoji:"🥤",tag:"OFERTA"}
];
let active="Todos",cart={};
const money=n=>"$"+n.toLocaleString("es-CL");
function renderCategories(){const cats=["Todos",...new Set(products.map(p=>p.cat))];document.getElementById("categories").innerHTML=cats.map(c=>`<button class="chip ${active===c?'active':''}" onclick="setCategory('${c}')">${c}</button>`).join("")}
function setCategory(c){active=c;renderCategories();renderProducts()}
function renderProducts(){const q=document.getElementById("search").value.toLowerCase();const list=products.filter(p=>(active==="Todos"||p.cat===active)&&(p.name.toLowerCase().includes(q)||p.cat.toLowerCase().includes(q)));document.getElementById("productGrid").innerHTML=list.length?list.map(p=>`<article class="product"><div class="photo">${p.emoji}</div><div class="pinfo">${p.tag?`<span class="tag">${p.tag}</span>`:""}<div class="pname">${p.name}</div><div class="price">${money(p.price)} ${p.old?`<span class="old">${money(p.old)}</span>`:""}</div><div class="shipping">✓ Disponible en catálogo demo</div><button class="add" onclick="addToCart(${p.id})">Agregar al carrito</button></div></article>`).join(""):'<div class="empty">No encontramos productos. Prueba otra búsqueda.</div>'}
function addToCart(id){cart[id]=(cart[id]||0)+1;updateCart()}
function updateCart(){const count=Object.values(cart).reduce((a,b)=>a+b,0);document.getElementById("cartCount").textContent=count;document.getElementById("cartItems").innerHTML=count?products.filter(p=>cart[p.id]).map(p=>`<div class="cartline"><div><b>${p.name}</b><br>${money(p.price)} c/u</div><div class="qty"><button onclick="changeQty(${p.id},-1)">−</button>${cart[p.id]}<button onclick="changeQty(${p.id},1)">+</button></div></div>`).join(""):'<p>Tu carrito está vacío.</p>';const total=products.reduce((s,p)=>s+p.price*(cart[p.id]||0),0);document.getElementById("cartTotal").textContent=money(total)}
function changeQty(id,n){cart[id]=(cart[id]||0)+n;if(cart[id]<=0)delete cart[id];updateCart()}
function openCart(){document.getElementById("overlay").classList.add("open")}
function closeCart(){document.getElementById("overlay").classList.remove("open")}
document.getElementById("search").addEventListener("input",renderProducts);
renderCategories();renderProducts();updateCart();
</script>
</body>
</html>
