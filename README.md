# Mis Cuentas

App estática (HTML/CSS/JS) conectada a Supabase, instalable en el celular (PWA).

## Publicar
Subí **esta carpeta completa** (no solo `index.html`):
- **Netlify**: arrastrá la carpeta a https://app.netlify.com/drop
- **Vercel**: `vercel` dentro de la carpeta, o importá el repo.
- **GitHub Pages**: subí la carpeta a un repo → Settings → Pages → rama `main`, carpeta `/ (root)`.

Tiene que servirse por **https** (o localhost) para que funcionen el service worker y la instalación.

## Supabase (una sola vez)
En Authentication → URL Configuration poné la URL publicada como **Site URL** y agregala en
**Redirect URLs** (para que el link de confirmación de email vuelva a la app).

## Instalar en el celular
Abrí la URL → Android/Chrome: menú ⋮ → *Instalar app*. iPhone/Safari: Compartir → *Agregar a inicio*.

## Datos
- Nube: `public.findata` (estado completo) y `public.comprobantes` (clave `comprobante_<movId>`).
- Copia local por usuario en `localStorage` (`miscuentas_findata_<userId>`); la clave vieja
  `miscuentas_findata` se lee para migrar y **nunca se borra**.
- Sin internet: se sigue usando con la copia local y se sube sola al volver la conexión.
- Comprobantes desde JS: `Comprobantes.guardar(movId, dataUrl)`, `Comprobantes.leer(movId)`, `Comprobantes.eliminar(movId)`.

Si cambiás archivos, subí `CACHE` en `sw.js` (p. ej. `miscuentas-v2`) para que los celulares tomen la versión nueva.
