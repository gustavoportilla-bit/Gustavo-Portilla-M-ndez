# Gustavo-Portilla-M-ndez
STEAM Project - My OWN Page

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Savia | Psicología y Ciencias Humanas</title>

  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    :root {
      --verde: #203d2f;
      --verde-hover: #2f5241;
      --verde-claro: #d9e4dc;
      --verde-suave: #edf1ec;
      --fondo: #f7f8f4;
      --blanco: #ffffff;
      --texto: #243e31;
      --gris: #68756d;
      --borde: #e1e6df;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: var(--fondo);
      color: var(--texto);
      line-height: 1.65;
      transition: background 0.2s, color 0.2s;
    }

    body.alto-contraste {
      --verde: #000000;
      --verde-hover: #222222;
      --verde-claro: #e6ebe7;
      --verde-suave: #f0f0f0;
      --fondo: #ffffff;
      --texto: #000000;
      --gris: #222222;
      --borde: #000000;
    }

    a { color: inherit; text-decoration: none; }
    button { font-family: inherit; cursor: pointer; }
    .contenedor { width: 90%; max-width: 1180px; margin: auto; }
    h1, h2, h3 { font-family: Georgia, 'Times New Roman', serif; font-weight: normal; line-height: 1.14; }

    /* ENCABEZADO (BLANCO/CLARO POR DEFECTO, SOPORTA .menu-negro) */
    header {
      background: var(--fondo);
      color: var(--texto);
      border-bottom: 1px solid var(--borde);
      padding: 18px 0;
      position: sticky;
      top: 0;
      z-index: 100;
      transition: background 0.2s, color 0.2s, border-color 0.2s;
    }

    header.menu-negro {
      background: #111614;
      color: #f4f7f5;
      border-bottom-color: #2b3832;
    }

    header.menu-negro nav a { color: #f4f7f5; }
    header.menu-negro .logo-texto small { color: #b7c7be; }
    header.menu-negro .estado-cuenta-nav { background: #22352c; color: #d9e4dc; }

    .barra { display: flex; justify-content: space-between; align-items: center; gap: 20px; flex-wrap: wrap; }
    .logo { display: flex; align-items: center; gap: 12px; }
    .logo-icono { width: 38px; height: 38px; flex-shrink: 0; }
    .logo-texto { font-family: Georgia, serif; font-size: 26px; line-height: 1; }
    .logo-texto small { display: block; font-family: Arial, sans-serif; font-size: 8.5px; letter-spacing: 1.8px; text-transform: uppercase; color: var(--gris); margin-top: 4px; }

    nav { display: flex; align-items: center; gap: 18px; font-size: 12.5px; flex-wrap: wrap; }
    .estado-cuenta-nav { font-size: 11px; background: var(--verde-claro); color: var(--verde); padding: 6px 12px; border-radius: 20px; font-weight: bold; }
    .btn-nav { background: var(--verde); color: #fff !important; padding: 10px 18px; border-radius: 6px; font-size: 12px; }

    /* BANNER CERRABLE */
    .banner-registro-flotante {
      position: fixed; bottom: 20px; right: 20px; max-width: 400px; width: calc(100% - 40px);
      background: var(--verde); color: #fff; border-radius: 12px; padding: 18px 20px;
      box-shadow: 0 14px 34px rgba(0, 0, 0, 0.22); z-index: 250; display: none;
    }
    .banner-registro-flotante.visible { display: block; }
    .banner-registro-top { display: flex; justify-content: space-between; gap: 12px; }
    .banner-registro-acciones { display: flex; gap: 10px; margin-top: 12px; }
    .btn-banner-claro { background: #fff; color: var(--verde); border: none; padding: 8px 14px; border-radius: 6px; font-size: 12px; font-weight: bold; }
    .btn-banner-cerrar, .btn-x-banner { background: transparent; color: #fff; border: 1px solid rgba(255,255,255,0.35); padding: 6px 12px; border-radius: 6px; font-size: 12px; }
    .btn-x-banner { border: none; padding: 2px 6px; }

    /* SECCIÓN MI RUTA */
    .seccion-ruta { padding: 56px 0 80px; }
    .grid-ruta { display: grid; grid-template-columns: 1.1fr 0.9fr; gap: 28px; margin-top: 24px; align-items: start; }
    .card { background: #fff; border: 1px solid var(--borde); border-radius: 12px; padding: 26px; }
    .card.dashed { border: 1.5px dashed #8fa393; background: #fcfdfb; }

    .auth-bar { background: var(--verde-suave); border: 1px solid var(--borde); border-radius: 8px; padding: 12px 16px; display: flex; justify-content: space-between; align-items: center; gap: 12px; margin-bottom: 18px; flex-wrap: wrap; font-size: 12px; }
    .campo { margin-bottom: 14px; }
    .campo label { display: block; font-size: 11.5px; font-weight: bold; margin-bottom: 6px; }
    .campo input, .campo select { width: 100%; padding: 10px 12px; border: 1px solid var(--borde); border-radius: 6px; font-size: 13px; }

    .fila-botones { display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 18px; }
    .boton { background: var(--verde); color: #fff; border: 1px solid var(--verde); padding: 11px 18px; border-radius: 6px; font-size: 12.5px; }
    .boton-outline { background: transparent; color: var(--texto); border: 1px solid var(--texto); padding: 10px 16px; border-radius: 6px; font-size: 12.5px; }

    .chips { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 16px; }
    .chip { background: #fff; border: 1px solid var(--borde); padding: 7px 12px; border-radius: 20px; font-size: 12px; color: var(--texto); }
    .chip.activo { background: var(--verde); color: #fff; border-color: var(--verde); font-weight: bold; }

    .prefs-box { background: var(--verde-suave); border-radius: 8px; padding: 16px; margin-top: 16px; }
    .prefs-fila { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 10px; }
    .resumen-box { background: var(--verde-suave); border-left: 3px solid var(--verde); border-radius: 8px; padding: 16px; margin-top: 12px; font-size: 13px; }

    .msg-ok { display: none; margin-top: 12px; background: var(--verde-claro); color: var(--verde); padding: 10px 14px; border-radius: 6px; font-size: 12px; }
    .msg-err { display: none; margin-top: 12px; background: #fdecec; color: #8a1f1f; padding: 10px 14px; border-radius: 6px; font-size: 12px; }

    @media (max-width: 860px) {
      .grid-ruta, .prefs-fila { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <header id="encabezado-savia">
    <div class="contenedor barra">
      <a href="#mi-ruta" class="logo">
        <svg class="logo-icono" viewBox="0 0 40 40" fill="none">
          <circle cx="20" cy="20" r="18.5" stroke="currentColor" stroke-width="1.2"/>
          <path d="M18 19C14.5 19 12 16.5 12 13.5C15.5 13.5 18 15.5 18 19Z" stroke="currentColor" stroke-width="1.2"/>
          <path d="M21 21C24.5 21 28 18 28 14C24 14 21 16.5 21 21Z" stroke="currentColor" stroke-width="1.2"/>
        </svg>
        <div class="logo-texto">savia <small>Psicología y ciencias humanas</small></div>
      </a>
      <nav>
        <a href="#mi-ruta">Mi ruta</a>
        <span id="nav-estado-cuenta" class="estado-cuenta-nav">Invitado</span>
        <a href="#mi-ruta" class="btn-nav">Cuenta</a>
      </nav>
    </div>
  </header>

  <aside id="banner-registro" class="banner-registro-flotante" aria-label="Sugerencia de cuenta">
    <div class="banner-registro-top">
      <div>
        <strong>Crea tu cuenta en Savia</strong>
        <p style="font-size:12px; color:#d3e1d6; margin-top:4px;">Guarda tu área favorita y el estilo de tu menú por cuenta.</p>
      </div>
      <button type="button" class="btn-x-banner" onclick="cerrarBannerRegistro()">✕</button>
    </div>
    <div class="banner-registro-acciones">
      <button type="button" class="btn-banner-claro" onclick="document.getElementById('auth-correo').focus(); cerrarBannerRegistro();">Ir a crear cuenta</button>
      <button type="button" class="btn-banner-cerrar" onclick="cerrarBannerRegistro()">Cerrar</button>
    </div>
  </aside>

  <main class="seccion-ruta" id="mi-ruta">
    <div class="contenedor">
      <h1>Mi espacio personal y preferencias por cuenta</h1>
      <p style="color:var(--gris); margin-top:8px;">Al cambiar de cuenta, se cargan el área favorita y las configuraciones propias de ese usuario.</p>

      <div class="grid-ruta">
        <div class="card">
          <div class="auth-bar">
            <div>
              <strong>Sesión actual</strong>
              <span id="estado-sesion-texto" style="display:block; color:var(--gris);">Sin sesión iniciada</span>
            </div>
            <button type="button" id="btn-cerrar-sesion" class="boton-outline" style="display:none; padding:6px 12px;" onclick="cerrarSesion()">Cerrar sesión</button>
          </div>

          <div class="campo">
            <label for="auth-correo">Correo electrónico</label>
            <input type="email" id="auth-correo" placeholder="guxportilla@gmail.com">
          </div>
          <div class="campo">
            <label for="auth-password">Contraseña</label>
            <input type="password" id="auth-password" placeholder="Mínimo 6 caracteres">
          </div>

          <div class="fila-botones">
            <button type="button" class="boton" onclick="registrarUsuario()">Registrarse</button>
            <button type="button" class="boton-outline" onclick="iniciarSesion()">Iniciar sesión</button>
          </div>

          <div class="campo">
            <label>Especialidad favorita</label>
            <div class="chips">
              <button type="button" class="chip activo" onclick="elegirEspecialidad('Psicología Clínica', this)">Clínica</button>
              <button type="button" class="chip" onclick="elegirEspecialidad('Psicología Educativa', this)">Educativa</button>
              <button type="button" class="chip" onclick="elegirEspecialidad('Psicología Organizacional', this)">Organizacional</button>
              <button type="button" class="chip" onclick="elegirEspecialidad('Psicología Social', this)">Social</button>
              <button type="button" class="chip" onclick="elegirEspecialidad('Neuropsicología', this)">Neuropsicología</button>
              <button type="button" class="chip" onclick="elegirEspecialidad('Psicología del desarrollo', this)">Del desarrollo</button>
            </div>
            <button type="button" class="boton" onclick="guardarFavorito()">Guardar mi área favorita</button>
          </div>

          <div class="prefs-box">
            <strong style="font-size:13px;">Configuración guardada por cuenta</strong>
            <div class="prefs-fila">
              <div class="campo" style="margin-bottom:0;">
                <label for="pref-menu">Color del menú</label>
                <select id="pref-menu" onchange="aplicarYGuardarPreferencias()">
                  <option value="claro">Blanco / Claro</option>
                  <option value="negro">Negro / Oscuro</option>
                </select>
              </div>
              <div class="campo" style="margin-bottom:0;">
                <label for="pref-contraste">Contraste de página</label>
                <select id="pref-contraste" onchange="aplicarYGuardarPreferencias()">
                  <option value="normal">Estándar</option>
                  <option value="alto">Alto contraste</option>
                </select>
              </div>
            </div>
          </div>

          <div id="msg-ok" class="msg-ok"></div>
          <div id="msg-err" class="msg-err"></div>
        </div>

        <div class="card dashed">
          <h3>Resumen de la cuenta activa</h3>
          <div class="resumen-box">
            <p><strong>Usuario:</strong> <span id="out-usuario">Sin sesión iniciada</span></p>
            <p style="margin-top:6px;"><strong>Área favorita:</strong> <span id="out-esp">Ninguna todavía</span></p>
            <p style="margin-top:6px;"><strong>Menú:</strong> <span id="out-menu">Blanco / Claro</span></p>
            <p style="margin-top:6px;"><strong>Contraste:</strong> <span id="out-contraste">Estándar</span></p>
          </div>
        </div>
      </div>
    </div>
  </main>

  <script>
    // ===== AGREGA AQUÍ TU URL Y TU CLAVE PUBLISHABLE DE SUPABASE =====
    const SUPABASE_URL = 'TU_PROJECT_URL';
    const SUPABASE_PUBLISHABLE_KEY = 'TU_PUBLISHABLE_KEY';

    const supabaseClient = (SUPABASE_URL.startsWith('http') && SUPABASE_PUBLISHABLE_KEY.length > 10)
      ? window.supabase.createClient(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY)
      : null;

    let usuarioActual = null;
    let especialidadSeleccionada = 'Psicología Clínica';

    const PREFS_DEFAULT = { menu_tema: 'claro', alto_contraste: false, banner_oculto: false };

    function mostrarOk(texto) {
      document.getElementById('msg-err').style.display = 'none';
      const el = document.getElementById('msg-ok');
      el.textContent = texto;
      el.style.display = 'block';
    }

    function mostrarErr(texto) {
      document.getElementById('msg-ok').style.display = 'none';
      const el = document.getElementById('msg-err');
      el.textContent = texto;
      el.style.display = 'block';
    }

    function aplicarPreferenciasUI(prefs) {
      const p = { ...PREFS_DEFAULT, ...(prefs || {}) };
      const header = document.getElementById('encabezado-savia');
      const selMenu = document.getElementById('pref-menu');
      const selContraste = document.getElementById('pref-contraste');
      const banner = document.getElementById('banner-registro');

      header.classList.toggle('menu-negro', p.menu_tema === 'negro');
      document.body.classList.toggle('alto-contraste', Boolean(p.alto_contraste));

      selMenu.value = p.menu_tema;
      selContraste.value = p.alto_contraste ? 'alto' : 'normal';

      document.getElementById('out-menu').textContent = p.menu_tema === 'negro' ? 'Negro / Oscuro' : 'Blanco / Claro';
      document.getElementById('out-contraste').textContent = p.alto_contraste ? 'Alto contraste' : 'Estándar';

      if (usuarioActual || p.banner_oculto) {
        banner.classList.remove('visible');
      } else {
        banner.classList.add('visible');
      }
    }

    function claveStoragePrefs(userId) {
      return `savia_prefs_${userId}`;
    }

    async function cargarPreferenciasUsuario(userId) {
      let prefs = { ...PREFS_DEFAULT };
      const localRaw = localStorage.getItem(claveStoragePrefs(userId));
      if (localRaw) {
        try { prefs = { ...prefs, ...JSON.parse(localRaw) }; } catch (_) {}
      }

      if (supabaseClient) {
        const { data, error } = await supabaseClient
          .from('preferencias_usuario')
          .select('menu_tema, alto_contraste, banner_oculto')
          .eq('user_id', userId)
          .maybeSingle();

        if (!error && data) {
          prefs = { ...prefs, ...data };
          localStorage.setItem(claveStoragePrefs(userId), JSON.stringify(prefs));
        }
      }
      aplicarPreferenciasUI(prefs);
    }

    async function guardarPreferenciasUsuario(prefs) {
      if (!usuarioActual) return;
      const payload = {
        user_id: usuarioActual.id,
        menu_tema: prefs.menu_tema,
        alto_contraste: Boolean(prefs.alto_contraste),
        banner_oculto: Boolean(prefs.banner_oculto),
        updated_at: new Date().toISOString()
      };

      localStorage.setItem(claveStoragePrefs(usuarioActual.id), JSON.stringify(payload));

      if (supabaseClient) {
        const { error } = await supabaseClient
          .from('preferencias_usuario')
          .upsert(payload, { onConflict: 'user_id' });
        if (error) mostrarErr('Guardado local OK; revisa tabla preferencias_usuario en Supabase.');
      }
    }

    async function aplicarYGuardarPreferencias() {
      const prefs = {
        menu_tema: document.getElementById('pref-menu').value,
        alto_contraste: document.getElementById('pref-contraste').value === 'alto',
        banner_oculto: true
      };
      aplicarPreferenciasUI(prefs);

      if (!usuarioActual) {
        mostrarOk('Vista previa aplicada. Inicia sesión para guardar esta configuración en tu cuenta.');
        return;
      }
      await guardarPreferenciasUsuario(prefs);
      mostrarOk(`✓ Preferencias guardadas para ${usuarioActual.email}.`);
    }

    async function cerrarBannerRegistro() {
      document.getElementById('banner-registro').classList.remove('visible');
      if (usuarioActual) {
        await guardarPreferenciasUsuario({
          menu_tema: document.getElementById('pref-menu').value,
          alto_contraste: document.getElementById('pref-contraste').value === 'alto',
          banner_oculto: true
        });
      }
    }

    function elegirEspecialidad(nombre, btn) {
      especialidadSeleccionada = nombre;
      document.querySelectorAll('.chip').forEach(c => c.classList.remove('activo'));
      btn.classList.add('activo');
    }

    async function cargarFavorito() {
      if (!supabaseClient || !usuarioActual) return;
      const { data, error } = await supabaseClient
        .from('favoritos')
        .select('area')
        .eq('user_id', usuarioActual.id)
        .maybeSingle();

      if (error) return mostrarErr('Error al consultar favorito: ' + error.message);

      if (data?.area) {
        especialidadSeleccionada = data.area;
        document.getElementById('out-esp').textContent = data.area;
      } else {
        document.getElementById('out-esp').textContent = 'Ninguna todavía';
      }
    }

    async function guardarFavorito() {
      if (!supabaseClient) return mostrarErr('Configura SUPABASE_URL y SUPABASE_PUBLISHABLE_KEY.');
      if (!usuarioActual) return mostrarErr('Inicia sesión primero.');

      const { data, error } = await supabaseClient
        .from('favoritos')
        .upsert({ user_id: usuarioActual.id, area: especialidadSeleccionada }, { onConflict: 'user_id' })
        .select('area')
        .single();

      if (error) return mostrarErr('Error al guardar favorito: ' + error.message);
      document.getElementById('out-esp').textContent = data.area;
      mostrarOk('✓ Área favorita guardada: ' + data.area);
    }

    async function actualizarInterfazSesion(user) {
      usuarioActual = user || null;
      const estado = document.getElementById('estado-sesion-texto');
      const navEstado = document.getElementById('nav-estado-cuenta');
      const outUsuario = document.getElementById('out-usuario');
      const btnCerrar = document.getElementById('btn-cerrar-sesion');

      if (usuarioActual) {
        estado.textContent = 'Sesión iniciada como ' + usuarioActual.email;
        navEstado.textContent = usuarioActual.email;
        outUsuario.textContent = usuarioActual.email;
        btnCerrar.style.display = 'inline-flex';
        await Promise.all([cargarFavorito(), cargarPreferenciasUsuario(usuarioActual.id)]);
      } else {
        // Reinicia el estado visual al salir para no heredar la cuenta anterior
        estado.textContent = 'Sin sesión iniciada';
        navEstado.textContent = 'Invitado';
        outUsuario.textContent = 'Sin sesión iniciada';
        document.getElementById('out-esp').textContent = 'Ninguna todavía';
        btnCerrar.style.display = 'none';
        aplicarPreferenciasUI(PREFS_DEFAULT);
      }
    }

    async function registrarUsuario() {
      if (!supabaseClient) return mostrarErr('Configura SUPABASE_URL y SUPABASE_PUBLISHABLE_KEY.');
      const email = document.getElementById('auth-correo').value.trim();
      const password = document.getElementById('auth-password').value;
      const { data, error } = await supabaseClient.auth.signUp({ email, password });
      if (error) return mostrarErr('Error al registrar: ' + error.message);
      if (data.session) await actualizarInterfazSesion(data.user);
      mostrarOk('✓ Registro completado.');
    }

    async function iniciarSesion() {
      if (!supabaseClient) return mostrarErr('Configura SUPABASE_URL y SUPABASE_PUBLISHABLE_KEY.');
      const email = document.getElementById('auth-correo').value.trim();
      const password = document.getElementById('auth-password').value;
      const { data, error } = await supabaseClient.auth.signInWithPassword({ email, password });
      if (error) return mostrarErr('Error al iniciar sesión: ' + error.message);
      await actualizarInterfazSesion(data.user);
      mostrarOk('✓ Sesión iniciada como ' + data.user.email);
    }

    async function cerrarSesion() {
      if (!supabaseClient) return;
      const { error } = await supabaseClient.auth.signOut();
      if (error) return mostrarErr('Error al cerrar sesión: ' + error.message);
      await actualizarInterfazSesion(null);
      mostrarOk('Sesión cerrada.');
    }

    (async function init() {
      aplicarPreferenciasUI(PREFS_DEFAULT);
      if (!supabaseClient) return;
      const { data } = await supabaseClient.auth.getSession();
      await actualizarInterfazSesion(data.session?.user || null);
      supabaseClient.auth.onAuthStateChange(async (_event, session) => {
        await actualizarInterfazSesion(session?.user || null);
      });
    })();
  </script>
</body>
</html>


    function irAMiRuta(evento) {
      if (evento) evento.preventDefault();
      mostrarVista('inicio', null);
      setTimeout(() => {
        const seccion = document.getElementById('mi-ruta-preview');
        if (seccion) seccion.scrollIntoView({ behavior: 'smooth' });
      }, 60);
    }

    function elegirEspecialidadPreview(nombreEsp, boton) {
      especialidadSeleccionada = nombreEsp;
      document.querySelectorAll('.chip-esp').forEach(c => c.classList.remove('activo'));
      boton.classList.add('activo');
    }

    function mostrarAvisoSupabase(texto) {
      const box = document.getElementById('feedback-preview');
      box.textContent = texto;
      box.style.display = 'block';
    }

    // Espacio para conectar auth.signUp con Supabase
    async function registrarUsuario() {
      if (!supabaseClient) {
        mostrarAvisoSupabase('Agrega primero tu SUPABASE_URL y SUPABASE_PUBLISHABLE_KEY en el código.');
        return;
      }
      // Aquí agregas tu lógica de supabaseClient.auth.signUp(...)
    }

    // Espacio para conectar auth.signInWithPassword con Supabase
    async function iniciarSesion() {
      if (!supabaseClient) {
        mostrarAvisoSupabase('Agrega primero tu SUPABASE_URL y SUPABASE_PUBLISHABLE_KEY en el código.');
        return;
      }
      // Aquí agregas tu lógica de supabaseClient.auth.signInWithPassword(...)
    }

    // Espacio para conectar auth.signOut con Supabase
    async function cerrarSesion() {
      if (!supabaseClient) return;
      // Aquí agregas tu lógica de supabaseClient.auth.signOut()
    }

    // Espacio para guardar/actualizar en la tabla public.favoritos
    async function guardarFavorito() {
      if (!supabaseClient) {
        mostrarAvisoSupabase('Agrega primero tu SUPABASE_URL y SUPABASE_PUBLISHABLE_KEY en el código.');
        return;
      }
      // Aquí agregas tu lógica de upsert/insert en public.favoritos
    }

    function toggleAcordeon(boton) {
      const item = boton.parentElement;
      const signo = boton.querySelector('.acordeon-signo');
      const estaAbierto = item.classList.contains('abierto');

      item.classList.toggle('abierto');
      signo.textContent = estaAbierto ? '+' : '−';
    }

    function filtrarFaq(categoria, boton) {
      document.querySelectorAll('.faq-tab').forEach(t => t.classList.remove('activa'));
      boton.classList.add('activa');

      document.querySelectorAll('.faq-bloque').forEach(bloque => {
        if (categoria === 'todas' || bloque.dataset.cat === categoria) {
          bloque.style.display = 'grid';
        } else {
          bloque.style.display = 'none';
        }
      });
    }

    function seleccionarHorario(boton) {
      document.querySelectorAll('.btn-horario').forEach(b => b.classList.remove('seleccionado'));
      boton.classList.add('seleccionado');
    }

    function cambiarContraste(activarAlto) {
      const dotEstandar = document.getElementById('dot-estandar');
      const dotAlto = document.getElementById('dot-alto');

      if (activarAlto) {
        document.body.classList.add('alto-contraste');
        dotEstandar.textContent = '○';
        dotAlto.textContent = '●';
      } else {
        document.body.classList.remove('alto-contraste');
        dotEstandar.textContent = '●';
        dotAlto.textContent = '○';
      }
    }

    function actualizarArchivo(input) {
      if (input.files && input.files[0]) {
        const preview = document.getElementById('archivo-preview');
        const nombre = document.getElementById('nombre-archivo');
        nombre.textContent = input.files[0].name;
        preview.style.display = 'flex';
      }
    }

    function mostrarMensajeExito(evento, idMensaje) {
      evento.preventDefault();
      document.getElementById(idMensaje).style.display = 'block';
    }
  </script>

</body>
</html>

