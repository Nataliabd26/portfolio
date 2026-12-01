# Natalia Blanco — Portfolio Profesional

Portfolio personal desarrollado con **Astro**, **HTML5**, **CSS3**, **Tailwind CSS v4**, **JavaScript (ES6+)** y **Alpine.js**, diseñado como carta de presentación técnica para roles de **Full-Stack Developer**, **Data Analytics / Data Engineering** y desarrollo de aplicaciones.

🌐 **Web en vivo:** [https://bynataliablanco-dev.vercel.app](https://bynataliablanco-dev.vercel.app)

---

## Perfil y enfoque

- **Doble Graduada en DAM y DAW** con base en los dos primeros cursos de **Ingeniería Informática (UCLM)**.
- Experiencia práctica en entornos de **Data & IA** (procesos ETL con Pentaho Data Integration, SQL en Oracle 12c y MySQL, automatización y reporting), desarrollo móvil **Android** y entornos logísticos automatizados.

---

## Qué constituye el proyecto y qué ha sido necesario para realizarlo

El portfolio está construido como una aplicación web estática en Astro con estilos y comportamientos interactivos integrados en el código fuente:

- **Estructura y marcado (`HTML5` dentro de `src/pages/index.astro`):**
  - Documento en español (`lang="es"`) con desplazamiento suave (`scroll-smooth`), barra de navegación fija con enlaces a secciones y acceso directo al CV, secciones principales y pie de página.
- **Estilos y diseño visual (`CSS3` + `Tailwind CSS v4`):**
  - Integración de Tailwind CSS v4 mediante `@tailwindcss/vite` en `astro.config.mjs` e importación en `src/styles/global.css` (`@import "tailwindcss";` y variables `@theme`).
  - Clases utilitarias de Tailwind para maquetación *responsive* (`grid`, `flex`, `md:`, `lg:`, `sm:`), degradados, desenfoques y bordes.
  - Bloque `<style is:global>` en `src/pages/index.astro` con animaciones (`@keyframes heroReveal`), transiciones de aparición (`reveal-slide`), tarjetas interactivas de tecnologías (`.tech-tag`) con *tooltips* (`::after`) y ocultación con `[x-cloak]`.
- **Tipografías e iconos:**
  - Fuentes **Space Grotesk** y **Plus Jakarta Sans** cargadas desde Google Fonts, junto con tipografía monoespaciada (`font-mono`) para etiquetas técnicas y bloques de estado.
  - Iconografía mediante SVG inline, iconos de **Simple Icons** (`cdn.jsdelivr.net`) para las herramientas del ecosistema y archivos en `public/` (`favicon.ico`, `favicon.svg`).
- **Interactividad y lógica cliente (`JavaScript ES6+` + `Alpine.js`):**
  - Script en `src/pages/index.astro` que gestiona `history.scrollRestoration`, un `<canvas>` de fondo animado con partículas/estrellas (`#starsCanvas`), cursor personalizado en escritorio (`#customCursor`), inclinación 3D e iluminación dinámica en `#card3D` / `#cardGlow` y `IntersectionObserver` para activar las animaciones de entrada.
  - **Alpine.js** (cargado vía CDN con `defer`) mediante directivas `x-data`, `@click`, `:class`, `x-show` y `x-transition` para cambiar entre las pestañas del caso de estudio.
- **Recursos estáticos y configuración del entorno:**
  - Carpeta `public/` con la fotografía de perfil (`perfil.jpg`), el currículum (`NataliaBlanco_CV.pdf`) y los favicons (`favicon.ico` y `favicon.svg`).
  - Configuración del proyecto en `package.json`, `package-lock.json`, `astro.config.mjs`, `tsconfig.json` y `.gitignore`.

---

## Secciones del portfolio y de qué trata cada una

- **Cabecera / Navegación (`<nav>`):** Marca `BYNAT.DEV`, accesos directos a **Sobre Mí**, **Trayectoria**, **Ecosistema** y **Evolución**, y botón de acceso rápido al **CV .PDF**.
- **Portada / Hero:** Presentación principal con etiqueta de estado (`FULL STACK DEVELOPER | DATA ANALYTICS`), titular con el nombre **Natalia Blanco**, resumen del perfil (Full-Stack, doble graduación en DAM y DAW, con base en Ingeniería Informática), botones de descarga del CV, GitHub y LinkedIn, y enlace **Explorar Perfil**.
- **1. Sobre Mí (`#sobre-mi`):** Fotografía de perfil en marco circular, resumen de trayectoria académica y profesional (base en Ingeniería Informática en la UCLM, doble grado DAM/DAW, paso por entornos logísticos automatizados y experiencia en Data & IA), etiquetas temáticas (`#FullStack`, `#DataEngineering`, `#DataAnalyst`, `#IndustrialAutomation`) y datos personales de contacto (Novés, Toledo; teléfono y correo electrónico).
- **2. Experiencia y Formación (`#experiencia`):** Línea de tiempo organizada en filas comparativas entre experiencia profesional y educación académica:
  - *Experiencia:* **Técnica en Data & IA** en Inetum (ETL con Pentaho Data Integration, SQL en Oracle 12c y MySQL, Jenkins y Power BI), **Desarrolladora Android** en IES Julio Verne (app nativa de gestión interna con control de horarios, partes de incidencias y base de datos local) y **Operadora de Logística** en Laboratorios Indas / Joma Sport (líneas automatizadas, inventario, stock y trazabilidad).
  - *Formación:* **Técnico Superior en DAW** (IES Julio Verne, 2025-2026), **Técnico Superior en DAM** (IES Julio Verne, 2023-2025) y **Grado en Ingeniería Informática (1º y 2º)** (UCLM, 2019-2022).
- **3. Ecosistema Técnico y Certificaciones (`#habilidades`):** Catálogo visual de capacidades agrupadas en **Lenguajes de Programación** (Java, Kotlin, JavaScript, PHP, Python, SQL, C#, Node.js), **Desarrollo Web / Frontend** (Angular, HTML5, CSS3, Tailwind CSS), **Bases de Datos & Almacenamiento** (Oracle 12c, MySQL InnoDB, MongoDB, DWH/DMs), **Herramientas & Tecnologías** (Pentaho PDI, Power BI, Android Studio, DBeaver, Postman), **DevOps & Cloud** (Jenkins, Docker, Git/GitHub, OCI Cloud), **Desarrollo Móvil & Multimedia** (Android Studio, Kotlin, Unity), **Otras Herramientas** (autenticación y autorización en SSOO, Windows, Linux, macOS) y el bloque de **Certificaciones Oficiales del Ecosistema** (Python I & II de Cisco Academy, Programa de Inteligencia Artificial de la Cámara de Comercio, Quantum Programming Foundations de QANSWER, Impresión 3D y Competencias Digitales, Aptis de inglés y Español nativo).
- **4. Evolución / Caso de Estudio (`#proyectos`):** Recorrido interactivo con pestañas y tarjeta 3D que muestra la evolución técnica a través de tres proyectos:
  - **Fase 01 — AutoZen Móvil (DAM):** Aplicación Android nativa de gestión de alquiler de vehículos bajo arquitectura MVVM y control de acceso por roles (Cliente, Asesor Operativo, Gestor de Filial y Administrador General), con Java/Kotlin, PHP, MySQL, Volley API y Glide.
  - **Fase 02 — AutoZen Web + IA (DAW):** Reingeniería hacia una SPA con Vanilla JavaScript (ES6+), PHP orientado a objetos con PDO, MySQL, Tailwind CSS, reglas de negocio y validación en interfaz (como el bloqueo de Bizum por encima de 1.000 € o contratos en modo solo lectura) y un chatbot asíncrono con la **API de Gemini**.
  - **Fase 03 — Equilibrio (Full-Stack):** Planificador de productividad y bienestar con **Node.js**, **Express**, operaciones CRUD asíncronas mediante `Fetch API` y persistencia en archivo JSON (`fs/promises`), con *roadmap* hacia **MongoDB** y autenticación con **JWT**.
- **Cierre / Pie de Página:** Botones de acceso al CV (PDF), GitHub y LinkedIn, y *footer* con el aviso de autoría y el stack base (`ASTRO + TAILWIND V4`).

---

## Stack del proyecto

- **Framework:** [Astro](https://astro.build/) (`^7.0.4`)
- **Marcado y estilos:** HTML5, CSS3 y [Tailwind CSS v4](https://tailwindcss.com/) (`^4.3.2` + `@tailwindcss/vite`)
- **Lenguajes y librerías en cliente:** JavaScript (ES6+), Canvas API, Intersection Observer y [Alpine.js](https://alpinejs.dev/) (`v3.x.x`)
- **Tipografías e iconos:** Google Fonts (*Space Grotesk* y *Plus Jakarta Sans*), SVG y Simple Icons
- **Despliegue:** [Vercel](https://vercel.com/)

---

## Ejecución en local

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev

# Compilar para producción
npm run build

# Previsualizar la compilación de producción
npm run preview
```