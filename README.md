
# Orientacion-uvm
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<meta name="theme-color" content="#b5122b">
<title>OrientaUVM | Campus Villahermosa</title>

<style>
:root {
  --red: #d9272e;
  --red-dark: #8d0106;
  --ink: #242326;
  --muted: #686b70;
  --line: #e7e7e9;
  --paper: #f5f5f6;
  --soft: #fff4f4;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  background: var(--paper);
  color: var(--ink);
  font: 16px/1.5 Arial, Helvetica, sans-serif;
}

/* ENCABEZADO */

header {
  background: white;
  border-bottom: 5px solid var(--red);
  padding: 15px max(18px, calc((100vw - 1120px)/2));
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  box-shadow: 0 3px 14px #0000000b;
}

.brand {
  display: flex;
  align-items: center;
  gap: 17px;
}

.brand img {
  width: 130px;
  max-height: 48px;
  object-fit: contain;
}

.brand-divider {
  height: 40px;
  width: 1px;
  background: #dedee1;
}

.brand-name {
  font-size: 1.1rem;
  font-weight: 800;
  color: var(--red-dark);
}

.brand-name small {
  display: block;
  font-size: .72rem;
  color: #5e6064;
  text-transform: uppercase;
}

.campus {
  font-size: .88rem;
  font-weight: 700;
  color: #555;
  text-align: right;
}

/* CONTENIDO */

main {
  max-width: 1120px;
  margin: 30px auto;
  padding: 0 18px;
}

.intro {
  margin-bottom: 22px;
  border-left: 5px solid var(--red);
  padding: 3px 0 3px 16px;
}

.intro h1 {
  font-size: clamp(1.55rem, 4vw, 2.25rem);
  margin: 0 0 5px;
}

.intro p {
  color: var(--muted);
  margin: 0;
}

.eyebrow {
  font-size: .74rem;
  text-transform: uppercase;
  color: var(--red);
  font-weight: 800;
  margin-bottom: 5px;
}

/* DISTRIBUCIÓN */

.layout {
  display: grid;
  grid-template-columns: minmax(0, 1.7fr) minmax(270px, .8fr);
  gap: 20px;
  align-items: start;
}

.panel {
  background: white;
  border: 1px solid var(--line);
  border-radius: 13px;
  box-shadow: 0 5px 22px #2222220b;
  overflow: hidden;
}

.panel-head {
  padding: 16px 19px;
  border-bottom: 1px solid var(--line);
  display: flex;
  align-items: center;
  gap: 10px;
}

.panel-head:before {
  content: "";
  height: 21px;
  width: 4px;
  border-radius: 4px;
  background: var(--red);
}

.panel-head h2 {
  font-size: 1rem;
  margin: 0;
}

/* MAPA */

.map-wrap {
  position: relative;
  padding: 12px;
  background: white;
  overflow: hidden;
}

.map-stage {
  position: relative;
  width: 100%;
  line-height: 0;
}

.map-stage img {
  display: block;
  width: 100%;
  height: auto;
}

.hotspot {
  position: absolute;
  transform: translate(-50%, -50%);
  width: clamp(27px, 4.2vw, 36px);
  height: clamp(27px, 4.2vw, 36px);
  border: 2px solid white;
  border-radius: 50%;
  background: var(--red);
  color: white;
  font-weight: 800;
  font-size: 14px;
  cursor: pointer;
  display: grid;
  place-items: center;
  padding: 0;
  box-shadow: 0 2px 7px #0006;
}

.hotspot:hover,
.hotspot:focus-visible,
.hotspot.active {
  background: var(--red-dark);
  outline: 3px solid #f2b9bb;
  outline-offset: 2px;
  z-index: 2;
  transform: translate(-50%, -50%) scale(1.08);
}

.map-hint {
  padding: 0 17px 15px;
  color: var(--muted);
  font-size: .82rem;
}

/* INFORMACIÓN DE UBICACIONES */

.side {
  padding: 18px;
}

.side h2 {
  font-size: 1.05rem;
  margin: 0 0 8px;
}

.detail {
  background: var(--soft);
  border: 1px solid #f3d6d7;
  border-left: 4px solid var(--red);
  border-radius: 10px;
  padding: 15px;
  margin: 12px 0 18px;
  min-height: 112px;
}

.detail .letter {
  font-size: .75rem;
  color: var(--red-dark);
  font-weight: 800;
  text-transform: uppercase;
}

.detail h3 {
  margin: 4px 0;
  font-size: 1.25rem;
}

.detail p {
  margin: 0;
  color: var(--muted);
  font-size: .9rem;
}

/* LISTA */

.list {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}

.place {
  border: 1px solid var(--line);
  border-radius: 9px;
  background: white;
  padding: 9px 10px;
  text-align: left;
  cursor: pointer;
  color: var(--ink);
  font: inherit;
  font-size: .86rem;
}

.place b {
  color: var(--red);
  margin-right: 6px;
}

.place:hover,
.place.active {
  border-color: var(--red);
  background: var(--soft);
}

.legend {
  font-size: .8rem;
  color: var(--muted);
  margin-top: 15px;
  padding-top: 13px;
  border-top: 1px solid var(--line);
}

/* PIE DE PÁGINA */

footer {
  background: #252326;
  color: white;
  text-align: center;
  font-size: .8rem;
  padding: 22px 16px;
  margin-top: 32px;
}

footer strong {
  color: #ff777b;
}

footer small {
  display: block;
  color: #c9c9cc;
  margin-top: 4px;
}

/* VERSIÓN CELULAR */

@media(max-width:760px) {
  header {
    padding: 13px 16px;
  }

  .brand img {
    width: 105px;
  }

  main {
    margin: 22px auto;
  }

  .layout {
    grid-template-columns: 1fr;
  }

  .map-wrap {
    padding: 6px;
  }

  .hotspot {
    width: 29px;
    height: 29px;
    font-size: 12px;
  }
}

@media(max-width:390px) {
  .brand {
    gap: 10px;
  }

  .brand img {
    width: 88px;
  }

  .campus {
    max-width: 100px;
  }
}
</style>
</head>

<body>

<header>
  <div class="brand">

    <img
      src="https://upload.wikimedia.org/wikipedia/commons/f/f3/Logo_UVM_Rojo.svg"
      alt="Logotipo UVM"
    >

    <span class="brand-divider"></span>

    <div class="brand-name">
      OrientaUVM
      <small>Guía del campus</small>
    </div>

  </div>

  <div class="campus">
    CAMPUS<br>
    VILLAHERMOSA
  </div>
</header>

<main>

<section class="intro">

  <div class="eyebrow">
    Universidad del Valle de México
  </div>

  <h1>Encuentra tu destino</h1>

  <p>
    Consulta el croquis del campus y selecciona
    un edificio o servicio para conocer su ubicación.
  </p>

</section>

<div class="layout">

  <!-- MAPA -->

  <section class="panel">

    <div class="panel-head">
      <h2>Mapa del campus</h2>
    </div>

    <div class="map-wrap">

      <div class="map-stage" id="map">

        <img
          src="croquis.webp"
          alt="Croquis de UVM Campus Villahermosa"
        >

      </div>

    </div>

    <div class="map-hint">
      Toca una letra del mapa para consultar el lugar.
      Puedes ampliar la imagen con los controles de tu dispositivo.
    </div>

  </section>

  <!-- INFORMACIÓN -->

  <aside class="panel side">

    <h2>Ubicaciones</h2>

    <div class="detail" aria-live="polite">

      <div class="letter" id="letter">
        Selecciona una ubicación
      </div>

      <h3 id="placeName">
        ¿A dónde necesitas ir?
      </h3>

      <p id="placeDesc">
        Elige una letra del mapa o de esta lista.
      </p>

    </div>

    <div class="list" id="places"></div>

    <div class="legend">
      Las letras B, C, D, F, I, J, K, L y N
      corresponden a edificios de salones.
    </div>

  </aside>

</div>
</main>

<footer>

  <strong>OrientaUVM</strong>
  · Herramienta de orientación
  · UVM Campus Villahermosa

  <small>
    Proyecto académico de orientación universitaria.
  </small>

</footer>

<script>

// INFORMACIÓN DE LOS EDIFICIOS

const places = [

  ['A', 'CAE', 'Centro de Atención al Estudiante'],
  ['B', 'Edificio de salones', ''],
  ['C', 'Edificio de salones', ''],
  ['D', 'Edificio de salones', ''],
  ['E', 'Área de comida', ''],
  ['F', 'Edificio de salones', ''],
  ['G', 'Biblioteca', ''],
  ['H', 'Auditorio', ''],
  ['I', 'Edificio de salones', ''],
  ['J', 'Edificio de salones', ''],
  ['K', 'Edificio de salones', ''],
  ['L', 'Edificio de salones', ''],
  ['M', 'Gimnasio', ''],
  ['N', 'Edificio de salones', '']

];

// POSICIONES DE LOS BOTONES EN EL CROQUIS

const coords = {

  A: [24, 79],
  B: [15.2, 73.5],
  C: [7.2, 71.6],
  D: [11.8, 43.6],
  E: [21.4, 43.6],
  F: [31.9, 43.6],
  G: [43.9, 58.1],
  H: [55.5, 57.5],
  I: [62.7, 58.6],
  J: [73.4, 67.5],
  K: [73.2, 47.4],
  L: [74.5, 36.7],
  M: [58.1, 45],
  N: [55.8, 30.1]

};

const map = document.getElementById('map');
const list = document.getElementById('places');

// MOSTRAR INFORMACIÓN AL SELECCIONAR

function select(code) {

  const p = places.find(x => x[0] === code);

  document.getElementById('letter').textContent =
    'Ubicación ' + p[0];

  document.getElementById('placeName').textContent =
    p[1];

  document.getElementById('placeDesc').textContent =
    p[2] || 'Identifica este edificio en el croquis del campus.';

  document.querySelectorAll('.hotspot, .place')
    .forEach(el => {
      el.classList.toggle(
        'active',
        el.dataset.code === code
      );
    });

}

// CREAR BOTONES INTERACTIVOS

places.forEach(p => {

  const [x, y] = coords[p[0]];

  // BOTÓN SOBRE EL MAPA

  const b = document.createElement('button');

  b.className = 'hotspot';
  b.textContent = p[0];

  b.style.left = x + '%';
  b.style.top = y + '%';

  b.dataset.code = p[0];

  b.setAttribute(
    'aria-label',
    p[0] + ': ' + p[1]
  );

  b.addEventListener('click', () => select(p[0]));

  map.appendChild(b);

  // BOTÓN DE LA LISTA

  const item = document.createElement('button');

  item.className = 'place';
  item.dataset.code = p[0];

  item.innerHTML = '<b>' + p[0] + '</b>' + p[1];

  item.addEventListener(
    'click',
    () => select(p[0])
  );

  list.appendChild(item);

});

</script>

</body>
</html>
