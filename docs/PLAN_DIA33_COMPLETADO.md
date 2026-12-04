# Día 33 — Historial de git, rendimiento medible y pendientes menores ✓ (cerrado 2026-12-02)

## Resultado (lo que realmente se hizo, 2026-11-28 → 2026-12-02)

- **Fase 1 completa:** el historial público ya no tiene letras de terceros ni el
  `google-services.json` real. El inventario encontró más que lo previsto (B, C y D, además de A).
  En vez de pedir la purga a GitHub Support, el repo se borró y se volvió a crear. Los commits viejos
  dan 404.
- **Fase 0 no se hizo:** no se revisó si la 1.4.6 pasó la revisión, el avance de testers ni
  Crashlytics. Pasa al día 34.
- **Fases 2 y 3 no se empezaron.** Pasan al día 34.
- Suite: 231 tests, 0 fallos (en el repo viejo tras `3ec392d` y en el clon filtrado).
- Commits del día en el repo nuevo: `0cf41f0` (hashes de docs actualizados). El cambio de
  `ChordLineTest` (`3ec392d`) quedó dentro del historial reescrito.

> Las tablas de 1.1–1.5 citan a propósito los hashes **previos a la reescritura**. Los commits
> equivalentes del historial nuevo se buscan por su mensaje.

Viene de [PLAN_DIA31_COMPLETADO](PLAN_DIA31_COMPLETADO.md) (días 31 y 32). Estado al empezar:
1.4.6 (versionCode 13) enviada a revisión en la prueba cerrada el 2026-11-26; `main` = `origin/main`;
231 tests en verde.

## Objetivo

1. Quitar las letras con derechos del historial público de git.
2. Tener una medida reproducible del rendimiento (arranque y home → lector) y bajarla con
   Baseline Profiles.

## Fase 0 — Arranque (no hecha → día 34)

1. `git status`; leer `STATUS.md`.
2. Play Console: ¿la 1.4.6 pasó la revisión? ¿Testers inscritos y días acumulados (12 × 14)?
3. Crashlytics: sin "Window couldn't find content container view" en la 1.4.6; revisar si hay
   fallos o ANR nuevos.

## Fase 1 — Reescribir el historial (decisión y confirmación de Luis en cada paso)

Letras de terceros en `5ea0339` y `81306c0`; el repo es público.

| # | Paso | Criterio de hecho |
|---|---|---|
| 1.1 | Inventario: qué rutas con letras existen en todo el historial (`git log --all --name-only`) | Lista cerrada de rutas a borrar, revisada por Luis |
| 1.2 | Respaldo: `git clone --mirror` fuera del repo | Respaldo existe y `git log` funciona en él |
| 1.3 | `git filter-repo` sobre un clon nuevo | Ninguna de las rutas aparece en `git log --all`; el árbol de `HEAD` es idéntico al de antes |
| 1.4 | **Force-push** (solo con confirmación explícita) | `origin` reescrito; GitHub Pages sigue publicando |
| 1.5 | Pedir a GitHub Support la purga de commits huérfanos/caché | Ticket abierto |
| 1.6 | Volver a clonar en local (los hashes cambian; actualizar referencias a hashes en docs si hace falta) | Build y suite en verde en el clon nuevo |

### 1.1 Inventario — cerrado y revisado por Luis (2026-11-28)

Recorridos los 101 commits de `main` (no hay otras ramas, tags ni stash). Cada blob del historial
se comparó con los versos de los archivos señalados y de los `.txt` locales de `docs/songs/`.
**Límite:** una letra que no esté en esos archivos no se detecta.

| # | Contenido | Commits | En `HEAD` | Acción en `filter-repo` |
|---|---|---|---|---|
| A | `docs/songs/la-voz-de-los-80.json`, `docs/songs/loca-chico-trujillo.json` (letras de terceros) | `5ea0339`, `81306c0`; borrados en `a852bda` | No | `--invert-paths --path docs/songs/` |
| B | Primer `app/src/main/assets/songs.json`: 11 canciones con derechos y fragmentos de letra (~70 palabras c/u, Zombie ~300) | `0ac03ee`, `25a02c4`; reemplazado en `d04d309` | No (solo 3 de dominio público) | `--strip-blobs-with-ids` con `3250c43af3827a582174cef3333688c449352810` y `99fbf50b1b727264cc5fb052ff08e0510ce36c4f` |
| C | Un verso de "Wish You Were Here" en `ChordLineTest.kt` (dato de test) y en un comentario de `SongDetailScreen.kt` (ya borrado) | `0ac03ee`, `25a02c4`, `981003a`, `6f82c75`, `fa8f9af` | Corregido en `3ec392d` (texto propio, mismo largo; 231 tests en verde) | `--replace-text`: el verso → `Strum along the old dirt road` |
| D | `app/google-services.json` real (API key de Firebase, la misma que se usa hoy) | `599c734`; quitado en `19dee40` | No (solo `.example`) | `--invert-paths --path app/google-services.json` |

Para D, la purga es solo limpieza: la clave va en cada APK. Lo que hay que comprobar es que esté
restringida en Google Cloud Console (paquete + SHA-1, solo APIs de Firebase). Sin verificar.
Pendiente: ver en GitHub si el repo tiene forks (`gh` no está instalado); un fork conserva el
historial viejo.

### 1.2 Respaldo — hecho (2026-11-28)

`~/Backups/guitar-songsbook-pre-filter-2026-11-28.git` (`git clone --mirror` del repo local, 16 MB).
Tiene `main` = `3ec392d` y `origin/main` = `9689a85` (igual que GitHub tras `git fetch`), con 102
commits. `git fsck --full` termina sin errores (solo objetos colgantes) y conserva los blobs de B.
**Contiene las letras y la API key: no subirlo a ningún sitio.**

### 1.3 `filter-repo` — hecho y verificado (2026-12-01)

Clon nuevo (`--no-local`) en `~/AndroidStudioProjects/GuitarSongsbook-filtered`, con git-filter-repo
`3b75eadd81d7` (Homebrew):

```
git filter-repo --invert-paths --path docs/songs/ --path app/google-services.json \
  --strip-blobs-with-ids <3250c43…, 99fbf50…> \
  --replace-text <'So, so you think you can tell==>Strum along the old dirt road'>
```

Verificación en el clon filtrado:
- El árbol de `HEAD` es idéntico al de `3ec392d` (`71c39cb…`). Nuevo `main` = `e82437f`.
- De 102 commits quedan 100. Se descartaron por quedar vacíos "add curated songs folder…" (`5ea0339`)
  y `3ec392d` (con `--replace-text` el cambio ya está en el historial).
- Ningún commit toca `docs/songs/` ni `app/google-services.json`. Los blobs de B ya no existen.
- Ningún blob contiene versos de la lista del inventario ni la API key. Tampoco hay mensajes con la key.
- `git fsck --full` termina sin errores.
- Efecto aceptado: los dos primeros commits ya no tienen `assets/songs.json` (no compilan tal cual).
- 25 hashes viejos citados en docs (sobre todo `PLAN_DIA31_COMPLETADO.md` y `STATUS.md`) se
  actualizan en la 1.6 con `.git/filter-repo/commit-map`. No se tocan las entradas que mapean a
  ceros (commits descartados) ni las tablas de 1.1–1.3, que citan hashes previos a la reescritura a
  propósito.
- `git ls-remote origin` (antes del push) solo devuelve `HEAD` y `refs/heads/main` = `9689a85`.
  No hay `refs/pull/*`, otras ramas ni tags.

### 1.4 Force-push — hecho (2026-12-02)

Luis lo confirmó y lo ejecutó él desde el clon filtrado (`--force-with-lease=main:9689a85…`).
Comprobado con `git ls-remote`: GitHub tiene `HEAD` y `refs/heads/main` en `e82437f`.
`privacy.html` y `delete-data.html` siguen respondiendo 200.

### 1.5 Purga en GitHub — hecha borrando y recreando el repo (2026-12-02)

Después del force-push, GitHub seguía sirviendo los commits viejos por su URL (`5ea0339…` daba 200).
En vez de pedir a Support que los purgara, Luis borró el repo y lo volvió a crear vacío con el mismo
nombre, porque tenía 0 forks. Después hizo `git push -u origin main` desde el clon filtrado.
- `git ls-remote`: `main` = `e82437f`.
- `…/commit/5ea0339…` y `…/commit/0ac03ee…` → 404. `…/commit/e82437f…` → 200.
- Pages: el push no lanzó el workflow. Luis lo lanzó a mano (Actions → Deploy Pages → Run workflow,
  success). `privacy.html`, `delete-data.html` y la raíz → 200. Las páginas estuvieron caídas unos
  minutos.
- Copias externas (clones ajenos, archivos tipo Software Heritage): fuera de nuestro alcance.

### 1.6 Archivos locales no versionados que hay que llevar al repo nuevo

`app/google-services.json`, `local.properties`, `docs/songs/`, `personal/` y `.claude/`. El keystore
está fuera del repo (`~/keystores/guitar-songbook.jks`) y no le afecta. **No volver a hacer push
desde el repo viejo**, porque reintroduciría el historial anterior.

Hecho (2026-12-02):
- Los cinco elementos copiados a `GuitarSongsbook-filtered` y comparados con `diff`/`cmp`: idénticos.
- `./gradlew :app:testDebugUnitTest` en el clon filtrado (compilado desde cero): 231 tests,
  0 fallos.
- `0cf41f0`: hashes viejos en plans, `STATUS.md` y ADRs pasan a los nuevos con el `commit-map`. Las
  menciones a commits de letras quedan marcadas como previas a la reescritura. ADR-022 y ADR-026
  registran la purga.
- **Pendiente (Luis):** cambiar de carpeta (`GuitarSongsbook` → `GuitarSongsbook-OLD`,
  `GuitarSongsbook-filtered` → `GuitarSongsbook`) y reabrir Android Studio y Claude Code. Pasa al
  día 34.

## Fase 2 — Rendimiento medible (no empezada → día 34)

| # | Tarea | Criterio |
|---|---|---|
| 2.1 | Módulo Macrobenchmark: arranque en frío y home → Todas las canciones → lector | Corre en el A50 y da medianas estables (≥10 iteraciones) |
| 2.2 | Baseline Profile generado con esos recorridos e incluido en el release | Comparación antes/después con el benchmark; reportar números aunque no mejoren |
| 2.3 | Revisar el objetivo "ningún frame >100 ms" con los datos nuevos | Criterio confirmado o reescrito con evidencia |

Nota: Luis percibe el arranque de la 1.4.6 "bastante más rápido" (UMP después de `setContent`).
No está medido; 2.1 lo confirma o no.

## Fase 3 — Pendientes menores (no empezada → día 34)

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

## Fuera de alcance

- Roadmap v2 (Firestore, Auth, comunidad, IAP para quitar anuncios, IA).
- Registro de marca y revisión legal de la §7 (ADR-026).
- Importación `.docx` (ADR-024, pausada).

## Definición de hecho del día 33

- Historial sin letras en `origin`, o decisión de Luis de no hacerlo registrada aquí.
- Benchmark corriendo con números antes/después citados.
- Suite completa en verde con el número de tests.
- Plan renombrado a `_COMPLETADO` con lo realmente hecho; `STATUS.md` actualizado.
