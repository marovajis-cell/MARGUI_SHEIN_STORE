# MARGUI_SHEIN_STORE
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>MARGUI SHEIN STORE</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#f8f6fa;color:#292536;font-family:Arial,sans-serif}
header{background:#30243b;color:white;padding:25px 7%}h1{margin:0;font-size:28px}header p{margin:7px 0 0;color:#e6dcec}
main{max-width:1050px;margin:28px auto;padding:0 18px}.intro{display:flex;align-items:center;justify-content:space-between;gap:15px;flex-wrap:wrap}
h2{margin:0 0 6px}.muted{color:#777184;font-size:14px;margin:0}
button{background:#9b5b9b;color:white;border:0;border-radius:9px;padding:11px 15px;font-weight:bold;cursor:pointer}
input,select{border:1px solid #e4dce9;padding:11px;border-radius:8px;font-size:14px;min-width:180px;flex:1}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:14px;margin:22px 0}
.card,.panel{background:white;border:1px solid #ece6ef;border-radius:13px;padding:18px;box-shadow:0 3px 12px #30243b0a}
.card small{color:#777184}.card strong{display:block;font-size:27px;margin-top:8px;color:#5f3c66}
.panel h3{margin:0 0 15px}.filters{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:14px}
table{width:100%;border-collapse:collapse;font-size:14px}th,td{text-align:left;padding:12px 9px;border-bottom:1px solid #eee9f1}th{color:#777184}
.tag{display:inline-block;background:#f3eaf5;color:#754879;padding:5px 9px;border-radius:20px;font-size:12px}
.note{font-size:12px;color:#777184;margin-top:13px;line-height:1.5}footer{text-align:center;color:#777184;font-size:12px;padding:25px}
@media(max-width:600px){table{font-size:12px}th,td{padding:9px 5px}.mobile-hide{display:none}}
</style>
</head>
<body>
<header><h1>MARGUI SHEIN STORE</h1><p>Sistema de gestión de una tienda de ropa</p></header>
<main>
<section class="intro"><div><h2>Panel de administración</h2><p class="muted">Organiza tus productos y revisa el inventario de tu tienda.</p></div><button onclick="addProduct()">+ Agregar producto</button></section>
<section class="stats">
<div class="card"><small>Productos registrados</small><strong id="total">4</strong></div>
<div class="card"><small>Unidades en inventario</small><strong id="units">39</strong></div>
<div class="card"><small>Productos con pocas unidades</small><strong id="low">1</strong></div>
</section>
<section class="panel"><h3>Inventario de productos</h3>
<div class="filters"><input id="search" placeholder="Buscar producto..." oninput="render()"><select id="filter" onchange="render()"><option value="">Todas las categorías</option><option>Camisas</option><option>Pantalones</option><option>Vestidos</option><option>Accesorios</option></select></div>
<div style="overflow-x:auto"><table><thead><tr><th>Producto</th><th>Categoría</th><th class="mobile-hide">Talla</th><th>Precio</th><th>Unidades</th><th>Estado</th></tr></thead><tbody id="rows"></tbody></table></div>
<p class="note">Prototipo académico. Los productos mostrados son datos de ejemplo. Esta versión permite visualizar y agregar productos durante la sesión, pero todavía no guarda información en una base de datos ni procesa ventas reales.</p>
</section>
</main>
<footer>MARGUI SHEIN STORE · Proyecto académico de Ingeniería de Software II</footer>
<script>
let products=[
{name:"Camiseta básica",category:"Camisas",size:"S / M / L",price:35000,qty:15},
{name:"Jean clásico",category:"Pantalones",size:"28 - 36",price:85000,qty:8},
{name:"Vestido casual",category:"Vestidos",size:"S / M",price:95000,qty:2},
{name:"Gorra urbana",category:"Accesorios",size:"Única",price:30000,qty:14}];
function pesos(n){return "$"+n.toLocaleString("es-CO")}
function render(){
let q=document.getElementById("search").value.toLowerCase(),f=document.getElementById("filter").value;
let list=products.filter(p=>(p.name.toLowerCase().includes(q)||p.category.toLowerCase().includes(q))&&(!f||p.category===f));
document.getElementById("rows").innerHTML=list.map(p=>`<tr><td>${p.name}</td><td>${p.category}</td><td class="mobile-hide">${p.size}</td><td>${pesos(p.price)}</td><td>${p.qty}</td><td><span class="tag">${p.qty<=3?"Stock bajo":"Disponible"}</span></td></tr>`).join("")||'<tr><td colspan="6">No se encontraron productos.</td></tr>';
document.getElementById("total").textContent=products.length;document.getElementById("units").textContent=products.reduce((s,p)=>s+p.qty,0);document.getElementById("low").textContent=products.filter(p=>p.qty<=3).length}
function addProduct(){let name=prompt("Nombre del producto:");if(!name||!name.trim())return;let category=prompt("Categoría: Camisas, Pantalones, Vestidos o Accesorios","Camisas")||"Camisas";let price=Number(prompt("Precio en pesos colombianos","40000"));let qty=Number(prompt("Cantidad disponible","5"));if(!Number.isFinite(price)||price<0||!Number.isInteger(qty)||qty<0){alert("Ingresa un precio y una cantidad válidos.");return}products.push({name:name.trim(),category:category.trim(),size:"Por definir",price,qty});render()}
render();
</script>
</body></html>
