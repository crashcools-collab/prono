[index.html](https://github.com/user-attachments/files/26759325/index.html)
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#070b14">
<title>PRO PREDICT ⚽</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
:root{--g:#00e5b0;--r:#ff4d6a;--y:#ffb830;--ok:#2ecc71;--bg:#070b14;--bg2:#0d1220;--card:#111827;--card2:#1a2236;--bd:#1f2d45;--t:#e8edf5;--t2:#8899b4;--t3:#5a6e8a}
body{font-family:'Inter',sans-serif;background:var(--bg);color:var(--t);min-height:100vh;padding-bottom:70px}
::-webkit-scrollbar{display:none}
header{position:sticky;top:0;z-index:200;background:rgba(7,11,20,.97);border-bottom:1px solid var(--bd);display:flex;align-items:center;padding:0 1rem;height:56px;gap:.75rem}
.logo{width:36px;height:36px;background:linear-gradient(135deg,#00e5b0,#00b38a);border-radius:9px;display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0}
.brand-txt{flex:1}.brand-txt h1{font-size:.95rem;font-weight:900;background:linear-gradient(90deg,#fff 55%,#00e5b0);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.brand-txt p{font-size:.62rem;color:var(--t3)}
.hdr-r{display:flex;align-items:center;gap:.5rem;flex-shrink:0}
.dot{width:8px;height:8px;border-radius:50%;background:var(--y);animation:blink 2s infinite}
.dot.ok{background:var(--ok)}.dot.err{background:var(--r);animation:none}
@keyframes blink{0%,100%{opacity:1}50%{opacity:.3}}
.tlbl{font-size:.65rem;color:var(--t3);font-family:monospace}
.ticker{background:var(--bg2);border-bottom:1px solid var(--bd);overflow:hidden;height:30px;display:flex;align-items:center}
.tt{display:flex;gap:2rem;animation:slide 30s linear infinite;width:max-content;padding:0 1rem;white-space:nowrap}
@keyframes slide{from{transform:translateX(0)}to{transform:translateX(-50%)}}
.tk{font-size:.7rem;color:var(--t2);display:flex;align-items:center;gap:.3rem}
.tk.live{color:var(--r);font-weight:700}
.tdot{width:6px;height:6px;border-radius:50%;background:var(--r);animation:blink 1s infinite}
.page{display:none;padding:.8rem}.page.on{display:block}
.pgtitle{font-size:.7rem;font-weight:800;text-transform:uppercase;letter-spacing:.5px;color:var(--t3);margin-bottom:.8rem;padding-bottom:.4rem;border-bottom:1px solid var(--bd)}
.srch{position:relative;margin-bottom:.8rem}
.srch input{width:100%;background:var(--card);border:1px solid var(--bd);color:var(--t);padding:.55rem .8rem .55rem 2rem;border-radius:9px;font-size:.8rem;outline:none}
.srch input:focus{border-color:var(--g)}
.srch span{position:absolute;left:.65rem;top:50%;transform:translateY(-50%);font-size:.85rem}
