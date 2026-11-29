
<!doctype html>
<html lang="cs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NOVARA AI</title>
<style>
*{box-sizing:border-box}
body{
margin:0;background:#07111f;color:#e1edf8;
font-family:Arial,sans-serif;padding:20px;
}
main{max-width:750px;margin:30px auto}
header{text-align:center;padding:25px}
.logo{font-size:34px;font-weight:bold;color:#91caff;letter-spacing:5px}
.tag{color:#9eb0c4;font-size:12px;margin-top:10px}
h1{text-align:center;font-size:30px}
.intro{text-align:center;color:#aabbd0;line-height:1.6}
.panel{
background:#101e30;border:1px solid #29415b;
border-radius:20px;padding:20px;margin-top:25px;
}
select,textarea{
width:100%;padding:14px;margin-top:10px;
border-radius:10px;border:1px solid #29415b;
background:#091625;color:white;font-size:16px;
}
textarea{min-height:110px;resize:vertical}
button{
width:100%;padding:15px;margin-top:15px;
border:0;border-radius:10px;
background:#91caff;color:#07111f;
font-size:16px;font-weight:bold;
}
#result{
white-space:pre-wrap;line-height:1.6;
background:#091625;border:1px solid #29415b;
border-radius:12px;padding:16px;margin-top:15px;
min-height:90px;
}
.status{text-align:center;color:#91caff;margin-top:15px;font-size:13px}
footer{text-align:center;color:#71869e;font-size:12px;margin-top:30px}
</style>
</head>
<body>
<main>
<header>
<div class="logo">NOVARA AI</div>
<div class="tag">INTELLIGENCE FOR A BETTER TOMORROW</div>
</header>

<h1>Váš chytrý AI pomocník</h1>
<p class="intro">
Povídej si s NOVARA AI. Ptej se, uč se,
překládej a objevuj nové možnosti.
</p>

<section class="panel">
<label>🌍 Vyber jazyk</label>
<select id="language">
<option>Čeština</option>
<option>English</option>
<option>Deutsch</option>
<option>Français</option>
<option>Español</option>
<option>Polski</option>
<option>Slovenčina</option>
<option>Italiano</option>
<option>Українська</option>
<option>العربية</option>
</select>

<label>💬 Tvoje zpráva</label>
<textarea id="message" placeholder="Napiš NOVARA AI, na co se chceš zeptat..."></textarea>

<button id="send">Odeslat zprávu</button>

<div id="result" aria-live="polite">
Ahoj! Jsem NOVARA AI. Jak ti mohu pomoci?
</div>

<div class="status" id="status">
NOVARA AI – ukázkový režim
</div>
</section>

<footer>© 2026 NOVARA AI | Your intelligent assistant</footer>
</main>

<script>
const message=document.getElementById("message");
const result=document.getElementById("result");
const button=document.getElementById("send");

button.addEventListener("click",async()=>{
const text=message.value.trim();

if(!text){
result.textContent="Nejdříve mi napiš zprávu.";
return;
}

button.disabled=true;
button.textContent="Pracuji...";
result.textContent="NOVARA AI připravuje odpověď...";

try{
const response=await fetch("/api/reply",{
method:"POST",
headers:{"Content-Type":"application/json"},
body:JSON.stringify({
message:text,
language:document.getElementById("language").value
})
});

if(!response.ok) throw new Error("Server není dostupný");

const data=await response.json();
result.textContent=data.reply||"Odpověď nebyla nalezena.";
}catch(error){
result.textContent="NOVARA AI zatím není připojena ke skutečné AI. Webová stránka funguje, ale potřebujeme ještě nastavit bezpečný AI server.";
}finally{
button.disabled=false;
button.textContent="Odeslat zprávu";
}
});
</script>
</body>
</html>
