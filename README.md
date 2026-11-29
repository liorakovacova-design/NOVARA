<!doctype html>
<html lang="cs"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>NOVARA AI</title>
<style>
:root{color-scheme:dark;--bg:#07111f;--panel:#101e30;--line:#29415b;--text:#e1edf8;--blue:#91caff}
*{box-sizing:border-box}body{margin:0;padding:24px;background:radial-gradient(circle at 15% 0%,#183451,transparent 38%),var(--bg);color:var(--text);font:16px Arial,sans-serif}
main{max-width:760px;margin:30px auto}.brand{letter-spacing:4px;font-weight:bold;font-size:24px;color:var(--blue)}.tag{color:#9eb0c4;font-size:11px;letter-spacing:2px;margin-top:6px}
h1{font-size:clamp(28px,5vw,42px);margin:38px 0 8px}.muted{color:#aabbd0;line-height:1.6}.panel{margin-top:25px;padding:24px;border:1px solid var(--line);border-radius:20px;background:var(--panel)}
label{display:block;margin:16px 0 8px;font-size:13px}select,textarea{width:100%;padding:13px;border-radius:10px;border:1px solid var(--line);background:#091625;color:var(--text);font:inherit}textarea{min-height:130px;resize:vertical}
button{padding:13px 18px;border:0;border-radius:10px;background:linear-gradient(90deg,#91caff,#e0efff);color:#07111f;font-weight:bold;cursor:pointer;margin-top:16px;width:100%}
#result{white-space:pre-wrap;line-height:1.6;min-height:70px;padding:15px;background:#091625;border:1px solid var(--line);border-radius:10px;margin-top:8px}
small{display:block;color:#9eb0c4;line-height:1.5;margin-top:16px}.status{font-size:12px;color:#9eb0c4;margin-top:12px}
</style></head><body><main>
<div class="brand">NOVARA AI</div><div class="tag">INTELLIGENCE FOR A BETTER TOMORROW</div>
<h1>Váš obchodní pomocník.</h1><p class="muted">Připravte profesionální odpověď zákazníkovi.</p>
<section class="panel">
<label for="language">Jazyk odpovědi</label><select id="language"><option>Čeština</option><option>English</option><option>Deutsch</option><option>Français</option><option>Español</option><option>Polski</option><option>Slovenčina</option></select>
<label for="tone">Styl</label><select id="tone"><option value="professional">Profesionální</option><option value="friendly">Přátelský</option><option value="short">Krátký a věcný</option></select>
<label for="message">Zpráva zákazníka</label><textarea id="message" maxlength="3000" placeholder="Například: Kde je moje objednávka? Čekám už týden."></textarea>
<button id="send">Vytvořit odpověď</button>
<label>Návrh odpovědi</label><div id="result" aria-live="polite">Zde se zobrazí návrh odpovědi.</div>
<div class="status" id="status">Stav: připravená ukázková verze</div>
<small>Nevkládejte skutečná osobní, platební ani přihlašovací data. Aplikace nic zákazníkům sama neposílá. AI vyžaduje bezpečně nastavený serverový klíč.</small>
</section></main>
<script>
const $=id=>document.getElementById(id);
$('send').addEventListener('click',async()=>{
 const message=$('message').value.trim(); if(message.length<3){$('result').textContent='Nejdříve napište zprávu zákazníka.';return;}
 $('send').disabled=true;$('send').textContent='Pracuji…';$('result').textContent='Připravuji návrh…';
 try{
  const r=await fetch('/api/reply',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({message,language:$('language').value,tone:$('tone').value})});
  const data=await r.json();$('result').textContent=data.reply||data.error||'Nastala chyba.';
 }catch{$('result').textContent='Server není dostupný. Spusťte aplikaci podle README.';}
 finally{$('send').disabled=false;$('send').textContent='Vytvořit odpověď';}
});
fetch('/api/status').then(r=>r.json()).then(s=>$('status').textContent=s.aiConfigured?'Stav: AI server je nastaven':'Stav: AI zatím není připojena').catch(()=>{});
</script></body></html>

