# Catálogo Web — Winterfell Perfumería (GitHub Pages + Google Sheets)

Sitio estático conectado en vivo a tu Google Sheet `Catalogo_Web_Perfumes` para que el inventario y los precios se actualicen automáticamente todos los días.

## Configuración en 3 pasos (una sola vez)

1. **Publica tu Google Sheet como CSV:**
   - Abre `Catalogo_Web_Perfumes` en Google Drive.
   - Ve a **Archivo → Compartir → Publicar en la web**.
   - Elige la hoja principal y en formato selecciona **Valores separados por comas (.csv)**.
   - Haz clic en **Publicar** y copia el enlace generado.

2. **Configura `index.html`:**
   - Abre `index.html` y busca la sección `const CONFIG = { ... }`.
   - Pega el enlace CSV en `GOOGLE_SHEET_CSV_URL`.
   - Reemplaza `WHATSAPP_NUMBER` con tu número de WhatsApp en formato `573XXXXXXXXX`.

3. **Sube a GitHub Pages:**
   - Sube el contenido de esta carpeta (`index.html`, `catalogo_data.json` y la carpeta `images/`) a un repositorio de GitHub.
   - En el repositorio ve a **Settings → Pages → Branch: `main` / `/ (root)` → Save**.
   - En ~1 minuto tu catálogo quedará publicado en `https://<tu-usuario>.github.io/<tu-repo>/`.
