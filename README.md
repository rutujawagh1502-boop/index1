<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Doctor Booking</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}
body{background:#EFF6FF;color:#1E293B}
.app{max-width:480px;margin:auto;min-height:100vh;background:#fff;padding:20px}
header{margin-bottom:20px}
h1{font-size:26px} h1 span{color:#2563EB}
p{color:#64748B;font-size:14px}
.search{width:100%;padding:14px;border:2px solid #E2E8F0;border-radius:16px;margin:16px 0;outline:none}
.search:focus{border-color:#2563EB}
.screen{display:none;animation:fade .3s ease}
.screen.active{display:block}
@keyframes fade{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
.card{background:#fff;border:1px solid #E2E8F0;border-radius:20px;padding:16px;margin-bottom:14px;box-shadow:0 8px 24px rgba(37,99,235,.08);display:flex;gap:14px;align-items:center}
.avatar{width:60px;height:60px;border-radius:50%;background:#DBEAFE;color:#2563EB;display:flex;align-items:center;justify-content:center;font-size:28px;flex-shrink:0}
.card h3{font-size:16px}
.btn{background:#2563EB;color:#fff;border:none;padding:12px 18px;border-radius:14px;cursor:pointer;font-weight:600;transition:.2s}
.btn:hover{transform:scale(1.03);background:#1D4ED8}
.btn-full{width:100%;padding:15px;margin-top:16px}
.back{background:none;border:none;color:#2563EB;font-weight:600;cursor:pointer;margin-bottom:16px}
.slots{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px;margin:16px 0}
.slot{padding:12px;border:2px solid #E2E8F0;background:#fff;border-radius:14px;cursor:pointer}
.slot.selected{background:#2563EB;color:#fff;border-color:#2563EB}
input{width:100%;padding:14px;border:2px solid #E2E8F0;border-radius:14px;margin:8px 0 4px;outline:none}
input:focus{border-color:#2563EB}
.error{color:#DC2626;font-size:12px;min-height:16px}
.success{text-align:center;padding-top:40px}
.tick{width:90px;height:90px;background:#DCFCE7;color:#16A34A;font-size:48px;border-radius:50%;display:flex;align-items:center;justify-content:center;margin:auto}
.summary{background:#EFF6FF;padding:18px;border-radius:18px;text-align:left;margin:20px 0;line-height:1.8}
</style>
</head>
<body>
<div class="app">
<header><h1>Book a <span>Doctor</span></h1><p>Best doctors, easy booking</p></header>

<!-- Screen 1 -->
<div id="screen1" class="screen active">
<input class="search" id="search" placeholder="Search doctor or speciality...">
<div id="doctorList"></div>
<p id="noResult" style="display:none;text-align:center">No doctor found</p>
</div>

<!-- Screen 2 -->
<div id="screen2" class="screen">
<button class="back" onclick="showScreen(1)">← Back</button>
<div class="card"><div class="avatar">👨‍⚕️</div><div><h3 id="selName"></h3><p id="selSpec"></p></div></div>
<h3>Select Time Slot</h3>
<div class="slots" id="slots"></div>
<p class="error" id="slotError"></p>

<label>Your Name</label>
<input id="name" placeholder="Enter full name">
<p class="error" id="nameError"></p>

<label>Phone Number</label>
<input id="phone" placeholder="Enter 10 digit number" maxlength="10">
<p class="error" id="phoneError"></p>

<button class="btn btn-full" onclick="confirmBooking()">Confirm Booking</button>
</div>

<!-- Screen 3 -->
<div id="screen3" class="screen success">
<div class="tick">✓</div>
<h2 style="margin-top:16px">Booking Confirmed!</h2>
<p>We will call you shortly</p>
<div class="summary" id="summary"></div>
<button class="btn btn-full" onclick="showScreen(1)">Book Another Doctor</button>
</div>
</div>

<script>
const doctors=[
{name:"Dr. Aarav Sharma",spec:"Cardiologist",fee:"₹800",rating:"⭐ 4.9"},
{name:"Dr. Priya Patel",spec:"Dentist",fee:"₹500",rating:"⭐ 4.8"},
{name:"Dr. Rohan Mehta",spec:"Dermatologist",fee:"₹600",rating:"⭐ 4.7"},
{name:"Dr. Sneha Kulkarni",spec:"Pediatrician",fee:"₹700",rating:"⭐ 5.0"}
];
const times=["10:00 AM","11:00 AM","12:00 PM","2:00 PM","4:00 PM","6:00 PM"];
let selectedDoctor=null, selectedSlot="";

function showScreen(n){
document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
document.getElementById('screen'+n).classList.add('active');
window.scrollTo(0,0);
}

function renderDoctors(list){
const box=document.getElementById('doctorList');
box.innerHTML=list.map((d,i)=>`
<div class="card">
<div class="avatar">👨‍⚕️</div>
<div style="flex:1"><h3>${d.name}</h3><p>${d.spec} • ${d.rating}</p><p><b>${d.fee}</b></p></div>
<button class="btn" onclick="selectDoctor('${d.name}','${d.spec}')">Book</button>
</div>`).join('');
document.getElementById('noResult').style.display=list.length?'none':'block';
}
renderDoctors(doctors);

document.getElementById('search').addEventListener('input',e=>{
const q=e.target.value.toLowerCase();
renderDoctors(doctors.filter(d=>d.name.toLowerCase().includes(q)||d.spec.toLowerCase().includes(q)));
});

function selectDoctor(name,spec){
selectedDoctor={name,spec}; selectedSlot="";
document.getElementById('selName').innerText=name;
document.getElementById('selSpec').innerText=spec;
document.getElementById('slots').innerHTML=times.map(t=>`<button class="slot" onclick="selectSlot(this,'${t}')">${t}</button>`).join('');
showScreen(2);
}

function selectSlot(btn,time){
selectedSlot=time;
document.querySelectorAll('.slot').forEach(s=>s.classList.remove('selected'));
btn.classList.add('selected');
document.getElementById('slotError').innerText="";
}

function confirmBooking(){
const name=document.getElementById('name').value.trim();
const phone=document.getElementById('phone').value.trim();
let valid=true;

document.getElementById('slotError').innerText=selectedSlot?"":"Please select a time slot";
if(!selectedSlot) valid=false;

document.getElementById('nameError').innerText=name.length>=3?"":"Enter valid name (min 3 letters)";
if(name.length<3) valid=false;

document.getElementById('phoneError').innerText=/^[6-9]\d{9}$/.test(phone)?"":"Enter valid 10 digit phone number";
if(!/^[6-9]\d{9}$/.test(phone)) valid=false;

if(!valid) return;

document.getElementById('summary').innerHTML=
`<b>Patient:</b> ${name}<br><b>Doctor:</b> ${selectedDoctor.name}<br><b>Speciality:</b> ${selectedDoctor.spec}<br><b>Time:</b> ${selectedSlot}<br><b>Phone:</b> ${phone}`;
showScreen(3);
}
</script>
</body>
</html>
