# NutriForge — guía de instalación y publicación

## Estado del proyecto

NutriForge 1.0 es una **PWA (Progressive Web App)** estática. Es instalable en Android desde Chrome cuando se publica bajo HTTPS. No es todavía un APK ni un Android App Bundle firmado, y no está publicada en Google Play.

## A. Instalar en Android sin Google Play

1. Publica todos los archivos de esta carpeta en un alojamiento estático con HTTPS (por ejemplo, GitHub Pages, Cloudflare Pages o Netlify).
2. Abre la URL HTTPS en Chrome para Android.
3. Usa el botón **Instalar NutriForge** si Chrome lo ofrece. Si no aparece: menú ⋮ → **Instalar aplicación** o **Añadir a pantalla de inicio**.
4. Abre NutriForge desde el nuevo icono. Tras la primera carga, el service worker permite usar la app sin conexión.

Para probar en ordenador: `python -m http.server 8080` dentro de esta carpeta y visita `http://localhost:8080`.

## B. Publicar en Google Play

Google Play no acepta una carpeta PWA directamente. Hay que empaquetar la PWA como Android Trusted Web Activity (TWA) o crear una envoltura Android nativa. Flujo habitual con Bubblewrap:

1. Publicar primero la PWA en una URL HTTPS estable.
2. Instalar Node.js y Bubblewrap en un entorno de desarrollo Android.
3. Ejecutar `bubblewrap init --manifest <URL-HTTPS>/manifest.webmanifest` y revisar package ID, nombre, iconos, orientación y URL de inicio.
4. Crear y alojar `/.well-known/assetlinks.json` con la huella SHA-256 del certificado de firma correcto.
5. Generar el proyecto Android y compilar un `.aab` firmado.
6. Probar el paquete en dispositivos reales y en una pista de pruebas interna de Play Console.
7. Completar ficha de tienda, capturas, icono de tienda, clasificación por edades, declaración de seguridad de datos, política de privacidad pública, contacto y demás formularios que Google solicite.
8. Enviar a revisión desde la cuenta de Google Play Console del titular.

No se incluye ni se debe compartir una clave privada de firma. El titular debe custodiar su keystore y sus contraseñas.

## C. Antes de una publicación pública

- Completar `privacidad.html` con la identidad legal y correo del editor. La plantilla actual avisa expresamente de que faltan esos datos.
- Publicar la política en una URL pública y estable.
- Revisar la legislación aplicable y el formulario de Seguridad de los datos de Google Play.
- Ampliar y verificar el catálogo nutricional con una base de composición fiable y con licencia adecuada. Los datos actuales son aproximados y educativos.
- Hacer pruebas funcionales, de accesibilidad, seguridad, restauración de copias y distintos tamaños de pantalla.
- Confirmar que el nombre NutriForge y los recursos gráficos pueden usarse comercialmente y que no infringen marcas existentes.

## D. Privacidad de la versión actual

No hay cuentas ni sincronización. Perfil, registros diarios y progreso se almacenan en el navegador del dispositivo. No hay SDK de publicidad ni analítica. El alojamiento puede registrar datos técnicos normales de acceso. La página `privacidad.html` es una plantilla y necesita que el editor complete sus datos antes de la publicación.
