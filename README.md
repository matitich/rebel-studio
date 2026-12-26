# Rebel Studio — Sitio Web

Rediseño *quiet luxury* de la landing page de **Rebel Studio** (Los Álamos, Región del Biobío, Chile), listo para publicar en **GitHub Pages**.

## Estructura de archivos

```text
rebel-studio/
├── .nojekyll
├── index.html
├── privacidad.html
├── terminos.html
├── 404.html
├── sitemap.xml
├── robots.txt
├── README.md
└── assets/
    ├── logo-light.svg      # Vector puro (trazos) para fondos oscuros (#090B0C)
    ├── logo-dark.svg       # Vector puro (trazos) para fondos claros (#F5F5F2)
    ├── logo-nav.svg        # Vector puro blanco para nav con mix-blend-mode: difference
    ├── logo-light.png      # PNG transparente 2304×864 px (uso en edición/redes/oscuros)
    ├── logo-dark.png       # PNG transparente 2304×864 px (uso en documentos/claros)
    ├── favicon.svg         # Ícono vectorial
    ├── favicon-192.png     # Ícono PNG 192×192 px (Apple Touch Icon / respaldo)
    └── og-image.jpg        # Imagen social 1200×630 px para WhatsApp/Instagram/X
```

## Cómo publicarlo en GitHub Pages

1. Descomprime `rebel-studio-github.zip`.
2. Crea un repositorio en GitHub (por ejemplo `rebel-studio`).
3. Sube todo el contenido que está **dentro** de la carpeta `rebel-studio/` a la raíz de la rama `main` (incluyendo el archivo oculto `.nojekyll`).
4. En GitHub, abre **Settings → Pages**.
5. En **Build and deployment**, selecciona **Source: Deploy from a branch**, rama **`main`**, carpeta **`/(root)`**, y pulsa **Save**.
6. Espera un minuto y activa **Enforce HTTPS** cuando esté disponible.

## Antes de publicar: completar marcadores `[RELLENAR:]`

Busca `[RELLENAR:` en el proyecto para completar:
- `index.html`: URL final en `og:url` y (opcional) etiqueta de analítica dentro de `cargarAnalitica()`.
- `privacidad.html` y `terminos.html`: fecha, correo oficial, plazo de conservación y condiciones de abono/reprogramación.
- `sitemap.xml` y `robots.txt`: dominio definitivo.

## Sobre los logos optimizados

Todos los `.svg` fueron reconstruidos como **trazos vectoriales puros (`<path>`)** a partir del logo original enviado (225 × 225 px). No dependen de fuentes instaladas en el computador o teléfono del visitante, por lo que se ven completamente nítidos en pantallas Retina y 4K.
