# Ejemplo de migración de AP Emails Template a MJML

## Conclusión del análisis

El sistema descrito en `APLATAM.md` no usa una sola tecnología: combina Eleventy,
Nunjucks, Markdown, Sass, `inline-css` y utilidades de imágenes para terminar
produciendo HTML de email basado en tablas.

MJML puede simplificar la capa de presentación, porque genera las tablas
compatibles, estilos inline y reglas responsivas a partir de componentes como
`mj-section`, `mj-column`, `mj-text` y `mj-button`. Sin embargo, MJML no reemplaza
por sí mismo estas funciones:

- edición de campañas en Markdown;
- lógica, macros y ciclos de Nunjucks;
- colección y generación de múltiples páginas de Eleventy;
- optimización o publicación de imágenes;
- sustitución de variables y envío del correo.

Por eso hay dos estrategias posibles:

1. **MJML puro:** un archivo `.mjml` por campaña, parciales con `mj-include` y
   variables que sustituye la plataforma de envío. Es la opción implementada en
   este ejemplo.
2. **Nunjucks + MJML:** conservar Nunjucks cuando existan ciclos, condiciones o
   muchas variantes, y usar MJML como formato de salida en lugar de construir
   tablas manualmente. Es más apropiado si el repositorio original tiene muchas
   campañas configuradas mediante datos.

## Equivalencias

| Implementación anterior | Equivalencia en este ejemplo |
| --- | --- |
| Eleventy escribe en `public/` | MJML CLI escribe en `dist/` |
| Layout Nunjucks base | `campania-maestria.mjml` |
| Includes y macros Nunjucks | `mj-include` y parciales `.mjml` |
| Configuración visual Nunjucks/Sass | `mj-attributes`, `mj-class` y `mj-style` |
| Tablas HTML manuales | `mj-section`, `mj-column` y `mj-group` |
| CTA macro | `mj-button` |
| Sass responsive | Responsive generado por MJML más media queries puntuales |
| `inline-css` | Estilos inline generados durante la compilación de MJML |
| Variables de campaña | Marcadores `{{nombre}}`, `{{programa}}`, etc. |
| `eleventy-img` | Pipeline externo; MJML solo referencia la URL final |

## Archivos del ejemplo

```text
src/aplatam/
├── campania-maestria.mjml
└── includes/
    ├── configuracion.mjml
    ├── header.mjml
    └── footer.mjml
```

La plantilla conserva conceptos importantes del proyecto descrito: ancho de
600 px, header y footer reutilizables, tokens compartidos, CTA, diseño responsive,
modo oscuro y campos de personalización.

## Compilación

Para compilar todos los ejemplos:

```bash
npm run build
```

Para compilar solamente la campaña migrada:

```bash
npm run predist
npm run build:aplatam
```

El resultado se genera en:

```text
dist/aplatam-maestria.html
```

Para visualizarlo:

```bash
npx serve dist
```

Durante la edición se puede mantener la campaña en compilación continua:

```bash
npm run watch:aplatam
```

## Variables de personalización

El HTML compilado conserva marcadores como `{{nombre}}` y `{{programa}}`. La
sintaxis real debe adaptarse a la plataforma de envío. Para una previsualización
local se pueden reemplazar temporalmente por datos ficticios; no conviene hacer
ese reemplazo en la fuente que se entrega a producción.

## Alcance de una migración real

Antes de migrar todo el repositorio original se necesita inventariar las macros,
variantes de header/footer, bloques Markdown, variables de la plataforma y
campañas que aún puedan regenerarse. Después conviene migrar primero una campaña
representativa, comparar su HTML en los clientes objetivo y solo entonces crear
los componentes compartidos definitivos.
