# Vivitrini
Fotosgoto
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <title>Portafolio Fotográfico - Aamn</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root {
      --bg: #050509;
      --bg-alt: #0d0d15;
      --accent: #f5b400;
      --text: #f5f5f5;
      --muted: #aaaaaa;
      --card: #151520;
      --accent-soft: rgba(245,180,0,0.12);
      --radius: 14px;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: radial-gradient(circle at top, #181830 0, #050509 55%);
      color: var(--text);
      line-height: 1.6;
    }
    a { color: var(--accent); text-decoration: none; }
    img { max-width: 100%; display: block; border-radius: 12px; }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(16px);
      background: linear-gradient(to bottom, rgba(5,5,9,0.95), rgba(5,5,9,0.75), transparent);
      border-bottom: 1px solid rgba(255,255,255,0.04);
    }
    .nav {
      max-width: 1100px;
      margin: 0 auto;
      padding: 14px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }
    .logo {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      font-size: 13px;
    }
    .logo-mark {
      width: 26px;
      height: 26px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 20%, #ffe9a6, #f5b400 45%, #f08a00 80%);
      box-shadow: 0 0 18px rgba(245,180,0,0.7);
    }
    .nav-links {
      display: flex;
      gap: 18px;
      font-size: 14px;
    }
    .nav-links a {
      color: var(--muted);
      padding: 4px 0;
      position: relative;
    }
    .nav-links a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -4px;
      width: 0;
      height: 2px;
      background: linear-gradient(90deg, #f5b400, #ffdd80);
      transition: width 0.2s ease;
    }
    .nav-links a:hover::after { width: 100%; }
    .nav-cta {
      padding: 7px 14px;
      border-radius: 999px;
      border: 1px solid rgba(245,180,0,0.6);
      background: radial-gradient(circle at top left, rgba(245,180,0,0.18), transparent 60%);
      font-size: 13px;
      color: #ffe9b0;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    main {
      max-width: 1100px;
      margin: 0 auto;
      padding: 26px 20px 60px;
    }

    /* Hero */
    .hero {
      display: grid;
      grid-template-columns: minmax(0, 1.4fr) minmax(0, 1fr);
      gap: 32px;
      align-items: center;
      padding: 26px 0 40px;
    }
    .hero-kicker {
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      color: var(--muted);
      margin-bottom: 10px;
    }
    .hero-title {
      font-size: clamp(32px, 4vw, 40px);
      font-weight: 650;
      line-height: 1.1;
      margin-bottom: 14px;
    }
    .hero-title span {
      background: linear-gradient(120deg, #ffe9a6, #f5b400, #ff9f40);
      -webkit-background-clip: text;
      color: transparent;
    }
    .hero-sub {
      color: var(--muted);
      font-size: 14px;
      max-width: 420px;
      margin-bottom: 18px;
    }
    .hero-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 20px;
    }
    .tag {
      font-size: 11px;
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.08);
      background: rgba(255,255,255,0.02);
      color: var(--muted);
    }
    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
    }
    .btn-primary {
      padding: 9px 18px;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      font-size: 13px;
      font-weight: 500;
      background: linear-gradient(120deg, #f5b400, #ff9f40);
      color: #1a1200;
      box-shadow: 0 0 22px rgba(245,180,0,0.45);
    }
    .btn-ghost {
      padding: 8px 14px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.12);
      background: rgba(10,10,18,0.9);
      color: var(--muted);
      font-size: 13px;
      cursor: pointer;
    }
    .hero-meta {
      display: flex;
      gap: 18px;
      margin-top: 14px;
      font-size: 11px;
      color: var(--muted);
    }
    .hero-meta strong { color: #f5d27a; }

    .hero-photo {
      position: relative;
    }
    .hero-frame {
      border-radius: 22px;
      padding: 10px;
      background: radial-gradient(circle at top, #26263c, #050509 70%);
      border: 1px solid rgba(255,255,255,0.06);
      box-shadow:
        0 24px 60px rgba(0,0,0,0.85),
        0 0 0 1px rgba(255,255,255,0.02);
    }
    .hero-photo-main {
      aspect-ratio: 4 / 5;
      background-image: linear-gradient(145deg, #111827, #020617);
      position: relative;
      overflow: hidden;
    }
    .hero-photo-main::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image:
        radial-gradient(circle at 20% 0, rgba(245,180,0,0.35), transparent 55%),
        radial-gradient(circle at 80% 100%, rgba(59,130,246,0.35), transparent 55%);
      mix-blend-mode: screen;
      opacity: 0.9;
    }
    .hero-photo-main::after {
      content: "";
      position: absolute;
      inset: 12%;
      border-radius: 18px;
      border: 1px solid rgba(255,255,255,0.12);
      box-shadow: inset 0 0 40px rgba(0,0,0,0.9);
    }
    .hero-chip {
      position: absolute;
      left: 16px;
      top: 16px;
      padding: 6px 10px;
      border-radius: 999px;
      background: rgba(5,5,9,0.82);
      border: 1px solid rgba(255,255,255,0.12);
      font-size: 11px;
      color: var(--muted);
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .hero-chip-dot {
      width: 7px;
      height: 7px;
      border-radius: 999px;
      background: #22c55e;
      box-shadow: 0 0 10px rgba(34,197,94,0.9);
    }
    .hero-stat {
      position: absolute;
      right: 16px;
      bottom: 16px;
      padding: 8px 10px;
      border-radius: 14px;
      background: rgba(5,5,9,0.9);
      border: 1px solid rgba(255,255,255,0.12);
      font-size: 11px;
      color: var(--muted);
      min-width: 120px;
    }
    .hero-stat strong {
      display: block;
      font-size: 14px;
      color: #f5d27a;
    }

    /* Sections */
    section {
      margin-top: 40px;
    }
    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 12px;
      margin-bottom: 18px;
    }
    .section-title {
      font-size: 18px;
      font-weight: 600;
    }
    .section-sub {
      font-size: 13px;
      color: var(--muted);
    }

    /* Grid */
    .grid {
      display: grid;
      gap: 18px;
    }
    @media (min-width: 720px) {
      .grid-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
      .grid-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }

    .card {
      background: radial-gradient(circle at top left, rgba(255,255,255,0.02), transparent 55%);
      border-radius: var(--radius);
      border: 1px solid rgba(255,255,255,0.06);
      padding: 14px;
      position: relative;
      overflow: hidden;
    }
    .card::before {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at top, rgba(245,180,0,0.08), transparent 55%);
      opacity: 0.7;
      pointer-events: none;
    }
    .card-inner { position: relative; z-index: 1; }
    .card-title {
      font-size: 14px;
      font-weight: 500;
      margin-bottom: 4px;
    }
    .card-text {
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 8px;
    }
    .pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 11px;
      padding: 3px 8px;
      border-radius: 999px;
      background: rgba(0,0,0,0.45);
      border: 1px solid rgba(255,255,255,0.08);
      color: var(--muted);
    }

    /* Gallery placeholders */
    .thumb {
      aspect-ratio: 4 / 3;
      border-radius: 10px;
      background: radial-gradient(circle at 20% 0, #f5b400, #020617 60%);
      margin-bottom: 10px;
      position: relative;
      overflow: hidden;
    }
    .thumb::after {
      content: "";
      position: absolute;
      inset: 18%;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.12);
      opacity: 0.7;
    }

    /* Services */
    .service-list {
      display: grid;
      gap: 12px;
    }
    @media (min-width: 720px) {
      .service-list { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    }
    .service {
      font-size: 12px;
      color: var(--muted);
    }
    .service strong {
      display: block;
      font-size: 13px;
      color: var(--text);
      margin-bottom: 4px;
    }

    /* Contact */
    .contact {
      display: grid;
      gap: 18px;
    }
    @media (min-width: 720px) {
      .contact { grid-template-columns: 1.2fr 1fr; }
    }
    .contact-info {
      font-size: 13px;
      color: var(--muted);
    }
    .contact-info p { margin-bottom: 8px; }
    .contact-info a { color: #f5d27a; }

    form {
      background: var(--bg-alt);
      border-radius: var(--radius);
      border: 1px solid rgba(255,255,255,0.08);
      padding: 14px;
      font-size: 13px;
    }
    label {
      display: block;
      margin-bottom: 4px;
      font-size: 12px;
      color: var(--muted);
    }
    input, textarea {
      width: 100%;
      padding: 7px 9px;
      border-radius: 8px;
      border: 1px solid rgba(255,255,255,0.12);
      background: rgba(5,5,9,0.9);
      color: var(--text);
      font-family: inherit;
      font-size: 13px;
      margin-bottom: 10px;
    }
    textarea { min-height: 80px; resize: vertical; }
    button[type="submit"] {
      margin-top: 4px;
      width: 100%;
      padding: 8px 0;
      border-radius: 999px;
      border: none;
      background: linear-gradient(120deg, #f5b400, #ff9f40);
      color: #1a1200;
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
    }

    footer {
      max-width: 1100px;
      margin: 0 auto;
      padding: 18px 20px 30px;
      font-size: 11px;
      color: var(--muted);
      border-top: 1px solid rgba(255,255,255,0.04);
      display: flex;
      justify-content: space-between;
      gap: 10px;
    }

    @media (max-width: 720px) {
      .hero { grid-template-columns: minmax(0, 1fr); }
      .hero-photo { order: -1; }
      .nav-links { display: none; }
    }
  </style>
</head>
<body>
  <header id="top">
    <div class="nav">
      <div class="logo">
        <div class="logo-mark"></div>
        <span>Aamn · Fotografía</span>
      </div>
      <nav class="nav-links">
        <a href="#portafolio">Portafolio</a>
        <a href="#servicios">Servicios</a>
        <a href="#sobre-mi">Sobre mí</a>
        <a href="#contacto">Contacto</a>
      </nav>
      <a href="#contacto" class="nav-cta">Reservar sesión ▸</a>
    </div>
  </header>

  <main>
    <!-- HERO -->
    <section class="hero">
      <div>
        <div class="hero-kicker">Portafolio fotográfico comercial</div>
        <h1 class="hero-title">
          Imágenes que <span>elevan tu marca</span> y cuentan historias reales.
        </h1>
        <p class="hero-sub">
          Fotografía profesional para marcas, productos y proyectos que necesitan
          verse tan bien como lo que prometen. Desde retratos hasta campañas
          completas, cada imagen está pensada para generar impacto.
        </p>
        <div class="hero-tags">
          <span class="tag">Fotografía de producto</span>
          <span class="tag">Retrato & lifestyle</span>
          <span class="tag">Contenido para redes</span>
          <span class="tag">E‑commerce</span>
        </div>
        <div class="hero-actions">
          <a href="#portafolio"><button class="btn-primary">Ver portafolio</button></a>
          <a href="#contacto"><button class="btn-ghost">Hablar sobre un proyecto</button></a>
        </div>
        <div class="hero-meta">
          <span><strong>+100</strong> sesiones realizadas</span>
          <span><strong>Marcas</strong> y proyectos personales</span>
        </div>
      </div>

      <div class="hero-photo">
        <div class="hero-frame">
          <div class="hero-photo-main">
            <div class="hero-chip">
              <span class="hero-chip-dot"></span>
              Sesión en progreso
            </div>
            <div class="hero-stat">
              <strong>Look & Feel</strong>
              Luz cuidada, color consistente y foco en el detalle.
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PORTAFOLIO -->
    <section id="portafolio">
      <div class="section-header">
        <div>
          <h2 class="section-title">Portafolio seleccionado</h2>
          <p class="section-sub">
            Una muestra de proyectos recientes. Reemplazá estos bloques con tus fotos reales.
          </p>
        </div>
      </div>

      <div class="grid grid-3">
        <article class="card">
          <div class="card-inner">
            <div class="thumb"></div>
            <h3 class="card-title">Producto · E‑commerce</h3>
            <p class="card-text">
              Fotografías limpias y consistentes para catálogos online, pensadas para convertir visitas en ventas.
            </p>
            <span class="pill">Luz controlada · Fondo neutro</span>
          </div>
        </article>

        <article class="card">
          <div class="card-inner">
            <div class="thumb"></div>
            <h3 class="card-title">Lifestyle · Marca</h3>
            <p class="card-text">
              Escenas reales que muestran el producto en uso, conectando con la vida cotidiana de tus clientes.
            </p>
            <span class="pill">Storytelling visual</span>
          </div>
        </article>

        <article class="card">
          <div class="card-inner">
            <div class="thumb"></div>
            <h3 class="card-title">Retrato profesional</h3>
            <p class="card-text">
              Retratos para perfiles, equipos y comunicación corporativa, con una estética cercana y cuidada.
            </p>
            <span class="pill">Ideal para LinkedIn y webs</span>
          </div>
        </article>
      </div>
    </section>

    <!-- SERVICIOS -->
    <section id="servicios">
      <div class="section-header">
        <div>
          <h2 class="section-title">Servicios</h2>
          <p class="section-sub">
            Pensados para marcas, emprendedores y proyectos personales que necesitan imagen profesional.
          </p>
        </div>
      </div>

      <div class="service-list">
        <div class="service">
          <strong>Fotografía de producto</strong>
          Ideal para catálogos, tiendas online y lanzamientos. Opciones de fondo neutro o ambientado.
        </div>
        <div class="service">
          <strong>Contenido para redes</strong>
          Packs mensuales de fotos para mantener tus redes activas, coherentes y alineadas a tu marca.
        </div>
        <div class="service">
          <strong>Retrato & corporativo</strong>
          Sesiones para profesionales, equipos y empresas que quieren comunicar confianza y cercanía.
        </div>
      </div>
    </section>

    <!-- SOBRE MÍ -->
    <section id="sobre-mi">
      <div class="section-header">
        <div>
          <h2 class="section-title">Sobre mí</h2>
          <p class="section-sub">
            Un poco de contexto detrás de la cámara.
          </p>
        </div>
      </div>

      <div class="grid grid-2">
        <div class="card">
          <div class="card-inner">
            <p class="card-text">
              Soy Aamn, fotógrafo enfocado en crear imágenes claras, honestas y funcionales. Me interesa tanto
              la estética como el objetivo: que cada foto tenga un propósito concreto, ya sea vender, comunicar
              o emocionar.
            </p>
            <p class="card-text">
              Trabajo con luz natural y artificial según el proyecto, y cuido especialmente el color y la
              coherencia visual para que tu marca se vea sólida en todos los canales.
            </p>
          </div>
        </div>
        <div class="card">
          <div class="card-inner">
            <p class="card-text">
              Podés adaptar este texto a tu historia real: años de experiencia, formación, clientes con los que
              trabajaste, ciudades donde trabajás, etc.
            </p>
            <p class="card-text">
              Si ya tenés logros (publicaciones, campañas, exposiciones), agregalos acá para reforzar tu perfil
              profesional.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- CONTACTO -->
    <section id="contacto">
      <div class="section-header">
        <div>
          <h2 class="section-title">Contacto</h2>
          <p class="section-sub">
            Contame qué necesitás y armamos algo a medida.
          </p>
        </div>
      </div>

      <div class="contact">
        <div class="contact-info">
          <p>
            📍 Oberá, Misiones, Argentina (podés cambiar esto si querés trabajar remoto o en otras ciudades).
          </p>
          <p>
            ✉️ Email: <a href="mailto:tuemail@ejemplo.com">tuemail@ejemplo.com</a><br />
            📱 WhatsApp: <a href="https://wa.me/5490000000000" target="_blank">+54 9 0000 0000</a><br />
            📷 Instagram: <a href="https://instagram.com/tuusuario" target="_blank">@tuusuario</a>
          </p>
          <p>
            Podés reemplazar estos datos por los tuyos reales. Si no querés mostrar teléfono, dejá solo email o redes.
          </p>
        </div>

        <form>
          <label for="nombre">Nombre</label>
          <input id="nombre" name="nombre" type="text" placeholder="Tu nombre o el de tu marca" />

          <label for="correo">Email</label>
          <input id="correo" name="correo" type="email" placeholder="tucorreo@ejemplo.com" />

          <label for="mensaje">Mensaje</label>
          <textarea id="mensaje" name="mensaje" placeholder="Contame qué tipo de sesión o proyecto tenés en mente."></textarea>

          <button type="submit">Enviar mensaje</button>
        </form>
      </div>
    </section>
  </main>

  <footer>
    <span>© <span id="year"></span> Aamn · Portafolio fotográfico</span>
    <span><a href="#top">Volver arriba</a></span>
  </footer>

  <script>
    document.getElementById("year").textContent = new Date().getFullYear();
  </script>
</body>
</html>
