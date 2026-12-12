
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#10233f">
<title>EarnHub | Earn. Complete. Get Rewarded.</title>
<style>
:root{
--navy:#10233f;
--blue:#203b5c;
--green:#16a36a;
--bg:#f3f6fa;
--white:#fff;
--text:#172338;
--muted:#758297;
--border:#e5eaf0;
}
*{box-sizing:border-box}
body{
margin:0;
background:var(--bg);
color:var(--text);
font-family:Arial,sans-serif;
}
header{
background:var(--navy);
color:white;
padding:24px 20px 27px;
border-radius:0 0 25px 25px;
}
.top{
display:flex;
justify-content:space-between;
align-items:center;
}
.logo{font-size:27px;font-weight:800}
.logo span{color:#40d69a}
.subtitle{color:#c6d5e5;margin-top:5px}
.profile-btn{
background:#294565;
color:white;
border:0;
padding:12px;
border-radius:12px;
font-size:18px;
}
.balance{
background:linear-gradient(130deg,#254667,#1a3452);
padding:20px;
border-radius:17px;
margin-top:24px;
border:1px solid #365575;
}
.balance-label{color:#c7d6e5;font-size:13px}
.amount{font-size:31px;font-weight:800;margin:9px 0}
.balance-bottom{
display:flex;
justify-content:space-between;
gap:10px;
font-size:12px;
color:#d0ddeb;
}
main{max-width:600px;margin:auto;padding:20px 16px 100px}
.demo{
background:#fff4d8;
color:#79550b;
padding:10px 12px;
border-radius:10px;
font-size:12px;
margin-bottom:20px;
}
.heading{
display:flex;
justify-content:space-between;
align-items:center;
margin:24px 0 13px;
}
.heading h2{font-size:18px;margin:0}
.heading small{color:var(--green)}
.quick{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:10px;
}
.quick button{
border:1px solid var(--border);
background:white;
border-radius:15px;
padding:15px 4px;
color:var(--navy);
font-weight:bold;
}
.quick span{display:block;font-size:23px;margin-bottom:7px}
.task{
background:white;
border:1px solid var(--border);
padding:16px;
border-radius:16px;
margin-bottom:12px;
}
.task-top{
display:flex;
justify-content:space-between;
gap:8px;
align-items:center;
}
.task h3{font-size:15px;margin:0}
.tag{
background:#e8f7ef;
color:#168456;
padding:5px 9px;
border-radius:20px;
font-size:10px;
font-weight:bold;
}
.task p{font-size:13px;color:var(--muted);line-height:1.5}
.task-bottom{
display:flex;
justify-content:space-between;
align-items:center;
}
.reward{font-weight:bold;color:var(--green)}
.primary{
background:var(--green);
color:white;
border:0;
border-radius:9px;
padding:11px 15px;
font-weight:bold;
}
.secondary{
background:#edf3f8;
color:var(--navy);
border:0;
border-radius:9px;
padding:10px 14px;
font-weight:bold;
}
.view{display:none}
.view.active{display:block}
.panel{
background:white;
border:1px solid var(--border);
border-radius:16px;
padding:17px;
margin:12px 0;
}
.panel h3{margin-top:0}
.stat-grid{
display:grid;
grid-template-columns:1fr 1fr;
gap:10px;
}
.stat{
background:#f5f8fb;
padding:13px;
border-radius:12px;
}
.stat small{color:var(--muted)}
.stat strong{display:block;margin-top:7px}
input,select{
width:100%;
padding:13px;
border:1px solid var(--border);
border-radius:9px;
margin:7px 0 15px;
background:white;
font-size:14px;
}
label{font-size:12px;font-weight:bold;color:var(--muted)}
nav{
position:fixed;
bottom:0;
left:0;
width:100%;
background:white;
border-top:1px solid var(--border);
display:flex;
justify-content:space-around;
padding:10px 2px;
z-index:10;
}
nav button{
border:0;
background:none;
color:#8995a6;
font-size:11px;
font-weight:bold;
}
nav button.active{color:var(--green)}
nav span{display:block;font-size:19px;margin-bottom:4px}
.empty-note{color:var(--muted);font-size:13px}
</style>
</head>
<body>

<header>
<div class="top">
<div>
<div class="logo">Earn<span>Hub</span></div>
<div class="subtitle">Earn. Complete. Get Rewarded.</div>
</div>
<button class="profile-btn" onclick="show('profile')">👤</button>
</div>

<div class="balance">
<div class="balance-label">Available demo balance</div>
<div class="amount">₦12,500.00</div>
<div class="balance-bottom">
<span>Pending: ₦2,000</span>
<span>Lifetime: ₦18,500</span>
</div>
</div>
</header>

<main>

<section id="home" class="view active">
<div class="demo">DEMO ACCOUNT — All displayed balances and rewards are illustrative, not withdrawable.</div>

<h2>Welcome to EarnHub!</h2>
<p class="empty-note">Discover opportunities and build your earnings.</p>

<div class="heading"><h2>Quick actions</h2></div>
<div class="quick">
<button onclick="show('tasks')"><span>📋</span>Tasks</button>
<button onclick="show('wallet')"><span>💳</span>Wallet</button>
<button onclick="show('refer')"><span>👥</span>Refer</button>
</div>

<div class="heading">
<h2>Recommended tasks</h2>
<small onclick="show('tasks')">View all →</small>
</div>
<div id="recommended"></div>
</section>

<section id="tasks" class="view">
<div class="heading"><h2>Explore earning tasks</h2></div>
<p class="empty-note">Choose an opportunity that matches your skills.</p>
<div id="tasklist"></div>
</section>

<section id="wallet" class="view">
<div class="heading"><h2>My Wallet</h2></div>
<div class="panel">
<p class="empty-note">Available demo balance</p>
<div class="amount" style="color:#10233f">₦12,500.00</div>
<div class="stat-grid">
<div class="stat"><small>Pending rewards</small><strong>₦2,000</strong></div>
<div class="stat"><small>Lifetime earnings</small><strong>₦18,500</strong></div>
</div>
</div>
<div class="panel">
<h3>Withdrawal methods</h3>
<label>Payment method</label>
<select><option>Bank transfer</option><option>Mobile money</option></select>
<label>Country</label>
<input placeholder="Enter your country">
<label>Account holder</label>
<input placeholder="Account holder name">
<label>Account details</label>
<input placeholder="Demo only — do not enter real details">
<button class="primary" onclick="alert('Demo only. Payment services are not connected.')">Request withdrawal</button>
</div>
</section>

<section id="refer" class="view">
<div class="heading"><h2>Referral centre</h2></div>
<div class="panel">
<p class="empty-note">Your referral code</p>
<h2>EARN-ALEX</h2>
<button class="primary" onclick="copyCode()">Copy referral code</button>
</div>
<div class="panel">
<h3>Invite and grow</h3>
<p class="empty-note">Invite genuine users. Referral rewards will only be issued when qualifying activities have been verified.</p>
</div>
</section>

<section id="profile" class="view">
<div class="heading"><h2>My profile</h2></div>
<div class="panel">
<h3>Account information</h3>
<label>Full name</label>
<input placeholder="Your full name">
<label>Email address</label>
<input type="email" placeholder="Your email address">
<label>Country</label>
<select>
<option>Select country</option>
<option>Nigeria</option>
<option>Ghana</option>
<option>Kenya</option>
<option>United Kingdom</option>
<option>United States</option>
<option>Other</option>
</select>
<label>Preferred currency</label>
<select>
<option>NGN</option>
<option>USD</option>
<option>GBP</option>
<option>GHS</option>
<option>KES</option>
</select>
<button class="primary" onclick="alert('Demo profile. Account saving is not connected yet.')">Save profile (demo)</button>
</div>
</section>

</main>

<nav>
<button class="active" data-page="home" onclick="show('home')"><span>⌂</span>Home</button>
<button data-page="tasks" onclick="show('tasks')"><span>▤</span>Tasks</button>
<button data-page="wallet" onclick="show('wallet')"><span>▣</span>Wallet</button>
<button data-page="refer" onclick="show('refer')"><span>♧</span>Refer</button>
<button data-page="profile" onclick="show('profile')"><span>◉</span>Profile</button>
</nav>

<script>
const tasks=[
["Paid survey","Answer market research questions.","₦500","SURVEY"],
["Website testing","Test websites and provide feedback.","₦1,000","TESTING"],
["Micro jobs","Complete simple online assignments.","₦750","MICRO JOB"],
["Sponsored activity","Participate in approved promotions.","₦300","SPONSORED"],
["Freelance assignment","Complete a short transcription task.","₦1,500","FREELANCE"]
];

function taskCard(t){
return `<div class="task">
<div class="task-top">
<h3>${t[0]}</h3>
<span class="tag">${t[3]}</span>
</div>
<p>${t[1]}</p>
<div class="task-bottom">
<span class="reward">${t[2]} sample</span>
<button class="secondary" onclick="alert('Demo task only. No real task submission or payment is connected.')">View task</button>
</div>
</div>`;
}

document.getElementById("tasklist").innerHTML=tasks.map(taskCard).join("");
document.getElementById("recommended").innerHTML=tasks.slice(0,2).map(taskCard).join("");

function show(id){
document.querySelectorAll(".view").forEach(s=>s.classList.remove("active"));
document.getElementById(id).classList.add("active");
document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===id));
window.scrollTo(0,0);
}

function copyCode(){
if(navigator.clipboard){
navigator.clipboard.writeText("EARN-ALEX")
.then(()=>alert("Referral code copied!"))
.catch(()=>alert("Referral code: EARN-ALEX"));
}else{
alert("Referral code: EARN-ALEX");
}
}
</script>
</body>
</html>
