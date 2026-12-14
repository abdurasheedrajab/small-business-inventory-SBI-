
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>StockPilot - Business Inventory</title>
<style>
:root{--p:#635bff;--dark:#172033;--bg:#f5f6fa;--muted:#778196;--line:#e9ebf1;--green:#13a477;--red:#e34c55}
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:var(--bg);color:var(--dark)}
button,input,select{font:inherit}
button{cursor:pointer}
.sidebar{position:fixed;left:0;top:0;bottom:0;width:245px;background:#151d30;color:white;padding:25px 16px;z-index:5;transition:.25s}
.brand{font-size:23px;font-weight:bold;margin:5px 8px 35px}
.brand span{color:#958dff}
.nav-label{font-size:10px;color:#8d98ae;margin:25px 10px 10px;letter-spacing:1.5px}
.nav button{width:100%;border:0;background:none;color:#bac3d3;padding:13px 12px;text-align:left;border-radius:8px;margin:3px 0;font-size:13px}
.nav button:hover,.nav button.active{background:#303451;color:white}
.main{margin-left:245px;min-height:100vh}
.topbar{height:70px;background:white;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 30px;position:sticky;top:0;z-index:3}
.topbar h2{font-size:19px;margin:0}
.topbar small{color:var(--muted)}
.content{padding:28px;max-width:1500px;margin:auto}
.header{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:23px}
.header h1{font-size:25px;margin:0}
.header p{font-size:12px;color:var(--muted);margin-top:7px}
.btn{border:0;padding:11px 16px;border-radius:8px;font-size:12px;font-weight:bold}
.primary{background:var(--p);color:white}
.secondary{background:white;border:1px solid var(--line);color:var(--dark)}
.danger{background:#fff0f0;color:var(--red)}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:15px;margin-bottom:22px}
.stat{background:white;border:1px solid var(--line);padding:19px;border-radius:12px}
.stat .label{color:var(--muted);font-size:12px}
.stat h2{font-size:25px;margin:15px 0 5px}
.stat small{color:var(--muted);font-size:11px}
.icon{float:right;background:#f0efff;padding:10px;border-radius:9px}
.panel{background:white;border:1px solid var(--line);border-radius:12px;margin-bottom:20px;overflow:hidden}
.panel-head{padding:18px 20px;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;align-items:center;gap:12px}
.panel-head h3{font-size:14px;margin:0}
.panel-body{padding:20px}
.grid{display:grid;grid-template-columns:1.5fr 1fr;gap:18px}
input,select{padding:10px;border:1px solid var(--line);border-radius:7px;background:white;min-width:0}
.search{width:220px;font-size:12px}
table{width:100%;border-collapse:collapse;white-space:nowrap}
th{text-align:left;background:#f8f9fb;padding:13px;font-size:10px;color:var(--muted);text-transform:uppercase}
td{padding:14px 13px;border-bottom:1px solid #f0f1f4;font-size:12px}
.status{display:inline-block;padding:5px 9px;border-radius:20px;font-size:10px;font-weight:bold}
.good{background:#e7f8f0;color:#13845e}
.low{background:#fff4dd;color:#b27a13}
.out{background:#ffeded;color:#d3444b}
.action{padding:6px 8px;background:white;border:1px solid var(--line);border-radius:6px;margin-right:3px;font-size:11px}
.table-wrap{overflow-x:auto}
.empty{text-align:center;color:var(--muted);padding:30px}
.alert{padding:13px 0;border-bottom:1px solid var(--line);font-size:12px;display:flex;justify-content:space-between;gap:10px}
.alert:last-child{border:0}
.modal-bg{display:none;position:fixed;inset:0;background:#11182799;z-index:20;align-items:center;justify-content:center;padding:15px}
.modal-bg.show{display:flex}
.modal{background:white;width:100%;max-width:480px;border-radius:13px;max-height:90vh;overflow:auto}
.modal-head{padding:19px;border-bottom:1px solid var(--line);display:flex;justify-content:space-between}
.modal-head h3{margin:0;font-size:16px}
.modal-body{padding:20px}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:13px}
.field{display:flex;flex-direction:column;gap:7px;margin-bottom:12px}
.field label{font-size:11px;font-weight:bold}
.field input,.field select{width:100%}
.full{grid-column:1/-1}
.modal-foot{padding:15px 20px;border-top:1px solid var(--line);display:flex;justify-content:flex-end;gap:10px}
.toast{position:fixed;bottom:20px;right:20px;background:#172033;color:white;padding:14px 20px;border-radius:8px;font-size:12px;z-index:30}
.bar-chart{height:160px;display:flex;align-items:flex-end;gap:12px}
.bar-item{flex:1;text-align:center;height:100%;display:flex;flex-direction:column;justify-content:flex-end;gap:7px}
.bar{background:var(--p);border-radius:5px 5px 0 0;min-height:3px}
.bar-item small{font-size:10px;color:var(--muted)}
.settings{display:grid;grid-template-columns:1fr 1fr;gap:15px}
.setting{background:white;border:1px solid var(--line);border-radius:12px;padding:20px}
.setting h3{font-size:14px}
.setting p{font-size:12px;color:var(--muted);line-height:1.6}
.mobile-menu{display:none}
@media(max-width:1000px){.stats{grid-template-columns:repeat(2,1fr)}.grid{grid-template-columns:1fr}}
@media(max-width:700px){
.sidebar{transform:translateX(-100%)}.sidebar.open{transform:translateX(0)}
.main{margin-left:0}.mobile-menu{display:inline-block}
.content{padding:17px 12px}.topbar{padding:0 14px}
.header{align-items:flex-start;flex-direction:column}
.search{width:100%}.panel-head{flex-wrap:wrap}
.settings{grid-template-columns:1fr}
}
</style>
</head>
<body>

<aside class="sidebar" id="sidebar">
<div class="brand">📦 Stock<span>Pilot</span></div>
<div class="nav">
<div class="nav-label">WORKSPACE</div>
<button class="active" onclick="page('dashboard',this)">▦ &nbsp; Dashboard</button>
<button onclick="page('products',this)">📦 &nbsp; Products</button>
<button onclick="page('sales',this)">🛒 &nbsp; Sales & Orders</button>
<button onclick="page('inventory',this)">📋 &nbsp; Inventory</button>
<div class="nav-label">MANAGEMENT</div>
<button onclick="page('customers',this)">👥 &nbsp; Customers</button>
<button onclick="page('reports',this)">📊 &nbsp; Reports</button>
<button onclick="page('settings',this)">⚙️ &nbsp; Settings</button>
</div>
</aside>

<main class="main">
<header class="topbar">
<div style="display:flex;align-items:center;gap:12px">
<button class="btn secondary mobile-menu" onclick="document.getElementById('sidebar').classList.toggle('open')">☰</button>
<div><h2 id="title">Dashboard</h2><small id="date"></small></div>
</div>
<button class="btn secondary" onclick="page('settings')">⚙️ Settings</button>
</header>
<div class="content" id="content"></div>
</main>

<div class="modal-bg" id="modalBg" onclick="if(event.target===this)closeModal()">
<div class="modal">
<div class="modal-head"><h3 id="modalTitle">Add Product</h3><button onclick="closeModal()" style="border:0;background:none;font-size:22px">×</button></div>
<div class="modal-body" id="modalBody"></div>
<div class="modal-foot"><button class="btn secondary" onclick="closeModal()">Cancel</button><button class="btn primary" id="saveBtn">Save</button></div>
</div>
</div>
<div id="toast"></div>

<script>
const $=id=>document.getElementById(id);
const money=n=>new Intl.NumberFormat('en-MW',{style:'currency',currency:'MWK',maximumFractionDigits:0}).format(Number(n)||0);
const get=(key,def)=>{try{return JSON.parse(localStorage.getItem(key))??def}catch{return def}};
let products=get('sp_products',[]);
let sales=get('sp_sales',[]);
let customers=get('sp_customers',[]);
let business=get('sp_business','My Business');
let currentPage='dashboard';

function persist(){
localStorage.setItem('sp_products',JSON.stringify(products));
localStorage.setItem('sp_sales',JSON.stringify(sales));
localStorage.setItem('sp_customers',JSON.stringify(customers));
localStorage.setItem('sp_business',business);
}
function toast(msg){
$('toast').textContent=msg;
$('toast').className='toast';
setTimeout(()=>$('toast').className='',2500);
}
function closeModal(){$('modalBg').classList.remove('show')}
function modal(title,html,callback){
$('modalTitle').textContent=title;
$('modalBody').innerHTML=html;
$('saveBtn').onclick=callback;
$('modalBg').classList.add('show');
}
function page(name,button){
currentPage=name;
if(button){
document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));
button.classList.add('active');
}
$('sidebar').classList.remove('open');
$('title').textContent=name.charAt(0).toUpperCase()+name.slice(1);
render();
}
function header(title,description,button=''){
return `<div class="header"><div><h1>${title}</h1><p>${description}</p></div>${button}</div>`;
}
function productStatus(p){
if(p.qty<=0)return '<span class="status out">Out of stock</span>';
if(p.qty<=p.min)return '<span class="status low">Low stock</span>';
return '<span class="status good">In stock</span>';
}
function dashboard(){
let value=products.reduce((a,p)=>a+p.qty*p.cost,0);
let revenue=sales.reduce((a,s)=>a+s.total,0);
let today=new Date().toDateString();
let todaySales=sales.filter(s=>new Date(s.date).toDateString()===today);
let low=products.filter(p=>p.qty<=p.min);
return header('Business overview','Welcome to '+business+' — here is your business summary.',
'<button class="btn primary" onclick="productModal()">+ Add product</button>')+
`<div class="stats">
<div class="stat"><span class="icon">📦</span><div class="label">Total products</div><h2>${products.length}</h2><small>Products registered</small></div>
<div class="stat"><span class="icon">💰</span><div class="label">Stock value</div><h2>${money(value)}</h2><small>Based on purchase cost</small></div>
<div class="stat"><span class="icon">🛒</span><div class="label">Total sales</div><h2>${money(revenue)}</h2><small>Recorded sales</small></div>
<div class="stat"><span class="icon">📈</span><div class="label">Today's sales</div><h2>${money(todaySales.reduce((a,s)=>a+s.total,0))}</h2><small>${todaySales.length} transactions</small></div>
</div>
<div class="grid">
<div class="panel"><div class="panel-head"><h3>Recent sales</h3><button class="btn secondary" onclick="page('sales')">View all</button></div>
<div class="table-wrap"><table><thead><tr><th>Invoice</th><th>Customer</th><th>Amount</th><th>Date</th></tr></thead><tbody>
${sales.slice(-5).reverse().map(s=>`<tr><td>${s.id}</td><td>${escapeHTML(s.customer)}</td><td>${money(s.total)}</td><td>${new Date(s.date).toLocaleDateString()}</td></tr>`).join('')||'<tr><td colspan="4" class="empty">No sales recorded yet.</td></tr>'}
</tbody></table></div></div>
<div class="panel"><div class="panel-head"><h3>Stock alerts</h3><span class="status ${low.length?'low':'good'}">${low.length} alerts</span></div><div class="panel-body">
${low.slice(0,7).map(p=>`<div class="alert"><span>${escapeHTML(p.name)}</span><strong>${p.qty} left</strong></div>`).join('')||'<div class="empty">All stock levels look good.</div>'}
</div></div></div>
<div class="panel"><div class="panel-head"><h3>Quick actions</h3></div><div class="panel-body" style="display:flex;gap:10px;flex-wrap:wrap">
<button class="btn primary" onclick="productModal()">+ Add product</button>
<button class="btn secondary" onclick="saleModal()">+ Record sale</button>
<button class="btn secondary" onclick="customerModal()">+ Add customer</button>
<button class="btn secondary" onclick="exportCSV()">↓ Export products</button>
</div></div>`;
}
function productRows(list){
return list.map(p=>`<tr>
<td><strong>${escapeHTML(p.name)}</strong><div style="color:#888;margin-top:4px">${escapeHTML(p.sku)}</div></td>
<td>${escapeHTML(p.category)}</td><td>${money(p.cost)}</td><td>${money(p.price)}</td><td>${p.qty}</td><td>${productStatus(p)}</td>
<td><button class="action" onclick="productModal('${p.id}')">Edit</button><button class="action" onclick="deleteProduct('${p.id}')">Delete</button></td>
</tr>`).join('')||'<tr><td colspan="7" class="empty">No products found.</td></tr>';
}
function productsPage(){
return header('Products','Manage your products, prices and stock.',
'<button class="btn primary" onclick="productModal()">+ Add product</button>')+
`<div class="panel"><div class="panel-head"><h3>Product catalogue (${products.length})</h3><input class="search" id="productSearch" placeholder="Search products..." oninput="filterProducts()"></div>
<div class="table-wrap"><table><thead><tr><th>Product</th><th>Category</th><th>Cost</th><th>Selling price</th><th>Quantity</th><th>Status</th><th>Actions</th></tr></thead><tbody id="productRows">${productRows(products)}</tbody></table></div></div>`;
}
function filterProducts(){
let q=$('productSearch').value.toLowerCase();
$('productRows').innerHTML=productRows(products.filter(p=>(p.name+' '+p.sku+' '+p.category).toLowerCase().includes(q)));
}
function productModal(id){
let p=products.find(x=>x.id===id)||{name:'',sku:'',category:'General',cost:0,price:0,qty:0,min:5};
modal(id?'Edit product':'Add new product',`<div class="form-grid">
<div class="field full"><label>Product name *</label><input id="pname" value="${escapeHTML(p.name)}" placeholder="e.g. Sugar 1kg"></div>
<div class="field"><label>Product code / SKU</label><input id="psku" value="${escapeHTML(p.sku)}" placeholder="SKU001"></div>
<div class="field"><label>Category</label><input id="pcat" value="${escapeHTML(p.category)}"></div>
<div class="field"><label>Purchase cost (MWK)</label><input type="number" id="pcost" min="0" value="${p.cost}"></div>
<div class="field"><label>Selling price (MWK)</label><input type="number" id="pprice" min="0" value="${p.price}"></div>
<div class="field"><label>Quantity</label><input type="number" id="pqty" min="0" value="${p.qty}"></div>
<div class="field"><label>Low-stock alert at</label><input type="number" id="pmin" min="0" value="${p.min}"></div>
</div>`,()=>{
let name=$('pname').value.trim();
let cost=+$('pcost').value,price=+$('pprice').value,qty=+$('pqty').value,min=+$('pmin').value;
if(!name||cost<0||price<0||qty<0||min<0){toast('Please enter valid product details.');return}
let sku=$('psku').value.trim()||'SKU-'+Date.now().toString().slice(-6);
if(products.some(x=>x.sku===sku&&x.id!==id)){toast('That product code already exists.');return}
let obj={id:id||String(Date.now()),name,sku,category:$('pcat').value.trim()||'General',cost,price,qty,min};
if(id)products=products.map(x=>x.id===id?obj:x);else products.push(obj);
persist();closeModal();render();toast('Product saved successfully.');
});
}
function deleteProduct(id){
if(!confirm('Delete this product?'))return;
products=products.filter(p=>p.id!==id);persist();render();toast('Product deleted.');
}
function salesPage(){
return header('Sales & Orders','Record transactions and track your sales.',
'<button class="btn primary" onclick="saleModal()">+ Record sale</button>')+
`<div class="stats"><div class="stat"><div class="label">Total revenue</div><h2>${money(sales.reduce((a,s)=>a+s.total,0))}</h2></div><div class="stat"><div class="label">Transactions</div><h2>${sales.length}</h2></div><div class="stat"><div class="label">Customers</div><h2>${customers.length}</h2></div><div class="stat"><div class="label">Items sold</div><h2>${sales.reduce((a,s)=>a+s.items.reduce((b,i)=>b+i.qty,0),0)}</h2></div></div>
<div class="panel"><div class="panel-head"><h3>Sales history</h3><button class="btn secondary" onclick="exportSales()">Export CSV</button></div>
<div class="table-wrap"><table><thead><tr><th>Invoice</th><th>Customer</th><th>Items</th><th>Total</th><th>Date</th><th>Action</th></tr></thead><tbody>
${sales.slice().reverse().map(s=>`<tr><td>${s.id}</td><td>${escapeHTML(s.customer)}</td><td>${s.items.reduce((a,i)=>a+i.qty,0)}</td><td>${money(s.total)}</td><td>${new Date(s.date).toLocaleDateString()}</td><td><button class="action" onclick="printInvoice('${s.id}')">Invoice</button></td></tr>`).join('')||'<tr><td colspan="6" class="empty">No sales recorded yet.</td></tr>'}
</tbody></table></div></div>`;
}
function saleModal(){
if(!products.some(p=>p.qty>0)){toast('Add products with available stock first.');return}
modal('Record a new sale',`<div class="field"><label>Customer</label><select id="scustomer"><option>Walk-in customer</option>${customers.map(c=>`<option>${escapeHTML(c.name)}</option>`).join('')}</select></div>
<div class="field"><label>Product</label><select id="sproduct" onchange="updateSalePrice()">${products.filter(p=>p.qty>0).map(p=>`<option value="${p.id}">${escapeHTML(p.name)} — ${p.qty} available</option>`).join('')}</select></div>
<div class="form-grid"><div class="field"><label>Quantity</label><input id="sqty" type="number" value="1" min="1"></div><div class="field"><label>Unit selling price (MWK)</label><input id="sprice" type="number" min="0"></div></div>
<div class="field"><label>Payment method</label><select id="spayment"><option>Cash</option><option>Mobile Money</option><option>Bank transfer</option><option>Other</option></select></div>
<p style="font-size:11px;color:#777">Stock will be reduced automatically when the sale is saved.</p>`,()=>{
let p=products.find(x=>x.id===$('sproduct').value),qty=+$('sqty').value,price=+$('sprice').value;
if(!p||qty<1||qty>p.qty||price<0||!Number.isFinite(price)){toast('Check the quantity and selling price.');return}
let sale={id:'INV-'+Date.now().toString().slice(-8),customer:$('scustomer').value,date:new Date().toISOString(),payment:$('spayment').value,total:qty*price,items:[{id:p.id,name:p.name,qty,price}]};
p.qty-=qty;sales.push(sale);persist();closeModal();render();toast('Sale recorded successfully.');
});
updateSalePrice();
}
function updateSalePrice(){
let p=products.find(x=>x.id===$('sproduct')?.value);
if(p)$('sprice').value=p.price;
}
function inventoryPage(){
let low=products.filter(p=>p.qty<=p.min);
return header('Stock management','Monitor available stock and identify products that need restocking.')+
`<div class="stats"><div class="stat"><div class="label">Total units</div><h2>${products.reduce((a,p)=>a+p.qty,0)}</h2></div><div class="stat"><div class="label">Low stock items</div><h2>${low.length}</h2></div><div class="stat"><div class="label">Out of stock</div><h2>${products.filter(p=>p.qty===0).length}</h2></div><div class="stat"><div class="label">Stock value</div><h2>${money(products.reduce((a,p)=>a+p.cost*p.qty,0))}</h2></div></div>
<div class="panel"><div class="panel-head"><h3>Inventory levels</h3></div><div class="table-wrap"><table><thead><tr><th>Product</th><th>Available</th><th>Alert level</th><th>Status</th><th>Restock</th></tr></thead><tbody>
${products.map(p=>`<tr><td>${escapeHTML(p.name)}</td><td>${p.qty}</td><td>${p.min}</td><td>${productStatus(p)}</td><td><button class="action" onclick="restock('${p.id}')">+ Add stock</button></td></tr>`).join('')||'<tr><td colspan="5" class="empty">No inventory available.</td></tr>'}
</tbody></table></div></div>`;
}
function restock(id){
let p=products.find(x=>x.id===id);
let n=prompt('How many units are you adding to '+p.name+'?');
if(n===null)return;
let qty=Number(n);
if(!Number.isInteger(qty)||qty<1){toast('Enter a valid quantity.');return}
p.qty+=qty;persist();render();toast('Stock updated.');
}
function customersPage(){
return header('Customers','Manage your customer information.',
'<button class="btn primary" onclick="customerModal()">+ Add customer</button>')+
`<div class="panel"><div class="panel-head"><h3>Customer directory</h3><input class="search" id="customerSearch" placeholder="Search customers..." oninput="filterCustomers()"></div><div class="table-wrap"><table><thead><tr><th>Name</th><th>Phone</th><th>Email</th><th>Actions</th></tr></thead><tbody id="customerRows">${customerRows(customers)}</tbody></table></div></div>`;
}
function customerRows(list){
return list.map(c=>`<tr><td>${escapeHTML(c.name)}</td><td>${escapeHTML(c.phone)}</td><td>${escapeHTML(c.email)}</td><td><button class="action" onclick="deleteCustomer('${c.id}')">Delete</button></td></tr>`).join('')||'<tr><td colspan="4" class="empty">No customers added.</td></tr>';
}
function filterCustomers(){
let q=$('customerSearch').value.toLowerCase();
$('customerRows').innerHTML=customerRows(customers.filter(c
