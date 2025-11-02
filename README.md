<!doctype html>
<html lang="kk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Ұлмекен — Информатика сабағы (CMD)</title>
  <style>
    :root{
      --bg:#f6fbff;
      --card:#ffffff;
      --accent:#0b67d1;
      --text:#1b2b3a;
      --muted:#556;
      --radius:12px;
      --maxw:900px;
    }
    *{box-sizing:border-box}
    body{
      font-family:"Inter",system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif;
      margin:0;
      color:var(--text);
      background:var(--bg);
      line-height:1.55;
    }
    .site-header{
      background:linear-gradient(90deg,rgba(11,103,209,0.08),rgba(11,103,209,0.02));
      padding:20px 16px;
      border-bottom:1px solid rgba(0,0,0,0.04);
    }
    .brand{display:flex;align-items:center;gap:12px}
    .logo{
      width:56px;height:56px;border-radius:12px;background:var(--accent);color:white;
      display:flex;align-items:center;justify-content:center;font-weight:700;font-size:24px;
      box-shadow:0 6px 18px rgba(11,103,209,0.12);
    }
    .site-header h1{margin:0;font-size:1.25rem}
    .subtitle{margin:6px 0 0;color:var(--muted)}
    .container{max-width:var(--maxw);margin:22px auto;padding:0 16px}
    h2{color:var(--accent);margin-top:18px}
    .code{background:#0b1220;color:#e6f7ff;padding:12px;border-radius:10px;overflow:auto;
      font-family:ui-monospace,SFMono-Regular,Menlo,Monaco,"Roboto Mono",monospace;font-size:0.95rem}
    .btn{display:inline-block;padding:8px 14px;border-radius:10px;border:0;background:var(--accent);
      color:white;cursor:pointer;margin-top:10px}
    ol,ul{padding-left:18px}
    .site-footer{padding:18px;text-align:center;color:var(--muted);font-size:0.95rem;margin-top:30px}
  </style>
</head>
<body>
  <header class="site-header">
    <div class="brand">
      <div class="logo">Ұ</div>
      <h1>Ұлмекен</h1>
    </div>
    <p class="subtitle">Информатика — CMD (командалық жол) практикалық сабақ</p>
  </header>

  <main class="container">
    <section id="about">
      <h2>Сабақ туралы</h2>
      <p>Бұл сабақ Windows-та папкалар және файлдармен жұмыс жасауды үйретеді. Мәтіндер мен тапсырмалар жүктелген «1 сабақ.docx» файлына негізделген.</p>
    </section>

    <section id="commands">
      <h2>Негізгі командалар (қысқаша)</h2>
      <pre class="code" id="cmd-list">
// mkdir Папка — жаңа папка құру
// cd Папка — папкаға кіру, cd .. — алдыңғы папкаға шығу
// dir — ағымдағы папкадағы тізім
// echo мәтін > файл.txt — жаңа файлға мәтін жазу
// type файл.txt — файл ішін көру
// rename ескі.txt жаңа.txt — атауын өзгерту
// del файл.txt — файлды өшіру
// copy файл.txt C:\Мекен — көшірме жасау
// move файл.txt C:\Мекен — файлды жылжыту
// cls — экранды тазалау
// exit — CMD-тан шығу
      </pre>
      <button class="btn" data-copy="#cmd-list">Көшіру</button>
    </section>

    <section id="steps">
      <h2>Қадамдық нұсқаулық</h2>
      <ol>
        <li>Documents ішінде «Практика» деген папка жасаңыз.</li>
        <li>Оның ішінде «ОЖ» атты ішкі папка жасаңыз.</li>
        <li>echo командасымен info.txt файлын жасаңыз және мәтін жазып сақтаңыз.</li>
        <li>Файлдың атын os_info.txt деп өзгертіңіз (rename).</li>
        <li>Файлдың көшірмесін Desktop-қа copy көмегімен жасаңыз.</li>
        <li>Файлды Практика\ОЖ ішіне move арқылы жылжытыңыз.</li>
      </ol>
    </section>

    <section id="task">
      <h2>Практикалық тапсырма</h2>
      <p>Тапсырма: CMD командаларын қолданып жоғарыдағы қадамдарды орындаңыз. Тексеру: «Практика» ішінде тек «ОЖ» қалуы, «ОЖ» ішінде os_info.txt файл болуы және Desktop-та оның көшірмесі болу керек.</p>
    </section>

    <section id="help">
      <h2>Кеңестер</h2>
      <ul>
        <li>Егер жолда бос орын болса, тырнақша қойыңыз: "Менің файлдарым".</li>
        <li>«Access is denied» шықса — CMD-ті әкімші ретінде іске қосып көріңіз.</li>
      </ul>
    </section>
  </main>

  <footer class="site-footer">
    <p>Ұлмекен — Информатика сабағы · Материал: "1 сабақ.docx"</p>
  </footer>

  <script>
    document.addEventListener('click', function(e){
      const btn = e.target.closest('.btn');
      if(!btn) return;
      const selector = btn.getAttribute('data-copy');
      const el = document.querySelector(selector);
      if(!el) return alert('Код блогы табылмады.');
      const text = el.innerText;
      navigator.clipboard?.writeText(text).then(()=> {
        const old = btn.innerText;
        btn.innerText = 'Көшірілді ✓';
        setTimeout(()=> btn.innerText = old, 1400);
      }).catch(()=> {
        const ta = document.createElement('textarea');
        ta.value = text; document.body.appendChild(ta); ta.select();
        try{ document.execCommand('copy'); btn.innerText = 'Көшірілді ✓'; }
        catch{ alert('Қолмен көшіріңіз: Ctrl+C'); }
        ta.remove();
        setTimeout(()=> btn.innerText = 'Көшіру', 1400);
      });
    });
  </script>
</body>
</html>
