# Despliegue estático

Sube el contenido completo de esta carpeta (no solo index.html) a un hosting estático que sirva HTTPS. La raíz pública debe contener `index.html`, `manifest.webmanifest`, `sw.js`, `privacidad.html` e `icons/`.

Comprueba después:
- `https://TU-DOMINIO/` abre NutriForge.
- `https://TU-DOMINIO/manifest.webmanifest` devuelve JSON.
- `https://TU-DOMINIO/sw.js` devuelve JavaScript con MIME correcto.
- `https://TU-DOMINIO/icons/icon-192.png` y `icon-512.png` cargan.
- `https://TU-DOMINIO/privacidad.html` abre la política.

El sitio debe funcionar en HTTPS para que Chrome permita instalar la PWA y registrar el service worker.
