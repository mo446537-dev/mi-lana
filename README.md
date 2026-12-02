# Mi Lana — PWA de Finanzas Personales

Aplicación web instalable (PWA) 100% offline-first. Tus datos financieros se guardan únicamente en el almacenamiento local de tu dispositivo (`localStorage`) y **no** se suben a este repositorio.

## 1. Publicar en GitHub Pages (gratis)

1. Crea un repositorio en GitHub (por ejemplo `mi-lana`).
2. Sube el contenido de esta carpeta (`index.html`, `manifest.json`, `sw.js`, `icons/` y `README.md`) usando **GitHub Desktop** o VS Code.
   - **Importante:** NO subas tu archivo `mi-lana-respaldo-inicial.json` al repositorio para mantener privados tus saldos y deudas.
3. En GitHub entra a **Settings → Pages**.
4. En **Build and deployment → Source**, elige **Deploy from a branch**, selecciona `main` y carpeta `/ (root)`, y guarda.
5. En ~1 minuto tendrás tu enlace: `https://TU_USUARIO.github.io/mi-lana/`.

## 2. Instalar en tu teléfono

- **Android (Chrome / Samsung Internet):** Abre tu enlace, toca el menú (⋮) → **Instalar aplicación** o **Agregar a pantalla de inicio**.
- **iOS (Safari):** Abre tu enlace, toca **Compartir** → **Agregar a inicio**.

## 3. Cargar tus datos iniciales

1. Copia `mi-lana-respaldo-inicial.json` a tu teléfono (Descargas o Google Drive).
2. Al abrir **Mi Lana** por primera vez, toca **Importar mi respaldo (.json)** y selecciona ese archivo.
3. Listo: tus cuentas, deudas, proyecciones e historial quedarán guardados de forma local.

## 4. Cómo actualizar la app sin reinstalar

Cuando agreguemos una función nueva:
1. Reemplaza `index.html` (y sube `APP_VERSION` en `sw.js`, por ejemplo de `'1.0.0'` a `'1.0.1'`).
2. Haz *commit* y *push* a GitHub.
3. La próxima vez que abras **Mi Lana** con internet, aparecerá el aviso **"Nueva versión disponible · Actualizar"**. Tus datos guardados en el teléfono se conservarán intactos.
