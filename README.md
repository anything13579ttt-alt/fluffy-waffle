# fluffy-waffle
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fasfos 🐾 My Little Memories</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Comic Sans MS', 'Segoe UI', cursive; }
  
  body {
    background: linear-gradient(135deg, #ffe4f1 0%, #fff5e4 50%, #e4f1ff 100%);
    overflow-x: hidden;
    color: #5a4a6a;
  }

  /* Floating paws background */
  .paw {
    position: fixed;
    font-size: 2rem;
    opacity: 0.3;
    animation: floatUp 15s linear infinite;
    pointer-events: none;
    z-index: 0;
  }
  @keyframes floatUp {
    0% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
    10% { opacity: 0.4; }
    90% { opacity: 0.4; }
    100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
  }

  /* HERO SECTION */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    position: relative;
    z-index: 1;
    text-align: center;
    padding: 20px;
  }
  .hero h1 {
    font-size: clamp(2rem, 6vw, 4.5rem);
    color: #ff7eb9;
    text-shadow: 3px 3px 0 #fff, 6px 6px 0 rgba(255,126,185,0.2);
    animation: bounce 2s ease-in-out infinite;
    margin-bottom: 20px;
  }
  @keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-15px); }
  }
  .hero p {
    font-size: clamp(1.2rem, 3vw, 1.8rem);
    color: #8b6fa8;
    margin-bottom: 40px;
    font-style: italic;
  }
  .cat-face {
    width: 180px;
    height: 180px;
    background: #ffd9b3;
    border-radius: 50%;
    position: relative;
    margin: 20px auto;
    box-shadow: 0 10px 30px rgba(255,126,185,0.3);
    animation: wiggle 3s ease-in-out infinite;
  }
  @keyframes wiggle {
    0%, 100% { transform: rotate(-5deg); }
    50% { transform: rotate(5deg); }
  }
  .ear {
    position: absolute;
    width: 0;
    height: 0;
    border-left: 35px solid transparent;
    border-right: 35px solid transparent;
    border-bottom: 60px solid #ffd9b3;
    top: -40px;
  }
  .ear.left { left: 15px; transform: rotate(-20deg); }
  .ear.right { right: 15px; transform: rotate(20deg); }
  .ear-inner {
    position: absolute;
    width: 0;
    height: 0;
    border-left: 18px solid transparent;
    border-right: 18px solid transparent;
    border-bottom: 35px solid #ffb3d1;
    top: 15px;
    left: -18px;
  }
  .eye {
    position: absolute;
    width: 25px;
    height: 30px;
    background: #2d1b3d;
    border-radius: 50%;
    top: 65px;
    animation: blink 4s infinite;
  }
  .eye.left { left: 45px; }
  .eye.right { right: 45px; }
  .eye::after {
    content: '';
    position: absolute;
    width: 8px;
    height: 8px;
    background: white;
    border-radius: 50%;
    top: 5px;
    left: 5px;
  }
  @keyframes blink {
    0%, 90%, 100% { transform: scaleY(1); }
    95% { transform: scaleY(0.1); }
  }
  .nose {
    position: absolute;
    width: 15px;
    height: 10px;
    background: #ff7eb9;
    border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
    top: 100px;
    left: 50%;
    transform: translateX(-50%);
  }
  .mouth {
    position: absolute;
    width: 40px;
    height: 20px;
    border: 3px solid #2d1b3d;
    border-top: none;
    border-radius: 0 0 40px 40px;
    top: 115px;
    left: 50%;
    transform: translateX(-50%);
  }
  .whisker {
    position: absolute;
    width: 40px;
    height: 2px;
    background: #2d1b3d;
    top: 110px;
  }
  .whisker.l1 { left: -10px; transform: rotate(-10deg); }
  .whisker.l2 { left: -10px; top: 120px; transform: rotate(10deg); }
  .whisker.r1 { right: -10px; transform: rotate(10deg); }
  .whisker.r2 { right: -10px; top: 120px; transform: rotate(-10deg); }
  .cheek {
    position: absolute;
    width: 30px;
    height: 15px;
    background: #ffb3d1;
    border-radius: 50%;
    top: 105px;
    opacity: 0.7;
  }
  .cheek.left { left: 20px; }
  .cheek.right { right: 20px; }

  .scroll-btn {
    margin-top: 30px;
    padding: 15px 40px;
    background: linear-gradient(135deg, #ff7eb9, #ff9a56);
    color: white;
    border: none;
    border-radius: 50px;
    font-size: 1.2rem;
    cursor: pointer;
    box-shadow: 0 5px 20px rgba(255,126,185,0.4);
    transition: all 0.3s;
    font-family: inherit;
  }
  .scroll-btn:hover { transform: scale(1.1); box-shadow: 0 8px 25px rgba(255,126,185,0.6); }

  /* SECTIONS */
  section {
    padding: 80px 20px;
    position: relative;
    z-index: 1;
  }
  .section-title {
    text-align: center;
    font-size: clamp(2rem, 5vw, 3.5rem);
    margin-bottom: 50px;
    position: relative;
    display: inline-block;
    width: 100%;
  }

  /* ABOUT */
  .about {
    background: rgba(255,255,255,0.5);
    backdrop-filter: blur(10px);
    margin: 40px auto;
    max-width: 900px;
    border-radius: 30px;
    padding: 50px 30px;
    box-shadow: 0 10px 40px rgba(255,126,185,0.2);
  }
  .about p {
    font-size: 1.2rem;
    line-height: 1.8;
    text-align: center;
    color: #6a5a7a;
  }
  .stats {
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    margin-top: 40px;
    gap: 20px;
  }
  .stat {
    background: linear-gradient(135deg, #fff5e4, #ffe4f1);
    padding: 20px 30px;
    border-radius: 20px;
    text-align: center;
    min-width: 150px;
    transition: transform 0.3s;
  }
  .stat:hover { transform: translateY(-10px) rotate(-2deg); }
  .stat-num { font-size: 2.5rem; color: #ff7eb9; font-weight: bold; }
  .stat-label { color: #8b6fa8; margin-top: 5px; }

  /* CARDS GRID */
  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 30px;
    max-width: 1200px;
    margin: 0 auto;
  }
  .card {
    background: white;
    border-radius: 25px;
    padding: 35px 25px;
    text-align: center;
    box-shadow: 0 10px 30px rgba(0,0,0,0.08);
    transition: all 0.4s;
    cursor: pointer;
    position: relative;
    overflow: hidden;
  }
  .card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 100%;
    height: 5px;
    background: var(--accent);
  }
  .card:hover {
    transform: translateY(-15px) rotate(-1deg);
    box-shadow: 0 20px 40px rgba(0,0,0,0.15);
  }
  .card-icon {
    font-size: 4rem;
    margin-bottom: 15px;
    display: inline-block;
    animation: pulse 2s infinite;
  }
  @keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.15); }
  }
  .card h3 {
    font-size: 1.6rem;
    margin-bottom: 15px;
    color: var(--accent);
  }
  .card p {
    color: #6a5a7a;
    line-height: 1.6;
  }

  /* Meal time theme */
  #meal { --accent: #ff9a56; }
  #meal .section-title { color: #ff9a56; }
  #meal .card h3 { color: #ff9a56; }

  /* Play time theme */
  #play { --accent: #7eb9ff; }
  #play .section-title { color: #7eb9ff; }
  #play .card h3 { color: #7eb9ff; }

  /* Nap time theme */
  #nap { --accent: #b49aff; }
  #nap .section-title { color: #b49aff; }
  #nap .card h3 { color: #b49aff; }

  /* Memories / Gallery */
  #memories { --accent: #ff7eb9; }
  #memories .section-title { color: #ff7eb9; }
  .memory-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 25px;
    max-width: 1100px;
    margin: 0 auto;
  }
  .memory {
    background: white;
    border-radius: 20px;
    padding: 25px;
    box-shadow: 0 8px 25px rgba(0,0,0,0.08);
    transition: all 0.3s;
    border-left: 5px solid #ff7eb9;
  }
  .memory:hover { transform: scale(1.05); }
  .memory-date {
    color: #ff7eb9;
    font-weight: bold;
    font-size: 0.9rem;
    margin-bottom: 10px;
  }
  .memory h4 {
    color: #5a4a6a;
    margin-bottom: 10px;
    font-size: 1.2rem;
  }
  .memory p { color: #8b6fa8; line-height: 1.5; }

  /* Footer */
  footer {
    background: linear-gradient(135deg, #ff7eb9, #b49aff);
    color: white;
    text-align: center;
    padding: 40px 20px;
    margin-top: 50px;
  }
  footer p { margin: 5px 0; }
  .heart { animation: heartbeat 1s infinite; display: inline-block; }
  @keyframes heartbeat {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.3); }
  }

  /* Responsive */
  @media (max-width: 600px) {
    .cat-face { width: 140px; height: 140px; }
    .eye { top: 50px; width: 20px; height: 25px; }
    .eye.left { left: 35px; }
    .eye.right { right: 35px; }
    .nose { top: 80px; }
    .mouth { top: 95px; }
    .whisker { top: 88px; width: 30px; }
    .whisker.l2, .whisker.r2 { top: 96px; }
    .cheek { top: 85px; }
  }
</style>
</head>
<body>

<!-- Floating paws -->
<div class="paw" style="left: 5%; animation-delay: 0s;">🐾</div>
<div class="paw" style="left: 20%; animation-delay: 3s;">🐾</div>
<div class="paw" style="left: 40%; animation-delay: 6s;">🐾</div>
<div class="paw" style="left: 60%; animation-delay: 2s;">🐾</div>
<div class="paw" style="left: 80%; animation-delay: 5s;">🐾</div>
<div class="paw" style="left: 90%; animation-delay: 8s;">🐾</div>

<!-- HERO -->
<section class="hero">
  <div class="cat-face">
    <div class="ear left"><div class="ear-inner"></div></div>
    <div class="ear right"><div class="ear-inner"></div></div>
    <div class="eye left"></div>
    <div class="eye right"></div>
    <div class="nose"></div>
    <div class="mouth"></div>
    <div class="whisker l1"></div>
    <div class="whisker l2"></div>
    <div class="whisker r1"></div>
    <div class="whisker r2"></div>
    <div class="cheek left"></div>
    <div class="cheek right"></div>
  </div>
  <h1>Hi, I am Fasfos 🐱</h1>
  <p>u wanna see me?</p>
  <button class="scroll-btn" onclick="document.getElementById('about').scrollIntoView({behavior:'smooth'})">
    Yes, show me everything! ✨
  </button>
</section>

<!-- ABOUT -->
<section id="about" class="about">
  <h2 class="section-title" style="color:#ff7eb9;">✨ About Me ✨</h2>
  <p>
    I'm <strong>Fasfos</strong>, a fluffy little cloud with paws 🐾<br>
    I love naps, treats, and chasing invisible bugs at 3 AM 🌙<br>
    This is my little corner of the internet — full of memories, purrs, and mischief! 💕
  </p>
  <div class="stats">
    <div class="stat">
      <div class="stat-num">∞</div>
      <div class="stat-label">Naps per day 😴</div>
    </div>
    <div class="stat">
      <div class="stat-num">9</div>
      <div class="stat-label">Lives left 🐈</div>
    </div>
    <div class="stat">
      <div class="stat-num">100%</div>
      <div class="stat-label">Cuteness 💖</div>
    </div>
    <div class="stat">
      <div class="stat-num">0</div>
      <div class="stat-label">Regrets 😼</div>
    </div>
  </div>
</section>

<!-- MEAL TIME -->
<section id="meal">
  <h2 class="section-title">🍗 Meal Time 🍗</h2>
  <div class="cards">
    <div class="card">
      <div class="card-icon">🥫</div>
      <h3>Wet Food</h3>
      <p>The juicy, saucy kind that makes me sing the song of my people at 6 AM sharp! 🎵</p>
    </div>
    <div class="card">
      <div class="card-icon">🐟</div>
      <h3>Fishy Treats</h3>
      <p>My absolute weakness. I'll do tricks... maybe... if you bribe me enough 😏</p>
    </div>
    <div class="card">
      <div class="card-icon">🥛</div>
      <h3>Milk Bowl</h3>
      <p>Just a tiny sip, please. Okay fine, the whole bowl. Don't tell my human 🤫</p>
    </div>
    <div class="card">
      <div class="card-icon">🍖</div>
      <h3>Chicken Bits</h3>
      <p>The premium stuff. I deserve it. I'm basically royalty 👑</p>
    </div>
  </div>
</section>

<!-- PLAY TIME -->
<section id="play">
  <h2 class="section-title">🧶 Play Time 🧶</h2>
  <div class="cards">
    <div class="card">
      <div class="card-icon">🧶</div>
      <h3>Yarn Ball</h3>
      <p>Roll, pounce, get tangled, repeat. It's a lifestyle 🌀</p>
    </div>
    <div class="card">
      <div class="card-icon">🪶</div>
      <h3>Feather Wand</h3>
      <p>I'm a fierce hunter when that feather dances. Rawr! 🦁</p>
    </div>
    <div class="card">
      <div class="card-icon">📦</div>
      <h3>Cardboard Box</h3>
      <p>If I fits, I sits. The box is mine now. You paid for it, but it's MINE 📦✨</p>
    </div>
    <div class="card">
      <div class="card-icon">🔴</div>
      <h3>Red Dot</h3>
      <p>The elusive red dot... one day I will catch it. One day... 🎯</p>
    </div>
    <div class="card">
      <div class="card-icon">🐭</div>
      <h3>Mouse Toy</h3>
      <p>I carry it around the house at midnight like a trophy 🏆</p>
    </div>
    <div class="card">
      <div class="card-icon">🪟</div>
      <h3>Bird Watching</h3>
      <p>Chattering at the window for hours. They're mocking me, I swear 🐦</p>
    </div>
  </div>
</section>

<!-- NAP TIME -->
<section id="nap">
  <h2 class="section-title">😴 Nap Time 😴</h2>
  <div class="cards">
    <div class="card">
      <div class="card-icon">☀️</div>
      <h3>Sunny Spot</h3>
      <p>Follow the sunbeam around the house like a tiny solar panel 🔆</p>
    </div>
    <div class="card">
      <div class="card-icon">💻</div>
      <h3>On the Keyboard</h3>
      <p>Oh, you're working? Let me help by sitting on your laptop 😸</p>
    </div>
    <div class="card">
      <div class="card-icon">🛋️</div>
      <h3>The Couch</h3>
      <p>Specifically, YOUR spot on the couch. Sorry not sorry 💅</p>
    </div>
    <div class="card">
      <div class="card-icon">🧺</div>
      <h3>Fresh Laundry</h3>
      <p>Warm clothes = warm bed. I'm basically a furry laundry monster 👕</p>
    </div>
  </div>
</section>

<!-- MEMORIES -->
<section id="memories">
  <h2 class="section-title">💝 Little Memories 💝</h2>
  <div class="memory-grid">
    <div class="memory">
      <div class="memory-date">📅 Day One</div>
      <h4>The day we met</h4>
      <p>You were so tiny, fitting in my palm. I knew you were mine forever 🐾</p>
    </div>
    <div class="memory">
      <div class="memory-date">📅 First Mischief</div>
      <h4>The knocked-over vase</h4>
      <p>I didn't do it. It was gravity. Gravity is to blame 🏺💥</p>
    </div>
    <div class="memory">
      <div class="memory-date">📅 3 AM Adventures</div>
      <h4>The zoomies</h4>
      <p>Racing through the hallway like I'm in the cat Olympics 🏃‍♂️💨</p>
    </div>
    <div class="memory">
      <div class="memory-date">📅 Quiet Moments</div>
      <h4>Purring on your lap</h4>
      <p>Just us, the soft blanket, and a million purrs 💕</p>
    </div>
    <div class="memory">
      <div class="memory-date">📅 The Gift</div>
      <h4>A "present" at the door</h4>
      <p>You're welcome, human. You needed this toy mouse 🐭🎁</p>
    </div>
    <div class="memory">
      <div class="memory-date">📅 Forever</div>
      <h4>My favorite human</h4>
      <p>Out of all the humans in the world, you're the one who opens the treats just right 🥰</p>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p style="font-size: 1.5rem;">Made with <span class="heart">❤️</span> for Fasfos</p>
  <p>🐾 Every paw print tells a story 🐾</p>
  <p style="margin-top: 15px; opacity: 0.8;">© 2026 Fasfos Inc. (Meow LLC)</p>
</footer>

<script>
  // Make cards interactive - meow on click
  document.querySelectorAll('.card').forEach(card => {
    card.addEventListener('click', () => {
      card.style.transform = 'scale(0.95)';
      setTimeout(() => card.style.transform = '', 150);
    });
  });

  // Parallax paws on mouse move
  document.addEventListener('mousemove', (e) => {
    const paws = document.querySelectorAll('.paw');
    const x = (e.clientX / window.innerWidth - 0.5) * 20;
    const y = (e.clientY / window.innerHeight - 0.5) * 20;
    paws.forEach((paw, i) => {
      paw.style.marginLeft = (x * (i % 3 + 1)) + 'px';
    });
  });
</script>

</body>
</html>
