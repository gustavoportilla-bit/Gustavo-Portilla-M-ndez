# Gustavo-Portilla-M-ndez
STEAM Project - My OWN Page

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Savia | Psicología y Ciencias Humanas</title>

  <style>
    /* ===== CONFIGURACIÓN GENERAL ===== */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: #f7f8f4;
      color: #243e31;
      line-height: 1.65;
    }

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

    a {
      color: inherit;
      text-decoration: none;
    }

    button {
      font-family: inherit;
      cursor: pointer;
    }

    .contenedor {
      width: 90%;
      max-width: 1180px;
      margin: auto;
    }

    .etiqueta {
      font-size: 10px;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: #627851;
      font-weight: bold;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .punto-etiqueta {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #627851;
      display: inline-block;
    }

    h1, h2, h3 {
      font-family: Georgia, 'Times New Roman', serif;
      font-weight: normal;
      line-height: 1.14;
    }

    h1 {
      font-size: clamp(38px, 5vw, 62px);
      letter-spacing: -1.5px;
    }

    h2 {
      font-size: clamp(28px, 3.8vw, 42px);
      letter-spacing: -1px;
    }

    .descripcion {
      font-size: 14px;
      color: var(--gris);
      max-width: 620px;
      margin-top: 16px;
    }

    .nota-pie-seccion {
      font-size: 10px;
      color: var(--gris);
      margin-top: 22px;
    }

    /* ===== CONTROL DE VISTAS (PÁGINAS) ===== */
    .vista {
      display: none;
      animation: aparecer 0.25s ease;
    }

    .vista.activa {
      display: block;
    }

    @keyframes aparecer {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* ===== ENCABEZADO ===== */
    header {
      background: var(--fondo);
      border-bottom: 1px solid var(--borde);
      padding: 18px 0;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .barra {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 12px;
      cursor: pointer;
    }

    .logo-icono {
      width: 38px;
      height: 38px;
      flex-shrink: 0;
    }

    .logo-texto {
      font-family: Georgia, serif;
      font-size: 26px;
      letter-spacing: -0.5px;
      line-height: 1;
    }

    .logo-texto small {
      display: block;
      font-family: Arial, sans-serif;
      font-size: 8.5px;
      letter-spacing: 1.8px;
      text-transform: uppercase;
      color: var(--gris);
      margin-top: 4px;
    }

    nav {
      display: flex;
      align-items: center;
      gap: 28px;
      font-size: 12.5px;
    }

    nav a {
      padding: 6px 0;
      border-bottom: 2px solid transparent;
      color: var(--texto);
      transition: 0.2s;
    }

    nav a:hover {
      color: #627851;
    }

    nav a.nav-activo {
      border-bottom-color: var(--verde);
      font-weight: bold;
    }

    .btn-nav {
      background: var(--verde);
      color: white !important;
      padding: 11px 20px !important;
      border-radius: 6px;
      font-size: 12px;
      border-bottom: none !important;
      transition: 0.2s;
    }

    .btn-nav:hover {
      background: var(--verde-hover);
    }

    /* ===== BOTONES GENERALES ===== */
    .boton {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: var(--verde);
      color: white;
      padding: 13px 22px;
      border-radius: 6px;
      font-size: 12.5px;
      border: none;
      transition: 0.25s;
    }

    .boton:hover {
      background: var(--verde-hover);
      transform: translateY(-1px);
    }

    .enlace-flecha {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 12.5px;
      font-weight: bold;
      color: var(--verde);
      border-bottom: 1px solid transparent;
      padding-bottom: 2px;
      transition: 0.2s;
    }

    .enlace-flecha:hover {
      border-bottom-color: var(--verde);
    }

    /* ===== SECCIÓN HERO / PORTADA CON IMAGEN ARCO ===== */
    .hero {
      padding: 65px 0 50px;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.05fr 0.95fr;
      align-items: center;
      gap: 60px;
    }

    .hero-descripcion {
      color: var(--gris);
      font-size: 14.5px;
      max-width: 470px;
      margin-top: 20px;
    }

    .hero-acciones {
      display: flex;
      align-items: center;
      gap: 24px;
      margin-top: 28px;
      flex-wrap: wrap;
    }

    .hero-nota-icono {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 11px;
      color: var(--gris);
      margin-top: 22px;
    }

    .pill-acreditacion {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--verde-suave);
      border: 1px solid var(--borde);
      padding: 7px 14px;
      border-radius: 20px;
      font-size: 11px;
      font-weight: bold;
      color: var(--texto);
      margin-top: 22px;
    }

    .imagen-arco-wrap {
      position: relative;
    }

    .imagen-arco {
      width: 100%;
      height: 460px;
      object-fit: cover;
      border-top-left-radius: 150px;
      border-top-right-radius: 12px;
      border-bottom-left-radius: 12px;
      border-bottom-right-radius: 12px;
      display: block;
    }

    .tarjeta-flotante {
      position: absolute;
      bottom: 18px;
      left: 18px;
      right: 18px;
      background: rgba(255, 255, 255, 0.96);
      padding: 16px 20px;
      border-radius: 8px;
      display: flex;
      align-items: center;
      gap: 14px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.06);
    }

    .tarjeta-flotante strong {
      font-family: Georgia, serif;
      font-weight: normal;
      font-size: 15px;
      display: block;
    }

    .tarjeta-flotante span {
      font-size: 11px;
      color: var(--gris);
    }

    .pie-foto {
      font-size: 10.5px;
      color: var(--gris);
      margin-top: 10px;
    }

    /* ===== FRANJA DE PUNTOS CLAVE (INICIO) ===== */
    .franja-conecta {
      border-top: 1px solid var(--borde);
      border-bottom: 1px solid var(--borde);
      padding: 22px 0;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 20px;
    }

    .franja-conecta .etiqueta {
      margin-bottom: 0;
    }

    .franja-items {
      display: flex;
      gap: 36px;
      flex-wrap: wrap;
      font-family: Georgia, serif;
      font-size: 15px;
    }

    .franja-items span::before {
      content: "• ";
      color: #627851;
    }

    /* ===== DATOS DEL PROGRAMA (CONOCE EL PROGRAMA) ===== */
    .datos-programa {
      border-top: 1px solid var(--borde);
      border-bottom: 1px solid var(--borde);
      padding: 26px 0;
      margin-top: 35px;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 20px;
    }

    .dato-item small {
      display: block;
      font-size: 10.5px;
      color: var(--gris);
      margin-bottom: 4px;
    }

    .dato-item strong {
      font-family: Georgia, serif;
      font-weight: normal;
      font-size: 20px;
    }

    /* ===== SECCIÓN OSCURA (CIENCIA / PERFIL / LICENCIATURA) ===== */
    .seccion-oscura {
      background: var(--verde);
      color: white;
      padding: 85px 0;
    }

    .seccion-oscura .etiqueta {
      color: #b8ccb9;
    }

    .grid-oscuro-2col {
      display: grid;
      grid-template-columns: 0.85fr 1.15fr;
      gap: 70px;
      align-items: start;
    }

    .texto-claro {
      color: #cad7cc;
      font-size: 13.5px;
      margin-top: 18px;
    }

    .linea-corta {
      width: 45px;
      height: 1px;
      background: rgba(255,255,255,0.3);
      margin-top: 28px;
    }

    .pilares-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 35px 40px;
    }

    .pilar-icono {
      width: 24px;
      height: 24px;
      margin-bottom: 12px;
      color: #b8d0bb;
    }

    .pilar h3 {
      font-size: 19px;
      margin-bottom: 8px;
    }

    .pilar p {
      font-size: 12.5px;
      color: #c5d3c8;
    }

    /* Lista perfil de egreso */
    .habilidades-lista {
      display: grid;
      gap: 26px;
    }

    .habilidad-item {
      display: flex;
      gap: 16px;
      align-items: flex-start;
    }

    .icono-check-circulo {
      width: 20px;
      height: 20px;
      border: 1px solid #b8d0bb;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      color: #b8d0bb;
      flex-shrink: 0;
      margin-top: 3px;
    }

    .habilidad-item h3 {
      font-size: 19px;
    }

    .habilidad-item p {
      font-size: 12.5px;
      color: #c5d3c8;
      margin-top: 5px;
    }

    /* Tarjeta blanca dentro de sección oscura (Especialidades) */
    .tarjeta-blanca-oscura {
      background: var(--fondo);
      color: var(--texto);
      padding: 34px;
      border-radius: 10px;
    }

    .tarjeta-blanca-oscura h3 {
      font-size: 22px;
      margin-bottom: 14px;
    }

    .tarjeta-blanca-oscura ul {
      list-style: none;
      font-size: 13px;
      color: var(--gris);
      margin-bottom: 20px;
    }

    .tarjeta-blanca-oscura li {
      margin-bottom: 5px;
    }

    /* ===== TARJETAS DE ÁREAS / ESPECIALIDADES ===== */
    .seccion-clara {
      padding: 85px 0;
    }

    .encabezado-doble {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 30px;
      margin-bottom: 35px;
    }

    .encabezado-doble-lado {
      max-width: 360px;
    }

    .encabezado-doble-lado p {
      font-size: 13px;
      color: var(--gris);
      margin-bottom: 12px;
    }

    .areas-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .tarjeta-area {
      background: white;
      border: 1px solid var(--borde);
      border-radius: 10px;
      padding: 24px;
      transition: 0.2s;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .tarjeta-area:hover {
      border-color: #9aaf9b;
      transform: translateY(-2px);
    }

    .tarjeta-area-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }

    .caja-icono {
      width: 34px;
      height: 34px;
      background: var(--verde-suave);
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--verde);
    }

    .flecha-card {
      color: var(--gris);
      font-size: 14px;
    }

    .sub-etiqueta {
      font-size: 9px;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      color: #627851;
      font-weight: bold;
      margin-bottom: 6px;
    }

    .tarjeta-area h3 {
      font-size: 21px;
      margin-bottom: 8px;
    }

    .tarjeta-area p {
      font-size: 12.5px;
      color: var(--gris);
    }

    /* Variación horizontal de tarjetas de áreas (vista Conoce el programa) */
    .tarjeta-area-compacta {
      background: white;
      border: 1px solid var(--borde);
      border-radius: 8px;
      padding: 22px;
    }

    .tarjeta-area-compacta-titulo {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 8px;
    }

    .tarjeta-area-compacta h3 {
      font-size: 20px;
    }

    .tarjeta-area-compacta p {
      font-size: 12px;
      color: var(--gris);
      padding-left: 32px;
    }

    /* ===== RECORRIDO ACADÉMICO (ACORDEÓN 8 SEMESTRES) ===== */
    .recorrido-grid {
      display: grid;
      grid-template-columns: 1.35fr 0.65fr;
      gap: 30px;
      align-items: start;
    }

    .semestres-lista {
      display: grid;
      gap: 12px;
    }

    .semestre-item {
      background: white;
      border: 1px solid var(--borde);
      border-radius: 8px;
      overflow: hidden;
    }

    .semestre-header {
      width: 100%;
      background: white;
      border: none;
      padding: 18px 22px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      text-align: left;
      color: var(--texto);
    }

    .semestre-header:hover {
      background: #fafbf8;
    }

    .semestre-num {
      font-size: 10px;
      color: #627851;
      font-weight: bold;
      display: block;
      margin-bottom: 3px;
    }

    .semestre-titulo {
      font-size: 14.5px;
      font-weight: bold;
    }

    .semestre-signo {
      font-size: 20px;
      color: var(--gris);
      font-weight: normal;
    }

    .semestre-body {
      display: none;
      padding: 0 22px 20px;
      border-top: 1px solid var(--borde);
    }

    .semestre-item.abierto .semestre-body {
      display: block;
    }

    .materias-lista {
      list-style: none;
      margin-top: 14px;
      display: grid;
      gap: 8px;
    }

    .materias-lista li {
      font-size: 12.5px;
      color: var(--gris);
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .semestre-meta {
      font-size: 10.5px;
      color: var(--gris);
      margin-top: 14px;
    }

    .sidebar-cards {
      display: grid;
      gap: 20px;
    }

    .card-verde-suave {
      background: var(--verde-claro);
      border-radius: 10px;
      padding: 26px;
    }

    .card-verde-suave h3 {
      font-size: 23px;
      margin: 12px 0;
    }

    .card-verde-suave p {
      font-size: 12.5px;
      color: #46574c;
      margin-bottom: 14px;
    }

    .card-blanca-borde {
      background: white;
      border: 1px solid var(--borde);
      border-radius: 10px;
      padding: 26px;
    }

    .card-blanca-borde h3 {
      font-size: 21px;
      margin-bottom: 12px;
    }

    .tabla-costos {
      width: 100%;
      font-size: 12.5px;
      margin: 14px 0;
      border-collapse: collapse;
    }

    .tabla-costos td {
      padding: 6px 0;
      color: var(--gris);
    }

    .tabla-costos td:last-child {
      text-align: right;
      font-weight: bold;
      color: var(--texto);
    }

    .tabla-costos tr.total td {
      border-top: 1px solid var(--borde);
      padding-top: 10px;
      color: var(--texto);
    }

    /* ===== DOCENTES (NOSOTROS) ===== */
    .seccion-verde-claro {
      background: var(--verde-claro);
      padding: 80px 0;
    }

    .tarjetas-docentes {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .docente {
      background: white;
      border-radius: 10px;
      padding: 22px;
    }

    .docente-persona {
      display: flex;
      align-items: center;
      gap: 15px;
      margin-bottom: 14px;
    }

    .docente img {
      width: 72px;
      height: 72px;
      object-fit: cover;
      border-radius: 8px;
    }

    .docente h3 {
      font-size: 19px;
    }

    .docente .especialidad {
      color: var(--gris);
      font-size: 11px;
      margin-top: 2px;
    }

    .docente > p {
      color: var(--gris);
      font-size: 12px;
    }

    /* ===== FORMULARIO DE INSCRIPCIÓN (INSCRIBIRME) ===== */
    .pasos-barra {
      background: var(--verde-suave);
      border: 1px solid var(--borde);
      border-radius: 8px;
      padding: 14px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 28px 0 12px;
      flex-wrap: wrap;
      gap: 15px;
    }

    .paso-pill {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 12px;
      color: var(--gris);
    }

    .paso-pill.activo {
      color: var(--texto);
      font-weight: bold;
    }

    .paso-num {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      border: 1px solid var(--gris);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 11px;
    }

    .paso-pill.activo .paso-num {
      background: var(--verde);
      color: white;
      border-color: var(--verde);
    }

    .admisiones-grid {
      display: grid;
      grid-template-columns: 1.35fr 0.65fr;
      gap: 30px;
      margin-top: 25px;
      align-items: start;
    }

    .formulario-caja {
      background: white;
      border: 1px solid var(--borde);
      border-radius: 10px;
      padding: 32px;
    }

    .form-bloque {
      padding-bottom: 26px;
      margin-bottom: 26px;
      border-bottom: 1px solid var(--borde);
    }

    .form-bloque-titulo {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
    }

    .badge-num {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: var(--verde-claro);
      color: var(--verde);
      font-size: 11px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .form-bloque-titulo h3 {
      font-size: 20px;
    }

    .campo {
      margin-bottom: 16px;
    }

    .campo label {
      display: block;
      font-size: 11.5px;
      font-weight: bold;
      margin-bottom: 6px;
    }

    .campo input, .campo select {
      width: 100%;
      padding: 11px 14px;
      border: 1px solid var(--borde);
      border-radius: 6px;
      font-size: 13px;
      color: var(--texto);
      background: white;
    }

    .campo input:focus, .campo select:focus {
      outline: none;
      border-color: var(--verde);
    }

    .campo small {
      display: block;
      font-size: 10.5px;
      color: var(--gris);
      margin-top: 5px;
    }

    .fila-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }

    .zona-archivo {
      border: 1.5px dashed #b7c4b9;
      border-radius: 8px;
      padding: 28px 20px;
      text-align: center;
      margin-top: 14px;
    }

    .zona-archivo strong {
      display: block;
      font-size: 12.5px;
      margin-top: 8px;
    }

    .zona-archivo span {
      display: block;
      font-size: 10.5px;
      color: var(--gris);
      margin: 4px 0 14px;
    }

    .btn-secundario {
      background: white;
      border: 1px solid var(--texto);
      padding: 9px 18px;
      border-radius: 6px;
      font-size: 12px;
      color: var(--texto);
    }

    .archivo-adjunto {
      background: var(--verde-suave);
      border-radius: 6px;
      padding: 12px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 12px;
      font-size: 12px;
    }

    .checkbox-privacidad {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      font-size: 12px;
      margin-bottom: 10px;
    }

    .checkbox-privacidad input {
      margin-top: 3px;
      accent-color: var(--verde);
    }

    .envio-fila {
      display: flex;
      align-items: center;
      gap: 18px;
      margin-top: 20px;
      flex-wrap: wrap;
    }

    .mensaje-exito {
      display: none;
      background: var(--verde-claro);
      color: var(--verde);
      padding: 14px 18px;
      border-radius: 6px;
      font-size: 12.5px;
      margin-top: 16px;
    }

    /* ===== CTA FINAL (VERDE CLARO) ===== */
    .cta-final {
      background: var(--verde-claro);
      padding: 75px 0;
    }

    .cta-grid {
      display: grid;
      grid-template-columns: 1.3fr 0.7fr;
      align-items: center;
      gap: 40px;
    }

    .cta-grid p {
      color: #46574c;
      font-size: 13.5px;
      margin-top: 14px;
      max-width: 560px;
    }

    .cta-derecha {
      text-align: center;
    }

    .cta-derecha small {
      display: block;
      margin-top: 10px;
      font-size: 11px;
      color: #46574c;
    }

    /* ===== PIE DE PÁGINA ===== */
    footer {
      background: var(--fondo);
      padding: 55px 0 25px;
      border-top: 1px solid var(--borde);
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 1.3fr 0.8fr 1fr 0.9fr;
      gap: 35px;
      padding-bottom: 40px;
    }

    footer h4 {
      font-size: 11.5px;
      margin-bottom: 12px;
      color: var(--texto);
    }

    footer p, footer a {
      font-size: 11.5px;
      color: var(--gris);
    }

    footer a {
      display: block;
      margin: 6px 0;
    }

    footer a:hover {
      color: var(--verde);
    }

    .footer-final {
      border-top: 1px solid var(--borde);
      padding-top: 20px;
      display: flex;
      justify-content: space-between;
      font-size: 10.5px;
      color: var(--gris);
    }

    .footer-links-legal {
      display: flex;
      gap: 20px;
    }

    .footer-links-legal a {
      margin: 0;
      font-size: 10.5px;
    }

    /* ===== RESPONSIVE ===== */
    @media (max-width: 900px) {
      .hero-grid,
      .grid-oscuro-2col,
      .recorrido-grid,
      .admisiones-grid,
      .cta-grid {
        grid-template-columns: 1fr;
        gap: 35px;
      }

      .areas-grid,
      .tarjetas-docentes {
        grid-template-columns: repeat(2, 1fr);
      }

      .datos-programa {
        grid-template-columns: repeat(2, 1fr);
      }

      .footer-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 600px) {
      .barra {
        flex-direction: column;
        align-items: flex-start;
      }

      nav {
        flex-wrap: wrap;
        gap: 14px;
      }

      .areas-grid,
      .tarjetas-docentes,
      .pilares-grid,
      .fila-2,
      .datos-programa,
      .footer-grid {
        grid-template-columns: 1fr;
      }

      .imagen-arco {
        height: 320px;
      }

      .cta-derecha {
        text-align: left;
      }

      .footer-final {
        flex-direction: column;
        gap: 10px;
      }
    }
  </style>
</head>

<body>

  <!-- ENCABEZADO Y MENÚ -->
  <header>
    <div class="contenedor barra">
      <a href="#inicio" class="logo" onclick="mostrarVista('inicio', event)">
        <svg class="logo-icono" viewBox="0 0 40 40" fill="none">
          <circle cx="20" cy="20" r="18.5" stroke="#203d2f" stroke-width="1.2"/>
          <path d="M18 19C14.5 19 12 16.5 12 13.5C15.5 13.5 18 15.5 18 19Z" stroke="#203d2f" stroke-width="1.2"/>
          <path d="M21 21C24.5 21 28 18 28 14C24 14 21 16.5 21 21Z" stroke="#203d2f" stroke-width="1.2"/>
        </svg>
        <div class="logo-texto">
          savia
          <small>Psicología y ciencias humanas</small>
        </div>
      </a>

      <nav>
        <a href="#inicio" id="nav-inicio" class="nav-activo" onclick="mostrarVista('inicio', event)">Inicio</a>
        <a href="#programa" id="nav-programa" onclick="mostrarVista('programa', event)">Conoce el programa</a>
        <a href="#especialidades" id="nav-especialidades" onclick="mostrarVista('especialidades', event)">Especialidades</a>
        <a href="#nosotros" id="nav-nosotros" onclick="mostrarVista('nosotros', event)">Nosotros</a>
        <a href="#inscribirme" id="nav-inscribirme" class="btn-nav" onclick="mostrarVista('inscribirme', event)">Inscribirme</a>
      </nav>
    </div>
  </header>

  <!-- =========================================================
       VISTA 1: INICIO
       ========================================================= -->
  <main id="vista-inicio" class="vista activa">
    <section class="hero">
      <div class="contenedor hero-grid">
        <div>
          <p class="etiqueta"><span class="punto-etiqueta"></span> Formación con sentido humano</p>
          <h1>Entender mentes.<br>Cambiar vidas.</h1>
          <p class="hero-descripcion">
            Fórmate en psicología y ciencias de la salud mental. Integra conocimiento científico,
            escucha y sensibilidad para acompañar a las personas en cada etapa de su vida.
          </p>

          <div class="hero-acciones">
            <a href="#inscribirme" class="boton" onclick="mostrarVista('inscribirme', event)">Inscribirme ↗</a>
            <a href="#programa" class="enlace-flecha" onclick="mostrarVista('programa', event)">Conoce el programa ↗</a>
          </div>

          <p class="hero-nota-icono">
            <span>📖</span> Ciencia, ética y compromiso con el bienestar.
          </p>
        </div>

        <div class="imagen-arco-wrap">
          <img class="imagen-arco"
               src="https://images.unsplash.com/photo-1573497019940-1c28c88b4f3e?auto=format&fit=crop&w=900&q=80"
               alt="Sesión de acompañamiento y diálogo">
          <div class="tarjeta-flotante">
            <span>💬</span>
            <div>
              <strong>Toda transformación empieza al escuchar.</strong>
              <span>Aprende a mirar más allá de lo evidente.</span>
            </div>
          </div>
        </div>
      </div>

      <div class="contenedor" style="margin-top: 50px;">
        <div class="franja-conecta">
          <p class="etiqueta">Una formación que conecta</p>
          <div class="franja-items">
            <span>La ciencia con la práctica</span>
            <span>La persona con su contexto</span>
            <span>La vocación con el propósito</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ÁREAS EN INICIO -->
    <section class="seccion-clara" style="padding-top: 40px;">
      <div class="contenedor">
        <div class="encabezado-doble">
          <div>
            <p class="etiqueta">Un campo, muchas formas de acompañar</p>
            <h2>Encuentra tu lugar en la<br>psicología.</h2>
          </div>
          <div class="encabezado-doble-lado">
            <p>
              Descubre seis áreas de estudio para orientar tu vocación y comprender la diversidad
              de la experiencia humana.
            </p>
            <a href="#especialidades" class="enlace-flecha" onclick="mostrarVista('especialidades', event)">
              Explorar especialidades ↗
            </a>
          </div>
        </div>

        <div class="areas-grid">
          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">♡</div>
                <span class="flecha-card">↗</span>
              </div>
              <p class="sub-etiqueta">Salud y bienestar</p>
              <h3>Clínica</h3>
              <p>Comprende los procesos emocionales y las bases de la evaluación y el acompañamiento psicológico.</p>
            </div>
          </article>

          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">📖</div>
                <span class="flecha-card">↗</span>
              </div>
              <p class="sub-etiqueta">Aprendizaje y desarrollo</p>
              <h3>Educativa</h3>
              <p>Explora cómo aprendemos y cómo crear entornos educativos inclusivos en las distintas etapas de la vida.</p>
            </div>
          </article>

          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">⌘</div>
                <span class="flecha-card">↗</span>
              </div>
              <p class="sub-etiqueta">Personas y trabajo</p>
              <h3>Organizacional</h3>
              <p>Promueve el bienestar laboral, el desarrollo del talento y relaciones más saludables en las organizaciones.</p>
            </div>
          </article>

          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">○</div>
                <span class="flecha-card">↗</span>
              </div>
              <p class="sub-etiqueta">Comunidad y cambio</p>
              <h3>Social</h3>
              <p>Analiza los vínculos entre las personas y su entorno para impulsar la participación y el bienestar colectivo.</p>
            </div>
          </article>

          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">🧠</div>
                <span class="flecha-card">↗</span>
              </div>
              <p class="sub-etiqueta">Cerebro y conducta</p>
              <h3>Neuropsicología</h3>
              <p>Acércate a la relación entre cerebro, cognición y comportamiento desde una perspectiva interdisciplinaria.</p>
            </div>
          </article>

          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">🌿</div>
                <span class="flecha-card">↗</span>
              </div>
              <p class="sub-etiqueta">Ciclo vital y vínculos</p>
              <h3>Del desarrollo</h3>
              <p>Estudia los cambios cognitivos, afectivos y sociales desde la infancia hasta el envejecimiento.</p>
            </div>
          </article>
        </div>

        <p class="nota-pie-seccion" style="text-align: center;">
          Cada área abre una perspectiva. La formación de base las conecta con una mirada integral de la persona.
        </p>
      </div>
    </section>

    <!-- SECCIÓN OSCURA: LA CIENCIA NOS GUÍA -->
    <section class="seccion-oscura">
      <div class="contenedor grid-oscuro-2col">
        <div>
          <p class="etiqueta">Lo que da sentido a tu formación</p>
          <h2>La ciencia nos guía.<br>La humanidad nos mueve.</h2>
          <p class="texto-claro">
            Prepararte para acompañar a otros requiere más que conocimientos.
            Requiere aprender a observar, cuestionar y actuar con responsabilidad.
          </p>
          <div class="linea-corta"></div>
        </div>

        <div class="pilares-grid">
          <div class="pilar">
            <div class="pilar-icono">🔬</div>
            <h3>Rigor científico</h3>
            <p>Aprende a leer la evidencia, formular preguntas y comprender los fundamentos de la conducta humana.</p>
          </div>

          <div class="pilar">
            <div class="pilar-icono">✏️</div>
            <h3>Aprendizaje aplicado</h3>
            <p>Conecta la teoría con el análisis de casos, ejercicios de observación y situaciones de la práctica profesional.</p>
          </div>

          <div class="pilar">
            <div class="pilar-icono">🛡️</div>
            <h3>Ética en cada decisión</h3>
            <p>Desarrolla criterio para cuidar la dignidad, la diversidad y la confidencialidad de las personas.</p>
          </div>

          <div class="pilar">
            <div class="pilar-icono">💬</div>
            <h3>Mirada interdisciplinaria</h3>
            <p>Dialoga con las ciencias humanas para comprender a cada persona dentro de su realidad social y cultural.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- SOMOS SAVIA -->
    <section class="seccion-clara">
      <div class="contenedor hero-grid">
        <div>
          <img style="width:100%; height:360px; object-fit:cover; border-radius:12px;"
               src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=900&q=80"
               alt="Estudiantes y docentes conversando">
          <p class="pie-foto">El diálogo y la reflexión compartida también son formas de aprender.</p>
        </div>

        <div>
          <p class="etiqueta">Somos Savia</p>
          <h2>Comprender a la persona.<br>Considerar su mundo.</h2>
          <p class="descripcion">
            Savia es una propuesta de formación en psicología y ciencias humanas que sitúa a las personas
            en el centro. Entendemos la salud mental desde sus dimensiones biológicas, emocionales y sociales.
          </p>
          <p class="descripcion">
            Por eso, conectamos el estudio con la reflexión crítica y el diálogo: para desarrollar una mirada
            sensible, fundamentada y abierta a la complejidad de cada historia.
          </p>
          <div style="margin-top: 24px;">
            <a href="#nosotros" class="enlace-flecha" onclick="mostrarVista('nosotros', event)">Conoce a Savia ↗</a>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA FINAL -->
    <section class="cta-final">
      <div class="contenedor cta-grid">
        <div>
          <p class="etiqueta">Da el siguiente paso</p>
          <h2>Tu vocación puede ser el inicio de un cambio.</h2>
          <p>
            Conoce la propuesta formativa y prepara tu solicitud. Te acompañamos para elegir con
            información y confianza.
          </p>
        </div>
        <div class="cta-derecha">
          <a href="#inscribirme" class="boton" onclick="mostrarVista('inscribirme', event)">Inscribirme ↗</a>
          <small>orientacion@savia.example</small>
          <small style="font-size: 9.5px; opacity: 0.8;">Contacto ilustrativo</small>
        </div>
      </div>
    </section>
  </main>

  <!-- =========================================================
       VISTA 2: CONOCE EL PROGRAMA
       ========================================================= -->
  <main id="vista-programa" class="vista">
    <section class="hero" style="padding-bottom: 30px;">
      <div class="contenedor hero-grid">
        <div>
          <p class="etiqueta">Conoce el programa</p>
          <h1>Licenciatura en Psicología y Ciencias Humanas</h1>
          <p class="hero-descripcion">
            Una formación para comprender la conducta, escuchar con sensibilidad y actuar con criterio.
            Integra las ciencias psicológicas con una mirada ética, social y humana.
          </p>

          <div class="pill-acreditacion">
            <span>🛡️</span> Acreditación por confirmar
          </div>

          <div style="margin-top: 24px;">
            <a href="#inscribirme" class="boton" onclick="mostrarVista('inscribirme', event)">
              Inscribirme a este programa ↗
            </a>
          </div>
        </div>

        <div>
          <img class="imagen-arco"
               src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=900&q=80"
               alt="Seminario en grupo">
          <p class="pie-foto">El diálogo y la reflexión compartida también son formas de aprender.</p>
        </div>
      </div>

      <div class="contenedor">
        <div class="datos-programa">
          <div class="dato-item">
            <small>Duración</small>
            <strong>4 años · 8 semestres</strong>
          </div>
          <div class="dato-item">
            <small>Modalidad</small>
            <strong>Presencial / Híbrida</strong>
          </div>
          <div class="dato-item">
            <small>Próximo ingreso</small>
            <strong>16 de agosto de 2027</strong>
          </div>
          <div class="dato-item">
            <small>Grado propuesto</small>
            <strong>Licenciatura</strong>
          </div>
        </div>
        <p class="nota-pie-seccion">
          Información ilustrativa · Duración, modalidades, calendario y grado propuestos. Validez oficial y acreditación pendientes de verificación.
        </p>
      </div>
    </section>

    <!-- TU RECORRIDO ACADÉMICO (8 SEMESTRES) -->
    <section class="seccion-clara" style="padding-top: 40px;">
      <div class="contenedor">
        <div class="encabezado-doble">
          <div>
            <p class="etiqueta">Tu recorrido académico</p>
            <h2>Una base integral.<br>Una mirada propia.</h2>
          </div>
          <div class="encabezado-doble-lado">
            <p>
              Del estudio de los procesos básicos a la práctica supervisada: un recorrido progresivo
              para conectar teoría y contexto.
            </p>
          </div>
        </div>

        <div class="recorrido-grid">
          <div class="semestres-lista">
            <!-- Semestre 1 (abierto por defecto) -->
            <div class="semestre-item abierto">
              <button class="semestre-header" onclick="toggleSemestre(this)">
                <div>
                  <span class="semestre-num">1.er semestre</span>
                  <span class="semestre-titulo">Fundamentos para comprender a la persona</span>
                </div>
                <span class="semestre-signo">−</span>
              </button>
              <div class="semestre-body">
                <ul class="materias-lista">
                  <li>📖 Introducción a la psicología</li>
                  <li>📖 Bases biológicas de la conducta</li>
                  <li>📖 Historia y pensamiento de las ciencias humanas</li>
                  <li>📖 Lectura y escritura académica</li>
                  <li>📖 Ética y derechos humanos</li>
                </ul>
                <p class="semestre-meta">5 asignaturas · Tronco común</p>
              </div>
            </div>

            <!-- Semestre 2 -->
            <div class="semestre-item">
              <button class="semestre-header" onclick="toggleSemestre(this)">
                <div>
                  <span class="semestre-num">2.º semestre</span>
                  <span class="semestre-titulo">Procesos psicológicos y desarrollo humano</span>
                </div>
                <span class="semestre-signo">+</span>
              </button>
              <div class="semestre-body">
                <ul class="materias-lista">
                  <li>📖 Sensación, percepción y atención</li>
                  <li>📖 Desarrollo humano en la infancia y adolescencia</li>
                  <li>📖 Filosofía y epistemología de la psicología</li>
                  <li>📖 Estadística aplicada a las ciencias sociales</li>
                </ul>
                <p class="semestre-meta">4 asignaturas · Tronco común</p>
              </div>
            </div>

            <!-- Semestre 3 -->
            <div class="semestre-item">
              <button class="semestre-header" onclick="toggleSemestre(this)">
                <div>
                  <span class="semestre-num">3.er semestre</span>
                  <span class="semestre-titulo">Evaluación y métodos de investigación</span>
                </div>
                <span class="semestre-signo">+</span>
              </button>
              <div class="semestre-body">
                <ul class="materias-lista">
                  <li>📖 Metodología de la investigación cuantitativa</li>
                  <li>📖 Metodología de la investigación cualitativa</li>
                  <li>📖 Entrevista psicológica y observación</li>
                  <li>📖 Memoria, pensamiento y lenguaje</li>
                </ul>
                <p class="semestre-meta">4 asignaturas · Tronco común</p>
              </div>
            </div>

            <!-- Semestre 4 -->
            <div class="semestre-item">
              <button class="semestre-header" onclick="toggleSemestre(this)">
                <div>
                  <span class="semestre-num">4.º semestre</span>
                  <span class="semestre-titulo">Aprendizaje, grupos y contextos sociales</span>
                </div>
                <span class="semestre-signo">+</span>
              </button>
              <div class="semestre-body">
                <ul class="materias-lista">
                  <li>📖 Teorías del aprendizaje y cognición</li>
                  <li>📖 Psicología social y dinámicas grupales</li>
                  <li>📖 Adultez y envejecimiento</li>
                  <li>📖 Psicometría y evaluación psicológica</li>
                </ul>
                <p class="semestre-meta">4 asignaturas · Tronco común</p>
              </div>
            </div>

            <!-- Semestre 5 -->
            <div class="semestre-item">
              <button class="semestre-header" onclick="toggleSemestre(this)">
                <div>
                  <span class="semestre-num">5.º semestre</span>
                  <span class="semestre-titulo">Ámbitos de intervención y ética aplicada</span>
                </div>
                <span class="semestre-signo">+</span>
              </button>
              <div class="semestre-body">
                <ul class="materias-lista">
                  <li>📖 Introducción a la psicología clínica y de la salud</li>
                  <li>📖 Psicología educativa y procesos escolares</li>
                  <li>📖 Psicología organizacional y del trabajo</li>
                  <li>📖 Bioética y responsabilidad profesional</li>
                </ul>
                <p class="semestre-meta">4 asignaturas · Formación disciplinar</p>
              </div>
            </div>

            <!-- Semestre 6 -->
            <div class="semestre-item">
              <button class="semestre-header" onclick="toggleSemestre(this)">
                <div>
                  <span class="semestre-num">6.º semestre</span>
                  <span class="semestre-titulo">Profundización en áreas de interés</span>
                </div>
                <span class="semestre-signo">+</span>
              </button>
              <div class="semestre-body">
                <ul class="materias-lista">
                  <li>📖 Seminario de especialización I</li>
                  <li>📖 Intervención comunitaria y políticas públicas</li>
                  <li>📖 Neuropsicología clínica y evaluación cognitiva</li>
                  <li>📖 Diseño de proyectos de intervención</li>
                </ul>
                <p class="semestre-meta">4 asignaturas · Trayectoria electiva</p>
              </div>
            </div>

            <!-- Semestre 7 -->
            <div class="semestre-item">
              <button class="semestre-header" onclick="toggleSemestre(this)">
                <div>
                  <span class="semestre-num">7.º semestre</span>
                  <span class="semestre-titulo">Prácticas supervisadas y proyecto de investigación</span>
                </div>
                <span class="semestre-signo">+</span>
              </button>
              <div class="semestre-body">
                <ul class="materias-lista">
                  <li>📖 Prácticas profesionales supervisadas I</li>
                  <li>📖 Seminario de investigación y tesis I</li>
                  <li>📖 Seminario de especialización II</li>
                </ul>
                <p class="semestre-meta">3 asignaturas · Práctica supervisada</p>
              </div>
            </div>

            <!-- Semestre 8 -->
            <div class="semestre-item">
              <button class="semestre-header" onclick="toggleSemestre(this)">
                <div>
                  <span class="semestre-num">8.º semestre</span>
                  <span class="semestre-titulo">Integración profesional y trabajo de titulación</span>
                </div>
                <span class="semestre-signo">+</span>
              </button>
              <div class="semestre-body">
                <ul class="materias-lista">
                  <li>📖 Prácticas profesionales supervisadas II</li>
                  <li>📖 Seminario de titulación e integración</li>
                  <li>📖 Ética y ejercicio profesional contemporáneo</li>
                </ul>
                <p class="semestre-meta">3 asignaturas · Cierre formativo</p>
              </div>
            </div>

            <p class="nota-pie-seccion">
              Información ilustrativa · Plan de estudios orientativo. Asignaturas, secuencia y requisitos sujetos a revisión académica.
            </p>
          </div>

          <!-- COLUMNA DERECHA -->
          <div class="sidebar-cards">
            <div class="card-verde-suave">
              <span style="font-size: 20px;">📝</span>
              <h3>La teoría cobra sentido en la práctica.</h3>
              <p>
                Análisis de casos, observación y seminarios de discusión acompañan el aprendizaje.
                Las prácticas se plantean con supervisión y cuidado ético.
              </p>
              <p style="font-size: 11.5px; margin-bottom: 0;">
                <strong>Presencial:</strong> actividades en campus.<br>
                <strong>Híbrida:</strong> encuentros presenciales y trabajo académico a distancia.
              </p>
            </div>

            <div class="card-blanca-borde">
              <h3>Planea tu siguiente paso.</h3>
              <table class="tabla-costos">
                <tr>
                  <td>Inscripción por semestre</td>
                  <td>$2,000 MXN</td>
                </tr>
                <tr>
                  <td>5 mensualidades de</td>
                  <td>$4,800 MXN</td>
                </tr>
                <tr class="total">
                  <td>Total semestral</td>
                  <td>$26,000 MXN</td>
                </tr>
              </table>
              <p style="font-size: 10px; color: var(--gris); margin-bottom: 18px;">
                Información ilustrativa · Materiales y titulación no incluidos. Consulta requisitos y calendario en Inscribirme.
              </p>
              <a href="#inscribirme" class="boton" onclick="mostrarVista('inscribirme', event)">Inscribirme ↗</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PERFIL DE EGRESO (OSCURO) -->
    <section class="seccion-oscura">
      <div class="contenedor grid-oscuro-2col">
        <div>
          <p class="etiqueta">Perfil de egreso</p>
          <h2>Conocimiento que cuida. Criterio que orienta.</h2>
          <p class="texto-claro">
            Al concluir el recorrido propuesto, podrás integrar evidencia y sensibilidad para comprender
            a las personas dentro de su realidad.
          </p>
        </div>

        <div class="habilidades-lista">
          <div class="habilidad-item">
            <span class="icono-check-circulo">✓</span>
            <div>
              <h3>Comprender y evaluar</h3>
              <p>Analizar procesos psicológicos y seleccionar herramientas de evaluación de manera fundamentada.</p>
            </div>
          </div>

          <div class="habilidad-item">
            <span class="icono-check-circulo">✓</span>
            <div>
              <h3>Investigar y cuestionar</h3>
              <p>Formular preguntas, interpretar evidencia y reconocer los límites de cada intervención.</p>
            </div>
          </div>

          <div class="habilidad-item">
            <span class="icono-check-circulo">✓</span>
            <div>
              <h3>Acompañar con responsabilidad</h3>
              <p>Colaborar con otros profesionales, respetando la diversidad, la confidencialidad y la dignidad humana.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- HORIZONTES PROFESIONALES -->
    <section class="seccion-clara">
      <div class="contenedor">
        <p class="etiqueta">Horizontes profesionales</p>
        <h2>Muchas formas de aportar al bienestar.</h2>
        <p class="descripcion">
          Seis perspectivas conectadas por una misma formación de base. Explora dónde podrías orientar
          tu desarrollo profesional.
        </p>

        <div class="areas-grid" style="margin-top: 32px;">
          <article class="tarjeta-area-compacta">
            <div class="tarjeta-area-compacta-titulo">
              <span>♡</span>
              <h3>Clínica</h3>
            </div>
            <p>Centros de salud mental, orientación y programas de prevención.</p>
          </article>

          <article class="tarjeta-area-compacta">
            <div class="tarjeta-area-compacta-titulo">
              <span>📖</span>
              <h3>Educativa</h3>
            </div>
            <p>Escuelas, orientación educativa y proyectos de inclusión.</p>
          </article>

          <article class="tarjeta-area-compacta">
            <div class="tarjeta-area-compacta-titulo">
              <span>⌘</span>
              <h3>Organizacional</h3>
            </div>
            <p>Desarrollo de talento, formación y bienestar en el trabajo.</p>
          </article>

          <article class="tarjeta-area-compacta">
            <div class="tarjeta-area-compacta-titulo">
              <span>○</span>
              <h3>Social</h3>
            </div>
            <p>Asociaciones civiles, proyectos comunitarios y políticas sociales.</p>
          </article>

          <article class="tarjeta-area-compacta">
            <div class="tarjeta-area-compacta-titulo">
              <span>🧠</span>
              <h3>Neuropsicología</h3>
            </div>
            <p>Equipos de evaluación cognitiva e investigación interdisciplinaria.</p>
          </article>

          <article class="tarjeta-area-compacta">
            <div class="tarjeta-area-compacta-titulo">
              <span>🌿</span>
              <h3>Del desarrollo</h3>
            </div>
            <p>Centros de desarrollo, atención familiar y programas de envejecimiento.</p>
          </article>
        </div>

        <p class="nota-pie-seccion">
          Información ilustrativa · Ámbitos orientativos, no garantías de empleo. Algunas prácticas requieren formación adicional y habilitación profesional según la normativa aplicable.
        </p>
      </div>
    </section>
  </main>

  <!-- =========================================================
       VISTA 3: ESPECIALIDADES
       ========================================================= -->
  <main id="vista-especialidades" class="vista">
    <section class="seccion-clara">
      <div class="contenedor">
        <p class="etiqueta">Especialidades y áreas de enfoque</p>
        <h1>Seis perspectivas.<br>Una misma mirada humana.</h1>
        <p class="descripcion">
          En Savia, las especialidades no fragmentan la comprensión de la persona: permiten profundizar
          en distintos contextos desde una formación científica y ética común.
        </p>

        <div class="areas-grid" style="margin-top: 40px;">
          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">♡</div>
              </div>
              <p class="sub-etiqueta">Salud y bienestar</p>
              <h3>Clínica</h3>
              <p>Comprende los procesos emocionales y las bases de la evaluación y el acompañamiento psicológico.</p>
            </div>
          </article>

          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">📖</div>
              </div>
              <p class="sub-etiqueta">Aprendizaje y desarrollo</p>
              <h3>Educativa</h3>
              <p>Explora cómo aprendemos y cómo crear entornos educativos inclusivos en las distintas etapas de la vida.</p>
            </div>
          </article>

          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">⌘</div>
              </div>
              <p class="sub-etiqueta">Personas y trabajo</p>
              <h3>Organizacional</h3>
              <p>Promueve el bienestar laboral, el desarrollo del talento y relaciones más saludables en las organizaciones.</p>
            </div>
          </article>

          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">○</div>
              </div>
              <p class="sub-etiqueta">Comunidad y cambio</p>
              <h3>Social</h3>
              <p>Analiza los vínculos entre las personas y su entorno para impulsar la participación y el bienestar colectivo.</p>
            </div>
          </article>

          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">🧠</div>
              </div>
              <p class="sub-etiqueta">Cerebro y conducta</p>
              <h3>Neuropsicología</h3>
              <p>Acércate a la relación entre cerebro, cognición y comportamiento desde una perspectiva interdisciplinaria.</p>
            </div>
          </article>

          <article class="tarjeta-area">
            <div>
              <div class="tarjeta-area-top">
                <div class="caja-icono">🌿</div>
              </div>
              <p class="sub-etiqueta">Ciclo vital y vínculos</p>
              <h3>Del desarrollo</h3>
              <p>Estudia los cambios cognitivos, afectivos y sociales desde la infancia hasta el envejecimiento.</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- DEL INTERÉS AL RECORRIDO ACADÉMICO (OSCURO) -->
    <section class="seccion-oscura">
      <div class="contenedor grid-oscuro-2col" style="align-items: center;">
        <div>
          <p class="etiqueta">Del interés al recorrido académico</p>
          <h2>Una licenciatura.<br>Perspectivas que dialogan.</h2>
          <p class="texto-claro">
            Empieza por una base científica y humanista compartida. Después, profundiza en tus intereses
            mediante asignaturas, proyectos y prácticas supervisadas.
          </p>
        </div>

        <div class="tarjeta-blanca-oscura">
          <h3>Conoce el programa completo.</h3>
          <ul>
            <li>4 años · 8 semestres</li>
            <li>Modalidad Presencial / Híbrida</li>
            <li>Ingreso previsto: 16 de agosto de 2027</li>
          </ul>
          <a href="#programa" class="enlace-flecha" onclick="mostrarVista('programa', event)">Ver plan de estudios ↗</a>
          <p class="nota-pie-seccion" style="margin-top: 16px;">
            Información ilustrativa · Estructura y calendario propuestos.
          </p>
        </div>
      </div>
    </section>

    <!-- TU CURIOSIDAD ES UN BUEN COMIENZO -->
    <section class="seccion-clara">
      <div class="contenedor grid-oscuro-2col">
        <div>
          <p class="etiqueta">Tu curiosidad es un buen comienzo</p>
          <h2>Elige desde tus preguntas, no desde la prisa.</h2>
        </div>

        <div class="habilidades-lista">
          <div>
            <h3 style="font-size: 19px;">Observa lo que te interesa</h3>
            <p style="font-size: 12.5px; color: var(--gris); margin-top: 5px;">
              ¿Te atraen los procesos de aprendizaje, los vínculos comunitarios o la relación entre cerebro y conducta?
            </p>
          </div>

          <div>
            <h3 style="font-size: 19px;">Revisa el recorrido</h3>
            <p style="font-size: 12.5px; color: var(--gris); margin-top: 5px;">
              Compara las asignaturas del plan y reconoce los conocimientos que comparten todas las áreas.
            </p>
          </div>

          <div>
            <h3 style="font-size: 19px;">Conversa con orientación</h3>
            <p style="font-size: 12.5px; color: var(--gris); margin-top: 5px;">
              Escríbenos a orientacion@savia.example para plantear tus dudas. Contacto ilustrativo.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA FINAL -->
    <section class="cta-final">
      <div class="contenedor cta-grid">
        <div>
          <p class="etiqueta">Da el siguiente paso</p>
          <h2>Tu vocación puede ser el inicio de un cambio.</h2>
          <p>
            Conoce la propuesta formativa y prepara tu solicitud. Te acompañamos para elegir con
            información y confianza.
          </p>
        </div>
        <div class="cta-derecha">
          <a href="#inscribirme" class="boton" onclick="mostrarVista('inscribirme', event)">Inscribirme a este programa ↗</a>
          <small>orientacion@savia.example</small>
          <small style="font-size: 9.5px; opacity: 0.8;">Contacto ilustrativo</small>
        </div>
      </div>
    </section>
  </main>

  <!-- =========================================================
       VISTA 4: NOSOTROS (DOCENTES Y PROPUESTA)
       ========================================================= -->
  <main id="vista-nosotros" class="vista">
    <section class="seccion-clara">
      <div class="contenedor hero-grid">
        <div>
          <p class="etiqueta">Nosotros · Identidad académica</p>
          <h1>Una comunidad que piensa y acompaña.</h1>
          <p class="hero-descripcion">
            Savia nace como una propuesta formativa que entiende la psicología en diálogo constante
            con las ciencias humanas, la ética y el compromiso social.
          </p>
        </div>
        <div>
          <img class="imagen-arco"
               src="https://images.unsplash.com/photo-1573497019940-1c28c88b4f3e?auto=format&fit=crop&w=900&q=80"
               alt="Encuentro académico">
        </div>
      </div>
    </section>

    <!-- QUIENES ACOMPAÑAN TU FORMACIÓN (DOCENTES) -->
    <section class="seccion-verde-claro">
      <div class="contenedor">
        <div class="encabezado-doble">
          <div>
            <p class="etiqueta">Quienes acompañan tu formación</p>
            <h2>El conocimiento también<br>es encuentro.</h2>
          </div>
          <div class="encabezado-doble-lado">
            <p>Un equipo que propone preguntas y abre conversaciones entre disciplinas.</p>
          </div>
        </div>

        <div class="tarjetas-docentes">
          <article class="docente">
            <div class="docente-persona">
              <img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&fit=crop&w=300&q=80"
                   alt="Elena Robles">
              <div>
                <h3>Elena Robles</h3>
                <p class="especialidad">Decana · Ética y práctica clínica</p>
              </div>
            </div>
            <p>Acompaña el desarrollo del criterio profesional y la escucha responsable.</p>
          </article>

          <article class="docente">
            <div class="docente-persona">
              <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=300&q=80"
                   alt="Martín Vidal">
              <div>
                <h3>Martín Vidal</h3>
                <p class="especialidad">Psicología social y comunitaria</p>
              </div>
            </div>
            <p>Conecta la investigación cualitativa con el análisis de los vínculos sociales.</p>
          </article>

          <article class="docente">
            <div class="docente-persona">
              <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=300&q=80"
                   alt="Lucía Montes">
              <div>
                <h3>Lucía Montes</h3>
                <p class="especialidad">Neurociencias y aprendizaje</p>
              </div>
            </div>
            <p>Explora las relaciones entre cognición, contexto y procesos de aprendizaje.</p>
          </article>
        </div>

        <p class="nota-pie-seccion">
          Información ilustrativa · Nombres, perfiles y retratos docentes ficticios.
        </p>
      </div>
    </section>

    <!-- CTA FINAL -->
    <section class="cta-final" style="border-top: 1px solid rgba(32,61,47,0.1);">
      <div class="contenedor cta-grid">
        <div>
          <p class="etiqueta">Da el siguiente paso</p>
          <h2>Tu vocación puede ser el inicio de un cambio.</h2>
          <p>
            Conoce la propuesta formativa y prepara tu solicitud. Te acompañamos para elegir con
            información y confianza.
          </p>
        </div>
        <div class="cta-derecha">
          <a href="#inscribirme" class="boton" onclick="mostrarVista('inscribirme', event)">Inscribirme a este programa ↗</a>
          <small>orientacion@savia.example</small>
          <small style="font-size: 9.5px; opacity: 0.8;">Contacto ilustrativo</small>
        </div>
      </div>
    </section>
  </main>

  <!-- =========================================================
       VISTA 5: INSCRIBIRME (ADMISIONES)
       ========================================================= -->
  <main id="vista-inscribirme" class="vista">
    <section class="seccion-clara" style="padding-bottom: 60px;">
      <div class="contenedor">
        <p class="etiqueta">Admisiones · Convocatoria agosto 2027</p>
        <h1>Empieza a cultivar tu vocación.</h1>
        <p class="descripcion">
          Queremos conocer tus intereses y acompañarte en el ingreso. Reúne tus documentos y completa
          la solicitud de la Licenciatura en Psicología y Ciencias Humanas.
        </p>

        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-top: 14px;">
          <span style="font-size: 10px; color: var(--gris);">Información ilustrativa · Convocatoria, fechas y costos de ejemplo.</span>
          <a href="#programa" class="enlace-flecha" onclick="mostrarVista('programa', event)">Conoce el programa ↗</a>
        </div>

        <!-- Barra de 3 pasos -->
        <div class="pasos-barra">
          <div class="paso-pill activo">
            <span class="paso-num">1</span>
            <span>1. Datos personales</span>
          </div>
          <div class="paso-pill">
            <span class="paso-num">2</span>
            <span>2. Selección de programa</span>
          </div>
          <div class="paso-pill">
            <span class="paso-num">3</span>
            <span>3. Documentación</span>
          </div>
        </div>
        <p style="font-size: 10.5px; color: var(--gris);">
          Los tres apartados están visibles a continuación. Los campos marcados con * son obligatorios.
        </p>

        <div class="admisiones-grid">
          <!-- FORMULARIO -->
          <form class="formulario-caja" onsubmit="enviarSolicitud(event)">
            <!-- Paso 1 -->
            <div class="form-bloque">
              <div class="form-bloque-titulo">
                <span class="badge-num">1</span>
                <h3>Datos personales</h3>
              </div>

              <div class="campo">
                <label for="nombre">Nombre completo *</label>
                <input type="text" id="nombre" value="Ana García López" required>
                <small>Escríbelo tal como aparece en tu identificación oficial.</small>
              </div>

              <div class="fila-2">
                <div class="campo">
                  <label for="correo">Correo electrónico *</label>
                  <input type="email" id="correo" value="ana.garcia@example.com" required>
                  <small>Aquí recibirás el seguimiento de tu solicitud.</small>
                </div>

                <div class="campo">
                  <label for="telefono">Teléfono de contacto *</label>
                  <input type="tel" id="telefono" value="+52 55 0100 0200" required>
                  <small>Incluye el código de país y de área.</small>
                </div>
              </div>

              <small style="font-size: 10px; color: var(--gris);">Datos personales de ejemplo. No corresponden a una aspirante real.</small>
            </div>

            <!-- Paso 2 -->
            <div class="form-bloque">
              <div class="form-bloque-titulo">
                <span class="badge-num">2</span>
                <h3>Selección de programa</h3>
              </div>

              <div class="campo">
                <label for="prog">Programa de interés *</label>
                <select id="prog">
                  <option>Licenciatura en Psicología y Ciencias Humanas</option>
                </select>
                <small>Formación de 4 años · 8 semestres. Inicio previsto: 16 de agosto de 2027.</small>
              </div>

              <div class="fila-2">
                <div class="campo">
                  <label for="modalidad">Modalidad preferida *</label>
                  <select id="modalidad">
                    <option>Híbrida</option>
                    <option>Presencial</option>
                  </select>
                  <small>También disponible en modalidad Presencial.</small>
                </div>

                <div class="campo">
                  <label for="area-interes">Área que te interesa</label>
                  <select id="area-interes">
                    <option>Clínica</option>
                    <option>Educativa</option>
                    <option>Organizacional</option>
                    <option>Social</option>
                    <option>Neuropsicología</option>
                    <option>Del desarrollo</option>
                  </select>
                  <small>Es orientativa; no limita tu formación.</small>
                </div>
              </div>
            </div>

            <!-- Paso 3 -->
            <div class="form-bloque" style="border-bottom: none; padding-bottom: 0;">
              <div class="form-bloque-titulo">
                <span class="badge-num">3</span>
                <h3>Documentación</h3>
              </div>

              <p style="font-size: 12px; color: var(--gris);">
                Adjunta identificación oficial, certificado de bachillerato o constancia de estudios y una carta de motivos de hasta una página.
              </p>

              <div class="zona-archivo">
                <span style="font-size: 22px;">☁️</span>
                <strong>Arrastra tus documentos o selecciona archivos</strong>
                <span>PDF, JPG o PNG · Máximo 10 MB por archivo</span>
                <input type="file" id="archivo-input" style="display: none;" onchange="actualizarArchivo(this)">
                <button type="button" class="btn-secundario" onclick="document.getElementById('archivo-input').click()">
                  Seleccionar archivos
                </button>
              </div>

              <div class="archivo-adjunto" id="archivo-preview">
                <div>
                  📄 <strong id="nombre-archivo">carta_de_motivos.pdf</strong>
                  <span style="display:block; font-size: 10px; color: var(--gris); margin-left: 20px;">
                    248 KB · Listo para adjuntar · Archivo de ejemplo
                  </span>
                </div>
                <button type="button" style="background:none; border:none; color:var(--gris);" onclick="this.parentElement.style.display='none'">✕</button>
              </div>
            </div>

            <div style="border-top: 1px solid var(--borde); padding-top: 20px; margin-top: 20px;">
              <label class="checkbox-privacidad">
                <input type="checkbox" checked required>
                <span>He leído el aviso de privacidad y autorizo el uso de mis datos para evaluar y dar seguimiento a esta solicitud. *</span>
              </label>
              <p style="font-size: 10.5px; color: var(--gris); margin-left: 22px;">
                Tus datos se destinarían exclusivamente al proceso de admisión. No incluyas información clínica sensible.
                Podrías solicitar acceso, rectificación o eliminación en privacidad@savia.example (contacto ilustrativo).
              </p>

              <div class="envio-fila">
                <button type="submit" class="boton">Enviar solicitud ↗</button>
                <span style="font-size: 11px; color: var(--gris);">La solicitud no implica inscripción ni compromiso de pago.</span>
              </div>

              <div id="mensaje-exito" class="mensaje-exito">
                ✓ Solicitud registrada de forma ilustrativa. Nuestro equipo de orientación revisará tus datos y se pondrá en contacto contigo.
              </div>
            </div>
          </form>

          <!-- COLUMNA DERECHA ADMISIONES -->
          <div class="sidebar-cards">
            <div class="card-verde-suave">
              <p class="etiqueta" style="margin-bottom: 6px;">Tu próximo ciclo</p>
              <h3 style="margin-top: 0;">Agosto 2027</h3>

              <p style="margin-bottom: 10px;">
                <strong>Recepción de solicitudes</strong><br>
                1 de marzo–30 de junio de 2027
              </p>
              <p style="margin-bottom: 10px;">
                <strong>Entrevistas de orientación</strong><br>
                5–16 de julio de 2027
              </p>
              <p style="margin-bottom: 12px;">
                <strong>Inicio de clases</strong><br>
                16 de agosto de 2027
              </p>
              <span style="font-size: 9.5px; color: #46574c;">Información ilustrativa · Fechas de una convocatoria de ejemplo.</span>
            </div>

            <div class="card-blanca-borde">
              <h3>Tu inversión académica</h3>
              <p style="font-size: 11.5px; color: var(--gris);">
                Importes en pesos mexicanos (MXN). Mismo esquema para Presencial e Híbrida.
              </p>
              <table class="tabla-costos">
                <tr>
                  <td>Inscripción por semestre</td>
                  <td>$2,000</td>
                </tr>
                <tr>
                  <td>Colegiatura mensual</td>
                  <td>$4,800</td>
                </tr>
                <tr>
                  <td>Mensualidades por semestre</td>
                  <td>5</td>
                </tr>
                <tr class="total">
                  <td>Total por semestre</td>
                  <td>$26,000</td>
                </tr>
              </table>
              <p style="font-size: 9.5px; color: var(--gris);">
                Información ilustrativa · No es una cotización. Materiales y trámites de titulación no incluidos; importes por confirmar.
              </p>
            </div>

            <div class="card-blanca-borde" style="background: var(--verde-suave);">
              <span style="font-size: 18px;">💬</span>
              <h3 style="margin-top: 8px;">No tienes que decidir a solas.</h3>
              <p style="font-size: 12px; color: var(--gris); margin-bottom: 12px;">
                Si aún no cuentas con tu certificado o tienes dudas sobre la modalidad, consulta con orientación antes de preparar tu solicitud.
              </p>
              <strong style="font-size: 12px; display: block;">orientacion@savia.example</strong>
              <span style="font-size: 10.5px; color: var(--gris); display: block; margin-top: 4px;">
                Lunes a viernes · 09:00–18:00 h<br>
                Contacto y horario ilustrativos.
              </span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- UNA SOLICITUD, UN PRIMER ENCUENTRO -->
    <section class="seccion-verde-claro">
      <div class="contenedor">
        <h2 style="margin-bottom: 35px;">Una solicitud, un primer encuentro.</h2>
        <div class="tarjetas-docentes" style="background: transparent;">
          <div>
            <h3 style="font-size: 20px; margin-bottom: 8px;">Revisión documental</h3>
            <p style="font-size: 12.5px; color: #46574c;">
              El equipo revisaría tus datos y te indicaría si falta algún documento.
            </p>
          </div>
          <div>
            <h3 style="font-size: 20px; margin-bottom: 8px;">Conversación de orientación</h3>
            <p style="font-size: 12.5px; color: #46574c;">
              Un espacio para conocer tus motivaciones y resolver tus preguntas sobre la carrera.
            </p>
          </div>
          <div>
            <h3 style="font-size: 20px; margin-bottom: 8px;">Decisión informada</h3>
            <p style="font-size: 12.5px; color: #46574c;">
              Recibirías los siguientes pasos y las condiciones antes de formalizar tu inscripción.
            </p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- =========================================================
       PIE DE PÁGINA COMÚN
       ========================================================= -->
  <footer>
    <div class="contenedor">
      <div class="footer-grid">
        <div>
          <div class="logo">
            <svg class="logo-icono" viewBox="0 0 40 40" fill="none">
              <circle cx="20" cy="20" r="18.5" stroke="#203d2f" stroke-width="1.2"/>
              <path d="M18 19C14.5 19 12 16.5 12 13.5C15.5 13.5 18 15.5 18 19Z" stroke="#203d2f" stroke-width="1.2"/>
              <path d="M21 21C24.5 21 28 18 28 14C24 14 21 16.5 21 21Z" stroke="#203d2f" stroke-width="1.2"/>
            </svg>
            <div class="logo-texto">
              savia
              <small>Psicología y ciencias humanas</small>
            </div>
          </div>
          <p style="margin-top: 16px;">
            Formación en psicología y ciencias humanas para comprender, acompañar y transformar.
          </p>
        </div>

        <div>
          <h4>Explora Savia</h4>
          <a href="#inicio" onclick="mostrarVista('inicio', event)">Inicio</a>
          <a href="#programa" onclick="mostrarVista('programa', event)">Conoce el programa</a>
          <a href="#especialidades" onclick="mostrarVista('especialidades', event)">Especialidades</a>
          <a href="#nosotros" onclick="mostrarVista('nosotros', event)">Nosotros</a>
          <a href="#inscribirme" onclick="mostrarVista('inscribirme', event)">Inscribirme</a>
        </div>

        <div>
          <h4>Orientación para aspirantes</h4>
          <a href="mailto:orientacion@savia.example">orientacion@savia.example</a>
          <p style="margin-top: 8px;">Lunes a viernes<br>09:00–18:00 h</p>
          <p style="font-size: 10px; margin-top: 10px;">
            Información ilustrativa · Correo y horario de ejemplo.
          </p>
        </div>

        <div>
          <h4>Una propuesta conceptual</h4>
          <p>
            Información ilustrativa. Savia es una identidad académica conceptual. Fechas, costos,
            trayectoria y perfiles no corresponden a una institución real.
          </p>
        </div>
      </div>

      <div class="footer-final">
        <span>© 2026 Savia · Psicología y ciencias humanas</span>
        <div class="footer-links-legal">
          <a href="#privacidad" onclick="event.preventDefault()">Privacidad</a>
          <a href="#accesibilidad" onclick="event.preventDefault()">Accesibilidad</a>
        </div>
      </div>
    </div>
  </footer>

  <!-- JAVASCRIPT PARA NAVEGACIÓN ENTRE PÁGINAS Y ACORDEÓN -->
  <script>
    function mostrarVista(nombreVista, evento) {
      if (evento) evento.preventDefault();

      // Ocultar todas las vistas
      document.querySelectorAll('.vista').forEach(v => v.classList.remove('activa'));

      // Mostrar la vista seleccionada
      const vistaActiva = document.getElementById('vista-' + nombreVista);
      if (vistaActiva) vistaActiva.classList.add('activa');

      // Actualizar estado activo en el menú
      document.querySelectorAll('nav a').forEach(link => link.classList.remove('nav-activo'));
      const navActivo = document.getElementById('nav-' + nombreVista);
      if (navActivo && nombreVista !== 'inscribirme') {
        navActivo.classList.add('nav-activo');
      }

      // Subir al inicio de la página
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function toggleSemestre(boton) {
      const item = boton.parentElement;
      const signo = boton.querySelector('.semestre-signo');
      const estaAbierto = item.classList.contains('abierto');

      item.classList.toggle('abierto');
      signo.textContent = estaAbierto ? '+' : '−';
    }

    function actualizarArchivo(input) {
      if (input.files && input.files[0]) {
        const preview = document.getElementById('archivo-preview');
        const nombre = document.getElementById('nombre-archivo');
        nombre.textContent = input.files[0].name;
        preview.style.display = 'flex';
      }
    }

    function enviarSolicitud(evento) {
      evento.preventDefault();
      document.getElementById('mensaje-exito').style.display = 'block';
    }
  </script>

</body>
</html>
