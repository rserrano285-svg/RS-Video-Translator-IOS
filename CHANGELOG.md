# Changelog — RS Video Translator (iOS)

Convención RS Video Translator: cada versión vive en su carpeta (`V1`, `V2`, …) y se registra aquí y en las notas de release de GitHub.

Versión actual: **V7** (2026-12-05).

## Corrección — Cierres de Safari y modelo de voz más ligero (2026-12-05)

- El vídeo se guarda ahora en IndexedDB **antes** de empezar la transcripción (`await guardarVideo`), para que no se pierda si Safari cierra la página por falta de memoria.
- La recuperación automática funciona también con **Google Translate** (antes solo reintentaba con Opus-MT, aunque el aviso decía «Trying again by itself» para todos).
- Nueva opción **Speech model**: permite elegir Whisper `tiny` (menos memoria) además de `base`, para vídeos largos en iPhone.
- Publicada en la carpeta `V7/`; las versiones anteriores redirigen a ella.

## Mejora — Renombrado a RS Video Translator (2026-12-02)

- La PWA se llama ahora **RS Video Translator iOS** en título, cabecera, pie, manifiestos y documentación; el icono usa la marca corta **RS-VT**.
- Se mantienen las claves internas (`lingua-paso`, `lingua-intentos`, base de datos `lingua`) para no perder la recuperación tras un cierre inesperado.
- El repositorio de GitHub se llama ahora `RS-Video-Translator-IOS` y la URL de despliegue es `https://rserrano285-svg.github.io/RS-Video-Translator-IOS/`.

## Corrección — Cuelgue al cargar videos (2026-12-02)

- El motor de Transformers.js ya no se importa con `await` al abrir la página: se carga al pulsar *Translate*, con timeout de 20 s y aviso si falla. La selección del vídeo responde al instante.
- El vídeo se guarda en IndexedDB en segundo plano; el texto «Extracting audio…» se pinta antes de decodificar y la duración se consulta en paralelo (timeout reducido a 2 s).
- Se cede el hilo entre ventanas de transcripción para que la barra y la interfaz sigan respondiendo.
- *Copy text* tiene fallback para Safari cuando la Clipboard API es denegada.

## Corrección — Google Translate 429 (2026-11-29)

- Se dejan de enviar 8 peticiones en paralelo: ahora es una por vez con pausa de 180 ms.
- Reintentos con espera exponencial ante 429/5xx y caché por texto e idiomas durante la sesión.

## Mejora — Nombre incremental al guardar (2026-11-28)

- Al descargar subtítulos o el video se sugiere el nombre con número: `subtitles1.srt`, `video-with-subtitles1.mp4`, etc.

## V3

- Versión publicada en https://rserrano285-svg.github.io/RS-Video-Translator-IOS/V3/
- Se eliminan las etiquetas de versión del nombre visible de la app; las versiones se documentan aquí y en las notas de release.

## V2

- Google Translate como motor predeterminado (Opus-MT sigue disponible como opción).
- Se quita el bucle de reintento que bloqueaba la traducción en Safari.
- 13 idiomas, transcripción con Whisper en el navegador y subtítulos editables.

## V1

- Primera PWA para iPhone: transcribe video, traduce subtítulos y graba un video nuevo con los subtítulos insertados.
