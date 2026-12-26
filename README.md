# Rebel Studio — Sitio Web

Sitio web de **Rebel Studio** (Los Álamos, Región del Biobío, Chile), listo para publicar en **GitHub Pages**.

## Estructura de archivos

```text
rebel-studio/
├── .nojekyll
├── index.html          # Landing principal (Servicios, Portafolio, Proceso, Equipo, Planes, FAQ)
├── tienda.html         # Tienda & Masterclass (presencial, online, grupal y próximos recursos)
├── privacidad.html     # Política de privacidad (borrador editable)
├── terminos.html       # Términos y condiciones (borrador editable)
├── 404.html            # Página de error personalizada
├── sitemap.xml         # Mapa del sitio para SEO
├── robots.txt          # Reglas de rastreo
├── README.md
└── assets/
    ├── logo-light.svg      # Vector puro para fondos oscuros (#090B0C)
    ├── logo-dark.svg       # Vector puro para fondos claros (#F5F5F2)
    ├── logo-nav.svg        # Vector blanco para nav con mix-blend-mode: difference
    ├── logo-light.png      # PNG transparente 2304×864 px
    ├── logo-dark.png       # PNG transparente 2304×864 px
    ├── favicon.svg         # Ícono vectorial
    ├── favicon-192.png     # Ícono PNG 192×192 px
    └── og-image.jpg        # Imagen social 1200×630 px
```

## Cómo publicarlo en GitHub Pages

1. Descomprime `rebel-studio-github-v3.zip`.
2. Crea o abre tu repositorio en GitHub (por ejemplo `rebel-studio`).
3. Sube todo el contenido que está **dentro** de la carpeta `rebel-studio/` a la raíz de la rama `main` (incluyendo el archivo oculto `.nojekyll`).
4. En GitHub, abre **Settings → Pages**.
5. En **Build and deployment**, selecciona **Source: Deploy from a branch**, rama **`main`**, carpeta **`/(root)`**, y pulsa **Save**.
6. Espera un minuto y activa **Enforce HTTPS** cuando aparezca disponible.

## Qué completar antes de publicar

Busca `[RELLENAR:` en el proyecto para completar:
- `index.html`: URL final en `og:url`, porcentaje de reserva (opcional) y etiqueta de analítica dentro de `cargarAnalitica()`.
- `tienda.html`: URL final en `og:url`.
- `privacidad.html` y `terminos.html`: fecha, correo oficial, plazo de conservación y condiciones de abono/reprogramación.
- `sitemap.xml` y `robots.txt`: dominio definitivo.

## Personalizar proyectos de YouTube y fotos propias

- **Links de YouTube (`index.html`):** dentro del arreglo `PROYECTOS` al final del archivo puedes pegar el enlace directo y `youtubeId` de *Esperanza Verde*, *BOYERO — DESCONEXIÓN*, *Festival del Río — Nahuelbuta Libre 2023* o cualquier playlist.
- **Foto de fondo de cobertura:** copia `assets/casa.jpeg` en `assets/` y descomenta la línea `<img src="assets/casa.jpeg" ...>` en la sección `#cobertura` de `index.html`.
- **Fotos del equipo:** copia `assets/equipo-tefo.jpg`, `assets/equipo-castro.jpg` y `assets/equipo-mati.jpg` en `assets/` y descomenta cada línea `<img>` dentro de la sección `#equipo` de `index.html`.
