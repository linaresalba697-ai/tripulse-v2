# TriPulse · Diario de Triatlón

PWA *local-first* para registrar y analizar entrenamientos de triatlón, fuerza y recuperación por temporadas (2027 en adelante), diseñada con estética rosa/magenta y desplegable en GitHub Pages.

## Características principales

* **Gestión multitemporada:** selector de temporada y botón **+ Año** para crear nuevas campañas.
* **6 disciplinas detalladas:**
  * Natación
  * Bici carretera
  * Rodillo / Indoor
  * Carrera exterior
  * Cinta
  * Fuerza
* **Totales combinados:** agrupación automática de **Bici total** (carretera + rodillo) y **Carrera total** (exterior + cinta).
* **Destacados y filtros:** marca sesiones clave y filtra por disciplina, tipo de sesión, mes, destacados o búsqueda de texto.
* **Gráficas mensuales:** evolución de los 12 meses por sesiones, horas o distancia (km), más reparto por disciplina.
* **Módulo de recuperación:** registro de fisioterapia, movilidad, soltar piernas y contrastes/sauna/hielo.
* **Persistencia local y respaldo:** almacenamiento en `localStorage` (`tripulse_state_v2`) con exportación e importación en JSON.
* **Soporte offline:** Service Worker (`sw.js`) con estrategia *network-first*.

## Estructura del repositorio

* `index.html` — Aplicación completa (estilos, estructura, SVG y lógica JS).
* `sw.js` — Service Worker (`tripulse-v2-clean`) para caché y respaldo sin conexión.
* `README.md` — Documentación del proyecto.

## Despliegue en GitHub Pages

1. Sube `index.html` y `sw.js` a la rama `main` del repositorio.
2. Ve a **Settings → Pages**.
3. En **Source**, selecciona **Deploy from a branch**, elige `main` y `/ (root)`, y guarda.
4. Abre `https://TU_USUARIO.github.io/tripulse-v2/`.

## Respaldo y edición de datos

* Usa **Datos → Exportar JSON** para guardar una copia de seguridad.
* Para eliminar una temporada sin usar consola, edita el JSON en un editor de texto plano (revisando comas y comillas) y vuelve a importarlo desde **Datos → Importar JSON**.
