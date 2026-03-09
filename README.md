# klemto-portfolio[index (1).html](https://github.com/user-attachments/files/25849129/index.1.html)
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Klemto｜Graphiste</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #f7f5f0;
      --fg: #111;
      --muted: #888;
      --border: #e0ddd7;
      --serif: 'Instrument Serif', Georgia, serif;
      --sans: 'DM Sans', sans-serif;
    }

    html { scroll-behavior: smooth; }
    body { background: var(--bg); color: var(--fg); font-family: var(--sans); overflow-x: hidden; }

    /* NAV */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1.4rem 2.5rem;
      background: rgba(247,245,240,0.88);
      backdrop-filter: blur(16px);
      border-bottom: 1px solid transparent;
      transition: border-color 0.3s, padding 0.3s;
    }
    nav.scrolled { border-color: var(--border); padding: 1rem 2.5rem; }
    .nav-logo { font-family: var(--serif); font-size: 1.25rem; color: var(--fg); text-decoration: none; }
    .nav-links { display: flex; align-items: center; gap: 2.5rem; list-style: none; }
    .nav-links a { font-size: 0.82rem; font-weight: 500; color: var(--muted); text-decoration: none; letter-spacing: 0.05em; transition: color 0.2s; }
    .nav-links a:hover { color: var(--fg); }
    .nav-dot { display: flex; align-items: center; gap: 0.5rem; font-size: 0.75rem; font-weight: 500; color: var(--muted); }
    .nav-dot::before { content: ''; width: 7px; height: 7px; border-radius: 50%; background: #22c55e; display: block; animation: pulse 2s infinite; }
    @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.4} }
    .hamburger { display:none; flex-direction:column; gap:5px; background:none; border:none; cursor:pointer; padding:4px; }
    .hamburger span { width:22px; height:1.5px; background:var(--fg); display:block; }

    /* MOBILE MENU */
    .mobile-menu {
      display:none; position:fixed; inset:0; background:var(--bg); z-index:200;
      flex-direction:column; align-items:center; justify-content:center; gap:2rem;
    }
    .mobile-menu.open { display:flex; }
    .mobile-menu a { font-family:var(--serif); font-size:2.5rem; color:var(--fg); text-decoration:none; }
    .mobile-close { position:absolute; top:1.5rem; right:1.8rem; background:none; border:none; font-size:1.5rem; cursor:pointer; color:var(--fg); }

    /* HERO */
    #hero { min-height:100vh; display:grid; grid-template-columns:1fr 1fr; padding-top:4.5rem; }
    .hero-left {
      display:flex; flex-direction:column; justify-content:flex-end;
      padding:4rem 2.5rem; border-right:1px solid var(--border);
    }
    .hero-tag { font-size:0.72rem; font-weight:600; letter-spacing:0.12em; text-transform:uppercase; color:var(--muted); margin-bottom:1.8rem; }
    .hero-name { font-family:var(--serif); font-size:clamp(3rem,6vw,6rem); line-height:1.0; font-weight:400; margin-bottom:1.5rem; }
    .hero-name em { font-style:italic; color:var(--muted); }
    .hero-desc { font-size:1rem; font-weight:300; color:var(--muted); line-height:1.8; max-width:360px; margin-bottom:3rem; }
    .hero-actions { display:flex; gap:1rem; align-items:center; flex-wrap:wrap; }
    .btn-dark {
      display:inline-flex; align-items:center; gap:0.5rem;
      background:var(--fg); color:var(--bg);
      padding:0.75rem 1.6rem; font-size:0.82rem; font-weight:600;
      letter-spacing:0.06em; text-transform:uppercase; text-decoration:none;
      border-radius:100px; transition:opacity 0.2s, transform 0.2s;
    }
    .btn-dark:hover { opacity:0.75; transform:translateY(-1px); }
    .btn-outline {
      display:inline-flex; align-items:center;
      border:1px solid var(--border); color:var(--fg);
      padding:0.75rem 1.6rem; font-size:0.82rem; font-weight:500;
      text-decoration:none; border-radius:100px;
      transition:border-color 0.2s, transform 0.2s;
    }
    .btn-outline:hover { border-color:var(--fg); transform:translateY(-1px); }
    .hero-right { position:relative; overflow:hidden; background:#e8e4dc; }
    .hero-right img { width:100%; height:100%; object-fit:cover; display:block; }
    .hero-scroll-hint {
      position:absolute; bottom:2rem; right:2rem;
      display:flex; align-items:center; gap:0.6rem;
      font-size:0.7rem; font-weight:500; color:rgba(0,0,0,0.35);
      letter-spacing:0.1em; text-transform:uppercase;
    }
    .hero-scroll-hint::before { content:''; width:24px; height:1px; background:rgba(0,0,0,0.25); }

    /* MARQUEE */
    .marquee-wrap { border-top:1px solid var(--border); border-bottom:1px solid var(--border); overflow:hidden; padding:0.85rem 0; }
    .marquee-track { display:inline-flex; gap:3rem; white-space:nowrap; animation:marquee 28s linear infinite; }
    .marquee-track span { font-size:0.76rem; font-weight:500; letter-spacing:0.1em; text-transform:uppercase; color:var(--muted); }
    .marquee-track .sep { color:var(--border); }
    @keyframes marquee { 0%{transform:translateX(0)} 100%{transform:translateX(-50%)} }

    /* SLIDER */
    #slider { padding:4.5rem 0; }
    .slider-header { display:flex; align-items:baseline; justify-content:space-between; padding:0 2.5rem 2rem; }
    .slider-header h2 { font-family:var(--serif); font-size:clamp(1.6rem,3vw,2.5rem); font-weight:400; }
    .slider-nav { display:flex; gap:0.6rem; }
    .slider-btn {
      width:40px; height:40px; border-radius:50%;
      border:1px solid var(--border); background:transparent;
      cursor:pointer; font-size:1rem; color:var(--fg);
      display:flex; align-items:center; justify-content:center;
      transition:background 0.2s, border-color 0.2s, color 0.2s;
    }
    .slider-btn:hover { background:var(--fg); color:var(--bg); border-color:var(--fg); }
    .slider-track-wrap { overflow:hidden; padding:0 2.5rem; }
    .slider-track { display:flex; gap:1rem; transition:transform 0.5s cubic-bezier(0.4,0,0.2,1); }
    .slide { flex-shrink:0; width:calc((100% - 3rem)/4); aspect-ratio:16/9; overflow:hidden; border-radius:6px; background:#e2ddd6; }
    .slide img { width:100%; height:100%; object-fit:cover; display:block; transition:transform 0.5s ease; }
    .slide:hover img { transform:scale(1.04); }

    /* PROJECTS */
    #projects { padding:4.5rem 2.5rem; }
    .projects-header { display:flex; align-items:baseline; justify-content:space-between; margin-bottom:2.5rem; }
    .projects-header h2 { font-family:var(--serif); font-size:clamp(1.6rem,3vw,2.5rem); font-weight:400; }
    .view-all { font-size:0.78rem; font-weight:600; letter-spacing:0.08em; text-transform:uppercase; color:var(--muted); text-decoration:none; transition:color 0.2s; }
    .view-all:hover { color:var(--fg); }
    .projects-grid { display:grid; grid-template-columns:repeat(2,1fr); gap:1px; background:var(--border); border:1px solid var(--border); border-radius:8px; overflow:hidden; }
    .project-card { background:var(--bg); overflow:hidden; cursor:pointer; }
    .project-img { aspect-ratio:16/9; overflow:hidden; background:#e2ddd6; }
    .project-img img { width:100%; height:100%; object-fit:cover; display:block; transition:transform 0.5s ease; }
    .project-card:hover .project-img img { transform:scale(1.04); }
    .project-info { padding:1.2rem 1.5rem; display:flex; align-items:center; justify-content:space-between; border-top:1px solid var(--border); }
    .project-info h3 { font-size:0.92rem; font-weight:600; }
    .project-meta { font-size:0.75rem; color:var(--muted); margin-top:0.15rem; }
    .project-arrow { font-size:0.95rem; color:var(--muted); transition:transform 0.2s, color 0.2s; }
    .project-card:hover .project-arrow { transform:translate(3px,-3px); color:var(--fg); }

    /* FOOTER / CONTACT */
    #footer-section { border-top:1px solid var(--border); display:grid; grid-template-columns:1fr 1fr; }
    .footer-left { padding:4rem 2.5rem; border-right:1px solid var(--border); display:flex; flex-direction:column; justify-content:space-between; min-height:380px; }
    .footer-left h2 { font-family:var(--serif); font-size:clamp(2rem,4vw,3.5rem); font-weight:400; line-height:1.1; margin-bottom:2.5rem; }
    .footer-left h2 em { font-style:italic; color:var(--muted); }
    .footer-email {
      display:inline-flex; align-items:center; gap:0.7rem;
      text-decoration:none; color:var(--fg);
      border:1px solid var(--border); border-radius:100px;
      padding:0.75rem 1.4rem; font-size:0.82rem; font-weight:600;
      letter-spacing:0.03em; width:fit-content;
      transition:border-color 0.2s, background 0.2s, color 0.2s;
    }
    .footer-email:hover { border-color:var(--fg); background:var(--fg); color:var(--bg); }
    .footer-copy { font-size:0.72rem; color:var(--muted); margin-top:auto; padding-top:2.5rem; }
    .footer-right { padding:4rem 2.5rem; display:flex; flex-direction:column; justify-content:space-between; }
    .footer-links { display:flex; flex-direction:column; }
    .footer-link {
      display:flex; align-items:center; justify-content:space-between;
      text-decoration:none; color:var(--fg);
      padding:1.1rem 0; border-bottom:1px solid var(--border);
      font-size:0.92rem; font-weight:500;
      transition:color 0.2s;
    }
    .footer-link:first-child { border-top:1px solid var(--border); }
    .footer-link:hover { color:var(--muted); }
    .footer-link span { font-size:0.85rem; transition:transform 0.2s; }
    .footer-link:hover span { transform:translate(2px,-2px); }
    .copy-wrap { margin-top:2.5rem; }
    .copy-wrap p { font-size:0.72rem; font-weight:600; letter-spacing:0.08em; text-transform:uppercase; color:var(--muted); margin-bottom:0.7rem; }
    .copy-btn {
      display:inline-flex; align-items:center; gap:0.4rem;
      font-size:0.78rem; font-weight:600; letter-spacing:0.05em;
      background:none; border:1px solid var(--border); border-radius:100px;
      padding:0.5rem 1.1rem; cursor:pointer; color:var(--fg);
      transition:background 0.2s, color 0.2s, border-color 0.2s;
    }
    .copy-btn:hover { background:var(--fg); color:var(--bg); border-color:var(--fg); }

    /* REVEAL */
    .reveal { opacity:0; transform:translateY(18px); transition:opacity 0.65s ease, transform 0.65s ease; }
    .reveal.visible { opacity:1; transform:translateY(0); }

    /* RESPONSIVE */
    @media (max-width:900px) {
      #hero { grid-template-columns:1fr; }
      .hero-right { height:60vw; }
      .hero-left { border-right:none; padding:3rem 1.5rem; }
      #footer-section { grid-template-columns:1fr; }
      .footer-left { border-right:none; border-bottom:1px solid var(--border); min-height:auto; }
      .projects-grid { grid-template-columns:1fr; }
      .slide { width:calc((100% - 1rem)/2); }
      .nav-links { display:none; }
      .nav-dot { display:none; }
      .hamburger { display:flex; }
    }
    @media (max-width:540px) {
      nav { padding:1.2rem 1.2rem; }
      .hero-left { padding:2.5rem 1.2rem; }
      #projects { padding:3.5rem 1.2rem; }
      .slider-header { padding:0 1.2rem 1.5rem; }
      .slider-track-wrap { padding:0 1.2rem; }
      #footer-section > * { padding:3rem 1.2rem; }
      .slide { width:78vw; }
    }
  </style>
</head>
<body>

<!-- MOBILE MENU -->
<div class="mobile-menu" id="mobileMenu">
  <button class="mobile-close" onclick="document.getElementById('mobileMenu').classList.remove('open')">✕</button>
  <a href="#projects" onclick="document.getElementById('mobileMenu').classList.remove('open')">Projects</a>
  <a href="#footer-section" onclick="document.getElementById('mobileMenu').classList.remove('open')">Contact</a>
</div>

<!-- NAV -->
<nav id="navbar">
  <a href="#" class="nav-logo">Klemto</a>
  <ul class="nav-links">
    <li><a href="#projects">Projects</a></li>
    <li><a href="#footer-section">Contact</a></li>
  </ul>
  <div class="nav-dot">Available for projects</div>
  <button class="hamburger" onclick="document.getElementById('mobileMenu').classList.add('open')">
    <span></span><span></span><span></span>
  </button>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-left">
    <p class="hero-tag">Graphiste & Designer — Lille, France</p>
    <h1 class="hero-name">KLEMTO<br><em>(Clément)</em></h1>
    <p class="hero-desc">Je suis un graphiste qui crée des visuels impactants pour des créateurs de contenus, marques, artistes...</p>
    <div class="hero-actions">
      <a href="#footer-section" class="btn-dark">Contact me →</a>
      <a href="#projects" class="btn-outline">Voir les projets</a>
    </div>
  </div>
  <div class="hero-right">
    <img src="https://framerusercontent.com/images/CbxyghyENyHVX3ltPyN9lv1U95A.jpg" alt="Klemto" />
    <div class="hero-scroll-hint">Scroll</div>
  </div>
</section>

<!-- MARQUEE -->
<div class="marquee-wrap">
  <div class="marquee-track">
    <span>Miniatures YouTube</span><span class="sep"> — </span>
    <span>Identité Visuelle</span><span class="sep"> — </span>
    <span>+300 Projets</span><span class="sep"> — </span>
    <span>+150M de Vues</span><span class="sep"> — </span>
    <span>100% Satisfaits</span><span class="sep"> — </span>
    <span>Design Graphique</span><span class="sep"> — </span>
    <span>Créateurs & Marques</span><span class="sep"> — </span>
    <span>Miniatures YouTube</span><span class="sep"> — </span>
    <span>Identité Visuelle</span><span class="sep"> — </span>
    <span>+300 Projets</span><span class="sep"> — </span>
    <span>+150M de Vues</span><span class="sep"> — </span>
    <span>100% Satisfaits</span><span class="sep"> — </span>
    <span>Design Graphique</span><span class="sep"> — </span>
    <span>Créateurs & Marques</span><span class="sep"> — </span>
  </div>
</div>

<!-- SLIDER -->
<section id="slider" class="reveal">
  <div class="slider-header">
    <h2>Aperçu</h2>
    <div class="slider-nav">
      <button class="slider-btn" id="sliderPrev">←</button>
      <button class="slider-btn" id="sliderNext">→</button>
    </div>
  </div>
  <div class="slider-track-wrap">
    <div class="slider-track" id="sliderTrack">
      <div class="slide"><img src="https://framerusercontent.com/images/YZAyTfCbVWBRvkapN5Nlj48KZQ.jpg" alt="" loading="lazy" /></div>
      <div class="slide"><img src="https://framerusercontent.com/images/uFVHXceM1D7LqFg3V9NalAbjI.jpg" alt="" loading="lazy" /></div>
      <div class="slide"><img src="https://framerusercontent.com/images/i5iJjiVhpGiOT7qk0XQHgXuasZ0.jpg" alt="" loading="lazy" /></div>
      <div class="slide"><img src="https://framerusercontent.com/images/j72Ay6XqtvkxJFjp3c8gfs2CLu8.jpg" alt="" loading="lazy" /></div>
      <div class="slide"><img src="https://framerusercontent.com/images/qXHmeiDp8U1sHODmqBYyqGkrsDE.jpg" alt="" loading="lazy" /></div>
      <div class="slide"><img src="https://klemtovisual.fr/wp-content/uploads/2025/07/Minia-V2.jpg" alt="" loading="lazy" /></div>
      <div class="slide"><img src="https://klemtovisual.fr/wp-content/uploads/2025/10/24H-a-la-mer-2.jpg" alt="" loading="lazy" /></div>
      <div class="slide"><img src="https://klemtovisual.fr/wp-content/uploads/2025/07/pizza-2.jpg" alt="" loading="lazy" /></div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="projects-header reveal">
    <h2>Mes projets</h2>
    <a href="https://klemtovisual.fr/portfolio/" target="_blank" class="view-all">Voir tout →</a>
  </div>
  <div class="projects-grid reveal" style="transition-delay:0.1s">
    <div class="project-card">
      <div class="project-img"><img src="https://framerusercontent.com/images/uFVHXceM1D7LqFg3V9NalAbjI.jpg" alt="Miniature Youtube" loading="lazy" /></div>
      <div class="project-info">
        <div><h3>Miniature Youtube</h3><p class="project-meta">// Klemto ©</p></div>
        <span class="project-arrow">↗</span>
      </div>
    </div>
    <div class="project-card">
      <div class="project-img"><img src="https://framerusercontent.com/images/HoN8akxh87AazL0TT4RCR3qWK2A.jpeg" alt="Campus" loading="lazy" /></div>
      <div class="project-info">
        <div><h3>Campus</h3><p class="project-meta">// Klemto ©</p></div>
        <span class="project-arrow">↗</span>
      </div>
    </div>
    <div class="project-card">
      <div class="project-img"><img src="https://framerusercontent.com/images/biPMVX9w2F4ToD7OM183LatCXSQ.jpeg" alt="Mate" loading="lazy" /></div>
      <div class="project-info">
        <div><h3>Mate</h3><p class="project-meta">// Klemto ©</p></div>
        <span class="project-arrow">↗</span>
      </div>
    </div>
    <div class="project-card">
      <div class="project-img"><img src="https://framerusercontent.com/images/2Hn2GREfZVKlMewhMDNSiF7q07c.jpeg" alt="Amore" loading="lazy" /></div>
      <div class="project-info">
        <div><h3>Amore</h3><p class="project-meta">// Klemto ©</p></div>
        <span class="project-arrow">↗</span>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER / CONTACT -->
<section id="footer-section">
  <div class="footer-left reveal">
    <h2>Let's<br><em>collaborate</em></h2>
    <a href="mailto:klemtovisual@gmail.com" class="footer-email">📩 klemtovisual@gmail.com</a>
    <p class="footer-copy">© 2026 Klemto — Tous droits réservés</p>
  </div>
  <div class="footer-right reveal" style="transition-delay:0.1s">
    <div class="footer-links">
      <a href="https://www.instagram.com/klemtovisual/" target="_blank" class="footer-link">Instagram <span>↗</span></a>
      <a href="https://x.com/klemtovisual" target="_blank" class="footer-link">X / Twitter <span>↗</span></a>
      <a href="https://klemtovisual.fr/portfolio/" target="_blank" class="footer-link">Portfolio complet <span>↗</span></a>
    </div>
    <div class="copy-wrap">
      <p>Email</p>
      <button class="copy-btn" onclick="copyEmail()"><span id="copyLabel">Copier l'email</span></button>
    </div>
  </div>
</section>

<script>
  /* NAV */
  window.addEventListener('scroll', () => {
    document.getElementById('navbar').classList.toggle('scrolled', window.scrollY > 40);
  });

  /* SLIDER */
  const track = document.getElementById('sliderTrack');
  let si = 0;
  function getW() { const s = track.querySelector('.slide'); return s ? s.offsetWidth + 16 : 0; }
  function getVis() { return window.innerWidth < 540 ? 1 : window.innerWidth < 900 ? 2 : 4; }
  function updateSlider() {
    const total = track.querySelectorAll('.slide').length;
    si = Math.max(0, Math.min(si, total - getVis()));
    track.style.transform = `translateX(-${si * getW()}px)`;
  }
  document.getElementById('sliderNext').addEventListener('click', () => { si++; updateSlider(); });
  document.getElementById('sliderPrev').addEventListener('click', () => { si--; updateSlider(); });
  window.addEventListener('resize', updateSlider);

  /* REVEAL */
  const obs = new IntersectionObserver(entries => {
    entries.forEach(e => { if(e.isIntersecting){ e.target.classList.add('visible'); obs.unobserve(e.target); }});
  }, { threshold: 0.08 });
  document.querySelectorAll('.reveal').forEach(el => obs.observe(el));

  /* COPY EMAIL */
  function copyEmail() {
    navigator.clipboard.writeText('klemtovisual@gmail.com');
    const lbl = document.getElementById('copyLabel');
    lbl.textContent = '✓ Copié !';
    setTimeout(() => lbl.textContent = "Copier l'email", 2000);
  }
</script>
</body>
</html>
