# 日本語 Academy — Academia de Japonés

## Publicar en GitHub Pages
1. Creá un repositorio nuevo en GitHub (por ejemplo `nihongo-academy`).
2. Subí **todo el contenido** de esta carpeta, manteniendo `index.html`, `manifest.webmanifest`, `service-worker.js` y la carpeta `icons`.
3. En GitHub: **Settings → Pages**.
4. En **Build and deployment**, elegí **Deploy from a branch**.
5. Elegí la rama `main` y la carpeta `/(root)`, y guardá.
6. Esperá a que GitHub Pages publique el sitio y abrí la URL que te muestra.

## Instalar en iPhone
1. Abrí la URL publicada en **Safari**.
2. Tocá **Compartir**.
3. Elegí **Agregar a pantalla de inicio**.
4. Confirmá con **Agregar**.

## Instalar en Android / escritorio
Usá el menú del navegador y elegí **Instalar aplicación** o **Agregar a pantalla de inicio**, si aparece.

## Notas
- Es una PWA básica: tiene manifiesto, iconos y caché offline.
- El progreso se guarda localmente en el navegador/dispositivo. No se sincroniza entre dispositivos.
- El service worker requiere HTTPS; GitHub Pages lo ofrece automáticamente.
- Para publicar actualizaciones, subí los archivos nuevos. Si el navegador conserva una versión anterior, cerrá y volvé a abrir la app o recargá el sitio.
