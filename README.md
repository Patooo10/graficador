<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gráfica de Funciones f(x) y g(x)</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
  body {
    font-family: "Poppins", sans-serif;
    background: #f2f5fa;
    color: #333;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 30px;
  }
  h1 {
    color: #004aad;
  }
  canvas {
    max-width: 750px;
    background: #fff;
    border-radius: 12px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    margin-top: 25px;
  }
  .btns {
    margin-top: 20px;
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
  }
  button {
    padding: 8px 14px;
    border: none;
    background: #004aad;
    color: white;
    border-radius: 8px;
    cursor: pointer;
    transition: 0.3s;
  }
  button:hover {
    background: #0075ff;
  }
</style>
</head>
<body>
  <h1>Gráficas de f(x) y g(x)</h1>
  <p><strong>f(x) = x³ - 1; x ∈ [2,5]</strong><br>
  <strong>g(x) = x² + x + 1; x ∈ [1,4]</strong></p>

  <div class="btns">
    <button onclick="graficar('f')">Gráfica f(x)</button>
    <button onclick="graficar('g')">Gráfica g(x)</button>
    <button onclick="graficar('suma')">f(x) + g(x)</button>
    <button onclick="graficar('resta')">f(x) - g(x)</button>
    <button onclick="graficar('multi')">f(x) × g(x)</button>
    <button onclick="graficar('div')">f(x) ÷ g(x)</button>
  </div>

  <canvas id="grafica" width="800" height="400"></canvas>

  <script>
    const ctx = document.getElementById("grafica").getContext("2d");
    let chart;

    // Funciones definidas
    function f(x){ return Math.pow(x,3) - 1; }
    function g(x){ return Math.pow(x,2) + x + 1; }

    function generarDatos(func, xMin, xMax, paso = 0.1){
      const puntos = [];
      for(let x = xMin; x <= xMax; x += paso){
        puntos.push({x: x, y: func(x)});
      }
      return puntos;
    }

    function graficar(tipo){
      let datos = [];
      let etiqueta = "";
      let color = "";

      const datosF = generarDatos(f, 2, 5);
      const datosG = generarDatos(g, 1, 4);

      switch(tipo){
        case "f":
          datos = datosF;
          etiqueta = "f(x) = x³ - 1";
          color = "#ff6b6b";
          break;
        case "g":
          datos = datosG;
          etiqueta = "g(x) = x² + x + 1";
          color = "#4ecdc4";
          break;
        case "suma":
          datos = combinarOperaciones((x)=>f(x)+g(x), 2, 4);
          etiqueta = "f(x) + g(x)";
          color = "#f7b731";
          break;
        case "resta":
          datos = combinarOperaciones((x)=>f(x)-g(x), 2, 4);
          etiqueta = "f(x) - g(x)";
          color = "#778beb";
          break;
        case "multi":
          datos = combinarOperaciones((x)=>f(x)*g(x), 2, 4);
          etiqueta = "f(x) × g(x)";
          color = "#ff9ff3";
          break;
        case "div":
          datos = combinarOperaciones((x)=>f(x)/g(x), 2, 4);
          etiqueta = "f(x) ÷ g(x)";
          color = "#32ff7e";
          break;
      }

      if(chart){ chart.destroy(); }

      chart = new Chart(ctx, {
        type: "line",
        data: {
          datasets: [{
            label: etiqueta,
            data: datos,
            borderColor: color,
            borderWidth: 2,
            fill: false,
            tension: 0.2,
            pointRadius: 0
          }]
        },
        options: {
          responsive: true,
          scales: {
            x: {
              type: "linear",
              position: "bottom",
              title: { display: true, text: "x" }
            },
            y: {
              title: { display: true, text: "y" }
            }
          }
        }
      });
    }

    function combinarOperaciones(operacion, min, max){
      const puntos = [];
      for(let x=min; x<=max; x+=0.1){
        puntos.push({x: x, y: operacion(x)});
      }
      return puntos;
    }
  </script>
</body>
</html>
