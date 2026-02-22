<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cami turns 15</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;1,300;1,400&family=Dancing+Script:wght@500&family=Montserrat:wght@300;400&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    min-height: 100vh;
    background: #fce8ee;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Montserrat', sans-serif;
    overflow: hidden;
    position: relative;
  }

  /* paper texture */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("https://www.transparenttextures.com/patterns/natural-paper.png");
    opacity: 0.18;
    pointer-events: none;
    z-index: 0;
  }

  /* Petals */
  .petals { position: fixed; inset: 0; pointer-events: none; z-index: 1; overflow: hidden; }
  .petal {
    position: absolute;
    border-radius: 50% 0 50% 50%;
    filter: blur(0.8px);
    opacity: 0;
    animation: fall linear infinite;
  }
  @keyframes fall {
    0%   { opacity: 0; transform: translateY(0) rotateZ(0deg) rotateY(0deg) scale(0.5); }
    10%  { opacity: 0.6; }
    90%  { opacity: 0.5; }
    100% { opacity: 0; transform: translateY(110vh) rotateZ(360deg) rotateY(720deg) scale(0.7); }
  }

  /* Content */
  .container {
    position: relative;
    z-index: 2;
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0;
  }

  /* Title */
  .title {
    font-family: 'Dancing Script', cursive;
    font-size: clamp(3.5rem, 10vw, 7rem);
    color: #c9687e;
    line-height: 1;
    margin-bottom: 2.5rem;
    opacity: 0;
    animation: fadeUp 1s ease forwards 0.5s;
    drop-shadow: 0 2px 4px rgba(180,80,110,0.1);
  }

  .divider {
    width: 120px;
    height: 1px;
    background: rgba(140, 161, 141, 0.35);
    margin: 0 auto 2.5rem;
    opacity: 0;
    animation: fadeUp 1s ease forwards 0.7s;
  }

  /* Countdown row */
  .countdown {
    display: flex;
    align-items: center;
    gap: 0;
    background: rgba(255,255,255,0.05);
    backdrop-filter: blur(2px);
    border: 1px solid rgba(140,161,141,0.12);
    border-radius: 9999px;
    padding: 2.5rem 3.5rem;
    opacity: 0;
    animation: fadeUp 1s ease forwards 0.9s;
  }

  .unit {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 0 2rem;
  }

  .num {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(4rem, 10vw, 7rem);
    font-weight: 300;
    font-style: italic;
    color: #8ca18d;
    line-height: 1;
    letter-spacing: -0.03em;
    display: block;
    transition: transform 0.3s ease;
  }

  .num.tick {
    animation: pop 0.4s ease;
  }
  @keyframes pop {
    0%   { transform: scale(1);    color: #c9687e; }
    40%  { transform: scale(1.06); }
    100% { transform: scale(1);    color: #8ca18d; }
  }

  .label {
    font-family: 'Montserrat', sans-serif;
    font-size: 0.62rem;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: #b87080;
    margin-top: 0.6rem;
    opacity: 0.85;
  }

  .colon {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(3rem, 6vw, 5rem);
    font-weight: 300;
    color: rgba(140,161,141,0.25);
    line-height: 1;
    padding-bottom: 0.8rem;
  }

  /* Date line */
  .date-line {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: clamp(1rem, 2.5vw, 1.4rem);
    color: #8ca18d;
    margin-top: 2.2rem;
    opacity: 0;
    animation: fadeUp 1s ease forwards 1.2s;
  }

  /* vignette */
  body::after {
    content: '';
    position: fixed;
    inset: 0;
    box-shadow: inset 0 0 200px rgba(180, 100, 130, 0.06);
    pointer-events: none;
    z-index: 0;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(18px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  @media (max-width: 600px) {
    .countdown { padding: 1.8rem 1.2rem; gap: 0; }
    .unit { padding: 0 0.8rem; }
    .colon { display: none; }
  }
</style>
</head>
<body>

<div class="petals" id="petals"></div>

<div class="container">
  <h1 class="title">Cami turns 15</h1>
  <div class="divider"></div>

  <div class="countdown" id="countdown">
    <div class="unit">
      <span class="num" id="days">00</span>
      <span class="label">Días</span>
    </div>
    <div class="colon">:</div>
    <div class="unit">
      <span class="num" id="hours">00</span>
      <span class="label">Horas</span>
    </div>
    <div class="colon">:</div>
    <div class="unit">
      <span class="num" id="minutes">00</span>
      <span class="label">Minutos</span>
    </div>
    <div class="colon">:</div>
    <div class="unit">
      <span class="num" id="seconds">00</span>
      <span class="label">Segundos</span>
    </div>
  </div>

  <p class="date-line">Domingo, 15 de Marzo, 2026</p>
</div>

<script>
  // Petals
  const container = document.getElementById('petals');
  const colors = ['#F2D1D1', '#8CA18D', '#B35A77', '#f7b8c8', '#d4e8c0'];
  for (let i = 0; i < 35; i++) {
    const p = document.createElement('div');
    p.className = 'petal';
    const size = 10 + Math.random() * 12;
    p.style.cssText = `
      left: ${Math.random() * 100}vw;
      top: -20px;
      width: ${size}px;
      height: ${size * 1.2}px;
      background: ${colors[Math.floor(Math.random() * colors.length)]};
      animation-duration: ${14 + Math.random() * 12}s;
      animation-delay: ${Math.random() * 14}s;
    `;
    container.appendChild(p);
  }

  // Countdown
  const target = new Date('2026-03-15T14:00:00').getTime();
  const dEl = document.getElementById('days');
  const hEl = document.getElementById('hours');
  const mEl = document.getElementById('minutes');
  const sEl = document.getElementById('seconds');
  let prevS = null;

  function pad(n) { return String(n).padStart(2, '0'); }
  function tick(el, val) {
    el.textContent = pad(val);
    el.classList.remove('tick');
    void el.offsetWidth;
    el.classList.add('tick');
  }

  function update() {
    const diff = target - Date.now();
    if (diff <= 0) { dEl.textContent = hEl.textContent = mEl.textContent = sEl.textContent = '00'; return; }
    dEl.textContent = pad(Math.floor(diff / 86400000));
    hEl.textContent = pad(Math.floor((diff % 86400000) / 3600000));
    mEl.textContent = pad(Math.floor((diff % 3600000) / 60000));
    const s = Math.floor((diff % 60000) / 1000);
    if (s !== prevS) { tick(sEl, s); prevS = s; }
  }

  update();
  setInterval(update, 250);
</script>
</body>
</html>
