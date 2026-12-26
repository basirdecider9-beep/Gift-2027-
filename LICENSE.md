<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>١ی کانوونی دووەمی ٢٠٢٧ — دیارییەک بۆ تۆ</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Naskh+Arabic:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-1: #0b0d1a;
      --bg-2: #1b112e;
      --accent: #ff5c8a;
      --accent-2: #ffd166;
      --glass: rgba(255, 255, 255, 0.08);
      --border: rgba(255, 255, 255, 0.16);
      --text: #f9f7ff;
      --muted: #cfc8e6;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100dvh;
      font-family: "Noto Naskh Arabic", system-ui, sans-serif;
      background: radial-gradient(circle at 20% 15%, #2b1442 0%, transparent 45%),
                  radial-gradient(circle at 80% 85%, #3a1230 0%, transparent 50%),
                  linear-gradient(160deg, var(--bg-1), var(--bg-2));
      color: var(--text);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      overflow-x: hidden;
      position: relative;
    }

    .sparkles { position: fixed; inset: 0; pointer-events: none; overflow: hidden; z-index: 0; }
    .dot {
      position: absolute; border-radius: 50%; background: rgba(255, 255, 255, 0.75);
      animation: floatDot linear infinite;
    }
    @keyframes floatDot {
      from { transform: translateY(105vh) scale(0.6); opacity: 0; }
      15% { opacity: 0.9; }
      85% { opacity: 0.8; }
      to { transform: translateY(-10vh) scale(1.2); opacity: 0; }
    }

    .stage { position: relative; z-index: 1; width: 100%; max-width: 440px; text-align: center; }

    .badge {
      display: inline-block; padding: 6px 14px; border-radius: 999px;
      background: var(--glass); border: 1px solid var(--border);
      color: var(--accent-2); font-size: 0.85rem; margin-bottom: 18px; backdrop-filter: blur(8px);
    }

    .gift-wrap {
      margin: 22px auto 18px; width: 190px; height: 190px;
      display: grid; place-items: center; cursor: pointer; position: relative;
      -webkit-tap-highlight-color: transparent;
    }

    .gift-box {
      position: relative; width: 148px; height: 120px; border-radius: 14px;
      background: linear-gradient(145deg, #ff4d7d, #b5174b);
      box-shadow: 0 22px 50px rgba(255, 77, 125, 0.35), inset 0 2px 0 rgba(255,255,255,0.35);
      transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.5s ease;
    }

    .gift-box::before {
      content: ""; position: absolute; inset: 0; margin: auto;
      width: 26px; height: 100%; background: linear-gradient(180deg, #ffe599, #f4b41a);
    }

    .lid {
      position: absolute; top: -28px; left: -8px; width: 164px; height: 38px; border-radius: 12px;
      background: linear-gradient(145deg, #ff6b94, #c9184a);
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.35); transform-origin: left bottom;
      transition: transform 0.7s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .lid::before {
      content: ""; position: absolute; inset: 0; margin: auto;
      width: 26px; height: 100%; background: linear-gradient(180deg, #ffe599, #f4b41a);
    }

    .bow {
      position: absolute; top: -18px; left: 50%; transform: translateX(-50%);
      width: 68px; height: 24px; display: flex; justify-content: space-between;
    }
    .bow span { width: 32px; height: 22px; border: 5px solid #ffd166; border-radius: 50% 50% 10% 50%; transform: rotate(-18deg); }
    .bow span:last-child { transform: scaleX(-1) rotate(-18deg); }

    .gift-wrap:not(.opened) .gift-box { animation: wiggle 2.4s ease-in-out infinite; }
    @keyframes wiggle {
      0%, 100% { transform: translateY(0) rotate(0deg); }
      20% { transform: translateY(-6px) rotate(-2deg); }
      40% { transform: translateY(-2px) rotate(2deg); }
      60% { transform: translateY(-5px) rotate(-1.5deg); }
    }

    .gift-wrap.opened .lid { transform: translate(-28px, -78px) rotate(-38deg); }
    .gift-wrap.opened .gift-box { transform: scale(0.88) translateY(14px); opacity: 0.15; }

    .hint { color: var(--muted); font-size: 0.95rem; margin-top: 6px; transition: opacity 0.35s ease; }

    .card {
      margin-top: 16px; background: var(--glass); border: 1px solid var(--border);
      border-radius: 24px; padding: 26px 22px; backdrop-filter: blur(16px);
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.4); opacity: 0;
      transform: translateY(24px) scale(0.96); pointer-events: none;
      transition: opacity 0.7s ease, transform 0.7s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .card.show { opacity: 1; transform: translateY(0) scale(1); pointer-events: auto; }
    .card h1 { font-size: 1.45rem; color: var(--accent-2); margin-bottom: 12px; }
    .card p { line-height: 1.95; font-size: 1.02rem; color: var(--text); margin-bottom: 14px; }
    .signature { margin-top: 12px; font-size: 0.95rem; color: #ff9ebb; font-weight: 600; }

    .btn-replay {
      margin-top: 18px; background: transparent; color: var(--muted);
      border: 1px solid var(--border); padding: 8px 16px; border-radius: 999px;
      font-family: inherit; font-size: 0.85rem; cursor: pointer;
    }

    .confetti {
      position: fixed; top: -12px; width: 10px; height: 16px; border-radius: 3px;
      pointer-events: none; z-index: 5; animation: fall var(--dur, 2.8s) linear forwards;
    }
    @keyframes fall { to { transform: translateY(105vh) rotate(680deg); opacity: 0; } }
  </style>
</head>
<body>
  <div class="sparkles" id="sparkles"></div>

  <main class="stage">
    <div class="badge">✨ ١ی کانوونی دووەمی ٢٠٢٧ ✨</div>

    <div class="gift-wrap" id="giftWrap" role="button" tabindex="0" aria-label="بۆکسی دیاری بکەرەوە">
      <div class="gift-box">
        <div class="lid">
          <div class="bow"><span></span><span></span></div>
        </div>
      </div>
    </div>

    <div class="hint" id="hint">کرتە لە بۆکسەکە بکە تا بکرێتەوە 🎁</div>

    <section class="card" id="card">
      <h1>ساڵی نوێ و ڕۆژی لەدایکبوونت پیرۆز 🎂</h1>
      <p>
        هەرچەندە لە نێوانماندا دووری هەیە و تەنها لە ڕێگەی شاشەوە دەتوانم دەنگ و پەیامەکانت بگەیەنم، بەڵام یەکەم بیرکردنەوەی من لە ٢٠٢٧دا هەر تۆ بوویت.
      </p>
      <p>
        هیوادارم ئەم ساڵە پڕ بێت لە ڕۆژی خۆش، ئارامی، و ئەو شتانەی لە دڵتدا هەن — و ڕۆژێک بێت پێویستمان بە لینک و چات نەمێنێت بۆ پیرۆزبایی.
      </p>
      <div class="signature">لە دوورەوە، بە دڵێکی نزیکەوە 🤍</div>
      <button class="btn-replay" id="replayBtn" type="button">داخستنەوەی بۆکس</button>
    </section>
  </main>

  <script>
    const sparkles = document.getElementById("sparkles");
    for (let i = 0; i < 28; i++) {
      const dot = document.createElement("span");
      dot.className = "dot";
      const size = 2 + Math.random() * 3.5;
      dot.style.width = `${size}px`;
      dot.style.height = `${size}px`;
      dot.style.left = `${Math.random() * 100}%`;
      dot.style.animationDuration = `${7 + Math.random() * 9}s`;
      dot.style.animationDelay = `${-Math.random() * 10}s`;
      sparkles.appendChild(dot);
    }

    const giftWrap = document.getElementById("giftWrap");
    const card = document.getElementById("card");
    const hint = document.getElementById("hint");
    const replayBtn = document.getElementById("replayBtn");

    function launchConfetti() {
      const colors = ["#ff5c8a", "#ffd166", "#8ecae6", "#cdb4db", "#ffffff"];
      for (let i = 0; i < 55; i++) {
        const piece = document.createElement("div");
        piece.className = "confetti";
        piece.style.left = `${Math.random() * 100}vw`;
        piece.style.background = colors[i % colors.length];
        piece.style.setProperty("--dur", `${2.1 + Math.random() * 1.9}s`);
        piece.style.animationDelay = `${Math.random() * 0.35}s`;
        document.body.appendChild(piece);
        setTimeout(() => piece.remove(), 4500);
      }
    }

    function openGift() {
      if (giftWrap.classList.contains("opened")) return;
      giftWrap.classList.add("opened");
      hint.style.opacity = "0";
      launchConfetti();
      setTimeout(() => card.classList.add("show"), 320);
    }

    function closeGift() {
      card.classList.remove("show");
      setTimeout(() => {
        giftWrap.classList.remove("opened");
        hint.style.opacity = "1";
      }, 280);
    }

    giftWrap.addEventListener("click", openGift);
    giftWrap.addEventListener("keydown", (e) => {
      if (e.key === "Enter" || e.key === " ") {
        e.preventDefault();
        openGift();
      }
    });
    replayBtn.addEventListener("click", closeGift);
  </script>
</body>
</html>
