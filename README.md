# Piikara Blood · web

Web promocional de **Piikara Blood** ([piikarablood.com](https://piikarablood.com)).
Es una sola página (`index.html`) sin dependencias ni compilación, publicada con GitHub Pages.

## Cómo cambiar el contenido

Casi todo se edita en el objeto `CONFIG`, dentro del `<script>` al final de `index.html`:

| Campo | Qué es |
|---|---|
| `email` | Email de contacto (botón «Escríbeme»). |
| `images.hero` | Foto principal, vertical 4:5. Ej.: `"img/hero.webp"`. |
| `images.about` | Foto de «Sobre mí», vertical 3:4. |
| `images.gallery` | Lista de 7 fotos de la galería. |
| `stats` | Cifras de la portada: `{ n: "120k", l: "Seguidores" }`. |
| `links` | Tarjetas de redes: `icon`, `name`, `desc`, `url`. Opcional: `featured: true` (destacado, y botón del menú) y `tag`. |
| `chips` | Etiquetas de temas en «Sobre mí». |
| `marquee` | Frases de la franja en movimiento. |

Iconos disponibles: `instagram`, `tiktok`, `twitch`, `x`, `youtube`, `star`, `gift`.

Si una imagen se deja como cadena vacía (`""`), se muestra un hueco de relleno marcado.

### Textos fuera de `CONFIG`

Se buscan en `index.html` por su atributo:

- `data-text="tagline"` — frase de la portada
- `data-text="status"` — línea de estado sobre el nombre
- `data-text="badge"` — etiqueta sobre la foto principal
- `data-text="about"` — bio

## Fotos

Guárdalas en `img/`, en WebP o JPG y con 1600 px de ancho como máximo.

## Publicar

Cada `git push` a `main` actualiza la web en GitHub Pages en un par de minutos.
