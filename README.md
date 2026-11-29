# Control Pro

App web (PWA) para control de viajes, pedidos, gastos, gasolina, taller y finanzas diarias.
Funciona sin internet y sincroniza con Firebase (Firestore) al recuperar la señal.

© 2026 Grupo Farav. Todos los derechos reservados.

## Publicación
Netlify publica automáticamente cada cambio en la rama `main` (sin build; directorio de publicación: `.`).

## Archivos
- `index.html` — la app completa.
- `sw.js` — service worker (abrir sin internet). Subir `VERSION` en cada cambio.
- `manifest.json` e íconos — instalación en el teléfono.
- `netlify.toml`, `_redirects`, `_headers` — inicio de sesión con Google por el mismo dominio y caché.
- `firestore.rules` — reglas de seguridad (copia; se publican desde la consola de Firebase).

Los datos del usuario viven en Firestore bajo `users/{uid}/...`; nunca se guardan en este repositorio.

Última prueba de publicación automática: 2026-11-27

## Tapicería Universal (carpeta `tapiceria/`)
Segunda app en el mismo proyecto de Firebase, publicada en su propio sitio (`tapiceria-universal`).
El mismo flujo de GitHub publica los dos sitios al hacer cambios en `main`.
Datos en Firestore bajo `tapiceria/negocio/...`; solo entran los correos listados en `firestore.rules`.
Subir `VERSION` de `tapiceria/sw.js` en cada cambio.
