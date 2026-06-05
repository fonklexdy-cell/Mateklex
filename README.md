<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
  <meta name="theme-color" content="#2962FF">
  <title>MateVida Digital PRO - Ultra Responsive</title>

  <style>
    :root {
      --azul: #2962FF;
      --azul-oscuro: #1A237E;
      --azul-claro: #E3F2FD;
      --naranja: #FF6D00;
      --amarillo: #FFD600;
      --verde: #00C853;
      --blanco: #FFFFFF;
      --gris-fondo: #F0F4F8;
      --texto: #263238;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', system-ui, sans-serif; }
    
    body { 
      background-color: var(--gris-fondo); 
      color: var(--texto); 
      line-height: 1.6;
      -webkit-tap-highlight-color: transparent;
    }

    /* =========================
    HEADER RESPONSIVO PRO
    ========================= */
    header {
      position: fixed; top: 0; width: 100%; 
      background: var(--azul);
      display: flex; justify-content: center; align-items: center; 
      padding: 10px; z-index: 1000; gap: 8px; flex-wrap: wrap;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    header div {
      cursor: pointer; font-weight: 700; padding: 10px 14px; border-radius: 12px;
      transition: 0.2s; font-size: 14px; color: white;
      display: flex; align-items: center; gap: 5px;
      border: 1px solid rgba(255,255,255,0.1);
    }
    header div.active { background: white; color: var(--azul); border-color: white; }

    @media (max-width: 480px) {
      header { padding: 8px 5px; gap: 5px; }
      header div { font-size: 12px; padding: 8px 10px; flex: 1 1 30%; justify-content: center; }
    }

    /* =========================
    CONTENIDO FLUIDO
    ========================= */
    main { 
      margin-top: 120px; padding: 15px; 
      width: 100%; max-width: 1200px; margin-left: auto; margin-right: auto; 
    }
    @media (max-width: 480px) { main { margin-top: 140px; } }

    .pantalla { display: none; animation: slideUp 0.3s ease-out; }
    .activa { display: block; }
    @keyframes slideUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

    /* =========================
    PORTADA ADAPTABLE
    ========================= */
    .hero {
      background: white; border-radius: 25px; padding: 30px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.05); text-align: center;
      margin-bottom: 25px; border: 1px solid #eef;
    }
    .hero h1 { color: var(--azul); font-size: clamp(24px, 8vw, 40px); font-weight: 900; margin-bottom: 15px; }
    .hero img { width: 100%; max-width: 200px; margin: 20px 0; }

    /* =========================
    JUEGOS (ESTILO NETFLIX / LISTA)
    ========================= */
    .section-title { 
      font-size: 24px; font-weight: 900; color: var(--azul); 
      margin-bottom: 20px; padding-left: 15px; border-left: 6px solid var(--naranja);
    }

    .grid-juegos {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
      gap: 20px;
    }

    /* MÓVIL: Una sola columna vertical */
    @media (max-width: 600px) {
      .grid-juegos { grid-template-columns: 1fr; }
      .card { height: 160px !important; flex-direction: row !important; align-items: center; padding: 15px !important; }
      .card .emoji { position: static !important; transform: none !important; font-size: 50px !important; margin-right: 20px; }
      .card .title { background: transparent !important; color: white !important; font-size: 20px !important; text-align: left !important; padding: 0 !important; box-shadow: none !important; }
    }

    .card {
      height: 300px; background: var(--azul); border-radius: 20px;
      position: relative; overflow: hidden; cursor: pointer;
      display: flex; flex-direction: column; justify-content: flex-end; padding: 20px;
      box-shadow: 0 8px 20px rgba(41, 98, 255, 0.2); transition: 0.3s;
    }
    .card:active { transform: scale(0.96); }
    .card .emoji { font-size: 80px; position: absolute; top: 40%; left: 50%; transform: translate(-50%, -50%); }
    .card .title { font-weight: 800; font-size: 18px; text-align: center; background: white; color: var(--azul); padding: 10px; border-radius: 12px; }
    
    .card.locked { opacity: 0.7; filter: grayscale(0.6); }
    .card.locked::after { content: '🔒'; position: absolute; top: 15px; right: 15px; font-size: 20px; background: white; border-radius: 50%; padding: 6px; }

    /* =========================
    FORMULARIOS Y PERFIL
    ========================= */
    .box { 
      background: white; padding: 25px; border-radius: 20px; 
      width: 100%; max-width: 550px; margin: 0 auto 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.05); border: 1px solid #eee;
    }
    .avatar {
      width: 110px; height: 110px; background: var(--azul-claro);
      border-radius: 50%; border: 4px solid var(--azul);
      display: flex; align-items: center; justify-content: center;
      font-size: 45px; margin: 0 auto 20px; color: var(--azul); font-weight: 900;
      cursor: pointer;
    }

    .form-group { margin-bottom: 15px; text-align: left; }
    .form-group label { display: block; margin-bottom: 6px; font-weight: 800; color: var(--azul); font-size: 15px; }
    input, select { 
      width: 100%; padding: 14px; border-radius: 12px; 
      border: 2px solid #F1F5F9; background: #F8FAFC; font-size: 16px; color: #333;
    }

    button { 
      width: 100%; padding: 16px; border: none; border-radius: 15px; 
      cursor: pointer; font-weight: 800; font-size: 17px; transition: 0.2s;
    }
    .btn-azul { background: var(--azul); color: white; }
    .btn-verde { background: var(--verde); color: white; }
    .btn-naranja { background: var(--naranja); color: white; }

    /* =========================
    MODAL JUEGO (FULL SCREEN)
    ========================= */
    #game-modal { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: white; z-index: 2500; display: none; flex-direction: column; }
    .game-header { background: var(--azul); padding: 12px 15px; display: flex; justify-content: space-between; align-items: center; color: white; }
    .game-header button { width: auto; padding: 8px 15px; font-size: 14px; border-radius: 10px; }
    iframe { flex: 1; border: none; width: 100%; height: 100%; }

    /* PWA BUTTON */
    #pwa-btn {
      position: fixed; bottom: 20px; right: 20px; background: var(--verde);
      color: white; padding: 15px 20px; border-radius: 50px; font-weight: 900;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2); z-index: 999; display: none;
    }

    /* BANNER PREMIUM */
    .banner-premium {
      background: linear-gradient(135deg, var(--amarillo), var(--naranja));
      padding: 30px; border-radius: 20px; text-align: center; margin-bottom: 25px;
      color: #000; box-shadow: 0 10px 25px rgba(255, 109, 0, 0.2);
    }
  </style>
</head>
<body>

<div id="pwa-btn" onclick="installPWA()">📲 INSTALAR APP</div>

<header>
  <div onclick="mostrar('inicio')" class="active">🏠 Inicio</div>
  <div onclick="mostrar('perfil')">👤 Perfil</div>
  <div onclick="mostrar('juegos')">🎮 Juegos</div>
  <div onclick="mostrar('fichas')">📄 Fichas</div>
  <div onclick="mostrar('premium')">💳 Premium</div>
  <div onclick="mostrar('admin')" id="nav-admin" style="display:none; background:var(--naranja)">👨‍🏫 Admin</div>
</header>

<main>
  <!-- INICIO -->
  <section id="inicio" class="pantalla activa">
    <div class="hero">
      <h1>MateVida Digital PRO</h1>
      <p style="font-size: 18px; color: #555;">Entrena tu mente con la mejor plataforma de juegos matemáticos.</p>
      <img src="https://cdn-icons-png.flaticon.com/512/3048/3048122.png" alt="Mascota">
      <button class="btn-azul" onclick="mostrar('juegos')">🚀 ¡EMPEZAR A JUGAR!</button>
    </div>
  </section>

  <!-- PERFIL -->
  <section id="perfil" class="pantalla">
    <div class="avatar" id="user-avatar" onclick="checkSecret()">👤</div>
    <div class="box">
      <h2 style="text-align:center; margin-bottom:20px; color:var(--azul);">Mi Perfil</h2>
      <div class="form-group"><label>Nombre:</label><input id="p-nombre" placeholder="Tu nombre"></div>
      <div class="form-group"><label>Correo:</label><input id="p-correo" placeholder="Tu correo"></div>
      <div class="form-group">
        <label>Cuenta:</label>
        <select id="p-tipo" onchange="toggleAdmin(this.value)">
          <option value="Estudiante">Estudiante</option>
          <option value="Docente">Docente</option>
          <option value="Tutor">Tutor</option>
        </select>
      </div>
      <div style="background:var(--azul-claro); padding:15px; border-radius:15px; margin:15px 0; text-align:center; border:2px solid var(--azul);">
        Código: <span id="p-codigo" style="font-weight:900; color:var(--azul); font-size:22px;">Mate----</span>
      </div>
      <button class="btn-azul" onclick="guardarPerfil()">✅ GUARDAR DATOS</button>
    </div>
  </section>

  <!-- JUEGOS -->
  <section id="juegos" class="pantalla">
    <h2 class="section-title">🎮 Catálogo de Juegos</h2>
    <div class="grid-juegos" id="juegos-grid"></div>
  </section>

  <!-- PREMIUM -->
  <section id="premium" class="pantalla">
    <div class="banner-premium">
      <h2 style="font-size: 30px; font-weight: 900;">💎 ACCESO TOTAL</h2>
      <p style="font-weight: 700;">Desbloquea todos los juegos y actividades.</p>
    </div>
    <div class="box">
      <h3 style="text-align:center; margin-bottom:15px;">Formulario de Activación</h3>
      <div class="form-group"><label>Nombre:</label><input id="pay-nombre" placeholder="Nombre"></div>
      <div class="form-group"><label>Referencia:</label><input id="pay-ref" placeholder="Número de transacción"></div>
      <button class="btn-verde" onclick="enviarWhatsApp()">🚀 ENVIAR POR WHATSAPP</button>
    </div>
  </section>

  <!-- ADMIN -->
  <section id="admin" class="pantalla">
    <h2 class="section-title">👨‍🏫 Administración</h2>
    <div id="admin-pagos"><p>No hay solicitudes pendientes.</p></div>
  </section>

  <!-- FICHAS -->
  <section id="fichas" class="pantalla">
    <h2 class="section-title">📄 Fichas Educativas</h2>
    <div class="grid-juegos">
      <div class="box" style="text-align:center;">
        <h3>Guía de Operaciones</h3>
        <button class="btn-azul" style="margin-top:15px;" onclick="alert('Enlace copiado')">🔗 COMPARTIR</button>
      </div>
    </div>
  </section>
</main>

<div id="game-modal">
  <div class="game-header">
    <div id="game-name" style="font-weight:900;">JUEGO</div>
    <div style="display:flex; gap:8px;">
      <span id="premium-tools" style="display:none; gap:8px;">
        <button class="btn-naranja" onclick="alert('Copiado')">🔗</button>
        <button class="btn-naranja" onclick="alert('QR')">📷</button>
      </span>
      <button class="btn-verde" onclick="resetGame()">🔄</button>
      <button class="btn-azul" style="background:#F44336;" onclick="cerrarJuego()">❌</button>
    </div>
  </div>
  <iframe id="game-frame"></iframe>
</div>

<script>
  const MI_TELEFONO = "5491122334455";
  const CLAVE_SECRETA = "MATEVIDA2026";

  let user = JSON.parse(localStorage.getItem('mv_pro_v9')) || { nombre: '', estado: 'Free', codigo: 'Mate----', tipo: 'Estudiante' };
  let clicks = 0;

  const juegos = [
    { n: 'Carrera Sumas', e: '🏎️', u: 'https://brimar26.github.io/Carrera-de-Operaciones/' },
    { n: 'Mundo Mate', e: '➕', u: 'https://brimar26.github.io/Operaciones-Matem-ticas/' },
    { n: 'Dados Mágicos', e: '🎲', u: 'https://brimar26.github.io/DADOS-M-GICOS/' },
    { n: 'Matecarrera', e: '🏁', u: 'https://brimar26.github.io/Matecarrera/' },
    { n: 'La Escuela', e: '🏫', u: 'https://brimar26.github.io/La-escuela/' },
    { n: 'Ruleta Tablas', e: '🎡', u: 'https://brimar26.github.io/Ruleta-Tablas-y-DIvisiones/' },
    { n: 'Aventura Espacial', e: '🚀', u: 'https://brimar26.github.io/Mate-Aventura-Espacial-/' },
    { n: 'El Mercado', e: '🛍️', u: 'https://brimar26.github.io/El-Mercado/' },
    { n: 'Mateblas Bot', e: '🤖', u: 'https://brimar26.github.io/tablas-de-multiplicar/' }
  ];

  function init() {
    renderJuegos();
    updateUI();
    setupPWA();
  }

  function renderJuegos() {
    const container = document.getElementById('juegos-grid');
    container.innerHTML = juegos.map((j, i) => `
      <div class="card ${i >= 3 && user.estado !== 'Premium' ? 'locked' : ''}" onclick="abrirJuego('${j.u}', '${j.n}', ${i})">
        <div class="emoji">${j.e}</div>
        <div class="title">${j.n}</div>
      </div>
    `).join('');
  }

  function mostrar(id) {
    document.querySelectorAll('.pantalla').forEach(p => p.classList.remove('activa'));
    document.querySelectorAll('header div').forEach(d => d.classList.remove('active'));
    document.getElementById(id).classList.add('activa');
    const btn = Array.from(document.querySelectorAll('header div')).find(d => d.innerText.toLowerCase().includes(id));
    if(btn) btn.classList.add('active');
    window.scrollTo(0,0);
  }

  function guardarPerfil() {
    const n = document.getElementById('p-nombre').value;
    if(!n) return alert("Escribe tu nombre");
    user.nombre = n;
    user.tipo = document.getElementById('p-tipo').value;
    if(user.codigo === 'Mate----') {
      let count = parseInt(localStorage.getItem('mate_count_v9')) || 0;
      count++;
      localStorage.setItem('mate_count_v9', count);
      user.codigo = 'Mate' + count.toString().padStart(4, '0');
    }
    localStorage.setItem('mv_pro_v9', JSON.stringify(user));
    alert("¡Perfil Guardado! Código: " + user.codigo);
    updateUI();
    renderJuegos();
  }

  function updateUI() {
    document.getElementById('p-nombre').value = user.nombre;
    document.getElementById('p-codigo').innerText = user.codigo;
    document.getElementById('p-tipo').value = user.tipo;
    if(user.nombre) document.getElementById('user-avatar').innerText = user.nombre[0].toUpperCase();
    toggleAdmin(user.tipo);
  }

  function toggleAdmin(t) { document.getElementById('nav-admin').style.display = (t === 'Docente' || t === 'Tutor') ? 'block' : 'none'; }

  function abrirJuego(url, nombre, i) {
    if(i >= 3 && user.estado !== 'Premium') { alert("🔒 Contenido Premium"); mostrar('premium'); return; }
    document.getElementById('game-name').innerText = nombre.toUpperCase();
    document.getElementById('game-frame').src = url;
    document.getElementById('game-modal').style.display = 'flex';
    document.getElementById('premium-tools').style.display = (user.estado === 'Premium') ? 'flex' : 'none';
  }

  function cerrarJuego() { document.getElementById('game-modal').style.display = 'none'; document.getElementById('game-frame').src = ''; }
  function resetGame() { document.getElementById('game-frame').src += ''; }

  function enviarWhatsApp() {
    const ref = document.getElementById('pay-ref').value;
    const nombre = document.getElementById('pay-nombre').value;
    if(!ref || !nombre) return alert("Completa los datos");
    const msg = `🚀 *SOLICITUD MATEVIDA*%0A👤 *Alumno:* ${nombre}%0A🆔 *Código:* ${user.codigo}%0A🔢 *Ref:* ${ref}`;
    window.open(`https://wa.me/${MI_TELEFONO}?text=${msg}`, '_blank');
    document.getElementById('admin-pagos').innerHTML = `
      <div class="box" style="border:2px solid var(--verde);">
        <b>${nombre} (${user.codigo})</b><br>Ref: ${ref}<br>
        <button class="btn-verde" onclick="activarPro()" style="margin-top:10px;">✅ ACTIVAR AHORA</button>
      </div>
    `;
  }

  function activarPro() {
    user.estado = 'Premium';
    localStorage.setItem('mv_pro_v9', JSON.stringify(user));
    alert("¡ACCESO PREMIUM ACTIVADO!");
    location.reload();
  }

  function checkSecret() {
    clicks++;
    if(clicks >= 5) {
      clicks = 0;
      let p = prompt("Clave de Administrador:");
      if(p === CLAVE_SECRETA) {
        user.estado = 'Premium';
        user.tipo = 'Docente';
        localStorage.setItem('mv_pro_v9', JSON.stringify(user));
        alert("¡Modo Master Activado!");
        location.reload();
      }
    }
    setTimeout(() => clicks = 0, 3000);
  }

  let deferredPrompt;
  function setupPWA() {
    window.addEventListener('beforeinstallprompt', (e) => {
      e.preventDefault(); deferredPrompt = e;
      document.getElementById('pwa-btn').style.display = 'block';
    });
  }
  function installPWA() {
    if(deferredPrompt) {
      deferredPrompt.prompt();
      deferredPrompt.userChoice.then((res) => { if(res.outcome === 'accepted') document.getElementById('pwa-btn').style.display = 'none'; });
    }
  }

  window.onload = init;
</script>

</body>
</html>
