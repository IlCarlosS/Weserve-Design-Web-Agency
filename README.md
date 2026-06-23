# Weserve - UX/UI Agency Portfolio

Weserve es una página web estática diseñada para una agencia ficticia de diseño y consultoría UX/UI. Este proyecto sirve como un portafolio frontend para demostrar habilidades en maquetación moderna, diseño responsivo y optimización de rendimiento.

### Actualización 1.0.1
- Mejoras en la accesibilidad web (index.astro, Footer,astro).
- Cambio del icono de la pagina.

## Características Principales

*   **Diseño 100% Responsivo:** Adaptación fluida desde dispositivos móviles hasta pantallas Ultra Wide, utilizando un enfoque *Mobile-First*.
*   **Navegación Optimizada:** Implementación de scroll horizontal oculto nativo en móviles para el Navbar, mejorando la experiencia de usuario sin saturar la pantalla.
*   **Interactividad sin JavaScript Pesado:** Uso de etiquetas HTML nativas como `<details>` y `<summary>` para el acordeón de Preguntas Frecuentes (FAQs), garantizando accesibilidad y tiempos de carga ultrarrápidos.
*   **Arquitectura de Componentes:** Código modular y reutilizable para facilitar la escalabilidad y el mantenimiento.

## Tecnologías Utilizadas

*   **[Astro](https://astro.build/):** Framework web principal. Elegido por su velocidad, su capacidad para generar sitios estáticos (SSG) y su excelente experiencia de desarrollo basada en componentes.
*   **[Tailwind CSS](https://tailwindcss.com/):** Framework de utilidades CSS para un estilizado rápido, coherente y directamente en el marcado, eliminando la necesidad de archivos CSS o SASS externos voluminosos.
*   **HTML5 / CSS3 Puro:** Utilizado para ajustes finos y específicos, como la manipulación del comportamiento nativo del scrollbar.

##  Estructura del Proyecto

El proyecto sigue una estructura limpia y estandarizada de Astro:

```text
📦 weserve-agency
 ┣ 📂 public/              # Archivos estáticos accesibles públicamente
 ┃ ┣ 📂 icons/             # Iconos SVG (redes sociales, utilidades)
 ┃ ┣ 📂 images/            # Imágenes de servicios, mockups y fondos
 ┣ 📂 src/                 # Código fuente del proyecto
 ┃ ┣ 📂 components/        # Componentes UI reutilizables
 ┃ ┃ ┣ 📜 Footer.astro
 ┃ ┃ ┗ 📜 Navbar.astro
 ┃ ┗ 📂 pages/             # Rutas de la aplicación
 ┃   ┣ 📜 index.astro      # Landing page principal (Home)
 ┃   ┣ 📜 services.astro   # Página de Servicios, Metodología y Precios
 ┃   ┗ 📜 contact.astro    # Página de contacto
 ┣ 📜 package.json         # Dependencias y scripts del proyecto
 ┣ 📜 tailwind.config.cjs  # Configuración del tema de Tailwind
 ┗ 📜 README.md            # Documentación del proyecto

## Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |