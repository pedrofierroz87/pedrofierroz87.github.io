# pedrofierroz87.github.io

Página académica personal de Pedro Fierro, hecha con [Quarto](https://quarto.org).

## Trabajar en RStudio

1. Abrir `pedrofierroz87.github.io.Rproj`.
2. Pestaña **Build → Render Website** (o en la consola: `quarto::quarto_preview()`).

## Dónde está cada cosa

| Qué | Archivo |
|---|---|
| Menú, colores, pie de página | `_quarto.yml`, `custom.scss`, `styles.css` |
| Inicio y bio | `index.qmd` |
| Lista de papers (datos) | `data/publications.yml` |
| Libros y capítulos | `books.qmd` |
| Columnas y videos | `media.qmd` |
| CV | `files/PedroFierro_CV.pdf` (reemplazar el archivo) |
| PDFs open access | `files/papers/`, `files/books/` |

**Agregar un paper:** copiar un bloque en `data/publications.yml` (los más nuevos arriba).
Si es open access, poner el PDF en `files/papers/` y agregar `pdf:` y `oa: true`.

## Publicar

Los archivos fuente están en la rama `main`. En cada push a `main`, el workflow
`.github/workflows/publish.yml` renderiza el sitio y lo deja en la rama `master`,
que es la que sirve GitHub Pages. No editar `master` a mano: se sobrescribe.
