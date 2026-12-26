<?php
session_start();

// If already unlocked, jump straight to the surprise
if (!empty($_SESSION['marwa_unlocked'])) {
    header('Location: start.php');
    exit;
}

$error = '';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $password = isset($_POST['password']) ? trim($_POST['password']) : '';

    if ($password === 'Marwa27') {
        $_SESSION['marwa_unlocked'] = true;
        header('Location: start.php');
        exit;
    }

    $error = 'Oops! That password isn\'t right. Try again 💗';
}
?>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>For Marwa ♥</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display:wght@500;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>
  *{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}

  :root{
    --pink:#ff5d8f;
    --pink-soft:#ffb3c9;
    --pink-light:#ffe3ec;
    --cream:#fff7fa;
    --deep:#c9184a;
    --shadow:rgba(255,93,143,.28);
  }

  html,body{height:100%}

  body{
    font-family:'Poppins',system-ui,-apple-system,sans-serif;
    min-height:100vh;
    min-height:100dvh;
    background:
      radial-gradient(circle at 15% 10%, #ffffff 0%, #fff1f6 25%, #ffe3ec 55%, #ffc9dd 80%, #ffb3cf 100%);
    display:flex;
    align-items:center;
    justify-content:center;
    overflow:hidden;
    position:relative;
    padding:20px;
  }

  /* ---------- floating background hearts ---------- */
  .floaters{
    position:fixed; inset:0; pointer-events:none; overflow:hidden; z-index:0;
  }
  .floaters span{
    position:absolute;
    bottom:-12%;
    color:rgba(255,93,143,.45);
    animation-name:floatUp;
    animation-timing-function:linear;
    animation-iteration-count:infinite;
    will-change:transform,opacity;
    user-select:none;
  }
  @keyframes floatUp{
    0%   {transform:translateY(0) scale(.5) rotate(0deg);opacity:0}
    12%  {opacity:1}
    50%  {transform:translateY(-58vh) scale(1) rotate(12deg);opacity:.85}
    100% {transform:translateY(-118vh) scale(1.15) rotate(-14deg);opacity:0}
  }

  /* ---------- soft glow blobs ---------- */
  .blob{
    position:fixed; border-radius:50%; filter:blur(70px); pointer-events:none; z-index:0;
    opacity:.55;
  }
  .blob.b1{width:340px;height:340px;background:#ffb3c9;top:-90px;left:-70px;animation:blobMove 14s ease-in-out infinite alternate}
  .blob.b2{width:300px;height:300px;background:#ffd6e5;bottom:-90px;right:-70px;animation:blobMove 17s ease-in-out infinite alternate-reverse}
  @keyframes blobMove{
    from{transform:translate(0,0) scale(1)}
    to{transform:translate(40px,30px) scale(1.15)}
  }

  /* ---------- card ---------- */
  .card{
    position:relative;
    z-index:2;
    width:min(92vw, 430px);
    padding:46px 34px 40px;
    border-radius:30px;
    background:rgba(255,255,255,.72);
    -webkit-backdrop-filter:blur(20px) saturate(160%);
    backdrop-filter:blur(20px) saturate(160%);
    border:1px solid rgba(255,255,255,.95);
    box-shadow:
      0 26px 70px var(--shadow),
      0 4px 14px rgba(255,93,143,.10),
      inset 0 1px 0 rgba(255,255,255,.95);
    text-align:center;
    animation:cardIn .9s cubic-bezier(.2,.9,.3,1) both;
  }
  @keyframes cardIn{
    0%{opacity:0; transform:translateY(36px) scale(.94)}
    100%{opacity:1; transform:translateY(0) scale(1)}
  }

  .card::before{
    content:'';
    position:absolute; inset:-2px;
    border-radius:32px;
    background:linear-gradient(140deg, rgba(255,93,143,.45), rgba(255,255,255,0) 40%, rgba(255,179,201,.55));
    z-index:-1;
    filter:blur(10px);
    opacity:.7;
  }

  /* ---------- lock badge ---------- */
  .badge{
    width:88px; height:88px;
    margin:0 auto 22px;
    border-radius:50%;
    background:linear-gradient(145deg,#ff8fb3,#ff5d8f);
    display:flex; align-items:center; justify-content:center;
    box-shadow:0 14px 34px rgba(255,93,143,.42), inset 0 -4px 10px rgba(201,24,74,.22), inset 0 4px 10px rgba(255,255,255,.4);
    animation:badgePulse 2.8s ease-in-out infinite;
  }
  @keyframes badgePulse{
    0%,100%{transform:scale(1); box-shadow:0 14px 34px rgba(255,93,143,.42), inset 0 -4px 10px rgba(201,24,74,.22), inset 0 4px 10px rgba(255,255,255,.4)}
    50%{transform:scale(1.06); box-shadow:0 20px 46px rgba(255,93,143,.55), inset 0 -4px 10px rgba(201,24,74,.22), inset 0 4px 10px rgba(255,255,255,.4)}
  }
  .badge svg{width:42px; height:42px; fill:#fff; filter:drop-shadow(0 2px 4px rgba(201,24,74,.35))}

  h1.title{
    font-family:'Playfair Display', serif;
    font-weight:700;
    font-size:clamp(1.55rem, 5.6vw, 2rem);
    color:var(--deep);
    letter-spacing:.01em;
    line-height:1.2;
    margin-bottom:8px;
  }
  .script{
    font-family:'Great Vibes', cursive;
    font-size:clamp(1.9rem, 7vw, 2.5rem);
    color:var(--pink);
    line-height:1;
    margin-bottom:20px;
    display:block;
  }
  .subtitle{
    font-size:.9rem;
    color:#a8657f;
    font-weight:300;
    line-height:1.65;
    margin-bottom:26px;
  }

  /* ---------- form ---------- */
  .field{
    position:relative;
    margin-bottom:16px;
  }

  input[type="password"],
  input[type="text"]{
    width:100%;
    padding:17px 52px 17px 20px;
    border-radius:16px;
    border:1.5px solid rgba(255,143,179,.45);
    background:rgba(255,255,255,.85);
    font-family:'Poppins',sans-serif;
    font-size:1rem;
    color:#7a3550;
    outline:none;
    transition:border-color .3s, box-shadow .3s, background .3s;
    letter-spacing:.04em;
  }
  input::placeholder{color:#d3a3b4; letter-spacing:0; font-weight:300}

  input:focus{
    border-color:var(--pink);
    background:#fff;
    box-shadow:0 0 0 4px rgba(255,93,143,.15);
  }

  .eye{
    position:absolute;
    right:14px; top:50%;
    transform:translateY(-50%);
    width:34px; height:34px;
    border:none; background:transparent;
    cursor:pointer;
    display:flex; align-items:center; justify-content:center;
    border-radius:50%;
    transition:background .2s;
    color:#d38ca4;
  }
  .eye:hover{background:rgba(255,93,143,.10)}
  .eye svg{width:20px;height:20px;fill:currentColor}

  .btn{
    width:100%;
    padding:17px 20px;
    border:none;
    border-radius:16px;
    background:linear-gradient(135deg,#ff8fb3 0%, #ff5d8f 55%, #e8367a 100%);
    color:#fff;
    font-family:'Poppins',sans-serif;
    font-size:1rem;
    font-weight:500;
    letter-spacing:.05em;
    cursor:pointer;
    box-shadow:0 12px 28px rgba(255,93,143,.42), inset 0 1px 0 rgba(255,255,255,.35);
    transition:transform .18s ease, box-shadow .25s ease, filter .2s;
    position:relative;
    overflow:hidden;
  }
  .btn::after{
    content:'';
    position:absolute; top:0; left:-120%;
    width:60%; height:100%;
    background:linear-gradient(90deg, transparent, rgba(255,255,255,.45), transparent);
    transform:skewX(-22deg);
    animation:shine 3.6s ease-in-out infinite;
  }
  @keyframes shine{
    0%,55%{left:-120%}
    85%,100%{left:130%}
  }
  .btn:hover{transform:translateY(-2px); box-shadow:0 18px 36px rgba(255,93,143,.5)}
  .btn:active{transform:translateY(0) scale(.985)}

  .error{
    display:flex; align-items:center; justify-content:center; gap:6px;
    margin-top:16px;
    font-size:.85rem;
    color:#e8367a;
    font-weight:400;
    min-height:20px;
    animation:shake .5s cubic-bezier(.36,.07,.19,.97);
  }
  @keyframes shake{
    10%,90%{transform:translateX(-2px)}
    20%,80%{transform:translateX(4px)}
    30%,50%,70%{transform:translateX(-7px)}
    40%,60%{transform:translateX(7px)}
  }

  .footnote{
    margin-top:22px;
    font-size:.72rem;
    color:#c98ba3;
    letter-spacing:.08em;
    text-transform:uppercase;
    font-weight:300;
  }

  @media (max-width:380px){
    .card{padding:38px 24px 32px}
    .badge{width:74px;height:74px}
    .badge svg{width:36px;height:36px}
  }
</style>
</head>
<body>

<div class="blob b1"></div>
<div class="blob b2"></div>
<div class="floaters" id="floaters"></div>

<main class="card">
  <div class="badge">
    <svg viewBox="0 0 24 24" aria-hidden="true">
      <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
    </svg>
  </div>

  <h1 class="title">A Little Surprise</h1>
  <span class="script">for Marwa</span>

  <p class="subtitle">
    This page is locked with a secret.<br>
    Enter the password to unlock your birthday surprise.
  </p>

  <form method="POST" action="" autocomplete="off">
    <div class="field">
      <input
        type="password"
        name="password"
        id="password"
        placeholder="Enter the secret password"
        autofocus
        required
        spellcheck="false"
        autocomplete="off"
      >
      <button type="button" class="eye" id="toggleEye" aria-label="Show password">
        <svg id="eyeIcon" viewBox="0 0 24 24">
          <path d="M12 5c-7 0-10 7-10 7s3 7 10 7 10-7 10-7-3-7-10-7zm0 11.5A4.5 4.5 0 1 1 12 7.5a4.5 4.5 0 0 1 0 9zm0-7A2.5 2.5 0 1 0 12 14a2.5 2.5 0 0 0 0-5z"/>
        </svg>
      </button>
    </div>

    <button type="submit" class="btn">Unlock the Surprise ♥</button>
  </form>

  <?php if ($error !== ''): ?>
    <div class="error">💔 <?php echo htmlspecialchars($error); ?></div>
  <?php endif; ?>

  <div class="footnote">Made with love, only for you</div>
</main>

<script>
/* ---------- floating hearts background ---------- */
(function () {
  const container = document.getElementById('floaters');
  const glyphs = ['♥', '♡', '❥', '✦', '✧', '❤'];

  for (let i = 0; i < 26; i++) {
    const el = document.createElement('span');
    el.textContent = glyphs[Math.floor(Math.random() * glyphs.length)];
    el.style.left = Math.random() * 100 + '%';
    el.style.fontSize = (11 + Math.random() * 22) + 'px';
    el.style.animationDuration = (9 + Math.random() * 12) + 's';
    el.style.animationDelay = (-Math.random() * 18) + 's';
    el.style.opacity = (0.25 + Math.random() * 0.45).toFixed(2);
    container.appendChild(el);
  }
})();

/* ---------- password visibility toggle ---------- */
(function () {
  const input = document.getElementById('password');
  const btn = document.getElementById('toggleEye');
  const icon = document.getElementById('eyeIcon');

  const OPEN_EYE = 'M12 5c-7 0-10 7-10 7s3 7 10 7 10-7 10-7-3-7-10-7zm0 11.5A4.5 4.5 0 1 1 12 7.5a4.5 4.5 0 0 1 0 9zm0-7A2.5 2.5 0 1 0 12 14a2.5 2.5 0 0 0 0-5z';
  const CLOSED_EYE = 'M2.1 3.5 3.5 2.1l18.4 18.4-1.4 1.4-3.1-3.1A11.6 11.6 0 0 1 12 19c-7 0-10-7-10-7a17.8 17.8 0 0 1 4.3-5.4L2.1 3.5zM12 7.5a4.5 4.5 0 0 0-4.2 6.1l5.8-5.8A4.5 4.5 0 0 0 12 7.5zm0 9c1 0 1.9-.2 2.7-.6L9.6 10.8A4.5 4.5 0 0 0 12 16.5z';

  btn.addEventListener('click', function () {
    const isHidden = input.type === 'password';
    input.type = isHidden ? 'text' : 'password';
    icon.innerHTML = `<path d="${isHidden ? CLOSED_EYE : OPEN_EYE}"/>`;
    input.focus();
  });
})();
</script>

</body>
</html>
