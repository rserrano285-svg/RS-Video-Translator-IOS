# Changelog — RS Video Translator (iOS)

Convención RS Video Translator: cada versión vive en su carpeta (`V1`, `V2`, …) y se registra aquí y en las notas de release de GitHub.

Versión actual: **V8** (2026-12-25).

## Mejora — Subtítulos más anchos (V8)

- La app se publica en la carpeta `V8/`; `V7/` solo redirige para no romper el ícono ya instalado

- Los subtítulos usan hasta el 94 % del ancho, incluidas las áreas laterales en videos verticales
- Las frases largas se muestran por partes de máximo 2 renglones (vista previa, video grabado y `.srt`)

## Mejora — Grabación sin fallos (V7.3)

- Corrección de problemas en la grabación del video final
- Mantiene la compatibilidad con V7.2

## Mejora — Detección de repeticiones en Whisper (V7.2)

- Detecta cuando Whisper repite una frase (ej: "the next day" repetido)
- Vuelve a escuchar tramos problemáticos en partes más cortas
- Bloquea repeticiones si persisten tras re-escucha
- Deja subtítulos vacíos si no se puede transcribir (evita texto repetido)
- Publicada en la carpeta `V7/`

## Mejora — Resiliencia y soporte videos verticales (V7.1)

- Guarda el avance por bloques de 30 segundos: continúa si Safari cierra la página
- Vuelve a escuchar tramos sin subtítulos que tuvieron sonido
- Detecta el idioma del audio antes de transcribir (evita error con Auto-detect)
- Mantiene la pantalla encendida con Wake Lock API
- En videos verticales: los subtítulos usan las áreas laterales negras del video
- Video final horizontal (16:9); opcional marcar "Vertical video" para mantenerlo vertical
- Publicada en la carpeta `V7/`

## Corrección — Cierres de Safari y modelo de voz más ligero (2026-12-05)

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
