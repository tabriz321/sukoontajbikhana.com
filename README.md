from pathlib import Path
import zipfile, shutil

base = Path("/mnt/data/sukoon_tajbikhana_website")
assets = base / "assets"
assets.mkdir(parents=True, exist_ok=True)
shutil.copy2("/mnt/data/1000087555.png", assets / "banner.png")
shutil.copy2("/mnt/data/1000087556.jpg", assets / "profile.jpg")

html = r'''<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#073b2b">
<meta name="description" content="সুকুন তাজবীখানা, টাঙ্গাইল শাখা — যোগাযোগ, সেবা ও রোগীর তথ্য পাঠানোর নিয়ম।">
<title>সুকুন তাজবীখানা | টাঙ্গাইল শাখা</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&family=Noto+Serif+Bengali:wght@500;600;700&display=swap" rel="stylesheet">
<style>
:root{--g:#073b2b;--g2:#0d563d;--gold:#e6bd54;--cream:#fffaf0;--ink:#21332b;--muted:#637269}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--cream);color:var(--ink);font-family:"Hind Siliguri",sans-serif;line-height:1.7}a{color:inherit;text-decoration:none}
.wrap{width:min(1120px,92%);margin:auto}.top{background:#052c20;color:#f7e7b4;padding:7px 0;font-size:14px}.top .wrap{display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap}
header{background:#073b2bf5;color:white;position:sticky;top:0;z-index:5;border-bottom:1px solid #ffffff25}nav{min-height:70px;display:flex;align-items:center;justify-content:space-between;gap:16px}.brand{font-weight:700;font-size:22px;color:#ffe08a}.brand span{color:white}.links{display:flex;gap:22px}.links a:hover{color:var(--gold)}.menu{display:none;background:transparent;border:1px solid #ffffff66;color:white;padding:7px 12px;border-radius:8px;font:inherit}
.hero{background:linear-gradient(120deg,#062c20,#0d563d);padding:26px 0 36px}.banner{display:block;width:100%;height:auto;border-radius:18px;border:2px solid #d7ad45;box-shadow:0 15px 40px #001c13aa}
section{padding:66px 0}.head{text-align:center;max-width:720px;margin:0 auto 34px}.head small{color:#9a7426;font-weight:700;letter-spacing:1px}.head h2{font:700 clamp(28px,4vw,40px)/1.3 "Noto Serif Bengali",serif;color:var(--g);margin:8px 0}.head p{color:var(--muted);margin:0}
.about{display:grid;grid-template-columns:260px 1fr;gap:30px;align-items:center}.portrait{width:100%;border-radius:18px;border:4px solid var(--gold);box-shadow:0 10px 28px #193d2b20}.bio{background:white;padding:26px;border:1px solid #eee2c6;border-radius:16px}.bio h3{color:var(--g);font-size:24px;margin:0 0 8px}.bio p{margin:5px 0}.credentials{color:#70551c;font-weight:600}
.services{background:#f3efdf}.cards{display:grid;grid-template-columns:repeat(2,1fr);gap:15px}.card{background:white;padding:20px 22px;border:1px solid #e9dfc8;border-radius:14px}.card h3{color:var(--g);margin:0 0 6px;font-size:19px}.card p{margin:0;color:#56665d}
.warning{background:#fff1d4;border-left:4px solid #c18b22;padding:15px 18px;border-radius:8px;margin-top:22px;color:#5b4b2c}
.inquiry{background:#fff}.formbox{max-width:800px;margin:auto;background:white;border:1px solid #eadfca;border-radius:18px;padding:clamp(18px,4vw,34px);box-shadow:0 12px 35px #183d2810}
.formgrid{display:grid;grid-template-columns:1fr 1fr;gap:14px}.field{display:flex;flex-direction:column;gap:5px}.field.full{grid-column:1/-1}.field label{font-weight:600;color:#284b3b}.field input,.field textarea,.field select{width:100%;padding:11px 12px;border:1px solid #cbd5ca;border-radius:9px;font:inherit;background:#fffefa;color:var(--ink)}.field textarea{min-height:88px;resize:vertical}.subhead{grid-column:1/-1;border-bottom:1px solid #e9dfca;padding:10px 0 5px;color:#8a6925;font-weight:700}.send{border:0;border-radius:30px;padding:12px 24px;background:#128c50;color:white;font:600 17px "Hind Siliguri";cursor:pointer;margin-top:18px}.send:hover{background:#08713e}.smallnote{font-size:14px;color:var(--muted);margin:8px 0 0}
.contact{background:var(--g);color:white}.contact .head h2{color:white}.contact .head p{color:#d5e4d9}.contactbox{max-width:760px;margin:auto;display:grid;grid-template-columns:1fr 1fr;gap:16px}.contactitem{padding:22px;border:1px solid #ffffff35;border-radius:14px;background:#ffffff0b}.contactitem h3{color:var(--gold);margin:0 0 8px}.wa{display:inline-block;background:#159b58;color:white;padding:10px 20px;border-radius:25px;font-weight:700;margin-top:8px}
footer{background:#04281d;color:#d5e1d8;text-align:center;padding:18px;font-size:14px}
@media(max-width:720px){.links{display:none;position:absolute;top:70px;left:0;right:0;background:var(--g);padding:16px 5%;flex-direction:column;gap:10px}.links.open{display:flex}.menu{display:block}.about{grid-template-columns:1fr;text-align:center}.portrait{max-width:260px;margin:auto}.cards,.formgrid,.contactbox{grid-template-columns:1fr}.field.full,.subhead{grid-column:auto}.top .wrap{justify-content:center;text-align:center}}
</style></head>
<body>
<div class="top"><div class="wrap"><span>সুকুন তাজবীখানা • টাঙ্গাইল শাখা</span><span>সুরীর চালা (টাওয়ার মার্কেট), সখিপুর, টাঙ্গাইল</span></div></div>
<header><nav class="wrap"><a class="brand" href="#home">۞ <span>সুকুন তাজবীখানা</span></a><button class="menu" id="menu">☰ মেনু</button><div class="links" id="links"><a href="#home">হোম</a><a href="#about">পরিচিতি</a><a href="#services">সেবাসমূহ</a><a href="#form">তথ্য পাঠান</a><a href="#contact">যোগাযোগ</a></div></nav></header>
<main>
<section class="hero" id="home"><div class="wrap"><img class="banner" src="assets/banner.png" alt="সুকুন তাজবীখানা টাঙ্গাইল শাখার পরিচিতি ব্যানার"></div></section>
<section id="about"><div class="wrap"><div class="head"><small>আমাদের পরিচিতি</small><h2>আপনাদের সেবায় সর্বদা নিয়োজিত</h2></div>
<div class="about"><img class="portrait" src="assets/profile.jpg" alt="সুকুন তাজবীখানার পরিচিতি ছবি"><div class="bio"><h3>ডাঃ সুফী সৈয়দ শামছ উদ্দীন তাব্রীজ আল কাদেরী</h3><p>আধ্যাত্মিক গবেষক ও ডিপ্লোমা চিকিৎসক</p><p>🎓 গ্রান্ড মাস্টার মোতাব্বির</p><p class="credentials">মা ও শিশু স্বাস্থ্য (এম.সি.এইচ), (ডি.এম.পি.এ), (ডি.এম.এফ) — ঢাকা</p><p>📜 রেজিস্ট্রেশন নং: 96803805</p><p>সুকুন তাজবীখানা — টাঙ্গাইল শাখা</p></div></div></div></section>
<section class="services" id="services"><div class="wrap"><div class="head"><small>আমাদের কার্যক্রম</small><h2>বিশেষ সেবাসমূহ</h2><p>সেবা গ্রহণের আগে প্রয়োজনীয় তথ্য ও উপযুক্ত বিশেষজ্ঞের পরামর্শ নিশ্চিত করুন।</p></div>
<div class="cards">
<div class="card"><h3>চিকিৎসা-সংক্রান্ত পরামর্শ</h3><p>পুরাতন ব্যথা, পাইলস, ফিস্টুলা, বিভিন্ন ইনফেকশন, চর্মরোগ, নাকের পলিপাস, ব্রণ, মেছতা, নাক-কান-গলা, ডায়াবেটিস, কিডনি রোগ ও টিউমার বিষয়ে পরামর্শের অনুরোধ।</p></div>
<div class="card"><h3>নারী ও পুরুষের স্বাস্থ্য</h3><p>নারী ও পুরুষের ব্যক্তিগত স্বাস্থ্যসমস্যা এবং বন্ধ্যাত্ব বিষয়ে উপযুক্ত চিকিৎসকের পরামর্শ গ্রহণে দিকনির্দেশনা।</p></div>
<div class="card"><h3>শিশু স্বাস্থ্য</h3><p>শিশুর বিকাশ ও স্বাস্থ্যসংক্রান্ত উদ্বেগে অভিভাবকের সঙ্গে আলোচনা এবং প্রয়োজনমতো চিকিৎসকের কাছে যাওয়ার পরামর্শ।</p></div>
<div class="card"><h3>আধ্যাত্মিক পরামর্শ</h3><p>দোয়া, আমল, যিকির ও আধ্যাত্মিক/ধর্মীয় বিষয়ে আলোচনা ও পরামর্শ।</p></div>
<div class="card"><h3>পারিবারিক পরামর্শ</h3><p>পারিবারিক অশান্তি, দাম্পত্য ও সামাজিক সমস্যায় সহমর্মিতাপূর্ণ আলোচনা ও সাধারণ দিকনির্দেশনা।</p></div>
<div class="card"><h3>যোগাযোগের নিয়ম</h3><p>ফোন কল করবেন না। WhatsApp-এ মেসেজ বা ভয়েস মেসেজ দিয়ে অপেক্ষা করুন। উত্তর মেসেজের মাধ্যমে দেওয়া হবে, ইনশাআল্লাহ।</p></div>
</div><div class="warning"><strong>স্বাস্থ্য সতর্কতা:</strong> কোনো রোগের ১০০% নিরাময় বা স্থায়ী সমাধানের নিশ্চয়তা দেওয়া যায় না। এই ওয়েবসাইটের আধ্যাত্মিক আলোচনা চিকিৎসার বিকল্প নয়। শারীরিক বা মানসিক অসুস্থতায় নিবন্ধিত চিকিৎসকের পরামর্শ নিন; জরুরি অবস্থায় নিকটস্থ হাসপাতাল/জরুরি সেবায় যোগাযোগ করুন।</div></div></section>
<section class="inquiry" id="form"><div class="wrap"><div class="head"><small>WhatsApp-এ তথ্য পাঠান</small><h2>রোগী/সেবা গ্রহণকারীর তথ্য</h2><p>ফর্ম পূরণ করে পাঠালে আপনার তথ্য WhatsApp মেসেজ হিসেবে প্রস্তুত হবে।</p></div>
<form class="formbox" id="patientForm"><div class="formgrid">
<div class="subhead">সাধারণ তথ্য</div>
<div class="field"><label for="need">কি সেবা নিতে আসছেন</label><input id="need" placeholder="আপনার প্রয়োজন লিখুন"></div>
<div class="field"><label for="pname">রোগীর নাম (ছোট ডাকনাম)</label><input id="pname" required placeholder="নাম"></div>
<div class="field"><label for="age">রোগীর বয়স</label><input id="age" placeholder="বয়স"></div>
<div class="field"><label for="mother">রোগীর মায়ের নাম</label><input id="mother" placeholder="মায়ের নাম"></div>
<div class="field"><label for="father">রোগীর বাবার নাম</label><input id="father" placeholder="বাবার নাম"></div>
<div class="field"><label for="grandmother">রোগীর নানীর নাম</label><input id="grandmother" placeholder="নানীর নাম"></div>
<div class="subhead">বিবাহিত হলে পূরণ করুন</div>
<div class="field"><label for="spouse">জীবনসঙ্গীর নাম</label><input id="spouse" placeholder="জীবনসঙ্গীর নাম"></div>
<div class="field"><label for="spouseage">জীবনসঙ্গীর বয়স</label><input id="spouseage" placeholder="বয়স"></div>
<div class="field"><label for="spousemother">জীবনসঙ্গীর মায়ের নাম</label><input id="spousemother" placeholder="মায়ের নাম"></div>
<div class="subhead">ঠিকানা ও অতিরিক্ত তথ্য</div>
<div class="field full"><label for="address">বর্তমান ও স্থায়ী ঠিকানা</label><textarea id="address" placeholder="গ্রাম, ইউনিয়ন, থানা, জেলা"></textarea></div>
<div class="field full"><label for="details">সমস্যা/অতিরিক্ত তথ্য (ঐচ্ছিক)</label><textarea id="details" placeholder="যতটুকু জানাতে স্বাচ্ছন্দ্যবোধ করেন"></textarea></div>
</div><button class="send" type="submit">WhatsApp-এ মেসেজ পাঠান</button><p class="smallnote">★ কল দেওয়া নিষেধ। শুধু মেসেজ বা ভয়েস মেসেজের মাধ্যমে যোগাযোগ করুন। অপ্রয়োজনীয় সংবেদনশীল তথ্য পাঠাবেন না।</p></form></div></section>
<section class="contact" id="contact"><div class="wrap"><div class="head"><small>যোগাযোগ</small><h2>আমাদের ঠিকানা</h2><p>মেসেজ পাঠিয়ে উত্তরের জন্য অপেক্ষা করুন। ফোন কল করবেন না।</p></div>
<div class="contactbox"><div class="contactitem"><h3>কেন্দ্রের ঠিকানা</h3><p>গ্রাম: সুরীর চালা (টাওয়ার মার্কেট)</p><p>ইউনিয়ন: কাকড়াজান</p><p>থানা: সখিপুর, জেলা: টাঙ্গাইল</p><p>বিভাগ: ঢাকা, বাংলাদেশ</p></div><div class="contactitem"><h3>WhatsApp যোগাযোগ</h3><p>01734387270</p><a class="wa" href="https://wa.me/8801734387270" target="_blank" rel="noopener">WhatsApp মেসেজ করুন</a><p style="font-size:14px;color:#d5e4d9">কল নয় — মেসেজ/ভয়েস মেসেজ পাঠান।</p></div></div></div></section>
</main><footer>© <span id="year"></span> সুকুন তাজবীখানা — টাঙ্গাইল শাখা</footer>
<script>
document.getElementById('year').textContent=new Date().getFullYear();
const menu=document.getElementById('menu'),links=document.getElementById('links');
menu.addEventListener('click',()=>links.classList.toggle('open'));
links.querySelectorAll('a').forEach(a=>a.addEventListener('click',()=>links.classList.remove('open')));
document.getElementById('patientForm').addEventListener('submit',e=>{
 e.preventDefault();
 const fields=[['কি সেবা নিতে আসছেন','need'],['রোগীর নাম','pname'],['রোগীর বয়স','age'],['রোগীর মায়ের নাম','mother'],['রোগীর বাবার নাম','father'],['রোগীর নানীর নাম','grandmother'],['জীবনসঙ্গীর নাম','spouse'],['জীবনসঙ্গীর বয়স','spouseage'],['জীবনসঙ্গীর মায়ের নাম','spousemother'],['বর্তমান ও স্থায়ী ঠিকানা','address'],['অতিরিক্ত তথ্য','details']];
 let msg='আসসালামু আলাইকুম। সুকুন তাজবীখানায় যোগাযোগের জন্য তথ্য দিচ্ছি।%0A';
 fields.forEach(([label,id])=>{const v=document.getElementById(id).value.trim();if(v)msg+='%0A'+encodeURIComponent(label+'：'+v)});
 msg+='%0A%0Aঅনুগ্রহ করে মেসেজের মাধ্যমে উত্তর দেবেন।';
 window.open('https://wa.me/8801734387270?text='+msg,'_blank','noopener');
});
</script></body></html>'''
(base / "index.html").write_text(html, encoding="utf-8")
readme = """# সুকুন তাজবীখানা — টাঙ্গাইল শাখা

Responsive Bengali website. Includes supplied banner and portrait, service information, WhatsApp contact and a patient inquiry form that opens a pre-filled WhatsApp message.

## Preview
Open `index.html` in a browser. Keep the `assets` folder beside it.

## Publish with GitHub Pages
1. Upload `index.html` and the complete `assets/` folder to the repository root.
2. In GitHub, open Settings → Pages.
3. Select Deploy from a branch, branch `main`, folder `/ (root)`, then Save.

WhatsApp contact: 01734387270 (link uses international format +8801734387270).
Review names, qualifications, registration details, address, and all service descriptions before publishing. Medical content is worded as consultation/referral information and does not promise guaranteed cures.
"""
(base / "README.md").write_text(readme, encoding="utf-8")
zip_path=Path("/mnt/data/sukoon_tajbikhana_website_updated.zip")
with zipfile.ZipFile(zip_path,"w",zipfile.ZIP_DEFLATED) as z:
    for p in base.rglob("*"):
        if p.is_file(): z.write(p,arcname=str(p.relative_to(base.parent)))
print("Updated website:", base/"index.html")
print("ZIP:", zip_path, "size:", zip_path.stat().st_size)
