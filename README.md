# Abizzio · web de concepto

Página de una sola vista para validar el concepto de cabañas Abizzio.

## Antes de publicar
1. Crea una cuenta gratis en https://formspree.io y un formulario nuevo.
2. Abre `index.html`, busca `const ENDPOINT = '';` y pega tu enlace: `const ENDPOINT = 'https://formspree.io/f/xxxxxxx';`
3. Sin ese enlace, la página funciona pero no guarda respuestas.

## Publicar gratis en GitHub Pages
1. Crea un repositorio **público** en GitHub (GitHub Pages gratis solo funciona con repositorios públicos).
2. Sube todo el contenido de esta carpeta (incluidos `CNAME` y `.nojekyll`).
3. En el repositorio: Settings → Pages → Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.
4. En tu proveedor de dominio, crea estos registros DNS:
   - 4 registros `A` para `abizzio.com`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - 1 registro `CNAME` para `www` que apunte a `TU-USUARIO.github.io`
5. Vuelve a Settings → Pages, espera la verificación y activa "Enforce HTTPS".

## Para medir desde TikTok
Usa enlaces con UTM, por ejemplo: `https://abizzio.com/?utm_source=tiktok&utm_campaign=bio`
