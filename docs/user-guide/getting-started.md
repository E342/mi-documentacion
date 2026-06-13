---
title: Primeros pasos
summary: Instalación y configuración inicial de MkDocs
authors: Erika Sofía Hernández Cortez
date: 2026-06-12
---

# Primeros pasos

## Requisitos

Antes de comenzar, asegúrate de tener instalado lo siguiente:

- **Python 3.8+** — MkDocs requiere Python
- **pip** — Gestor de paquetes de Python

Verifica que estén disponibles con:

```bash
python --version
pip --version
```

## Instalación

### 1. Crea y activa un entorno virtual

```bash
mkdir mi-proyecto
cd mi-proyecto
python -m venv .venv
```

Activa el entorno según tu sistema operativo:

=== "Windows"
    ```bash
    .venv\Scripts\activate
    ```

=== "macOS / Linux"
    ```bash
    source .venv/bin/activate
    ```

!!! warning "Importante"
    Siempre activa el entorno virtual antes de instalar paquetes o ejecutar MkDocs, de lo contrario los paquetes se instalarán de forma global en tu sistema.

### 2. Instala MkDocs y dependencias

```bash
pip install mkdocs mkdocs-material pymdown-extensions
```

Verifica la instalación:

```bash
mkdocs --version
```

Deberías ver algo como:

```
mkdocs, version x.x.x
```

## Primeros pasos

### Crear un nuevo proyecto

```bash
mkdocs new .
```

Esto generará la siguiente estructura:

```
mi-proyecto/
├── docs/
│   └── index.md
└── mkdocs.yml
```

### Iniciar el servidor local

```bash
mkdocs serve
```

Abre tu navegador en [http://127.0.0.1:8000](http://127.0.0.1:8000) para ver tu documentación en tiempo real.

---

Continúa con la [configuración](configuration.md) para personalizar tu proyecto.
