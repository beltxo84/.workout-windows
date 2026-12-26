# .workout designer para Windows

Versión para Windows de **.workout designer** (la app de Mac está en [beltxo84/.workout](https://github.com/beltxo84/.workout)).

## Descargar
En [Releases](../../releases/latest):
- `WorkoutDesigner-Windows-instalador.exe`: se instala (menú Inicio, abre los `.workout` con doble clic).
- `WorkoutDesigner-Windows-portable.exe`: se usa sin instalar.

La app no está firmada: al abrirla, Windows puede avisar («Windows protegió su PC» → **Más información → Ejecutar de todas formas**).

## Cómo está hecha
Carcasa **Electron** que carga la MISMA página que la app de Mac (`index.html`) e imita su puente (`webkit.messageHandlers.native`).
- Al compilar, GitHub Actions descarga la página del **último Release** de `beltxo84/.workout`. Aquí no se guarda ninguna copia.
- `patch.js` retoca la página al cargarla, solo en Windows: no hay AirDrop, así que el botón y el menú pasan a «Enviar al iPhone…» (explica iCloud Drive, correo y nubes, y guarda el archivo). Textos en 12 idiomas (traducción de Claude, pendiente de revisión).
- `main.js`: ventanas (visor, tramos, gráficas), menú, archivos, sincronización con carpeta, tema y actualizaciones.
  - Páginas nuevas: desde los Releases del Mac (se actualiza sin reinstalar, como en el Mac).
  - App nueva de Windows: desde los Releases de este repositorio (avisa y abre la descarga).
  - `BRIDGE = "2.1.0"`: nivel del puente. Si una página pide un `min-shell` mayor, hay que publicar aquí una versión nueva de la app.
- `preload.js`: el puente.

## Publicar una versión
1. Sube `version` en `package.json` (p. ej. `1.0.1`).
2. Crea la etiqueta `v1.0.1`: Actions compila y publica el Release con los dos `.exe`.

Cada push a `main` compila y deja los `.exe` 7 días en **Actions → Artifacts**.

## Probado / no probado
- Probado en Linux con Electron (mismo código): arranque, retoques de AirDrop, importar GPX, ventana del visor con ajuste de alto, datos persistentes.
- **No probado en Windows real**, ni el instalador, ni iCloud para Windows, ni abrir el `.workout` en el iPhone desde Archivos.
