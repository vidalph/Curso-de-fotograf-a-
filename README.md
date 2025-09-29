```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Entorno de Aprendizaje: Fotografía Boudoir</title>
  <style>
    /* Reset y base */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    :root {
      --color-bg: #f9f7f3;
      --color-text: #333;
      --color-primary: #5a5a5a;
      --color-accent: #8c7b6b;
      --color-border: #e0dcd5;
      --color-card-bg: #fff;
      --spacing-xs: 0.5rem;
      --spacing-sm: 1rem;
      --spacing-md: 1.5rem;
      --spacing-lg: 2rem;
      --font-main: 'Segoe UI', system-ui, sans-serif;
    }

    body {
      background-color: var(--color-bg);
      color: var(--color-text);
      font-family: var(--font-main);
      line-height: 1.6;
      padding: var(--spacing-sm);
    }

    /* Encabezado */
    header {
      text-align: center;
      margin-bottom: var(--spacing-lg);
      padding: var(--spacing-md) 0;
    }

    h1 {
      font-size: 1.8rem;
      font-weight: 600;
      color: var(--color-primary);
      margin-bottom: var(--spacing-xs);
    }

    .subtitle {
      font-size: 1rem;
      color: var(--color-accent);
    }

    /* Contenedor principal */
    .container {
      max-width: 1000px;
      margin: 0 auto;
    }

    /* Tarjetas de recursos */
    .resources {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: var(--spacing-md);
    }

    .card {
      background: var(--color-card-bg);
      border: 1px solid var(--color-border);
      border-radius: 8px;
      padding: var(--spacing-md);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .card:hover {
      transform: translateY(-3px);
      box-shadow: 0 4px 12px rgba(0,0,0,0.06);
    }

    .card h2 {
      font-size: 1.25rem;
      margin-bottom: var(--spacing-sm);
      color: var(--color-primary);
    }

    .card p {
      font-size: 0.95rem;
      margin-bottom: var(--spacing-sm);
      color: #555;
    }

    .card a {
      display: inline-block;
      background-color: var(--color-accent);
      color: white;
      text-decoration: none;
      padding: 0.5rem 1rem;
      border-radius: 4px;
      font-weight: 500;
      font-size: 0.95rem;
    }

    .card a:hover {
      opacity: 0.9;
    }

    /* Accesibilidad y enfoque */
    a:focus,
    button:focus {
      outline: 2px solid var(--color-accent);
      outline-offset: 2px;
    }

    /* Responsive */
    @media (max-width: 600px) {
      body {
        padding: var(--spacing-xs);
      }

      h1 {
        font-size: 1.5rem;
      }

      .resources {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Curso: El Arte de la Fotografía Boudoir</h1>
      <p class="subtitle">Por Carlos Candia — Entorno de aprendizaje intuitivo y minimalista</p>
    </header>

    <main class="resources">
      <!-- Lectura principal -->
      <div class="card">
        <h2>Lectura Fundamental</h2>
        <p>Explora los orígenes históricos, principios estéticos y diferencias entre sensualidad y erotismo en la fotografía boudoir.</p>
        <a href="#" aria-label="Leer el PDF del curso">Acceder al PDF</a>
      </div>

      <!-- Videos -->
      <div class="card">
        <h2>Videos Explicativos</h2>
        <p>Clases en video sobre composición visual, iluminación natural y dirección de modelos en sesiones boudoir.</p>
        <a href="#" aria-label="Ver videos del curso">Ver videos</a>
      </div>

      <!-- Ejercicios prácticos -->
      <div class="card">
        <h2>Ejercicios Prácticos</h2>
        <p>Guías paso a paso para planificar tu propia sesión boudoir, con ejemplos de poses, ambientación y moodboards.</p>
        <a href="#" aria-label="Descargar ejercicios">Hacer ejercicios</a>
      </div>

      <!-- Composición visual -->
      <div class="card">
        <h2>Composición y Estética</h2>
        <p>Aprende sobre la regla de los tercios, espiral de Fibonacci y cómo usar formas suaves para transmitir sensualidad.</p>
        <a href="#" aria-label="Estudiar composición visual">Ver guía</a>
      </div>

      <!-- Iluminación -->
      <div class="card">
        <h2>Iluminación en Boudoir</h2>
        <p>Técnicas con luz natural, ventanas, reflectores y flashes suaves para crear atmósferas íntimas y cálidas.</p>
        <a href="#" aria-label="Aprender sobre iluminación">Explorar iluminación</a>
      </div>

      <!-- Galería de ejemplos -->
      <div class="card">
        <h2>Galería de Referencia</h2>
        <p>Análisis visual de fotografías boudoir clásicas y contemporáneas que cumplen con los principios del estilo.</p>
        <a href="#" aria-label="Ver galería de ejemplos">Ver ejemplos</a>
      </div>
    </main>
  </div>
</body>
</html>
```# Curso-de-fotograf-a-
