---
title: Configuración
summary: Configuración del archivo mkdocs.yml y comandos útiles
authors: Erika Sofía Hernández Cortez
date: 2026-06-12
---

# Configuración

## El archivo `mkdocs.yml`

El archivo `mkdocs.yml` es el núcleo de tu proyecto. Controla el nombre del sitio, el tema, la navegación y los plugins activos.

Ejemplo de configuración básica:

```yaml
site_name: Mi Proyecto de Documentación
site_description: Documentación con MkDocs
site_author: Tu Nombre

theme:
  name: material
  language: es
  palette:
    primary: pink
    accent: purple

nav:
  - Inicio: index.md
  - Acerca de: about.md
  - Guía de usuario:
      - Primeros pasos: user-guide/getting-started.md
      - Configuración: user-guide/configuration.md

plugins:
  - search

markdown_extensions:
  - pymdownx.highlight
  - pymdownx.superfences
  - admonition
  - toc:
      permalink: true
```

## Estructura de navegación (`nav`)

La sección `nav` define el menú del sitio. Siempre referencia archivos que existan dentro de la carpeta `docs/`.

```yaml
nav:
  - Inicio: index.md
  - Guía:
      - Primeros pasos: user-guide/getting-started.md
      - Configuración: user-guide/configuration.md
```
## Explicación de la configuración


* **`site_name`**: Define el nombre del sitio, el cual se muestra en el encabezado y en la pestaña del navegador.

* **`theme`**: Especifica el tema visual que utilizará la documentación, permitiendo personalizar su apariencia y funcionalidades.

* **`nav`**: Organiza la estructura de navegación del sitio, indicando el orden y las páginas que aparecerán en el menú.

* **`plugins`**: Habilita funcionalidades adicionales para MkDocs, como búsquedas, generación automática de contenido u otras extensiones.

* **`markdown_extensions`**: Agrega características avanzadas al lenguaje Markdown, como tablas mejoradas, bloques de código con resaltado de sintaxis, pestañas y otros elementos enriquecidos.

## Ejecución

### Modo desarrollo (con recarga automática)

```bash
mkdocs serve
```

El sitio estará disponible en `http://127.0.0.1:8000` y se actualizará automáticamente cada vez que guardes un archivo.

### Generar el sitio estático

```bash
mkdocs build
```

Esto genera la carpeta `site/` lista para desplegarse en cualquier servidor web.


## Comandos útiles

| Comando          | Descripción                                      |
|------------------|--------------------------------------------------|
| `mkdocs new .`   | Crea la estructura inicial del proyecto          |
| `mkdocs serve`   | Inicia el servidor local con recarga automática  |
| `mkdocs build`   | Genera el sitio estático en la carpeta `site/`   |
| `mkdocs --version` | Muestra la versión instalada de MkDocs         |

---

!!! tip "Consejo"
    Usa `mkdocs serve` durante el desarrollo para ver los cambios en tiempo real, y reserva `mkdocs build` únicamente cuando vayas a publicar el sitio.
