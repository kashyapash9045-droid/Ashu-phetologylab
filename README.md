# Ashu-phetologylab
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Aashu Phenology Lab</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{
margin:0;
font-family:Arial, sans-serif;
background:linear-gradient(135deg,#e3f2fd,#e8f5e9);
}
header{
background:linear-gradient(90deg,#1565c0,#2e7d32);
color:white;
padding:20px;
text-align:center;
}
header h1{margin:0;font-size:26px;}
header p{margin:5px 0;}
.container{
max-width:420px;
margin:20px auto;
background:white;
padding:20px;
border-radius:12px;
box-shadow:0 10px 20px rgba(0,0,0,0.2);
}
input,select,button{
width:100%;
padding:12px;
margin-top:10px;
border-radius:6px;
border:1px solid #ccc;
font-size:14px;
}
button{
background:#1565c0;
color:white;
border:none;
font-size:16px;
cursor:pointer;
}
button:hover{
background:#0d47a1;
}
footer{
text-align:center;
font-size:13px;
color:#555;
margin:20px;
}
</style>
</head>
<body>
<header>
<h1>Aashu Phenology Lab</h1>
<p>📞 9045478330 | Home Sample Collection Available</p>
</header>

<div class="container">
<h3 style="text-align:center;color:#2e7d32;">Online Test Booking</h3>
<input id="name" placeholder="Patient Name">
<input id="mobile" placeholder="Mobile Number">
<input id="address" placeholder="Home Address">
<select id="test">
<option>Select Test</option>
<option>CBC</option>
<option>Hemoglobin</option>
<option>ESR</option>
<option>Blood Sugar (Fasting)</option>
<option>Blood Sugar (PP)</option>
<option>HbA1c</option>
<option>LFT</option>
<option>KFT</option>
<option>Lipid Profile</option>
<option>Thyroid (T3 T4 TSH)</option>
<option>Urine Routine</option>
<option>Widal</option>
<option>CRP</option>
<option>HBsAg</option>
<option>Malaria</option>
<option>Dengue</option>
<option>Other Tests</option>
</select>
<input type="date" id="date">
<input type="time" id="time">
<button onclick="sendWhatsApp()">Book Test & Send WhatsApp</button>
</div>

<footer>
AI Powered Lab Website © Aashu Phenology Lab
</footer>

<script>
function sendWhatsApp(){
let name=document.getElementById("name").value;
let mobile=document.getElementById("mobile").value;
let address=document.getElementById("address").value;
let test=document.getElementById("test").value;
let date=document.getElementById("date").value;
let time=document.getElementById("time").value;

let msg=`New Test Booking 🧪%0A
Lab: Aashu Phenology Lab%0A
Patient Name: ${name}%0A
Mobile: ${mobile}%0A
Test: ${test}%0A
Collection: Home Sample%0A
Address: ${address}%0A
Date: ${date}%0A
Time: ${time}`;

window.open("https://wa.me/919045478330?text="+msg,"_blank");
}
</script>
</body>
</html>
