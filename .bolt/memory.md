# Project memory

## Product intent & audience

- Web app presenting "Transformación Digital SRP UNR" — likely an educational/informative site about a digital transformation initiative at Universidad Nacional de Rosario.
- Content delivered in Spanish; UI text and media are Spanish-language.
- Structured as a tabbed interface; at least one tab is "2. Video Explicativo & Arquitectura", implying numbered sections with explanatory media.

## Brand personality & voice

- Spanish-language communication throughout (both UI and assistant–user interaction).
- User prefers direct, concise responses; doesn't want generated placeholder content substituted for real assets.

## Visual design & UX direction

- Vite + React framework.
- Tab-based navigation pattern for organizing content sections.
- Video content embedded within tabs; requires progressive streaming (faststart/moov atom at file start) for smooth browser playback.
- Media files should be validated (complete, decodable) and optimized before deployment.

## Decisions, constraints & rationale

- Videos must be re-packaged with `faststart` (moov atom moved to file start) to enable progressive streaming in browsers.
- Corrupted or incomplete media files are replaced rather than patched.
- Build verification is performed after asset/component changes.
- User explicitly rejects generated content as substitutes for original assets — only real supplied files should be used.

## Open questions & assumptions

- Full list of tabs/sections beyond "2. Video Explicativo & Arquitectura" is unknown.
- Overall design system (colors, typography, layout details) not yet inferred — needs more turns.
- Hosting/deployment target unspecified.
- Whether other media types (images, audio) are used alongside video is unknown.