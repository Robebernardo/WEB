# Roberto — Landing Page (Static)

Esta carpeta contiene una **landing page estática** lista para publicar en Vercel (o Netlify/GitHub Pages).

## Publicar en Vercel
1. Ve a https://vercel.com → Add New → Project → **Importar** esta carpeta.
2. Framework: **Other** (estático). No requiere build.
3. Deploy. Obtendrás una URL tipo `https://tu-proyecto.vercel.app`.

## Configurar integraciones
- Abre `index.html` y busca la sección `// ====== CONFIG ======`.
  - Reemplaza `APPS_SCRIPT_ENDPOINT` por tu URL de despliegue de Google Apps Script.
  - Reemplaza `APPOINTMENT_LINK` por tu enlace de citas de Google Calendar (opcional).

## Imágenes
Ahora mismo se usan imágenes de stock. Cuando tengas tus imágenes generadas con IA, reemplaza las URLs en las cuatro tarjetas del inventario.

## Notas
- No se muestra ubicación real en las tarjetas.
- El formulario de cita intenta crear evento vía Apps Script. Si no hay endpoint, usa tu enlace de citas como fallback.
