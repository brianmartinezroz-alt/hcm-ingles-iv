# App de inglés del Heroico Colegio Militar (Inglés IV) — reglas para Claude

App de repaso para cadetes de 3er año (grupos 301–306) del maestro Brian Martínez, más su juego de clase (Tile Rush, `juego.html`, tinyurl.com/juegoshcm) y los juegos de Vianeey (`escapa48.html`, `carrera48.html`).

## Dónde vive y cómo se publica
- GitHub Pages desde `main`. Sin build: HTML/JS estático; lo que subas a `main` sale en vivo.
- `sw.js` cachea: sube la versión del caché cuando cambies archivos.
- `servidor/*.gs` es Apps Script: se edita aquí, pero Brian lo pega y despliega en script.google.com. Avísale con pasos numerados.
- Voces: workflow "Voces Azure" cuando cambia `voces/frases.json`. Diálogos con voces distintas de hombre y mujer.

## Reglas del curso
- El libro base es NALC 3 (lecciones 1–16 en el ciclo 2026-2027). En la app, desde la parada 9 (1er parcial) el número va uno arriba del libro.
- Instrucciones en español, ejercicios en inglés. Listening siempre de opción múltiple.
- La pantalla del salón es táctil, con Chromium viejo y sin teclado físico: todo debe funcionar solo tocando.
- Los cadetes no usan celular en clase.
- Juegos: opción múltiple, respuestas cortas, una opción-chiste por pregunta, sin nombres propios.
- Datos de cadetes: no subir listas, nombres ni calificaciones a este repo (es público).

## Cómo hablarle a Brian
- Español de México, directo. Pasos numerados y completos. Es docente civil, no militar.
