!DOCTYPE html>
<html lang="mr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Akshay BI</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#081426;color:#eef6ff;font-family:Arial,sans-serif}
header{background:#102b4d;padding:16px;display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
h1{font-size:23px;color:#58bdff;margin:0}button,input{font:inherit;border-radius:8px;padding:10px;border:1px solid #355778}
button{background:#087bd5;color:white;cursor:pointer;margin:3px}input{background:#102844;color:white;max-width:100%;margin:4px 0}
.layout{display:flex;min-height:calc(100vh - 65px)}nav{width:190px;background:#0c2039;padding:12px}
nav button{display:block;width:100%;text-align:left;background:#183653;margin:5px 0}
main{padding:18px;flex:1;min-width:0}.page{display:none}.page.active{display:block}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:12px}
.card{background:#122b49;border:1px solid #294b6d;border-radius:12px;padding:16px;margin:10px 0}
.metric{font-size:25px;color:#58bdff;font-weight:bold;margin-top:8px}
.tablewrap{overflow:auto}table{width:100%;border-collapse:collapse;min-width:380px}td,th{padding:10px;border-bottom:1px solid #35506c;text-align:left}
small{color:#b4c7dc}.muted{color:#b4c7dc}footer{text-align:center;padding:18px;color:#9db2c9}
@media(max-width:650px){.layout{display:block}nav{width:100%;display:flex;overflow-x:auto}nav button{min-width:112px;text-align:center}main{padding:12px}}
</style>
</head>
<body>
<header><h1>⚡ Akshay BI</h1><button onclick="toggleLanguage()" id="languageButton">मराठी / English</button></header>
<div class="layout">
<nav>
<button onclick="showPage('dashboard')">📊 Dashboard</button>
<button onclick="showPage('sales')">💰 Sales</button>
<button onclick="showPage('customers')">👥 Customers</button>
<button onclick="showPage('data')">📁 Data</button>
<button onclick="showPage('insights')">🤖 AI Insights</button>
<button onclick="showPage('settings')">⚙️ Settings</button>
</nav>
<main>
<section id="dashboard" class="page active">
<h2 id="dashboardTitle">व्यवसाय डॅशबोर्ड</h2>
<div class="cards">
<div class="card"><span id="salesLabel">एकूण विक्री</span><div class="metric" id="totalSales">₹0</div></div>
<div class="card"><span id="ordersLabel">ऑर्डर्स</span><div class="metric" id="orderCount">0</div></div>
<div class="card"><span id="customersLabel">ग्राहक</span><div class="metric" id="customerCount">0</div></div>
<div class="card"><span id="averageLabel">सरासरी विक्री</span><div class="metric" id="averageSale">₹0</div></div>
</div>
<div class="card"><h3>अलीकडील विक्री</h3><div class="tablewrap"><table id="recentTable"></table></div></div>
</section>
<section id="sales" class="page">
<h2>विक्री व्यवस्थापन</h2><div class="card">
<input id="saleName" placeholder="उत्पादन किंवा ग्राहकाचे नाव"><br>
<input id="saleAmount" type="number" min="1" placeholder="रक्कम ₹"><br>
<button onclick="addSale()">विक्री जोडा</button>
</div><div class="card"><div class="tablewrap"><table id="salesTable"></table></div></div>
</section>
<section id="customers" class="page">
<h2>ग्राहक व्यवस्थापन</h2><div class="card">
<input id="customerName" placeholder="ग्राहकाचे नाव"><br>
<input id="customerPhone" placeholder="मोबाईल क्रमांक"><br>
<button onclick="addCustomer()">ग्राहक जोडा</button>
</div><div class="card"><div class="tablewrap"><table id="customerTable"></table></div></div>
</section>
<section id="data" class="page">
<h2>डेटा व्यवस्थापन</h2><div class="card">
<p>तुमच्या विक्रीचा CSV बॅकअप डाउनलोड करा.</p>
<button onclick="downloadCSV()">CSV डाउनलोड</button>
<button onclick="downloadBackup()">JSON बॅकअप</button>
</div><div class="card">
<p class="muted">टीप: हा डेमो डेटा या ब्राउझरमध्येच साठवला जातो.</p>
</div></section>
<section id="insights" class="page">
<h2>🤖 व्यवसाय विश्लेषण</h2><div class="card">
<p>तुमच्या विक्रीच्या डेटावर आधारित प्राथमिक स्वयंचलित निरीक्षणे.</p>
<button onclick="makeInsights()">विश्लेषण तयार करा</button>
<div id="insightResult" class="muted">विश्लेषण पाहण्यासाठी बटण दाबा.</div>
</div></section>
<section id="settings" class="page">
<h2>सेटिंग्ज</h2><div class="card">
<p>Akshay BI — मोफत Business Intelligence डेमो</p>
<p>आवृत्ती 1.0</p>
<button onclick="clearData()">सर्व डेटा हटवा</button>
</div></section>
</main></div>
<footer>© 2026 Akshay BI | Free BI Demo</footer>
<script>
let sales=JSON.parse(localStorage.getItem('akshay_sales')||'[]');
let customers=JSON.parse(localStorage.getItem('akshay_customers')||'[]');
function save(){localStorage.setItem('akshay_sales',JSON.stringify(sales));localStorage.setItem('akshay_customers',JSON.stringify(customers))}
function money(n){return '₹'+Number(n).toLocaleString('en-IN')}
function safe(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function showPage(id){document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));document.getElementById(id).classList.add('active');render()}
function addSale(){let name=document.getElementById('saleName').value.trim(),amount=Number(document.getElementById('saleAmount').value);if(!name||!Number.isFinite(amount)||amount<=0){alert('कृपया नाव आणि योग्य रक्कम भरा.');return}sales.push({name,amount,date:new Date().toLocaleDateString('en-IN')});save();document.getElementById('saleName').value='';document.getElementById('saleAmount').value='';render();alert('विक्री नोंदवली!')}
function addCustomer(){let name=document.getElementById('customerName').value.trim(),phone=document.getElementById('customerPhone').value.trim();if(!name){alert('ग्राहकाचे नाव भरा.');return}customers.push({name,phone});save();document.getElementById('customerName').value='';document.getElementById('customerPhone').value='';render();alert('ग्राहक जोडला!')}
function tableRows(items,headers,values){return '<tr>'+headers.map(x=>'<th>'+x+'</th>').join('')+'</tr>'+items.map(x=>'<tr>'+values(x).map(v=>'<td>'+safe(v)+'</td>').join('')+'</tr>').join('')}
function render(){let total=sales.reduce((a,x)=>a+x.amount,0);document.getElementById('totalSales').textContent=money(total);document.getElementById('orderCount').textContent=sales.length;document.getElementById('customerCount').textContent=customers.length;document.getElementById('averageSale').textContent=money(sales.length?Math.round(total/sales.length):0);let rows=sales.slice().reverse();let st=tableRows(rows,['नाव','रक्कम','दिनांक'],x=>[x.name,money(x.amount),x.date]);document.getElementById('salesTable').innerHTML=st;document.getElementById('recentTable').innerHTML=st;document.getElementById('customerTable').innerHTML=tableRows(customers,['नाव','मोबाईल'],x=>[x.name,x.phone])}
function downloadFile(name,type,content){let a=document.createElement('a'),url=URL.createObjectURL(new Blob([content],{type}));a.href=url;a.download=name;a.click();URL.revokeObjectURL(url)}
function downloadCSV(){let lines=['Name,Amount,Date',...sales.map(x=>[x.name,x.amount,x.date].map(v=>'"'+String(v).replace(/"/g,'""')+'"').join(','))];downloadFile('akshay-bi-sales.csv','text/csv;charset=utf-8',lines.join('\n'))}
function downloadBackup(){downloadFile('akshay-bi-backup.json','application/json',JSON.stringify({sales,customers},null,2))}
function makeInsights(){let total=sales.reduce((a,x)=>a+x.amount,0),best=sales.slice().sort((a,b)=>b.amount-a.amount)[0];let msg=sales.length?`एकूण विक्री ${money(total)} आहे. एकूण ${sales.length} व्यवहार नोंदले आहेत. ${best?'सर्वात मोठी नोंद '+safe(best.name)+' — '+money(best.amount)+'.':''} ग्राहक संख्या ${customers.length} आहे.`:'अजून विक्रीची नोंद नाही. Sales पेजवर पहिली विक्री जोडा.';document.getElementById('insightResult').innerHTML='<p>'+msg+'</p><small>हे नियमांवर आधारित प्राथमिक विश्लेषण आहे; बाह्य AI सेवा जोडलेली नाही.</small>'}
function clearData(){if(confirm('सर्व विक्री आणि ग्राहक डेटा हटवायचा का?')){sales=[];customers=[];save();render();alert('डेटा हटवला.')} }
function toggleLanguage(){alert('मराठी इंटरफेस सध्या उपलब्ध आहे. English पर्याय पुढील आवृत्तीत जोडू.')}
render();
</script>
</body>
</html>
