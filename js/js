/* ==========================================================
   FOTO DEL INICIO
   Pega aquí el enlace de tu foto entre las comillas.
   Ejemplo: const FOTO_URL = 'https://mi-sitio.com/foto.png';
   Si lo dejas vacío, se usa la imagen local img/irving.png
   ========================================================== */
const FOTO_URL = '';

(() => {
  'use strict';
  document.documentElement.classList.add('js');
  const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;

  /* MENÚ MÓVIL */
  const toggle = document.getElementById('menu-toggle');
  const nav = document.getElementById('main-navigation');
  const setMenu = open => {
    nav.classList.toggle('active', open);
    toggle.classList.toggle('open', open);
    toggle.setAttribute('aria-expanded', open);
    toggle.setAttribute('aria-label', open ? 'Cerrar menú' : 'Abrir menú');
  };
  toggle.addEventListener('click', () => setMenu(!nav.classList.contains('active')));
  nav.addEventListener('click', e => { if (e.target.closest('a')) setMenu(false); });
  addEventListener('keydown', e => { if (e.key === 'Escape') setMenu(false); });
  addEventListener('resize', () => { if (innerWidth > 900) setMenu(false); });

  /* ENLACE ACTIVO */
  const links = [...document.querySelectorAll('.nav-link')];
  const sections = links.map(l => document.querySelector(l.getAttribute('href'))).filter(Boolean);
  const spy = new IntersectionObserver(entries => {
    entries.forEach(en => {
      if (en.isIntersecting) links.forEach(l => l.classList.toggle('active', l.getAttribute('href') === '#' + en.target.id));
    });
  }, { rootMargin: '-45% 0px -50% 0px' });
  sections.forEach(s => spy.observe(s));

  /* REVEAL AL HACER SCROLL */
  const targets = document.querySelectorAll('.section-heading,.about-main-text,.about-detail-card,.education-item,.project-card,.gallery-item,.skill-card,.language-card,.certification-item,.resume-panel,.contact-link,.contact-description,.contact-bottom-line,.projects-introduction,.gallery-introduction,.skills-introduction');
  if ('IntersectionObserver' in window && !reduce) {
    const io = new IntersectionObserver(es => es.forEach(en => {
      if (en.isIntersecting) { en.target.classList.add('visible'); io.unobserve(en.target); }
    }), { threshold: .12 });
    targets.forEach((t, i) => { t.classList.add('reveal'); t.style.transitionDelay = (i % 3) * 90 + 'ms'; io.observe(t); });
  }

  /* IMÁGENES FALTANTES → fondo degradado */
  document.querySelectorAll('.gallery-image-container img').forEach(img => {
    const fail = () => img.parentElement.classList.add('no-image');
    img.addEventListener('error', fail);
    if (img.complete && img.naturalWidth === 0) fail();
  });

  /* AURORA ANIMADA */
  const canvas = document.getElementById('aurora');
  const ctx = canvas.getContext('2d');
  const colors = [[63,182,255],[30,107,255],[0,214,214],[255,77,125],[90,140,255]];
  const blobs = colors.map((c, i) => ({
    c, x: Math.random(), y: Math.random(),
    r: .28 + Math.random() * .22,
    sx: .00006 + Math.random() * .00008, sy: .00005 + Math.random() * .00008,
    px: Math.random() * 6.28, py: Math.random() * 6.28, a: i < 3 ? .34 : .2
  }));
  const mouse = { x: .5, y: .5, tx: .5, ty: .5 };
  let w, h, dpr;
  const resize = () => {
    dpr = Math.min(devicePixelRatio || 1, 1.5);
    w = canvas.width = Math.ceil(innerWidth * dpr / 2);   // resolución reducida: mejor rendimiento
    h = canvas.height = Math.ceil(innerHeight * dpr / 2);
  };
  resize(); addEventListener('resize', resize);
  addEventListener('pointermove', e => { mouse.tx = e.clientX / innerWidth; mouse.ty = e.clientY / innerHeight; });

  const draw = t => {
    mouse.x += (mouse.tx - mouse.x) * .04; mouse.y += (mouse.ty - mouse.y) * .04;
    ctx.clearRect(0, 0, w, h);
    ctx.globalCompositeOperation = 'lighter';
    blobs.forEach((b, i) => {
      const x = (.5 + Math.sin(t * b.sx + b.px) * .45 + (mouse.x - .5) * .12 * (i + 1)) * w;
      const y = (.5 + Math.cos(t * b.sy + b.py) * .4 + (mouse.y - .5) * .12 * (i + 1)) * h;
      const r = b.r * Math.max(w, h) * (1 + Math.sin(t * .0003 + i) * .15);
      const g = ctx.createRadialGradient(x, y, 0, x, y, r);
      g.addColorStop(0, `rgba(${b.c},${b.a})`);
      g.addColorStop(1, `rgba(${b.c},0)`);
      ctx.fillStyle = g;
      ctx.fillRect(0, 0, w, h);
    });
    /* cortinas de aurora */
    for (let k = 0; k < 3; k++) {
      const base = h * (.18 + k * .14);
      const g = ctx.createLinearGradient(0, base - h * .12, 0, base + h * .12);
      const c = colors[k];
      g.addColorStop(0, `rgba(${c},0)`); g.addColorStop(.5, `rgba(${c},.09)`); g.addColorStop(1, `rgba(${c},0)`);
      ctx.fillStyle = g;
      ctx.beginPath(); ctx.moveTo(0, h);
      for (let x = 0; x <= w; x += w / 24) {
        const y = base + Math.sin(x * .004 + t * .0004 * (k + 1) + k) * h * .08 + Math.sin(x * .011 - t * .0006) * h * .03;
        ctx.lineTo(x, y);
      }
      ctx.lineTo(w, h); ctx.closePath(); ctx.fill();
    }
    ctx.globalCompositeOperation = 'source-over';
  };
  let raf, running = true;
  const loop = t => { if (running) { draw(t); raf = requestAnimationFrame(loop); } };
  if (reduce) draw(3000); else raf = requestAnimationFrame(loop);
  document.addEventListener('visibilitychange', () => {
    running = !document.hidden;
    if (running && !reduce) raf = requestAnimationFrame(loop);
  });
})();

/* EFECTO DE ESCRITURA + FOTO */
(() => {
  const el = document.getElementById('typed');
  const photo = document.querySelector('.photo-blob img');
  if (photo) {
    if (FOTO_URL.trim()) photo.src = FOTO_URL.trim();
    const fail = () => photo.parentElement.classList.add('no-photo');
    photo.addEventListener('error', fail);
    if (photo.complete && photo.naturalWidth === 0) fail();
  }
  if (!el) return;
  const words = el.dataset.words.split('|');
  if (matchMedia('(prefers-reduced-motion: reduce)').matches) { el.textContent = words[0]; return; }
  let w = 0, i = 0, del = false;
  const tick = () => {
    const word = words[w];
    el.textContent = word.slice(0, i);
    if (!del && i === word.length) { del = true; return setTimeout(tick, 1600); }
    if (del && i === 0) { del = false; w = (w + 1) % words.length; }
    i += del ? -1 : 1;
    setTimeout(tick, del ? 40 : 85);
  };
  tick();
})();
