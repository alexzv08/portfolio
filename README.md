# Portfolio · Alejandro de la Torre

Portfolio personal de desarrollador frontend y full stack (React, TypeScript, Node.js).

Versión actual: una sola página estática (`index.html`), sin dependencias ni paso de compilación.

## Qué incluye

- Portada con un campo de puntos en canvas que reacciona al cursor.
- Experiencia, proyectos y stack con los iconos de cada tecnología.
- Laboratorio con 8 experimentos de interacción hechos a mano, sin librerías: rayos X con `mask-image`, texto que se descifra, ondas en una rejilla, física 2D con colisiones, input que se desintegra en partículas, blob líquido con filtro SVG, linterna y tarjeta holográfica.

## Desarrollo local

Abre `index.html` en el navegador o sírvelo con cualquier servidor estático:

```bash
npx serve .
```

## Despliegue

En Vercel: importa este repositorio sin framework y sin comando de build. La raíz del proyecto es la del repositorio.

## Próximos pasos

Migrar a Astro con un archivo Markdown por proyecto y una página de caso de estudio para cada uno.

## Saber qué empresa abrió el portfolio

Manda a cada empresa un enlace distinto: `https://tu-dominio/?ref=nombre-empresa`.

- El `ref` se normaliza (minúsculas, sin tildes, guiones, máx. 40 caracteres) y se guarda en `sessionStorage`.
- Se envía a Vercel Web Analytics como página virtual: `/ref/empresa` al entrar y `/ref/empresa/proyectos`, `/ref/empresa/contacto`… al llegar a cada sección.
- Todas se agrupan bajo la ruta `/ref/[empresa]` en el panel de Analytics.
- Las visitas sin `ref` cuentan como `/` normal.

Requiere activar **Analytics** en el proyecto de Vercel. Analytics no identifica personas: sabes que alguien abrió el enlace de esa empresa, no quién.
