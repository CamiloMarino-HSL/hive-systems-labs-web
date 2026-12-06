# Hive Systems Labs · sitio web

Sitio web de Hive Systems Labs, estudio de ingeniería de IA y software en Barcelona. Bilingüe (español e inglés), estático y sin dependencias.

## Páginas

| Español | English |
| --- | --- |
| `inicio.html` | `index.html` |
| `automatizacion.html` | `workflow-automation.html` |
| `inteligencia-documental.html` | `document-transcription.html` |
| `desarrollo-software.html` | `software-development.html` |
| `analitica-mantenimiento.html` | `maintenance-analytics.html` |
| `herramientas-ia.html` | `ai-coding-assistants.html` |

Cada fila es una pareja de traducción. El selector de idioma de la cabecera lleva de una a otra y conserva la sección y el ejemplo seleccionado.

## Cómo está hecho

No hay paso de compilación ni archivos externos. Cada página lleva dentro su propio CSS, su JavaScript y sus ilustraciones en SVG, así que funciona abierta directamente desde el disco o servida por cualquier alojamiento estático.

Esto tiene una consecuencia al editar:

- El bloque `<style>` es idéntico en las 12 páginas. Un cambio de estilos hay que aplicarlo en todas.
- El bloque `<script>` es idéntico dentro de cada idioma (6 páginas en español, 6 en inglés). Contiene los textos de los cinco ejemplos interactivos.
- Las dos portadas usan los mismos identificadores de sección (`#servicios`, `#estudio`, `#auditoria`, `#metodo`, `#contacto`) para que el cambio de idioma mantenga la posición. Si se renombran, hay que hacerlo en ambas.

## Ver el sitio en local

Abre `inicio.html` (español) o `index.html` (inglés) en el navegador. No hace falta servidor.

## Publicar

Sirve la carpeta tal cual desde cualquier alojamiento estático. Para GitHub Pages: *Settings → Pages → Deploy from a branch → `main` / root*. El archivo `.nojekyll` evita que GitHub procese el contenido.

El formulario de contacto no envía datos a ningún servidor: abre un borrador en la aplicación de correo del visitante.

## Contacto

hello@hivesystemslabs.com

© Hive Systems Labs. Todos los derechos reservados.
