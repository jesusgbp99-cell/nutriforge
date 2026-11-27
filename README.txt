NUTRIFORGE — PWA instalable · versión 1.0.0

QUÉ INCLUYE
- Calculadora de metabolismo basal Mifflin–St Jeor y gasto energético estimado.
- Objetivos de recomposición, pérdida de grasa, ganancia muscular y mantenimiento.
- Macros y reparto de 3, 4 o 5 comidas.
- Catálogo local de alimentos con valores aproximados por 100 g.
- Registro diario de alimentos, gramos y macros consumidos.
- Registro de peso y cintura.
- Exportación e importación de copia de seguridad JSON.
- Funcionamiento offline tras la primera carga (service worker).
- Diseño responsive y manifiesto PWA con iconos 192/512.

INSTALACIÓN EN ANDROID (SIN PLAY STORE)
1. Aloja el contenido de esta carpeta en un dominio HTTPS. No basta con abrir index.html como archivo local: las PWA necesitan HTTPS (o localhost para pruebas).
2. En tu Android abre la dirección publicada con Google Chrome.
3. Pulsa “Instalar NutriForge” si aparece; si no, menú ⋮ > Instalar aplicación o Añadir a pantalla de inicio.
4. La app se abrirá en ventana independiente y conservará los datos localmente en ese navegador/dispositivo.

PUBLICACIÓN EN GOOGLE PLAY
Esta carpeta es una PWA, no un APK/AAB firmado. Para Google Play hay que empaquetarla como Android Trusted Web Activity (Bubblewrap) o con una envoltura nativa, configurar Digital Asset Links (assetlinks.json), generar un Android App Bundle firmado, probarlo y completar Play Console (ficha, clasificación, seguridad de datos, política de privacidad y revisión). Se requiere cuenta de desarrollador de Google Play del titular. No se incluye una firma privada ni se debe compartir una clave de firma.

PRIVACIDAD Y LIMITACIONES
- Esta versión no tiene cuenta ni backend: perfil, registros y diario se guardan en localStorage del navegador.
- Exporta una copia antes de borrar datos del navegador o cambiar de dispositivo.
- Catálogo nutricional de demostración: valores aproximados, pueden variar por marca, corte, cocción y base de datos. No sustituye etiquetas ni tablas oficiales.
- Cálculos energéticos son orientativos y no son consejo médico. No está diseñada para menores ni para necesidades clínicas especiales.

DESARROLLO
Archivos principales: index.html, manifest.webmanifest, sw.js, icons/.
Para probar en local: sirve esta carpeta por HTTP (por ejemplo `python -m http.server 8080`) y abre http://localhost:8080.
Antes de una publicación comercial: ampliar/verificar el catálogo con una fuente de composición nutricional licenciada, añadir política de privacidad alojada públicamente, accesibilidad, pruebas en dispositivos y revisión de políticas de Google Play.
