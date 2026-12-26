
<?php
session_start();

$password = "Marwa27";

if (isset($_POST['password'])) {
    if (hash_equals($password, $_POST['password'])) {
        $_SESSION['marwa_unlocked'] = true;
    } else {
        $error = "Wrong password! Try again ❤️";
    }
}

$unlocked = !empty($_SESSION['marwa_unlocked']);
?>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Marwa ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    font-family: Georgia, serif;
    background: linear-gradient(135deg,#ffe0e9,#fff0f4,#ffd0df);
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    color: #9d3159;
}

.card {
    width: 90%;
    max-width: 430px;
    min-height: 570px;
    background: rgba(255,255,255,.75);
    border: 2px solid white;
    border-radius: 28px;
    box-shadow: 0 15px 50px #d8759b40;
    padding: 35px 22px;
    text-align: center;
    position: relative;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}

h1 {
    color: #e63f79;
    font-size: 32px;
    margin: 15px 0;
}

p {
    color: #a85b78;
    line-height: 1.7;
}

.heart {
    font-size: 85px;
    animation: heartbeat 1.2s infinite;
    margin: 20px;
}

@keyframes heartbeat {
    0%,100% { transform: scale(1); }
    50% { transform: scale(1.18); }
}

input {
    width: 100%;
    padding: 15px;
    margin: 20px 0 12px;
    border: 1px solid #f3a6bf;
    border-radius: 30px;
    text-align: center;
    outline: none;
    font-size: 17px;
    background: #fff8fa;
}

button {
    border: none;
    background: linear-gradient(90deg,#ff6696,#ed3475);
    color: white;
    padding: 14px 28px;
    border-radius: 30px;
    font-size: 16px;
    cursor: pointer;
    box-shadow: 0 5px 15px #ec649455;
    transition: .3s;
}

button:active {
    transform: scale(.94);
}

.error {
    color: #e02d58;
    margin-bottom: 10px;
}

.hidden {
    display: none !important;
}

.scene {
    width: 100%;
    position: relative;
    height: 230px;
    display: flex;
    justify-content: center;
    align-items: center;
}

.big-heart {
    font-size: 125px;
    filter: drop-shadow(0 8px 12px #ed649566);
    animation: heartbeat 1s infinite;
}

.arrow {
    position: absolute;
    font-size: 65px;
    transform: rotate(-35deg);
    cursor: pointer;
    left: 4%;
    top: 10px;
    z-index: 5;
    transition: left 1s ease, top 1s ease;
    user-select: none;
}

.arrow.shoot {
    left: 58%;
    top: 95px;
}

.hint {
    font-size: 14px;
    margin-top: 10px;
}

.reveal {
    animation: appear 1.5s ease forwards;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: scale(.5);
    }
    to {
        opacity: 1;
        transform: scale(1);
    }
}

.birthday {
    font-size: 36px;
    font-weight: bold;
    color: #ed3475;
    text-shadow: 0 3px 12px #ff9cbd;
    line-height: 1.3;
}

.subtitle {
    font-size: 17px;
    margin-top: 15px;
}

.float {
    position: fixed;
    bottom: -30px;
    font-size: 22px;
    animation: floatUp 7s linear infinite;
    pointer-events: none;
}

@keyframes floatUp {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

.confetti {
    position: fixed;
    top: -15px;
    width: 9px;
    height: 13px;
    animation: fall 4s linear forwards;
    pointer-events: none;
}

@keyframes fall {
    to {
        transform: translateY(110vh) rotate(720deg);
    }
}

.small {
    font-size: 13px;
    margin-top: 30px;
    color: #c27691;
}
</style>
</head>

<body>

<div class="card">

<?php if (!$unlocked): ?>

    <div id="lockScreen">
        <div class="heart">💗</div>
        <h1>A Little Surprise</h1>
        <p>Someone special has prepared something for you.</p>
        <p>Enter your secret password to unlock it.</p>

        <form method="POST">
            <input
                type="password"
                name="password"
                placeholder="Enter Secret Password"
                required
                autocomplete="off"
            >

            <?php if (isset($error)): ?>
                <div class="error">
                    <?= htmlspecialchars($error) ?>
                </div>
            <?php endif; ?>

            <button type="submit">Unlock My Surprise ❤️</button>
        </form>

        <div class="small">Made with love, just for you 💕</div>
    </div>

<?php else: ?>

    <div id="arrowScreen">
        <div class="heart">💘</div>
        <h1>Hey Marwa!</h1>
        <p>Something beautiful is waiting for you...</p>

        <div class="scene">
            <div class="big-heart">❤️</div>
            <div class="arrow" id="arrow">➶</div>
        </div>

        <p class="hint">Tap the arrow and shoot the heart! 💗</p>

        <button onclick="shootArrow()" style="margin-top:20px">
            Shoot The Arrow 🏹
        </button>
    </div>

    <div id="birthdayScreen" class="hidden">
        <div class="heart">💖</div>

        <div class="birthday reveal">
            HAPPY<br>
            BIRTHDAY<br>
            MARWA! 🎂
        </div>

        <p class="subtitle">
            May your life always be filled with happiness,
            endless smiles and beautiful memories.
        </p>

        <div class="heart">🥰</div>

        <p>
            You are special, today and always. ❤️
        </p>

        <button onclick="celebrate()" style="margin-top:25px">
            Celebrate Again 🎉
        </button>
    </div>

<?php endif; ?>

</div>

<script>
function shootArrow() {
    const arrow = document.getElementById("arrow");

    if (arrow.classList.contains("shoot")) return;

    arrow.classList.add("shoot");

    setTimeout(() => {
        document.getElementById("arrowScreen")
            .classList.add("hidden");

        document.getElementById("birthdayScreen")
            .classList.remove("hidden");

        celebrate();
    }, 1100);
}

function celebrate() {
    for (let i = 0; i < 90; i++) {
        let c = document.createElement("div");
        c.className = "confetti";

        c.style.left = Math.random() * 100 + "vw";
        c.style.background = [
            "#ff4d88",
            "#ffd166",
            "#ff8fab",
            "#c77dff",
            "#ffffff"
        ][Math.floor(Math.random() * 5)];

        c.style.animationDelay = Math.random() * 2 + "s";
        document.body.appendChild(c);

        setTimeout(() => c.remove(), 6000);
    }
}

// Floating hearts
setInterval(() => {
    let h = document.createElement("div");
    h.className = "float";
    h.innerHTML = ["❤️","💕","💗","💖","🌸"][
        Math.floor(Math.random() * 5)
    ];

    h.style.left = Math.random() * 100 + "vw";
    document.body.appendChild(h);

    setTimeout(() => h.remove(), 7000);
}, 900);
</script>

</body>
</html>
