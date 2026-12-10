# ORION 2.0 — primera versión

PWA minimalista para Chrome Android.

## Archivos
- `index.html`: interfaz y funciones principales.
- `manifest.json`: configuración instalable.
- `sw.js`: caché básica para funcionamiento offline del panel.

## Publicar en GitHub Pages
1. Abre tu repositorio `REX-8888/rexapp`.
2. Sube los archivos de esta carpeta a la raíz del repositorio.
3. En GitHub entra en Settings → Pages.
4. En Build and deployment elige Deploy from a branch.
5. Selecciona `main` y `/ (root)`, guarda.
6. Espera a que GitHub Pages publique el sitio.

Dirección esperada: https://rex-8888.github.io/rexapp/

## Importante
Esta versión guarda favoritos, historial y scripts en el almacenamiento local del navegador.
El editor administra código y permisos declarados, pero no ejecuta scripts automáticamente en sitios externos.
Para eso hará falta una versión APK con un motor de navegación controlado por ORION.
