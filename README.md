<p align="center">
  <img src="./assets/hero.svg" alt="Pablo González, estudiante de Ingeniería Informática. Software, datos e inteligencia artificial." width="100%" />
</p>

<p align="center">
  <a href="#proyectos">Proyectos</a> &nbsp;·&nbsp;
  <a href="#en-pocas-palabras">Sobre mí</a> &nbsp;·&nbsp;
  <a href="#herramientas">Tecnologías</a>
</p>

## En pocas palabras

Soy estudiante de **Ingeniería Informática**. Me gusta construir aplicaciones que resuelvan problemas concretos, con atención a los datos, la experiencia de uso y la trazabilidad. Aquí comparto lo que voy creando y aprendiendo.

## Proyectos

<a href="https://github.com/PabloFernando26/nexo-bodega">
  <img src="./assets/nexo.svg" alt="Abrir Nexo Bodega: inventario con roles, escaneo, trazabilidad y KPI" width="100%" />
</a>

Sistema de gestión de bodega con productos, ubicaciones, entradas y salidas. Permite registrar cantidades tras escanear un código de barras y consultar quién realizó cada movimiento. Incluye paneles KPI y pruebas automatizadas.

[Ver repositorio](https://github.com/PabloFernando26/nexo-bodega) · [Leer documentación](https://github.com/PabloFernando26/nexo-bodega#readme) · ![Pruebas de Nexo Bodega](https://github.com/PabloFernando26/nexo-bodega/actions/workflows/ci.yml/badge.svg)

<details>
  <summary><strong>Explorar funciones de Nexo Bodega</strong></summary>

  - Roles de administrador, jefe de bodega y trabajador.
  - Registro de entradas, salidas y ajustes con historial de movimientos.
  - Identificación de productos por código de barras.
  - Trazabilidad por usuario, producto, fecha y tipo de operación.
  - Indicadores de inventario y alertas para apoyar decisiones.

  **Tecnologías:** JavaScript, Node.js y SQLite.
</details>

<br />

<a href="https://github.com/PabloFernando26/faro-ppu">
  <img src="./assets/faro.svg" alt="Abrir Faro PPU: diseño de vigilancia vehicular con patentes chilenas, privacidad y revisión humana" width="100%" />
</a>

Diseño de un sistema de vigilancia vehicular y lectura de patentes chilenas para accesos privados. Incluye investigación, requisitos, arquitectura, seguridad, privacidad, contrato API, esquema de datos y una demo interactiva con datos sintéticos. **Aún no conecta cámaras ni ejecuta OCR real.**

[Ver repositorio](https://github.com/PabloFernando26/faro-ppu) · [Abrir demo](https://pablofernando26.github.io/faro-ppu/) · [Ver arquitectura](https://github.com/PabloFernando26/faro-ppu/blob/main/docs/02-arquitectura.md)

<details>
  <summary><strong>Explorar el diseño de Faro PPU</strong></summary>

  - Compatibilidad prevista mediante ONVIF/RTSP y adaptadores verificados por equipo.
  - Revisión humana de lecturas dudosas y trazabilidad de consultas y decisiones.
  - Indicadores de calidad por cámara, precisión y salud operativa.
  - Controles propuestos con referencias ISO/IEC y OWASP, sin afirmar certificación.

  **Tecnologías del prototipo:** HTML, CSS y JavaScript. **Diseño de datos:** PostgreSQL y OpenAPI.
</details>

<br />

<a href="https://github.com/PabloFernando26/brujula-academica">
  <img src="./assets/brujula.svg" alt="Abrir Brújula Académica: agenda web con horarios, entregas y plan de estudio explicable" width="100%" />
</a>

Agenda académica local para organizar cursos, detectar choques de clases y planificar bloques de estudio según fechas límite y disponibilidad. Incluye respaldos JSON, exportación de calendario y uso sin conexión tras la primera carga.

[Ver repositorio](https://github.com/PabloFernando26/brujula-academica) · [Abrir aplicación](https://pablofernando26.github.io/brujula-academica/) · ![Pruebas de Brújula Académica](https://github.com/PabloFernando26/brujula-academica/actions/workflows/ci.yml/badge.svg)

<details>
  <summary><strong>Explorar Brújula Académica</strong></summary>

  - Cursos, clases semanales y alertas de superposición.
  - Entregas con prioridad, fechas límite y estimación de estudio.
  - Planificador determinista que explica qué trabajo no cabe antes de la fecha.
  - Datos locales, respaldo JSON validado y calendario ICS.

  **Tecnologías:** HTML, CSS y JavaScript; PWA, GitHub Actions y pruebas unitarias sin dependencias.
</details>

<br />

<a href="https://github.com/PabloFernando26/Algoritmos">
  <img src="./assets/algoritmos.svg" alt="Abrir Algoritmos: dashboard de nueve escenarios con datos sintéticos" width="100%" />
</a>

Dashboard de escritorio para generar datos sintéticos, explorar nueve escenarios de análisis y visualizar sus resultados. Permite exportar los datos a CSV. Es una demostración educativa con reglas simuladas.

[Ver repositorio](https://github.com/PabloFernando26/Algoritmos) · [Cómo ejecutarlo](https://github.com/PabloFernando26/Algoritmos#ejecutar)

<details>
  <summary><strong>Explorar escenarios de Algoritmos</strong></summary>

  Incluye ejemplos de ventas, salud, marketing, crédito, recursos humanos, fraude, spam, calidad y tráfico. Los resultados son simulaciones para aprender sobre interfaces y visualización; no son modelos validados para decisiones reales.

  **Tecnologías:** Python, CustomTkinter, Pandas, NumPy y Matplotlib.
</details>

<br />

<a href="https://github.com/PabloFernando26/FrutIA">
  <img src="./assets/frutia.svg" alt="Abrir FrutIA: reconocimiento de alimentos en fotos y cámara web" width="100%" />
</a>

Aplicación de escritorio que detecta frutas y otros alimentos en imágenes y video de cámara web. El repositorio incluye una variante con un modelo entrenado y otra con YOLO-World.

[Ver repositorio](https://github.com/PabloFernando26/FrutIA) · [Cómo ejecutarlo](https://github.com/PabloFernando26/FrutIA#ejecutar)

<details>
  <summary><strong>Explorar las dos variantes de FrutIA</strong></summary>

  - `main.py` utiliza el modelo `best.pt`.
  - `frutiApp.py` utiliza `yolov8s-worldv2.pt` y permite ajustar la confianza de detección.

  **Tecnologías:** Python, CustomTkinter, OpenCV, Pillow y Ultralytics YOLO.
</details>

## Herramientas

| Área | Herramientas que uso en estos proyectos |
| --- | --- |
| Aplicaciones y datos | JavaScript, Node.js, SQLite |
| Análisis y visualización | Python, Pandas, NumPy, Matplotlib |
| Visión por computador | OpenCV, Pillow, Ultralytics YOLO |
| Prácticas de desarrollo | Git, GitHub Actions, pruebas automatizadas |

<p align="center">
  <sub>Gracias por visitar mi perfil. Si quieres empezar por un proyecto, explora <a href="https://github.com/PabloFernando26/nexo-bodega">Nexo Bodega</a>.</sub>
</p>
