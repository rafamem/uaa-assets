# uaa-assets

Recursos estáticos (CSS, JavaScript de terceros e imágenes) del sitio de la
**Universidad Autónoma de Asunción (UAA)** — uaa.edu.py, preparados para
servirse desde un **CDN**.

Repositorio: https://github.com/rafamem/uaa-assets

## Estructura

```
uaa-assets/
├── css/          Hojas de estilo del sitio (fuente + compiladas)
├── img/          Imágenes estáticas
└── bootstrap/    Bootstrap (CSS + JS) — vendor
```

## Contenido

### `css/`
Estilos propios del sitio. Conviven las **fuentes** y sus versiones
**compiladas/minificadas** (build con Prepros, ver `prepros-6.config`).

| Archivo | Tipo | Notas |
|---|---|---|
| `style.scss` | Fuente SCSS | Origen de `style.css` |
| `style.css` / `style.min.css` | Compilado | `style.min.css` es el que sirve el sitio |
| `style.css.map` | Source map | |
| `slick.css` / `slick.min.css` | Carrusel Slick | `*.min` en producción |
| `loader.css` / `loader.min.css` | Loader | `*.min` en producción |
| `whatsapp.css` / `whatsapp.min.css` | Botón WhatsApp | |
| `fotos.css` | Galería de fotos | |
| `acortador.css` | Acortador de enlaces | |
| `fonts.css` | Tipografías | **Vacío actualmente** |
| `prepros-6.config` | Config de build | Herramienta Prepros |

Las que efectivamente carga el sitio (`html/inc/head.inc.php`) son las
versiones minificadas: `loader.min.css`, `slick.min.css`, `style.min.css` y
`whatsapp.min.css`.

### `img/`
Imágenes estáticas referenciadas desde el HTML (`<img>`) y desde el CSS
(`background`). 20 archivos (SVG, PNG, JPG, WEBP): logos, escudos, íconos de
redes sociales, flechas de carrusel y fondos.

### `bootstrap/`
Bootstrap 4.x de terceros: `bootstrap.min.css` y `bootstrap.min.js`.

## Notas

- Existía una carpeta `stackpath/` con copias **idénticas byte a byte** de los
  archivos de `bootstrap/` (nombre heredado de cuando Bootstrap se servía desde
  `stackpath.bootstrapcdn.com`). Se eliminó por redundante; queda `bootstrap/`
  como única ruta. Verificar que las referencias del sitio apunten a ella.
- `css/fonts.css` está vacío; revisar si debe poblarse o eliminarse antes de
  publicar.
- Para producción se sirven las versiones `*.min.css`; las fuentes (`.scss`,
  `.css` sin minificar, `.map`, `prepros-6.config`) se incluyen para el flujo
  de edición y podrían excluirse del CDN si se quiere reducir el payload.

## Uso

Al publicar en el CDN, las rutas relativas del sitio (`assets/css/...`,
`assets/img/...`) deben apuntar al dominio del CDN. Las URL dentro de las
hojas de estilo usan rutas relativas (`../img/...`), por lo que `css/` e `img/`
deben mantener su posición relativa entre sí.
