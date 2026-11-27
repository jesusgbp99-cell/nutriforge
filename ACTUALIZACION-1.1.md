# NutriForge 1.1 — actualización en rama de pruebas

## Novedades
- Añadir alimentos propios con nombre, valores de etiqueta y referencia por 100 g o 100 ml.
- Capturar una foto de la tabla nutricional desde el móvil y realizar OCR asistido con Tesseract.js.
- Revisar y corregir los valores reconocidos antes de guardar.
- Guardar y eliminar alimentos personalizados en el almacenamiento local del dispositivo.
- Incluir los alimentos personalizados en las copias de seguridad JSON y restaurarlos al importar.

## Requisitos y límites
- La cámara requiere HTTPS y permiso del navegador. GitHub Pages proporciona HTTPS.
- La primera lectura OCR necesita conexión para cargar Tesseract.js desde jsDelivr. Después, la app puede usar sus funciones normales sin depender del OCR.
- El OCR puede confundir cifras o etiquetas; siempre hay que comprobar los datos de la tabla antes de guardar.
- Los alimentos personalizados se guardan en el almacenamiento local del mismo navegador/dispositivo, no en GitHub ni en una cuenta sincronizada.

## Publicación
Esta carpeta es para probar en la rama `nutriforge-1.1`. No cambies la fuente de GitHub Pages: debe seguir en `main` hasta que la nueva versión se haya revisado y probado.
Disparador de despliegue para generar vista previa en Vercel.
