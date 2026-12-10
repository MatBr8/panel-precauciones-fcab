# FCAB · Panel Corporativo de Gestión de Precauciones (>30 Días)

Aplicación Web Progresiva (PWA) adaptable a **computador, iOS (iPhone/iPad) y Android**, lista para alojar en **GitHub Pages**.

## Archivos incluidos
- `index.html` — Panel completo con base de datos incrustada y diseño adaptable PC / móvil.
- `manifest.json` — Configuración de aplicación instalable (nombre, colores corporativos FCAB e íconos).
- `sw.js` — Service Worker para carga rápida y funcionamiento sin conexión en terreno.
- `icon-192.png` y `icon-512.png` — Íconos de pantalla de inicio para iOS, Android y escritorio.
- `.nojekyll` — Evita procesamiento innecesario en GitHub Pages.

## Cómo publicar en GitHub Pages
1. Crea un repositorio en GitHub (por ejemplo, `panel-precauciones-fcab`).
2. Sube todos los archivos de esta carpeta a la raíz del repositorio (`main`).
3. Ve a **Settings → Pages** en tu repositorio.
4. En **Build and deployment → Source**, selecciona **Deploy from a branch**, elige la rama `main` y carpeta `/ (root)`, y haz clic en **Save**.
5. En ~1 minuto tendrás tu enlace `https://<tu-usuario>.github.io/panel-precauciones-fcab/`.

## Cómo instalar en teléfono y computador
- **iOS (Safari):** Abrir el enlace → tocar **Compartir** (cuadrado con flecha hacia arriba) → **Agregar a pantalla de inicio**.
- **Android (Chrome):** Abrir el enlace → tocar **Instalar App** o menú `⋮` → **Instalar aplicación**.
- **Computador (Chrome / Edge):** Abrir el enlace → clic en **Instalar App** en la barra superior o en el ícono de instalación de la barra de direcciones.

## Cómo actualizar datos en GitHub
1. Carga tu nueva planilla `.csv` o `.xlsx` en el panel y realiza tus gestiones.
2. Haz clic en **💾 Guardar HTML Actualizado**.
3. Renombra el archivo descargado a `index.html` y súbelo reemplazando el `index.html` del repositorio en GitHub.
