<!DOCTYPE html>  
<html>  
<head>  
<title>For My Chinnuu 🫀</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<style>  
body {  
    margin: 0;  
    padding: 0;  
    background: linear-gradient(135deg,#ff9a9e,#fad0c4);  
    display:flex;  
    justify-content:center;  
    align-items:center;  
    height:100vh;  
    font-family:'Segoe UI',sans-serif;  
    overflow:hidden;  
    text-align:center;  
}  
  
/* Floating Hearts */  
.heart {  
    position:absolute;  
    color:red;  
    font-size:20px;  
    animation: float 6s linear infinite;  
}  
@keyframes float {  
    0% {transform: translateY(100vh); opacity:1;}  
    100% {transform: translateY(-10vh); opacity:0;}  
}  
  
/* Gift */  
.gift {  
    font-size:120px;  
    cursor:pointer;  
    animation:bounce 1.5s infinite;  
}  
@keyframes bounce {  
    0%,100%{transform:translateY(0);}  
    50%{transform:translateY(-20px);}  
}  
  
.box {  
    display:none;  
    background:white;  
    padding:25px;  
    border-radius:20px;  
    width:90%;  
    max-width:500px;  
    box-shadow:0 15px 40px rgba(0,0,0,0.3);  
    animation:fadeIn 1.5s ease forwards;  
}  
@keyframes fadeIn {  
    from{opacity:0; transform:scale(0.8);}  
    to{opacity:1; transform:scale(1);}  
}  
  
.name {  
    font-size:28px;  
    font-weight:bold;  
    color:#ff1e56;  
    text-shadow:0 0 20px #ff4d6d;  
}  
  
.countdown {  
    margin-top:10px;  
    font-size:18px;  
}  
  
input, button {  
    padding:8px;  
    margin-top:10px;  
    border-radius:8px;  
    border:none;  
}  
button {  
    background:#ff4d6d;  
    color:white;  
    cursor:pointer;  
}  
</style>  
</head>  
<body>  
  
<!-- PASSWORD SCREEN -->  
<div id="lock">  
    <h2>Enter Password 💌</h2>  
    <input type="password" id="pass" placeholder="Enter special word">  
    <br>  
    <button onclick="checkPass()">Open Gift 🎁</button>  
</div>  
  
<!-- GIFT -->  
<div class="gift" id="gift" onclick="openGift()" style="display:none;">🎁</div>  
  
<!-- MESSAGE BOX -->  
<div class="box" id="messageBox">  
    <div class="name">Chinnuu 🫀🌏🫂😘</div>  
    <h3>Advance Happy Birthday 💖</h3>  
    <p id="typing"></p>  
    <div class="countdown" id="countdown"></div>  
    <button onclick="playMusic()">Play Our Song 🎵</button>  
</div>  
  
<!-- MUSIC -->  
<iframe id="musicFrame" width="0" height="0"  
src="https://www.youtube.com/embed/YOUR_VIDEO_ID?autoplay=1&loop=1"  
frameborder="0" allow="autoplay"></iframe>  
  
<script>  
  
/* PASSWORD */  
function checkPass(){  
    if(document.getElementById("pass").value === "chinnuu"){  
        document.getElementById("lock").style.display="none";  
        document.getElementById("gift").style.display="block";  
    } else {  
        alert("Wrong password 😜 Try again");  
    }  
}  
  
/* OPEN GIFT */  
function openGift(){  
    document.getElementById("gift").style.display="none";  
    document.getElementById("messageBox").style.display="block";  
    typeMessage();  
}  
  
/* TYPING EFFECT */  
var text = "Advance happy birthday chinnu😘 nan golduu🥰, nan diamonduuu💎, nan princess👸, nan heart🫀, nan world🌏, my everything. You r the best thing happened to me in life which I never wished and excepted that I deserve u. Thank you so so so muchhh for everything chinnuuuu 💖 Love uuuuuu lotsssss chinnuuuuu😘😘🫀🥰🥰😘🫂🤗🤗🤗🫂🫂";  
var i=0;  
function typeMessage(){  
    if(i<text.length){  
        document.getElementById("typing").innerHTML += text.charAt(i);  
        i++;  
        setTimeout(typeMessage,40);  
    }  
}  
  
/* COUNTDOWN */  
var birthday = new Date("March 28, 2026 00:00:00").getTime();  
setInterval(function(){  
    var now=new Date().getTime();  
    var d=birthday-now;  
    var days=Math.floor(d/(1000*60*60*24));  
    var hours=Math.floor((d%(1000*60*60*24))/(1000*60*60));  
    var minutes=Math.floor((d%(1000*60*60))/(1000*60));  
    var seconds=Math.floor((d%(1000*60))/1000);  
    if(d>0){  
        document.getElementById("countdown").innerHTML=  
        "Countdown: "+days+"d "+hours+"h "+minutes+"m "+seconds+"s";  
    } else {  
        document.getElementById("countdown").innerHTML="🎉 Happy Birthday My Love 🎉";  
    }  
},1000);  
  
/* FLOATING HEARTS */  
setInterval(function(){  
    var heart=document.createElement("div");  
    heart.className="heart";  
    heart.innerHTML="❤️";  
    heart.style.left=Math.random()*100+"vw";  
    heart.style.fontSize=(Math.random()*20+10)+"px";  
    document.body.appendChild(heart);  
    setTimeout(()=>{heart.remove();},6000);  
},300);  
  
/* MUSIC */  
function playMusic(){  
    document.getElementById("musicFrame").style.width="300px";  
    document.getElementById("musicFrame").style.height="200px";  
}  
  
</script>  
</body>  
</html>  
