# RS Video Translator (iOS)

**RS Video Translator iOS** es una PWA para iPhone (Safari) que transcribe un video con Whisper, traduce los subtítulos y graba un video nuevo con los subtítulos puestos. Todo en el teléfono: no usa servidor ni laptop.

La app usa **Google Translate** como motor predeterminado (Opus-MT sigue disponible como opción), evita los 429 de Google y carga el motor de voz solo cuando pulsas *Translate* para que la página no se quede colgada al elegir un vídeo.

## Idiomas y motores

- 13 idiomas: inglés, español, francés, alemán, italiano, portugués, ruso, chino, japonés, árabe, hindi, neerlandés y sueco.
- **Google Translate** (predeterminado): necesita internet, no descarga modelos de traducción; solo se envía el texto de los subtítulos.
- **Opus-MT** (opcional): traduce en el dispositivo, descarga modelos la primera vez.
- Transcripción: Whisper en el navegador (descarga el modelo la primera vez). Puedes elegir `whisper-base` (equilibrado) o `whisper-tiny` (más ligero, recomendado en iPhone con vídeos largos).

## Subtítulos

Tamaño, altura, color de texto, color y opacidad del fondo. Se puede descargar el `.srt`, copiar todo el texto traducido al portapapeles y grabar el video con subtítulos; en iPhone se guarda desde *Compartir → Guardar en Archivos / Fotos*.

## Versión y acceso

Versión actual: **V7.3** (2026-12-24). Ver [CHANGELOG.md](CHANGELOG.md) y las notas de la versión en el repositorio — https://rserrano285-svg.github.io/RS-Video-Translator-IOS/V7/

La URL raíz redirige a `V7/`, la única versión publicada. Convención RS Video Translator: cada versión vive en su carpeta (`V1`, `V2`, ..., `V7`); al publicar una nueva se retiran las carpetas anteriores.

Para instalarla: abre la URL en Safari → *Compartir → Agregar a pantalla de inicio*.

## Límites conocidos

- Videos cortos (hasta ~8 min); Safari en iPhone tiene poca memoria.
- La primera vez descarga modelos de Whisper (decenas de MB).
- iOS no permite guardar silenciosamente: se usa el menú Compartir.

## Apoyo

Gratuita y de código abierto. [PayPal (rene285serrano)](https://paypal.me/rene285serrano).
