# Biodegradable
Página 
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BioPlastics Lab</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0; padding: 0;
      background: #f4f9f4;
      color: #333;
    }
    header {
      background: #2e7d32;
      color: white;
      padding: 15px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: space-around;
      background: #81c784;
      padding: 10px;
    }
    nav button {
      background: white;
      border: none;
      padding: 10px;
      border-radius: 8px;
      cursor: pointer;
    }
    section {
      padding: 20px;
      display: none; /* oculto por defecto */
    }
    section.active {
      display: block; /* se muestra la pantalla activa */
    }
    .resultado {
      margin-top: 10px;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <header>
    <h1>🌱 BioPlastics Lab</h1>
  </header>

  <nav>
    <button onclick="mostrar('info')">¿Qué son?</button>
    <button onclick="mostrar('recetas')">Recetas</button>
    <button onclick="mostrar('impacto')">Impacto</button>
    <button onclick="mostrar('bitacora')">Bitácora</button>
  </nav>

  <section id="info" class="active">
    <h2>¿Qué son los bioplásticos?</h2>
    <p>Son materiales creados a partir de recursos renovables como almidón, glicerina o cáscaras de fruta. 
    Se biodegradan más rápido que los plásticos tradicionales.</p>
  </section>

  <section id="recetas">
    <h2>Receta básica</h2>
    <ul>
      <li>2 cucharadas de almidón de maíz</li>
      <li>1 cucharada de glicerina</li>
      <li>1 cucharadita de vinagre</li>
      <li>1 taza de agua</li>
    </ul>
    <p>Mezcla, calienta y vierte en un molde. Deja secar 24h.</p>
  </section>

  <section id="impacto">
    <h2>Calculadora de impacto</h2>
    <label>¿Cuántas botellas de plástico usas al mes?</label><br>
    <input type="number" id="botellas" placeholder="Ej: 10">
    <button onclick="calcular()">Calcular</button>
    <p class="resultado" id="resultado"></p>
  </section>

  <section id="bitacora">
    <h2>Mi bitácora</h2>
    <textarea id="nota" rows="5" cols="30" placeholder="Escribe tu observación..."></textarea><br>
    <button onclick="guardarNota()">Guardar</button>
    <p id="notasGuardadas"></p>
  </section>

  <script>
    // Cambiar entre pantallas
    function mostrar(id) {
      document.querySelectorAll("section").forEach(sec => sec.classList.remove("active"));
      document.getElementById(id).classList.add("active");
    }

    // Calculadora de impacto
    function calcular() {
      let botellas = document.getElementById("botellas").value;
      let total = botellas * 12;
      document.getElementById("resultado").innerText = 
        "Eso equivale a " + total + " botellas al año. Con bioplástico se biodegradarían mucho más rápido 🌍.";
    }

    // Guardar notas en la bitácora
    function guardarNota() {
      let nota = document.getElementById("nota").value;
      document.getElementById("notasGuardadas").innerText = "Tu última nota: " + nota;
      document.getElementById("nota").value = "";
    }
  </script>

</body>
</html>

