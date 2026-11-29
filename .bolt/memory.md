# Project memory

## Product intent & audience

- Sitio React + Vite que presenta contenido en video (intro + "Transformación Digital").
- Contexto profesional/corporativo; la comunicación con el usuario es en español.

## Brand personality & voice

- Tono profesional, orientado a negocio/tecnología ("Transformación Digital").
- Respuestas y comentarios técnicos dirigidos al usuario en español.

## Visual design & UX direction

- Secciones basadas en reproducción de video dentro del preview del navegador.
- El video debe reproducirse sin fricción: formatos compatibles y streaming optimizado.

## Decisions, constraints & rationale

- Framework: **Vite + React**.
- Videos deben codificarse en **H.264/AAC** con `faststart` (`moov` al inicio) para compatibilidad universal en navegadores y inicio rápido de reproducción.
- **Evitar HEVC/H.265**: la mayoría de los navegadores no lo soportan.
- `Intro.mp4` original estaba en HEVC y truncado; re-codificado a H.264 (~1.6 MB).
- Video de "Transformación Digital" tenía H.264 pero datos corruptos y sin optimización web; re-codificado (~2.7 MB).
- El build del proyecto pasa correctamente.

## Open questions & assumptions

- Se asume que el sitio es principalmente una presentación audiovisual; no se conoce el resto del contenido.
- Desconocido: comportamiento exacto del reproductor (autoplay, controles, muted, loop, poster).
- Desconocido: estructura completa del componente de video y cómo se referencia cada archivo.
- Desconocido: si habrá más videos agregados en el futuro.