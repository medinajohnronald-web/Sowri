<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>meowronn</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;1,500&family=Georgia&display=swap" rel="stylesheet">
  <style>
    :root {
      --sky-pale: #eaf7fb;
      --sky-light: #cdeef8;
      --sky-mid: #9fddf0;
      --sky-deep: #63c5e3;
      --sky-teal: #3fb4d6;
      --sky-ink: #2f5e6e;
      --white-wash: #ffffff;
      --ink: #2f5e6e;
    }

    * { box-sizing: border-box; }

    body {
      font-family: "Georgia", serif;
      color: var(--ink);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      overflow: hidden;
      position: relative;
      background-color: var(--sky-pale);
      background-image:
        radial-gradient(ellipse 60% 45% at 15% 10%, rgba(159, 221, 240, 0.9), transparent 60%),
        radial-gradient(ellipse 55% 40% at 85% 5%, rgba(99, 197, 227, 0.75), transparent 65%),
        radial-gradient(ellipse 70% 50% at 90% 55%, rgba(205, 238, 248, 0.9), transparent 60%),
        radial-gradient(ellipse 65% 45% at 10% 60%, rgba(63, 180, 214, 0.35), transparent 65%),
        radial-gradient(ellipse 80% 55% at 50% 95%, rgba(159, 221, 240, 0.85), transparent 60%),
        linear-gradient(180deg, var(--sky-pale) 0%, var(--sky-light) 55%, var(--sky-mid) 100%);
      background-size: 180% 180%;
      animation: skyDrift 45s ease-in-out infinite;
    }

    @keyframes skyDrift {
      0%, 100% { background-position: 0% 0%; }
      50% { background-position: 20% 15%; }
    }

    /* watercolor grain / texture overlay */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 5;
      opacity: 0.04;
      mix-blend-mode: multiply;
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
    }

    /* soft edge wash instead of a dark vignette */
    body::after {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 4;
      background: radial-gradient(ellipse at center, transparent 55%, rgba(159, 221, 240, 0.35) 100%);
    }

    .stars {
      position: fixed;
      inset: 0;
      z-index: 1;
      pointer-events: none;
    }
    .star {
      position: absolute;
      background: radial-gradient(circle, rgba(255,255,255,0.95) 0%, rgba(255,255,255,0.5) 55%, transparent 75%);
      border-radius: 50%;
      animation: twinkle 4s ease-in-out infinite;
    }
    @keyframes twinkle {
      0%, 100% { opacity: 0.25; transform: scale(0.85); }
      50% { opacity: 0.9; transform: scale(1.1); }
    }

    .clouds {
      position: fixed;
      inset: 0;
      z-index: 2;
      pointer-events: none;
      overflow: hidden;
    }
    .cloud {
      position: absolute;
      background: rgba(255, 255, 255, 0.55);
      border-radius: 50%;
      filter: blur(10px);
      animation: driftAcross linear infinite;
    }
    .cloud::before, .cloud::after {
      content: "";
      position: absolute;
      background: inherit;
      border-radius: 50%;
    }
    @keyframes driftAcross {
      from { transform: translateX(-20vw); }
      to { transform: translateX(120vw); }
    }

    .card {
      background: rgba(255, 255, 255, 0.78);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      padding: 36px 30px;
      border-radius: 28px;
      box-shadow:
        0 10px 40px rgba(63, 180, 214, 0.28),
        0 0 0 1px rgba(255,255,255,0.6) inset;
      max-width: 600px;
      width: min(88vw, 600px);
      text-align: center;
      display: none;
      position: relative;
      z-index: 10;
    }
    .card.active {
      display: block;
      animation: fadeIn 0.7s ease-in-out;
    }
    h1 {
      font-family: "Cormorant Garamond", "Georgia", serif;
      font-weight: 600;
      font-size: 2.1rem;
      color: var(--sky-teal);
      margin-bottom: 20px;
      letter-spacing: 0.02em;
    }
    p {
      font-size: 18px;
      line-height: 1.6;
      color: var(--ink);
    }
    button {
      background: linear-gradient(135deg, var(--sky-mid), var(--sky-teal));
      color: #fff;
      border: none;
      border: 1px solid rgba(255,255,255,0.6);
      padding: 10px 22px;
      margin: 10px;
      border-radius: 999px;
      cursor: pointer;
      font-size: 16px;
      font-family: "Georgia", serif;
      position: relative;
      overflow: hidden;
      box-shadow:
        0 4px 14px rgba(63, 180, 214, 0.4),
        inset 0 1px 0 rgba(255,255,255,0.5);
      transition: transform 0.3s ease, box-shadow 0.3s ease, font-size 0.3s ease;
    }
    button::after {
      content: "";
      position: absolute;
      top: -50%;
      left: -20%;
      width: 40%;
      height: 200%;
      background: rgba(255,255,255,0.35);
      transform: rotate(20deg);
      pointer-events: none;
    }
    button:hover {
      box-shadow:
        0 6px 20px rgba(63, 180, 214, 0.55),
        inset 0 1px 0 rgba(255,255,255,0.6);
      transform: translateY(-2px);
    }
    .yesBtn:hover {
      transform: scale(1.2);
      box-shadow: 0 0 18px var(--sky-deep);
    }
    input {
      padding: 10px 14px;
      font-size: 16px;
      border: 2px solid var(--sky-deep);
      border-radius: 999px;
      width: 70%;
      background: rgba(255,255,255,0.75);
      color: var(--ink);
      outline: none;
    }
    input:focus {
      border-color: var(--sky-teal);
    }
    @keyframes fadeIn {
      from {opacity: 0; transform: translateY(20px);}
      to {opacity: 1; transform: translateY(0);}
    }
    .heart {
      position: absolute;
      color: #ff8fab;
      font-size: 24px;
      z-index: 15;
      animation: float 5s linear infinite;
    }
    @keyframes float {
      from {transform: translateY(100vh) scale(1);}
      to {transform: translateY(-10vh) scale(1.5);}
    }

    /* falling petals */
    .petal {
      position: fixed;
      top: -5vh;
      z-index: 15;
      pointer-events: none;
      animation: petalFall linear forwards;
    }
    @keyframes petalFall {
      0% {
        transform: translateY(0) translateX(0) rotate(0deg);
        opacity: 0.9;
      }
      100% {
        transform: translateY(110vh) translateX(var(--drift, 40px)) rotate(360deg);
        opacity: 0.7;
      }
    }
  
    /* bouquet on the final page */
    .bouquet {
      display: flex;
      justify-content: center;
      align-items: flex-end;
      gap: 6px;
      margin: 10px 0 18px;
      font-size: 2.6rem;
      filter: drop-shadow(0 6px 10px rgba(63, 180, 214, 0.35));
    }
    .bouquet span {
      display: inline-block;
      animation: sway 3.2s ease-in-out infinite;
    }
    .bouquet span:nth-child(2) { animation-delay: 0.3s; font-size: 3.2rem; }
    .bouquet span:nth-child(3) { animation-delay: 0.6s; }
    .bouquet span:nth-child(4) { animation-delay: 0.15s; font-size: 2.9rem; }
    .bouquet span:nth-child(5) { animation-delay: 0.45s; }
    @keyframes sway {
      0%, 100% { transform: rotate(-4deg); }
      50% { transform: rotate(4deg); }
    }
  </style>
</head>
<body>
  <div class="stars" id="starField"></div>
  <div class="clouds" id="cloudField"></div>

  <!-- Part 1: Enter name -->
  <div class="card active" id="part1">
    <h1>Hiii</h1>
    <p>could you please enter the name of the recipient:</p>
    <input type="text" id="nameInput" placeholder="Your name here...">
    <br><br>
    <button onclick="goToPart2()">Enter</button>
  </div>

  <!-- Part 2: Valentine Question with Runaway No -->
  <div class="card" id="part2">
    <h1 id="valentineQuestion">Sorry naaaaa, Bati na tayo?</h1>
    <button class="yesBtn" onclick="nextPart('celebration')"> Yes </button>
    <button id="noBtn"> No </button>
  </div>

  <!-- Part 3: Funny “Are you sure?” -->
  <div class="card" id="part3">
    <h1 id="funnyQuestion">Im really really soorryy <span id="funnyName"></span> please give me a chance.</h1>
    <p>ill make sure it wont happen again, mag papakabait nako, mag bebehave, and Ill do anything you want..so please forgive me na</p>
    <button class="yesBtn" onclick="nextPart('celebration')">I forgive you</button>
    <button onclick="nextPart('part4')">Still No</button>
  </div>

  <!-- Part 4: Last Chance (Shrinking No & Growing Yes) -->
  <div class="card" id="part4">
    <h1>could you just please forgive me na <span id="lastChanceName"></span>...🙁🙁</h1>
    <p>I mean just so you know...at this point, wala nakay choice</p>
    <button class="yesBtn" id="growingYes" onclick="nextPart('part5')"> I forgive you 🫶🏻</button>
    <button id="shrinkingNo">still no?</button>
  </div>

  <!-- Part 5: Celebration -->
  <div class="card" id="part5">
    <h1>well behaved and well mannered ron.</h1>
    <p id="celebrationMsg"></p>
    <p>mission accomplished</p>
    <button onclick="nextPart('part6')">one last thing</button>
  </div>

  <!-- Part 6: Flowers -->
  <div class="card" id="part6">
    <h1>this bouquet of flowers is for you, <span id="flowerName"></span> 🫶🏻</h1>
    <div class="bouquet">
      <span>☁️</span><span>🌸</span><span>🌷</span><span>🌸</span><span>☁️</span>
    </div>
    <p>flowers, para naman maibsan ang galit mo..</p>
  </div>

  <script>
    let userName = "";

    function goToPart2() {
      const nameField = document.getElementById("nameInput").value.trim();
      userName = nameField || "Friend"; // default if blank
      document.getElementById("funnyName").innerText = userName;
      document.getElementById("lastChanceName").innerText = userName;
      document.getElementById("valentineQuestion").innerText = `Im really sorry for what I did ${userName}, please forgive me..`;
      nextPart('part2');
    }

    function nextPart(id) {
      if (id === "celebration") id = "part5"; // alias fix

      document.querySelectorAll('.card').forEach(c => c.classList.remove('active'));
      document.getElementById(id).classList.add('active');

      if(id === "part5") {
        document.getElementById("celebrationMsg").innerText =
          `awww thank you ${userName}...for accepting my apology letter VOLUNTARILY🫶🏻`;
        launchHearts();
      }

      if(id === "part6") {
        document.getElementById("flowerName").innerText = userName;
        launchPetals();
      }
    }

    function launchHearts() {
      document.querySelectorAll(".heart").forEach(h => h.remove()); // cleanup
      for (let i = 0; i < 20; i++) {
        let heart = document.createElement("div");
        heart.classList.add("heart");
        heart.innerHTML = "🌸";
        heart.style.left = Math.random() * 100 + "vw";
        heart.style.animationDuration = (3 + Math.random() * 2) + "s";
        document.body.appendChild(heart);

        setTimeout(() => {
          heart.remove();
        }, 5000);
      }
    }

    let petalInterval = null;

    function launchPetals() {
      document.querySelectorAll(".petal").forEach(p => p.remove()); // cleanup
      if (petalInterval) clearInterval(petalInterval);

      const petalEmojis = ["🌸", "🌸", "🌸", "🌸"];

      const spawnPetal = () => {
        // stop spawning if the user has navigated away from part6
        if (!document.getElementById("part6").classList.contains("active")) {
          clearInterval(petalInterval);
          return;
        }
        const petal = document.createElement("div");
        petal.classList.add("petal");
        petal.innerHTML = petalEmojis[Math.floor(Math.random() * petalEmojis.length)];
        petal.style.left = Math.random() * 100 + "vw";
        petal.style.fontSize = (16 + Math.random() * 16) + "px";
        petal.style.setProperty("--drift", (Math.random() * 160 - 80) + "px");
        const duration = 5 + Math.random() * 4;
        petal.style.animationDuration = duration + "s";
        document.body.appendChild(petal);
        setTimeout(() => petal.remove(), duration * 1000);
      };

      spawnPetal();
      petalInterval = setInterval(spawnPetal, 250);
    }

    // Runaway effect for No button (Part 2)
    const noBtn = document.getElementById("noBtn");
    let runCount = 0;
    const maxRuns = Math.floor(Math.random() * 4) + 2; // random 2–5

    function runaway(btn) {
      if (runCount < maxRuns) {
        let x = Math.random() * (window.innerWidth - btn.offsetWidth - 100);
        let y = Math.random() * (window.innerHeight - btn.offsetHeight - 150);
        btn.style.position = "absolute";
        btn.style.left = x + "px";
        btn.style.top = y + "px";
        runCount++;
      } else {
        nextPart('part3');
      }
    }

    noBtn.addEventListener("mouseover", () => runaway(noBtn));
    noBtn.addEventListener("touchstart", () => runaway(noBtn));
    noBtn.addEventListener("touchmove", () => runaway(noBtn));

    // Shrinking No & Growing Yes (Part 4)
    const shrinkingNo = document.getElementById("shrinkingNo");
    const growingYes = document.getElementById("growingYes");
    let shrinkSize = 16;
    let growSize = 16;

    shrinkingNo.addEventListener("click", () => {
      if (shrinkSize > 2) {
        shrinkSize -= 2;
        shrinkingNo.style.fontSize = shrinkSize + "px";
      }
      growSize += 4;
      growingYes.style.fontSize = growSize + "px";
    });

    // --- Sky decoration: bokeh dots ---
    const starField = document.getElementById("starField");
    const starCount = 45;
    for (let i = 0; i < starCount; i++) {
      const star = document.createElement("div");
      star.className = "star";
      const size = 4 + Math.random() * 14;
      star.style.width = size + "px";
      star.style.height = size + "px";
      star.style.left = Math.random() * 100 + "vw";
      star.style.top = Math.random() * 100 + "%";
      star.style.animationDelay = (Math.random() * 4) + "s";
      star.style.animationDuration = (3 + Math.random() * 3) + "s";
      starField.appendChild(star);
    }

    // --- Sky decoration: drifting clouds ---
    const cloudField = document.getElementById("cloudField");
    const cloudCount = 6;
    for (let i = 0; i < cloudCount; i++) {
      const cloud = document.createElement("div");
      cloud.className = "cloud";
      const size = 60 + Math.random() * 90;
      cloud.style.width = size + "px";
      cloud.style.height = size * 0.4 + "px";
      cloud.style.top = (Math.random() * 60) + "%";
      cloud.style.animationDuration = (35 + Math.random() * 30) + "s";
      cloud.style.animationDelay = (-Math.random() * 40) + "s";
      cloud.style.opacity = 0.3 + Math.random() * 0.4;
      cloudField.appendChild(cloud);
    }
  </script>
</body>
</html>
