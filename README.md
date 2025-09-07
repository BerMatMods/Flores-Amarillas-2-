
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Flores Amarillas - Una Dedicatoria</title>

  <!-- Fuentes elegantes -->
  <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Playfair+Display:wght@700;800&family=Montserrat:wght@400;500&display=swap" rel="stylesheet">

  <style>
    *,
    *::after,
    *::before {
      padding: 0;
      margin: 0;
      box-sizing: border-box;
    }

    /* Fondo limpio: rosado suave */
    body {
      background: linear-gradient(135deg, #fdf2f8, #fce4ec, #f8bbd0);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: flex-start;
      align-items: center;
      overflow: hidden;
      font-family: 'Montserrat', sans-serif;
      position: relative;
      padding-top: 40px;
      cursor: pointer;
    }

    /* Contenedor principal */
    .content {
      position: relative;
      z-index: 2;
      width: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    /* --- Título grande --- */
    .main-title {
      font-family: 'Playfair Display', serif;
      font-size: 3.4em;
      font-weight: 800;
      color: #e0f209;
      text-shadow: 0 0 18px rgba(0,0,0,0.6);
      margin-bottom: 60px;
      animation: aparecer-titulo 2s ease-out forwards;
      opacity: 0;
      letter-spacing: 1px;
      text-align: center;
      position: relative;
    }

    .main-title::after {
      content: " 🌻💛";
      font-size: 1.7em;
      position: absolute;
      right: -80px;
      top: 50%;
      transform: translateY(-50%);
    }

    @keyframes aparecer-titulo {
      0% {
        opacity: 0;
        transform: translateY(-50px) scale(0.85);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    /* --- Carta de amor --- */
    .love-letter {
      width: 90vmin;
      max-width: 680px;
      background: rgba(255, 255, 255, 0.98);
      backdrop-filter: blur(12px);
      border-radius: 32px;
      box-shadow: 0 35px 80px rgba(0, 0, 0, 0.3);
      padding: 50px;
      text-align: center;
      z-index: 8;
      margin-bottom: 100px;
      border: 6px solid #e0f209;
      color: #4a235a;
      animation: aparecer-carta 2.5s ease-out forwards;
      opacity: 0;
      position: relative;
      overflow: hidden;
    }

    .love-letter::before {
      content: "🌻";
      position: absolute;
      top: 25px;
      left: 25px;
      font-size: 34px;
      animation: girar 8s infinite linear;
    }

    .love-letter::after {
      content: "💛";
      position: absolute;
      bottom: 25px;
      right: 25px;
      font-size: 32px;
      animation: latido 1.7s infinite ease-in-out;
    }

    @keyframes girar {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }

    @keyframes latido {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.35); }
    }

    .love-letter h2 {
      font-family: 'Dancing Script', cursive;
      font-size: 3.4em;
      color: #e0f209;
      margin-bottom: 25px;
      text-shadow: 0 0 14px rgba(0,0,0,0.4);
    }

    .love-letter p {
      font-family: 'Montserrat', sans-serif;
      font-size: 1.4em;
      line-height: 2.1;
      margin-bottom: 22px;
    }

    .love-letter .highlight {
      font-weight: 600;
      color: #d400ff;
    }

    .love-letter .highlight::after {
      content: " 🌻";
      font-size: 1.3em;
    }

    .love-letter .signature {
      font-family: 'Dancing Script', cursive;
      font-size: 2.7em;
      color: #e0f209;
      text-align: right;
      margin-top: 40px;
      font-weight: bold;
    }

    .love-letter .signature::before {
      content: " 💛 ";
    }

    @keyframes aparecer-carta {
      0% {
        opacity: 0;
        transform: translateY(-70px) rotate(-10deg);
      }
      100% {
        opacity: 1;
        transform: translateY(0) rotate(0);
      }
    }

    /* --- Contenedor de flores: ¡MÁS ABAJO QUE EL FONDO! --- */
    .flower-container {
      width: 100%;
      display: flex;
      justify-content: center;
      margin-top: 200px;   /* ¡Mucho más arriba del fondo! */
      margin-bottom: 220px; /* ¡Espacio para respirar! */
      z-index: 5;
      position: relative;
      transform: scale(0.8); /* Tamaño reducido, pero nítido */
      transform-origin: top;
    }

    .flower {
      position: relative;
    }

    /* --- Estilos originales de las flores (sin cambios) --- */
    .flower__glass {
      width: 20vmin;
      height: 30vmin;
      background-image: linear-gradient(to left, #142544, #1a9092);
      clip-path: polygon(0 0, 100% 0, 85% 100%, 15% 100%);
      opacity: 0.8;
      position: relative;
    }

    .flower__glass::after {
      content: "";
      position: absolute;
      bottom: 0;
      left: 0;
      background-color: #182843;
      width: 100%;
      height: 2vmin;
    }

    .flower__glass::before {
      content: "";
      position: absolute;
      bottom: 0;
      left: 0;
      background-image: linear-gradient(to left, #142544, #1b6d6e);
      width: 100%;
      height: 15vmin;
    }

    .f-wrapper {
      position: absolute;
      left: 45%;
      bottom: 2vmin;
    }

    .f-wrapper--2 {
      left: 50%;
      bottom: 5%;
      transform-origin: 10% left;
      transform: rotate(20deg);
    }

    .f-wrapper--3 {
      left: 30%;
      bottom: 5%;
      transform-origin: 10% left;
      transform: rotate(-10deg);
    }

    .f-wrapper--3 .flower__line {
      height: 45vmin;
      position: relative;
    }

    .f-wrapper--3 .flower__line::after {
      content: "";
      position: absolute;
      left: 0;
      top: 0;
      width: 6vmin;
      height: 6vmin;
      transform: translate(-69%, -30%) rotate(-5deg);
      border-radius: 10vmin 10vmin 0 0;
      border: 2vmin solid #104d4e;
      border-bottom: transparent;
      border-left: transparent;
    }

    .f-wrapper--3 .flower__line::before {
      content: "";
      position: absolute;
      left: -40%;
      top: -1%;
      width: 6vmin;
      height: 2vmin;
      transform-origin: right;
      transform: translate(-100%, -80%) rotate(-20deg);
      background-color: #104d4e;
      border-radius: 2vmin;
    }

    .f-wrapper--3 .flower__line {
      background-image: linear-gradient(to top, #142544, #104d4e);
    }

    .f-wrapper--2 .flower__line {
      height: 45vmin;
    }

    .f-wrapper--2 .f {
      transform: translateX(-50%) rotate(20deg);
    }

    .f-wrapper--3 .f {
      transform: translate(-350%, -50%) rotate(-120deg);
    }

    .f-wrapper--2 .flower__leaf:not(:first-child) {
      width: 3.8vmin;
      height: 10vmin;
      background-image: linear-gradient(to bottom, #ddee0e, #dbde1f, #92940f 99%);
    }

    .f-wrapper--3 .flower__leaf:not(:first-child) {
      width: 3.8vmin;
      height: 10vmin;
      background-image: linear-gradient(to bottom, #ddee0e, #dbde1f, #92940f 99%);
    }

    .f-wrapper--3 .flower__leaf--1 {
      width: 8vmin;
      height: 10vmin;
      bottom: 2vmin;
      background-color: #665027;
    }

    .f-wrapper--2 .flower__leaf--1 {
      width: 8vmin;
      height: 10vmin;
      bottom: 2vmin;
      background-color: #d5d80c;
    }

    .f-wrapper--2 .f .flower__leaf--8 {
      width: 10vmin;
      height: 9vmin;
      bottom: 3vmin;
      left: -30%;
      transform: rotate(-50deg);
      background-image: linear-gradient(to left bottom, #e0f209, #745d3a);
    }

    .f-wrapper--3 .f .flower__leaf--8 {
      width: 10vmin;
      height: 9vmin;
      left: -10% !important;
      background-image: linear-gradient(to left bottom, #e0f209, #745d3a);
    }

    .flower__line {
      width: 2vmin;
      height: 56vmin;
      background-image: linear-gradient(to left top, #82fdff 20%, #142544, #104d4e);
      border-radius: 4vmin;
    }

    .f {
      position: absolute;
      top: 1vmin;
      left: 50%;
      transform: translateX(-50%) rotate(-10deg);
      width: 2vmin;
      height: 2vmin;
    }

    .flower__leaf {
      position: absolute;
      left: 50%;
      bottom: 2vmin;
      transform: translateX(-50%);
      width: 5vmin;
      height: 14vmin;
      background-image: linear-gradient(to bottom, #e0f209, #9b9c34, #745d3a 99%);
      clip-path: ellipse(50% 50% at 50% 50%);
      transform-origin: center bottom;
      animation: open-flower 2s 1s backwards;
    }

    .flower__leaf--1 {
      width: 10vmin;
      height: 12vmin;
      bottom: 3vmin;
      border-radius: 50% 50% 50% 50% / 80% 80% 20% 20%;
      background-color: #e0f209;
      background-image: none;
      animation: open-flowe--middle 1.4s 1s backwards;
    }

    .flower__leaf--2 { transform: translateX(-50%) rotate(-30deg); }
    .flower__leaf--3 { transform: translateX(-50%) rotate(-50deg); }
    .flower__leaf--4 { transform: translateX(-50%) rotate(-70deg); }
    .flower__leaf--5 { transform: translateX(-50%) rotate(30deg); }
    .flower__leaf--6 { transform: translateX(-50%) rotate(50deg); }
    .flower__leaf--7 { transform: translateX(-50%) rotate(70deg); }

    .flower__leaf--8 {
      width: 13vmin;
      height: 11vmin;
      bottom: 6vmin;
      left: -30%;
      border-radius: 10vmin 2vmin 10vmin 2vmin;
      transform: rotate(-55deg);
      background-image: linear-gradient(to left bottom, #e0f209, #9b9c34, #745d3a 98%);
    }

    .flower__fall-down--yellow {
      animation: flower-fall-down-yellow 8s 1.2s linear forwards;
    }

    .flower__fall-down--pink {
      animation: flower-fall-down-pink 5s 1.2s linear forwards;
    }

    .flower__fall-down--purple {
      bottom: 4vmin;
      animation: flower-fall-down-purple 6s 1.2s linear forwards,
                 flower-falling 6s 7.2s linear infinite;
    }

    /* Animaciones originales (sin cambios) */
    @keyframes open-flower {
      0% { transform: translateX(-50%) rotate(0); }
    }

    @keyframes open-flowe--middle {
      0% {
        opacity: 0;
        transform: translateX(-50%) scale(0);
      }
      100% {
        opacity: 1;
        transform: translateX(-50%) scale(1);
      }
    }

    @keyframes flower-fall-down-pink {
      0% { transform: rotate(-55deg); }
      50% { transform: rotateX(-100deg); }
      100% { transform: translate(2vmin, 28vmin); }
    }

    @keyframes flower-fall-down-yellow {
      0% { transform: rotate(-55deg); }
      50% { bottom: 3vmin; transform: rotateX(-100deg); }
      100% { transform: translate(2vmin, 70vmin) rotate(150deg); }
    }

    @keyframes flower-fall-down-purple {
      0% { transform: rotate(-50deg); }
      25% { bottom: 1vmin; transform: rotateX(-100deg); perspective: 0px; }
      50% { perspective: 0px; transform: translate(-30vmin, 2vmin) rotate(90deg); }
      75% { perspective: 0px; transform: translate(-34vmin, -2vmin); }
      100% { transform-origin: center; transform: translate(-34vmin, -2vmin) rotateY(-80deg) rotateX(35deg); }
    }

    @keyframes flower-falling {
      0%, 100% { transform: translate(-34vmin, -2vmin) rotateY(-80deg) rotateX(35deg); }
      25% { transform: translate(-34.4vmin, -2vmin) rotateY(-84deg) rotateX(35deg); }
      50% { transform: translate(-32vmin, -4.2vmin) rotateY(-80deg) rotateX(35deg); }
      75% { transform: translate(-36vmin, 1.1vmin) rotateY(-80deg) rotateX(35deg); }
    }

    /* --- Animaciones decorativas --- */
    .bee {
      position: absolute;
      font-size: 28px;
      user-select: none;
      animation: volar 15s infinite linear;
      opacity: 0.95;
      z-index: 3;
      filter: drop-shadow(0 0 4px rgba(0,0,0,0.3));
    }

    @keyframes volar {
      0% { transform: translateX(-100px) translateY(0); }
      100% { transform: translateX(calc(100vw + 100px)) translateY(50px); }
    }

    .heart, .sunflower {
      position: absolute;
      user-select: none;
      z-index: 1;
      opacity: 0.65;
      animation: caer 14s infinite linear;
    }

    .heart { color: #ffeb3b; font-size: 22px; }
    .sunflower { font-size: 24px; }

    @keyframes caer {
      0% { transform: translateY(-100px); opacity: 0; }
      10% { opacity: 1; }
      100% { transform: translateY(120vh); opacity: 0; }
    }

    .explosion {
      position: absolute;
      pointer-events: none;
      z-index: 50;
    }

    .explosion .sunflower {
      position: absolute;
      font-size: 26px;
      animation: explotar 1.8s ease-out forwards;
      opacity: 1;
    }

    @keyframes explotar {
      0% {
        transform: translate(0, 0) scale(0.1);
        opacity: 0;
      }
      50% {
        opacity: 1;
      }
      100% {
        transform: translate(var(--tx), var(--ty)) scale(1.8);
        opacity: 0;
      }
    }

    /* --- WhatsApp Button --- */
    .whatsapp-link {
      position: relative;
      z-index: 10;
      margin-top: 20px;
      margin-bottom: 30px;
      text-align: center;
    }

    .whatsapp-link a {
      font-family: 'Montserrat', sans-serif;
      font-size: 1.1em;
      color: #e0f209;
      text-decoration: none;
      font-weight: 600;
      text-shadow: 0 0 8px rgba(0,0,0,0.5);
      background: rgba(255, 255, 255, 0.2);
      padding: 12px 24px;
      border-radius: 25px;
      border: 2px solid #e0f209;
      transition: all 0.3s ease;
      display: inline-block;
    }

    .whatsapp-link a:hover {
      background: rgba(224, 242, 9, 0.3);
      transform: scale(1.05);
    }

    /* --- Crédito --- */
    .credit {
      position: absolute;
      bottom: 25px;
      left: 50%;
      transform: translateX(-50%);
      font-family: 'Montserrat', sans-serif;
      font-size: 16px;
      color: rgba(224, 242, 9, 0.98);
      z-index: 100;
      pointer-events: none;
      user-select: none;
      background: rgba(0, 0, 0, 0.35);
      padding: 8px 14px;
      border-radius: 14px;
      box-shadow: 0 0 12px rgba(0,0,0,0.5);
      font-weight: 500;
    }
  </style>
</head>
<body>

  <!-- Contenido principal -->
  <div class="content">

    <!-- Título -->
    <div class="main-title">Flores Amarillas para Ti</div>

    <!-- Carta -->
    <div class="love-letter">
      <h2>Con todo mi corazón</h2>
      <p>
        Desde el primer momento en que sonreíste, 
        supe que en tu luz florecerían las <span class="highlight">flores amarillas</span> 
        de mi alma.
      </p>
      <p>
        No son solo pétalos ni colores... 
        son cada recuerdo, cada mirada, cada palabra tuya 
        que ilumina mi mundo como el sol.
      </p>
      <p>
        Hoy te las regalo, no en un jardín, 
        sino en cada latido, en cada sueño, 
        en cada verso que escribo pensando en ti.
      </p>
      <div class="signature">— Siempre tuyo</div>
    </div>

    <!-- Enlace a WhatsApp -->
    <div class="whatsapp-link">
      <a href="https://wa.me/930569195" target="_blank">
        💬 ¿Quieres una personalizada? Escríbeme por WhatsApp
      </a>
    </div>

    <!-- Flores: ¡BAJADAS AL MÁXIMO! -->
    <div class="flower-container">
      <div class="flower">
        <div class="f-wrapper">
          <div class="flower__line"></div>
          <div class="f">
            <div class="flower__leaf flower__leaf--1"></div>
            <div class="flower__leaf flower__leaf--2"></div>
            <div class="flower__leaf flower__leaf--3"></div>
            <div class="flower__leaf flower__leaf--4"></div>
            <div class="flower__leaf flower__leaf--5"></div>
            <div class="flower__leaf flower__leaf--6"></div>
            <div class="flower__leaf flower__leaf--7"></div>
            <div class="flower__leaf flower__leaf--8 flower__fall-down--yellow"></div>
          </div>
        </div>

        <div class="f-wrapper f-wrapper--2">
          <div class="flower__line"></div>
          <div class="f">
            <div class="flower__leaf flower__leaf--1"></div>
            <div class="flower__leaf flower__leaf--2"></div>
            <div class="flower__leaf flower__leaf--3"></div>
            <div class="flower__leaf flower__leaf--4"></div>
            <div class="flower__leaf flower__leaf--5"></div>
            <div class="flower__leaf flower__leaf--6"></div>
            <div class="flower__leaf flower__leaf--7"></div>
            <div class="flower__leaf flower__leaf--8 flower__fall-down--pink"></div>
          </div>
        </div>

        <div class="f-wrapper f-wrapper--3">
          <div class="flower__line"></div>
          <div class="f">
            <div class="flower__leaf flower__leaf--1"></div>
            <div class="flower__leaf flower__leaf--2"></div>
            <div class="flower__leaf flower__leaf--3"></div>
            <div class="flower__leaf flower__leaf--4"></div>
            <div class="flower__leaf flower__leaf--5"></div>
            <div class="flower__leaf flower__leaf--6"></div>
            <div class="flower__leaf flower__leaf--7"></div>
            <div class="flower__leaf flower__leaf--8 flower__fall-down--purple"></div>
          </div>
        </div>
        <div class="flower__glass"></div>
      </div>
    </div>

  </div>

  <!-- Crédito -->
  <div class="credit">By AnthZz Berrocal BerMatMods</div>

  <!-- Scripts -->
  <script>
    // Abejas
    function crearAbeja() {
      const bee = document.createElement('div');
      bee.className = 'bee';
      bee.textContent = '🐝';
      bee.style.top = Math.random() * 40 + 20 + 'vh';
      bee.style.animationDuration = (Math.random() * 7 + 12) + 's';
      document.body.appendChild(bee);
      setTimeout(() => bee.remove(), 20000);
    }
    setInterval(crearAbeja, 4000);
    crearAbeja();

    // Lluvia
    function crearElemento(clase, emoji) {
      const el = document.createElement('div');
      el.className = clase;
      el.textContent = emoji;
      el.style.left = Math.random() * 100 + 'vw';
      el.style.animationDuration = (Math.random() * 8 + 10) + 's';
      document.body.appendChild(el);
      setTimeout(() => el.remove(), 18000);
    }
    setInterval(() => crearElemento('heart', '💛'), 1000);
    setInterval(() => crearElemento('sunflower', '🌻'), 1500);

    // Explosión al tocar
    document.body.addEventListener('click', function(e) {
      const explosion = document.createElement('div');
      explosion.className = 'explosion';
      explosion.style.left = e.clientX + 'px';
      explosion.style.top = e.clientY + 'px';

      for (let i = 0; i < 16; i++) {
        const sunflower = document.createElement('div');
        sunflower.className = 'sunflower';
        sunflower.textContent = '🌻';
        const angle = (i / 16) * Math.PI * 2;
        const distance = 90 + Math.random() * 160;
        sunflower.style.setProperty('--tx', `${Math.cos(angle) * distance}px`);
        sunflower.style.setProperty('--ty', `${Math.sin(angle) * distance}px`);
        explosion.appendChild(sunflower);
      }

      document.body.appendChild(explosion);
      setTimeout(() => explosion.remove(), 1900);
    });
  </script>

</body>
</html>
