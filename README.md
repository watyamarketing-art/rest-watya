﻿﻿# Watya - Cocina de Origen

Sitio web estático de Watya, adaptado con la base visual del template Massively (HTML5 UP) y contenido orientado al restaurante.

## Ejecutar en local

Usa un servidor local. Ejemplo con Python:

```bash
python -m http.server 8000
```

Luego abre `http://localhost:8000`.

## Estructura

- `index.html`: landing principal.
- `404.html`: pagina de error.
- `pages/experiencia/`: secciones de experiencia, carta, territorio y servicios.
- `pages/reservas-contacto/`: reserva y contacto.
- `assets/css/massively-main.css`: estilo base del template.
- `assets/css/site.css`: personalizacion visual de V2Watya.
- `assets/js/massively-main.js`: comportamiento base del template.
- `assets/js/site.js`: ajustes del sitio (estado activo del menu).
- `assets/img/`: imagenes del restaurante.

## Notas

- El proyecto usa rutas absolutas desde raiz (por ejemplo `/assets/...`).
- Formularios estan en modo estatico y no envian a backend por defecto.

## Despliegue en GitHub Pages

Para desplegar este proyecto en GitHub Pages, asegúrate de configurar el repositorio para que sirva desde la rama `main`.

**Nota importante:** Dado que el sitio utiliza rutas absolutas (`/assets/...`), se recomienda usar un **dominio personalizado** o configurar el repositorio como el sitio principal de usuario (`usuario.github.io`) para evitar errores 404 en los recursos. Si se despliega en un subdirectorio (`usuario.github.io/repo`), será necesario ajustar las rutas a relativas.
