# Strawbabblle
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Strawbabble 💜</title>
  <style>
    :root {
      --purple: #9b59b6;
      --soft-purple: #e8daff;
      --deep-purple: #6a0dad;
      --lavender: #f1e8ff;
      --straw: #ff6b6b;
      --leaf: #4ecdc4;
    }
    * { margin:0; padding:0; box-sizing:border-box; }
    body {
      background: linear-gradient(to bottom, #2c3e50, #1a1a2e);
      color: white;
      font-family: 'Georgia', serif;
      overflow: hidden;
      height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      position: relative;
    }
    .stars {
      position: absolute;
      top: 0; left: 0; width: 100%; height: 100%;
      background: transparent;
      pointer-events: none;
    }
    .star { position: absolute; background: white; border-radius: 50%; opacity: 0; }
    header {
      margin: 2rem 0 1rem;
      text-align: center;
      z-index: 10;
    }
    .logo {
      width: 80px; height: 80px;
      background: url('https://i.imgur.com/9kZfW3J.png') center/contain no-repeat;
      animation: float 4s ease-in-out infinite;
    }
    h1 {
      font-size: 2.5rem;
      color: var(--purple);
      text-shadow: 0 0 10px var(--soft-purple);
      margin-top: 0.5rem;
    }
    .garden {
      flex: 1;
      width: 100%;
      position: relative;
      overflow: hidden;
    }
    .cloud {
      position: absolute;
      background: url('https://i.imgur.com/2kR5v8P.png') center/contain no-repeat;
      opacity: 0.8;
      animation: drift 20s linear infinite;
    }
    .cloud:nth-child(1) { width: 120px; height: 60px; top: 10%; left: -120px; animation-duration: 28s; }
    .cloud:nth-child(2) { width: 100px; height: 50px; top: 20%; left: -100px; animation-duration: 35s; animation-delay: 5s; }
    .flower {
      position: absolute;
      width: 60px; height: 60px;
      background: url('https://i.imgur.com/8vJ3kLm.png') center/contain no-repeat;
      cursor: pointer;
      transition: transform 0.3s;
      animation: sway 6s ease-in-out infinite;
    }
    .flower:hover { transform: scale(1.2); }
    .verse {
      position: absolute;
      background: rgba(155, 89, 182, 0.9);
      color: white;
      padding: 1rem;
      border-radius: 15px;
      font-size: 1rem;
      max-width: 280px;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.5s;
      box-shadow: 0 0 20px var(--soft-purple);
      z-index: 100;
    }
    .pray-btn {
      position: fixed;
      bottom: 2rem;
      right: 2rem;
      width: 70px; height: 70px;
      background: var(--deep-purple) url('https://i.imgur.com/5mK8vXt.png') center/50% no-repeat;
      border: 4px solid var(--lavender);
      border-radius: 50%;
      cursor: pointer;
      box-shadow: 0 0 20px var(--purple);
      z-index: 1000;
      transition: all 0.3s;
    }
    .pray-btn:hover { transform: scale(1.1); box-shadow: 0 0 30px white; }
    .prayer {
      position: fixed;
      top: 50%; left: 50%;
      transform: translate(-50%, -50%);
      background: rgba(26, 26, 46, 0.95);
      padding: 2rem;
      border-radius: 20px;
      text-align: center;
      max-width: 90%;
      opacity: 0;
      pointer-events: none;
      z-index: 2000;
      border: 2px solid var(--purple);
      box-shadow: 0 0 40px var(--soft-purple);
    }
    .close-prayer {
      margin-top: 1rem;
      padding: 0.5rem 1rem;
      background: var(--straw);
      color: white;
      border: none;
      border-radius: 10px;
      cursor: pointer;
    }
    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    @keyframes drift {
      from { transform: translateX(-150px); }
      to { transform: translateX(calc(100vw + 150px)); }
    }
    @keyframes sway {
      0%, 100% { transform: rotate(-3deg); }
      50% { transform: rotate(3deg); }
    }
    @keyframes twinkle {
      0%, 100% { opacity: 0; }
      50% { opacity: 1; }
    }
  </style>
</head>
<body>
  <div class="stars" id="stars"></div>
  
  <header>
    <div class="logo"></div>
    <h1>Strawbabble</h1>
  </header>

  <div class="garden" id="garden">
    <!-- Clouds -->
    <div class="cloud"></div>
    <div class="cloud"></div>

    <!-- Flowers with verses -->
    <div class="flower" style="bottom:10%; left:15%;" data-verse="John 3:16 – 'For God so loved the world...'"></div>
    <div class="flower" style="bottom:15%; left:35%;" data-verse="Psalm 23:1 – 'The Lord is my shepherd...'"></div>
    <div class="flower" style="bottom:8%; left:60%;" data-verse="Philippians 4:13 – 'I can do all things...'"></div>
    <div class="flower" style="bottom:20%; left:80%;" data-verse="Isaiah 40:31 – 'They will soar on wings like eagles...'"></div>
    <div class="flower" style="bottom:12%; left:45%;" data-verse="Matthew 5:16 – 'Let your light shine...'"></div>

    <!-- Verse popups -->
    <div class="verse" id="verse-popup"></div>
  </div>

  <button class="pray-btn" id="pray-btn"></button>
  <div class="prayer" id="prayer">
    <p id="prayer-text">Lord, plant peace in the purple dusk. Let every seed of pain bloom into rest. Amen.</p>
    <button class="close-prayer">Close</button>
  </div>

  <script>
    // Stars
    const starsContainer = document.getElementById('stars');
    for (let i = 0; i < 80; i++) {
      const star = document.createElement('div');
      star.className = 'star';
      star.style.width = star.style.height = Math.random() * 3 + 'px';
      star.style.top = Math.random() * 100 + '%';
      star.style.left = Math.random() * 100 + '%';
      star.style.animation = `twinkle ${Math.random() * 3 + 2}s infinite`;
      star.style.animationDelay = Math.random() * 3 + 's';
      starsContainer.appendChild(star);
    }

    // Flowers
    document.querySelectorAll('.flower').forEach(flower => {
      flower.addEventListener('click', () => {
        const verse = flower.getAttribute('data-verse');
        const popup = document.getElementById('verse-popup');
        popup.textContent = verse;
        popup.style.opacity = 1;
        popup.style.top = (flower.offsetTop - 80) + 'px';
        popup.style.left = (flower.offsetLeft - 100) + 'px';
        setTimeout(() => popup.style.opacity = 0, 4000);
      });
    });

    // Prayer
    const prayBtn = document.getElementById('pray-btn');
    const prayer = document.getElementById('prayer');
    const closePrayer = document.querySelector('.close-prayer');
    const prayers = [
      "Lord, let the purple night hold him gently. Amen.",
      "May every breath be a seed of peace. Amen.",
      "In the hush between heartbeats, be near. Amen.",
      "Turn pain into petals. Rest into roots. Amen."
    ];

    prayBtn.addEventListener('click', () => {
      const randomPrayer = prayers[Math.floor(Math.random() * prayers.length)];
      document.getElementById('prayer-text').textContent = randomPrayer;
      prayer.style.opacity = 1;
      prayer.style.pointerEvents = 'auto';
    });

    closePrayer.addEventListener('click', () => {
      prayer.style.opacity = 0;
      prayer.style.pointerEvents = 'none';
    });

    // Gentle sway on mobile
    window.addEventListener('deviceorientation', e => {
      document.querySelectorAll('.flower').forEach(f => {
        f.style.transform = `rotate(${e.gamma / 20}deg)`;
      });
    });
  </script>
</body>
</html>
