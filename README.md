<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shop Management</title>

    <link rel="stylesheet" href="style.css">

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
</head>

<body>

<div class="background"></div>

<div class="container">

    <h1 id="typing"></h1>

    <p class="subtitle">
        Manage your business with a modern dashboard.
    </p>

    <div class="cards">

        <div class="card">
            <div class="icon">🛒</div>
            <h2>Buyer</h2>
            <p>Purchase products quickly and safely.</p>
            <button>Continue</button>
        </div>

        <div class="card">
            <div class="icon">💼</div>
            <h2>Seller</h2>
            <p>Sell products and manage orders.</p>
            <button>Continue</button>
        </div>

        <div class="card">
            <div class="icon">🏪</div>
            <h2>Shop Owner</h2>
            <p>Complete business management dashboard.</p>
            <button>Continue</button>
        </div>

    </div>

</div>

<script src="script.js"></script>

</body>
</html>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
background:#0f172a;
color:white;
overflow-x:hidden;
}

.background{
position:fixed;
width:100%;
height:100%;
background:linear-gradient(-45deg,#0f172a,#1e293b,#2563eb,#0ea5e9);
background-size:400% 400%;
animation:bgMove 12s ease infinite;
z-index:-1;
}

@keyframes bgMove{
0%{background-position:0% 50%;}
50%{background-position:100% 50%;}
100%{background-position:0% 50%;}
}

.container{
width:90%;
max-width:1200px;
margin:auto;
padding-top:80px;
text-align:center;
}

#typing{
font-size:52px;
font-weight:bold;
margin-bottom:10px;
}

.subtitle{
opacity:.8;
margin-bottom:60px;
font-size:18px;
}

.cards{
display:flex;
justify-content:center;
gap:30px;
flex-wrap:wrap;
}

.card{
width:300px;
padding:30px;
background:rgba(255,255,255,.08);
backdrop-filter:blur(15px);
border-radius:20px;
transition:.4s;
box-shadow:0 15px 35px rgba(0,0,0,.35);
}

.card:hover{
transform:translateY(-12px) scale(1.03);
background:rgba(255,255,255,.15);
}

.icon{
font-size:65px;
margin-bottom:20px;
}

.card h2{
margin-bottom:15px;
}

.card p{
opacity:.8;
margin-bottom:25px;
}

button{
padding:12px 30px;
border:none;
border-radius:30px;
background:#00d4ff;
color:white;
font-size:16px;
cursor:pointer;
transition:.3s;
}

button:hover{
background:#0099cc;
transform:scale(1.05);
}
const text = "Welcome Sir 👋";

let i = 0;

function typing(){

if(i < text.length){

document.getElementById("typing").innerHTML += text.charAt(i);

i++;

setTimeout(typing,100);

}

}

typing();
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Register - ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Poppins,sans-serif;
}

body{
display:flex;
justify-content:center;
align-items:center;
height:100vh;
background:linear-gradient(135deg,#0f172a,#1e3a8a);
}

.container{
width:400px;
background:white;
padding:30px;
border-radius:15px;
box-shadow:0 20px 40px rgba(0,0,0,.3);
}

h2{
text-align:center;
margin-bottom:20px;
}

input,select{
width:100%;
padding:12px;
margin:10px 0;
border:1px solid #ccc;
border-radius:8px;
}

button{
width:100%;
padding:12px;
background:#2563eb;
color:white;
border:none;
border-radius:8px;
cursor:pointer;
font-size:16px;
}

button:hover{
background:#1d4ed8;
}
</style>

</head>
<body>

<div class="container">
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dashboard | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
display:flex;
background:#f4f6f9;
}

.sidebar{
width:250px;
height:100vh;
background:#111827;
color:white;
padding:20px;
position:fixed;
}

.sidebar h2{
text-align:center;
margin-bottom:30px;
}

.sidebar a{
display:block;
color:white;
text-decoration:none;
padding:12px;
margin:8px 0;
border-radius:8px;
transition:.3s;
}

.sidebar a:hover{
background:#2563eb;
}

.main{
margin-left:250px;
width:100%;
padding:25px;
}

.header{
display:flex;
justify-content:space-between;
align-items:center;
margin-bottom:30px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
}

.card{
background:white;
padding:25px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
transition:.3s;
}

.card:hover{
transform:translateY(-5px);
}

.card h3{
color:#555;
margin-bottom:10px;
}

.card h1{
color:#2563eb;
}

.table{
margin-top:35
<h2>Create Account</h2>

<input type="text" id="name" placeholder="Full Name">

<input type="email
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Products | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#eef2f7;
padding:30px;
}

.container{
max-width:1000px;
margin:auto;
}

h1{
margin-bottom:20px;
color:#1e
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Orders | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#f4f7fc;
padding:30px;
}

.container{
max-width:1100px;
margin:auto;
}

h1{
margin-bottom:20px;
color:#2563eb;
}

.card{
background:#fff;
padding:20px;
border-radius:12px;
box-shadow:0 4px 12px rgba(0,0,0,.1);
margin-bottom:20px;
}

input,select{
width:100%;
padding:12px;
margin:10px 0;
border:1px solid #ccc;
border-radius:8px;
}

button{
padding:12px 20px;
background:#2563eb;
color:#fff;
border:none;
border-radius:8px;
cursor:pointer;
}

button:hover{
background:#1d4ed8;
}

table{
width:100%;
border-collapse:collapse;
background:#fff;
box-shadow:0 4px 12px rgba(0,0,0,.1);
border-radius:12px;
overflow:hidden;
}

th,td{
padding:15px;
border-bottom:1px solid #ddd;
text-align:left;
}

th{
background:#2563eb;
color:#fff;
}
</style>

</head>
<body>

<div class="container">

<h1>🛒 Orders Management</h1>

<div class="card">

<input type="text" id="customer" placeholder="Customer Name">

<input type="text" id="product" placeholder="Product Name">

<input type="number" id="amount" placeholder="Amount">

<select id="status">
<option>Pending</option>
<option>Processing</option>
<option>Shipped</option>
<option>Delivered</option>
</select>

<button onclick="addOrder()">Add Order</button>

</div>

<table>

<thead>
<tr>
<th>Customer</th>
<th>Product</th>
<th>Amount</th>
<th>Status</th>
</tr>
</thead>

<tbody id="orders"></tbody>

</table>

</div>

<script>

function addOrder(){

let customer=document.getElementById("customer").value;
let product=document.getElementById("product").value;
let amount=document.getElementById("amount").value;
let status=document.getElementById("status").value;

if(customer==""||product==""||amount==""){
alert("Please fill all fields");
return;
}

document.getElementById("orders").innerHTML+=`
<tr>
<td>${customer}</td>
<td>${product}</td>
<td>$${amount}</td>
<td>${status}</td>
</tr>
`;

document.getElementById("customer").value="";
document.getElementById("product").value="";
document.getElementById("amount").value="";
document.getElementById("status").selectedIndex=0;

}

</script>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Customers | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#eef3f8;
padding:30px;
}

.container{
max-width:1100px;
margin:auto;
}

h1{
color:#2563eb;
margin-bottom:20px;
}

.card{
background:white;
padding:20px;
border-radius:12px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
margin-bottom:25px;
}

input{
width:100%;
padding:12px;
margin:10px 0;
border:1px solid #ccc;
border-radius:8px;
}

button{
padding:12px 20px;
background:#2563eb;
color:white;
border:none;
border-radius:8px;
cursor:pointer;
}

button:hover{
background:#1d4ed8;
}

table{
width:100%;
background:white;
border-collapse:collapse;
border-radius:12px;
overflow:hidden;
box-shadow:0 5px 15px rgba(0,0,0,.1);
}

th,td{
padding:15px;
border-bottom:1px solid #ddd;
text-align:left;
}

th{
background:#2563eb;
color:white;
}
</style>

</head>
<body>

<div class="container">

<h1>👥 Customer Management</h1>

<div class="card">

<input type="text" id="name" placeholder="Customer Name">

<input type="email"
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Analytics | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#eef2f7;
padding:30px;
}

.container{
max-width:1200px;
margin:auto;
}

h1{
color:#2563eb;
margin-bottom:25px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
margin-bottom:30px;
}

.card{
background:#fff;
padding:25px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
text-align:center;
transition:.3s;
}

.card:hover{
transform:translateY(-5px);
}

.card h3{
color:#555;
margin-bottom:10px;
}

.card h2{
color:#2563eb;
}

.chart{
background:white;
padding:25px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
}

.bar{
display:flex;
align-items:flex-end;
justify-content:space-around;
height:300px;
margin-top:20px;
}

.column{
width:60px;
background:#2563eb;
border-radius:8px 8px 0 0;
color:white;
display:flex;
justify-content:center;
align-items:flex-end;
padding-bottom:10px;
font-size:14px;
}
</style>

</head>

<body>

<div class="container">

<h1>📊 Sales Analytics</h1>

<div class="cards">

<div class="card">
<h3>Total Revenue</h3>
<h2>$25,000</h2>
</div>

<div class="card">
<h3>Total Profit</h3>
<h2>$9,200</h2>
</div>

<div class="card">
<h3>Expenses</h3>
<h2>$4,500</h2>
</div>

<div class="
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Analytics | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#eef2f7;
padding:30px;
}

.container{
max-width:1200px;
margin:auto;
}

h1{
color:#2563eb;
margin-bottom:25px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
margin-bottom:30px;
}

.card{
background:#fff;
padding:25px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
text-align:center;
transition:.3s;
}

.card:hover{
transform:translateY(-5px);
}

.card h3{
color:#555;
margin-bottom:10px;
}

.card h2{
color:#2563eb;
}

.chart{
background:white;
padding:25px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
}

.bar{
display:flex;
align-items:flex-end;
justify-content:space-around;
height:300px;
margin-top:20px;
}

.column{
width:60px;
background:#2563eb;
border-radius:8px 8px 0 0;
color:white;
display:flex;
justify-content:center;
align-items:flex-end;
padding-bottom:10px;
font-size:14px;
}
</style>

</head>

<body>

<div class="container">

<h1>📊 Sales Analytics</h1>

<div class="cards">

<div class="card">
<h3>Total Revenue</h3>
<h2>$25,000</h2>
</div>

<div class="card">
<h3>Total Profit</h3>
<h2>$9,200</h2>
</div>

<div class="card">
<h3>Expenses</h3>
<h2>$4,500</h2>
</div>

<div class="card">
<h3>Customers</h3>
<h2>520</h2>
</div>

</div>

<div class="chart">

<h2>Monthly Sales</h2>

<div class="bar">

<div class="column" style="height:80px;">Jan</div>

<div class="column" style="height:130px;">Feb</div>

<div class="column" style="height:170px;">Mar</div>

<div class="column" style="height:220px;">Apr</div>

<div class="column" style="height:260px;">May</div>

<div class="column" style="height:290px;">Jun</div>

</div>

</div>

</div>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Admin Panel | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#f3f4f6;
display:flex;
}

.sidebar{
width:240px;
height:100vh;
background:#111827;
color:white;
padding:20px;
position:fixed;
}

.sidebar h2{
text-align:center;
margin-bottom:30px;
}

.sidebar a{
display:block;
padding:12px;
margin:8px 0;
text-decoration:none;
color:white;
border-radius:8px;
transition:.3s;
}

.sidebar a:hover{
background:#2563eb;
}

.main{
margin-left:240px;
padding:30px;
width:100%;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
margin-bottom:30px;
}

.card{
background:white;
padding:20px;
border-radius:12px;
box-shadow
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Settings | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#f4f7fc;
padding:30px;
}

.container{
max-width:700px;
margin:auto;
background:#fff;
padding:30px;
border-radius:15px;
box-shadow:0 8px 20px rgba(0,0,0,.1);
}

h1{
text-align:center;
margin-bottom:25px;
color:#2563eb;
}

.setting{
display:flex;
justify-content:space-between;
align-items:center;
padding:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Profile | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#eef2f7;
padding:30px;
}

.container{
max-width:900px;
margin:auto;
background:#fff;
border-radius:15px;
padding:30px;
box-shadow:0 10px 25px rgba(0,0,0,.1);
}

.profile{
display:flex;
align-items:center;
gap:25px;
flex-wrap:wrap;
}

.profile img{
width:140px;
height:140px;
border-radius:50%;
border:5px solid #2563eb;
object-fit:cover;
}

.info{
flex:1;
}

.info h2{
color:#2563eb;
margin-bottom:10px;
}

.info p{
margin:8px 0;
color:#555;
}

.verify{
display:inline-block;
background
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Notifications | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#eef2f7;
padding:30px;
}

.container{
max-width:900px;
margin:auto;
}

h1{
color:#2563eb;
margin-bottom:20px;
}

.notification{
background:white;
padding:20px;
margin-bottom:15px;
border-left:6px solid #2563eb;
border-radius:10px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
transition:.3s;
}

.notification:hover{
transform:translateX(8px);
}

.time{
font-size:13px;
color:gray;
margin-top:10px;
}

.success{
border-left-color:#
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Invoice | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#eef2f7;
padding:30px;
}

.invoice{
max-width:900px;
margin:auto;
background:white;
padding:30px;
border-radius:15px;
box-shadow:0 5px 20px rgba(0,0,0,.1);
}

.header{
display:flex;
justify-content:space-between;
align-items:center;
margin-bottom:30px;
flex-wrap:wrap;
}

.logo{
font-size:30px;
font-weight:bold;
color:#
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Reports | ShopFlow</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#eef3f8;
padding:30px;
}

.container{
max-width:1200px;
margin:auto;
}

h1{
color:#2563eb;
margin-bottom:20px;
}

.search{
width:100%;
padding:15px;
font-size:18px;
border-radius:10px;
border:1px solid #ccc;
margin-bottom:25px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
margin-bottom:30px;
}

.card{
background:white;
padding:20px;
border-radius:12px;
  
text
