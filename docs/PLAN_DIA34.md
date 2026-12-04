# Día 34 — Cambio al repo nuevo, revisión de Play/Crashlytics y rendimiento medible

Viene de [PLAN_DIA33_COMPLETADO](PLAN_DIA33_COMPLETADO.md). Estado al empezar: historial reescrito y
publicado en un repo de GitHub recreado (sin letras ni `google-services.json`). El repo de trabajo
sigue en `~/AndroidStudioProjects/GuitarSongsbook-filtered`, con commits locales sin push
(`0cf41f0` y el cierre del día 33). 231 tests en verde.

## Fase 0 — Arranque

| # | Tarea | Criterio de hecho |
|---|---|---|
| 0.1 | **Luis:** cambiar de carpeta: `GuitarSongsbook` → `GuitarSongsbook-OLD`; `GuitarSongsbook-filtered` → `GuitarSongsbook`. Reabrir Android Studio y Claude Code | `git log -1` en `~/AndroidStudioProjects/GuitarSongsbook` muestra el cierre del día 33; `git remote -v` apunta a GitHub |
| 0.2 | Build debug e instalación en el A50 desde el repo nuevo | La app abre y el banner carga |
| 0.3 | Push de los commits pendientes (solo cuando Luis lo pida) | `origin/main` = `main` |
| 0.4 | Play Console: ¿la 1.4.6 pasó la revisión? ¿Testers inscritos y días (12 × 14)? | Anotado en `STATUS.md` |
| 0.5 | Crashlytics: que no vuelva "Window couldn't find content container view" en la 1.4.6; fallos o ANR nuevos | Anotado aquí |
| 0.6 | **Luis:** Google Cloud Console → Credenciales: la API key de Firebase restringida a apps Android (`com.guitarapp.songsbook` + SHA-1) y solo a las APIs de Firebase | Anotado en `STATUS.md` (fila de la API key) |
| 0.7 | Cuando el repo nuevo lleve unos días sin problemas: decidir si borrar `GuitarSongsbook-OLD`. El respaldo `~/Backups/guitar-songsbook-pre-filter-2026-11-28.git` se conserva fuera de GitHub | Decisión de Luis anotada |

## Fase 1 — Rendimiento medible (arrastrado del día 33)

| # | Tarea | Criterio |
|---|---|---|
| 1.1 | Módulo Macrobenchmark: arranque en frío y home → Todas las canciones → lector | Corre en el A50 y da medianas estables (≥10 iteraciones) |
| 1.2 | Baseline Profile generado con esos recorridos e incluido en el release | Comparación antes/después con el benchmark; reportar números aunque no mejoren |
| 1.3 | Revisar el objetivo "ningún frame >100 ms" con los datos nuevos | Criterio confirmado o reescrito con evidencia |

Nota: Luis percibe el arranque de la 1.4.6 "bastante más rápido" (UMP después de `setContent`).
No está medido; 1.1 lo confirma o no.

## Fase 2 — Pendientes menores (en orden; cortar donde acabe el tiempo)

1. Aviso breve al compartir un respaldo JSON (puede llevar letras completas).
2. Botón plano del estado vacío de la biblioteca → `BrassButton`.
3. Borrar las fuentes Fraunces sin uso (y actualizar `THIRD_PARTY_NOTICES.md`).
4. Actualizar `play-services-ads` (el SDK avisa que 25.1.0 está desactualizado); revisar el changelog
   y volver a probar banner + consentimiento en el A50.
5. Opcional: `ndk { debugSymbolLevel = "SYMBOL_TABLE" }` en release, por la advertencia de Play
   sobre símbolos nativos (solo sirve si las librerías traen `.so` sin recortar).

## Sin verificar (arrastrado)

- Instalación nueva en el EEE sin red (falla cerrado; solo tests unitarios).
- Que al volver del lector no se haga una segunda petición de anuncio (solo tests del holder).
- Restricción de la API key de Firebase (0.6).

## Fuera de alcance

- Roadmap v2 (Firestore, Auth, comunidad, IAP para quitar anuncios, IA).
- Registro de marca y revisión legal de la §7 (ADR-026).
- Importación `.docx` (ADR-024, pausada).

## Definición de hecho del día 34

- Trabajando en el repo nuevo en la ruta original, con la app instalada desde él.
- Revisión de Play, testers, Crashlytics y API key anotada en `STATUS.md`.
- Benchmark corriendo con números antes/después citados.
- Suite completa en verde con el número de tests.
- Plan renombrado a `_COMPLETADO` con lo realmente hecho; `STATUS.md` actualizado.
