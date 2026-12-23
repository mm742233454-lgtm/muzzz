<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>حفظ الفيديو</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
<style>
  :root{--bg:#f2efe8;--ink:#1c1b19;--muted:#6d6a63;--accent:#2b3dd9;--line:#d8d3c7;--err:#b3261e}
  @media (prefers-color-scheme:dark){
    :root{--bg:#16161a;--ink:#f0eee8;--muted:#9a978f;--accent:#8c98ff;--line:#33333a;--err:#ff8a80}
  }
  *{box-sizing:border-box}
  body{margin:0;min-height:100dvh;background:var(--bg);color:var(--ink);
    font-family:"Cairo",system-ui,sans-serif;display:flex;align-items:center;justify-content:center;padding:24px}
  main{width:100%;max-width:440px}
  h1{font-size:2.4rem;font-weight:900;line-height:1.2;margin:0 0 8px}
  p.sub{color:var(--muted);margin:0 0 28px}
  input{width:100%;padding:16px;border:2px solid var(--line);border-radius:6px;
    background:transparent;color:var(--ink);font:inherit;direction:ltr;text-align:left}
  input:focus-visible,button:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
  button{width:100%;margin-top:12px;padding:16px;border:0;border-radius:6px;
    background:var(--accent);color:#fff;font:inherit;font-weight:700;font-size:1.05rem;cursor:pointer}
  @media (prefers-color-scheme:dark){button{color:#10121f}}
  button:disabled{opacity:.55;cursor:wait}
  #msg{min-height:1.6em;margin-top:16px;color:var(--muted)}
  #msg.err{color:var(--err)}
  video{width:100%;margin-top:16px;border-radius:6px;display:none;background:#000}
  a#dl{display:none;margin-top:12px;color:var(--accent);font-weight:700}
</style>
</head>
<body>
<main>
  <h1>احفظ الفيديو</h1>
  <p class="sub">الصق رابط من انستغرام أو تيك توك.</p>

  <input id="url" type="url" inputmode="url" placeholder="https://www.tiktok.com/..." autocomplete="off">
  <button id="go">نزّل الفيديو</button>

  <div id="msg" role="status"></div>
  <video id="player" controls playsinline></video>
  <a id="dl" download="video.mp4">تحميل الملف</a>
</main>

<script>
const $ = id => document.getElementById(id);
const msg = (t, err=false) => { $("msg").textContent = t; $("msg").className = err ? "err" : ""; };

$("go").onclick = async () => {
  const url = $("url").value.trim();
  if (!url) return msg("الصق الرابط أول.", true);

  $("go").disabled = true;
  $("player").style.display = $("dl").style.display = "none";
  msg("جاري التنزيل...");

  try {
    const r = await fetch("/api/download", {
      method: "POST",
      headers: {"Content-Type": "application/json"},
      body: JSON.stringify({url})
    });
    if (!r.ok) throw new Error((await r.json()).error);

    const blob = await r.blob();
    const file = new File([blob], "video.mp4", {type: "video/mp4"});
    const href = URL.createObjectURL(blob);

    $("player").src = href;
    $("player").style.display = "block";
    $("dl").href = href;
    $("dl").style.display = "inline-block";

    if (navigator.canShare && navigator.canShare({files: [file]})) {
      msg("جاهز. اختار «حفظ الفيديو» من القائمة.");
      try { await navigator.share({files: [file]}); msg("تم."); } catch {}
    } else {
      msg("جاهز. اضغط «تحميل الملف».");
    }
  } catch (e) {
    msg(e.message || "صار خطأ، جرّب مرة ثانية.", true);
  } finally {
    $("go").disabled = false;
  }
};
</script>
</body>
</html>