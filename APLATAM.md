# AP Emails Template

Generador estático de plantillas HTML para correo electrónico. El nombre proviene del paquete `ap_emails_template` y la descripción `AP Emails Template Installation` declarados en `package.json`.


## Descripción general

El proyecto permite construir correos promocionales y transaccionales a partir de contenido Markdown, plantillas Nunjucks y estilos Sass. Eleventy procesa esas fuentes, compone cabeceras, contenido y pies reutilizables, convierte el Markdown extendido en tablas compatibles con clientes de correo, inserta estilos CSS y entrega archivos HTML en `public/`.

El contenido fuente actual incluye ejemplos de los módulos disponibles y campañas de maestrías y especializaciones de Universidad Continental. Sus usuarios principales son desarrolladores o equipos creativos que preparan HTML de email a partir de diseños y contenido de campaña.


## Características principales

- Generación de HTML para email mediante Eleventy 11ty.
- Contenido en Markdown con atributos y tablas avanzadas.
- Plantillas y macros Nunjucks reutilizables para headers, footers, CTA, listas, tablas, imágenes y espaciadores.
- Configuración de variantes de cabecera y pie para maestrías y especializaciones.
- Sass compilado por documento, estilos responsivos y soporte opcional de modo oscuro.
- Inserción de CSS y formateo del HTML generado.
- Optimización de imágenes locales mediante `@11ty/eleventy-img`; las imágenes externas conservan su URL.
- Variables de personalización dentro de las plantillas de campaña, por ejemplo los campos de nombre y programa que debe sustituir la plataforma de envío.

## Stack tecnológico

| Tecnología | Uso dentro del proyecto |
| ---------- | ----------------------- |
| Node.js | Runtime de la configuración y las utilidades de compilación. |
| npm | Instalación de dependencias y ejecución de scripts. |
| Eleventy 1.0.2 | Generador estático; lee `src/` y escribe en `public/`. |
| Nunjucks | Layouts, includes, macros, shortcodes y composición de módulos. |
| Markdown-it | Renderizado del contenido Markdown. |
| markdown-it-attrs | Clases y atributos dentro del Markdown. |
| markdown-it-multimd-table | Tablas Markdown multilínea, sin encabezado y con `rowspan`. |
| Sass 1.53.0 | Compilación de estilos generales, responsivos y de modo oscuro. |
| inline-css | Procesamiento de CSS para el HTML de email. |
| js-beautify | Formato final del HTML generado. |
| @11ty/eleventy-img | Conversión y compresión de imágenes locales. |

Las versiones exactas anteriores son las resueltas actualmente por `package-lock.json`; los rangos declarados se encuentran en `package.json`.

## Arquitectura del proyecto

Es una aplicación Node.js monolítica de generación estática, sin frontend interactivo, backend, API ni base de datos. La arquitectura está organizada por capas de plantillas:

1. Los documentos Markdown de `src/` definen front matter y bloques de contenido.
2. Los layouts e includes Nunjucks transforman esos bloques en tablas HTML para email.
3. Sass, Markdown-it y las transformaciones de Eleventy preparan estilos y HTML.
4. La utilidad de imágenes procesa recursos locales cuando una plantilla los referencia.
5. Eleventy escribe los artefactos en `public/`.

## Estructura de carpetas

```text
emails-ap-3/
├── src/
│   ├── _content/
│   │   └── general_config.njk
│   ├── _data/
│   │   ├── enviroment.js
│   │   └── main.json
│   ├── _includes/
│   │   ├── common/
│   │   ├── components/
│   │   ├── css/
│   │   ├── modules/
│   │   └── base.njk
│   ├── _layouts/
│   ├── especializaciones/
│   ├── maestrias/
│   ├── index.md
│   ├── table_cells.md
│   └── text_list_cta.md
├── utils/
│   └── optimizeImage.js
├── public/
│   ├── aol/
│   ├── ap/
│   ├── css/
│   ├── especializaciones/
│   ├── maestrias/
│   ├── pucmm/
│   ├── uft/
│   ├── ulatina/
│   └── usmp/
├── .eleventy.js
├── .eleventyignore
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

- `src/`: fuentes que Eleventy procesa.
- `src/_content/`: objetos Nunjucks compartidos para colores, espaciado, headers, footers y variantes de componentes.
- `src/_data/`: datos globales y exposición de `ELEVENTY_ENV` a las plantillas.
- `src/_includes/components/`: primitivas de tablas HTML y componentes reutilizables.
- `src/_includes/modules/`: composiciones de alto nivel seleccionadas por cada bloque de contenido.
- `src/_includes/css/`: configuración Sass y estilos generales, inline, responsivos y de modo oscuro.
- `src/_layouts/`: esqueletos de documento con o sin header/footer.
- `src/maestrias/` y `src/especializaciones/`: fuentes de campañas en formato Markdown/Nunjucks.
- `utils/`: procesamiento de imágenes locales.
- `public/`: salida de compilación y archivos HTML históricos versionados. Una compilación no reconstruye necesariamente todo su contenido.

## Diagrama de arquitectura

```mermaid
flowchart LR
    A[Autor de plantillas] --> M[Markdown y front matter<br/>src]
    M --> E[Eleventy]
    N[Layouts, módulos y macros<br/>Nunjucks] --> E
    D[Datos y configuración<br/>Nunjucks y JSON] --> E
    S[Estilos Sass] --> E
    I[Imágenes locales] --> O[eleventy-img]
    O --> E
    E --> T[Markdown-it]
    E --> C[Compilación Sass e inline-css]
    T --> H[HTML de email en public]
    C --> H
    X[Imágenes externas referenciadas] --> H
```

## Módulos o componentes principales

| Componente | Ubicación | Responsabilidad y relación | Estado aparente |
| ---------- | --------- | -------------------------- | --------------- |
| Contenido de campañas | `src/maestrias/`, `src/especializaciones/` | Declara el layout, variante de header/footer y bloques que consumen los módulos. | Compila actualmente. |
| Ejemplos de módulos | `src/index.md`, `src/table_cells.md`, `src/text_list_cta.md` | Demuestra el uso del sistema de bloques, tablas, listas y CTA. | Compila actualmente. |
| Layouts | `src/_layouts/` | Selecciona el documento base completo o vacío. | En uso. |
| Componentes base y core | `src/_includes/components/` | Genera tablas, filas, celdas, espaciadores, contenido, CTA, header y footer. | En uso. |
| Módulos | `src/_includes/modules/` | Configura y ensambla componentes según el `file` indicado en cada `setBlock`. | En uso; existen variantes `_old` conservadas. |
| Configuración visual | `src/_content/general_config.njk`, `src/_includes/css/` | Centraliza tokens visuales, configuraciones de componentes y Sass. | En uso. |
| Pipeline de Eleventy | `.eleventy.js` | Define rutas, Markdown, eventos, transformaciones, shortcodes y filtros. | Funcional con avisos de deprecación en Node.js moderno. |
| Optimización de imágenes | `utils/optimizeImage.js` | Produce imágenes locales optimizadas en `public/images/` y conserva referencias externas. | Implementado; no hay imágenes locales versionadas en `src/`. |
| Salidas históricas | `public/aol/`, `public/ap/`, `public/pucmm/`, `public/uft/`, `public/ulatina/`, `public/usmp/` | Conserva plantillas ya generadas para varias marcas. | No se encontró fuente equivalente para regenerarlas. |

## Requisitos previos

- Node.js. El repositorio no fija una versión mediante `engines`, `.nvmrc` u otro archivo; las dependencias bloqueadas de Eleventy y Sass requieren Node.js 12 o superior.
- npm. No se especifica una versión concreta.
- Acceso de red durante la instalación de dependencias.
- Acceso a los hosts externos de imágenes si se desea previsualizar las plantillas con todos sus recursos.

No se requieren base de datos, Docker ni servicios locales adicionales.

## Instalación

1. Clona el repositorio declarado en `package.json`:

   ```bash
   git clone https://github.com/TecnologiaSistemas/11ty-emails-v2.git
   ```

2. Entra al directorio clonado:

   ```bash
   cd 11ty-emails-v2
   ```

3. Instala exactamente las dependencias bloqueadas:

   ```bash
   npm ci
   ```

No hay migraciones, generación de clientes ni preparación de base de datos.

## Configuración

- `.eleventy.js`: configura `src/` como entrada, `public/` como salida, los motores Nunjucks/Markdown, shortcodes, filtros, Sass, CSS inline y formato HTML.
- `.eleventyignore`: excluye contenido bajo `src/deprecated/`, `src/pending/` y archivos Markdown de `src/_content/`.
- `src/_data/main.json`: contiene datos globales no secretos usados por las plantillas.
- `src/_content/general_config.njk`: centraliza tokens y variantes de componentes; debe revisarse al adaptar una marca.
- `src/_includes/css/base/_config.scss`: define paleta, tipografía y utilidades Sass.
- El front matter de cada `.md` selecciona layout, permalink, header, footer, responsividad y, cuando aplica, modo oscuro.

Los archivos incluyen enlaces, datos de contacto e imágenes externas específicos de campañas. Revísalos antes de reutilizar o distribuir una plantilla.

## Variables de entorno

No existen archivos `.env.example`, `.env.sample` ni carga de secretos. Solo se encontró esta variable:

| Variable | Requerida | Descripción |
| -------- | --------- | ----------- |
| `ELEVENTY_ENV` | Sí | Selecciona el contexto de compilación. Los scripts npm la establecen automáticamente y la configuración la consulta para resolver imágenes locales. |

La configuración aplica `trim()` directamente, por lo que ejecutar Eleventy fuera de los scripts npm sin definir esta variable provoca un error.

## Comandos disponibles

| Comando | Descripción |
| ------- | ----------- |
| `npm run watch` | Inicia Eleventy en desarrollo, silencioso e incremental. |
| `npm run watch-log` | Inicia Eleventy en desarrollo mostrando el registro normal. |
| `npm run build` | Genera la salida de producción en `public/`. |
| `npm run debug` | Ejecuta una compilación de desarrollo con el registro de depuración habilitado. |
| `npm test` | Ejecuta el `dryrun` de Eleventy para comprobar que las plantillas pueden procesarse sin escribir HTML. Los hooks aún pueden escribir CSS; no contiene aserciones unitarias. |

No hay scripts de lint, formato, validación de tipos, migraciones ni generación de código.

## Ejecución en desarrollo

Inicia el servidor incremental:

```bash
npm run watch
```

Para ver el registro completo:

```bash
npm run watch-log
```

Eleventy mostrará en la terminal la URL de previsualización. El repositorio no configura explícitamente un puerto. No hay aplicaciones o servicios independientes que deban iniciarse por separado.

## Base de datos

El proyecto no utiliza una base de datos ni contiene esquemas, migraciones o semillas.

## Pruebas y calidad de código

Valida el procesamiento de las plantillas sin generar HTML:

```bash
npm test
```

Genera todos los documentos actuales como verificación adicional:

```bash
npm run build
```

No se encontraron archivos de pruebas ni configuración de un framework de testing. Tampoco hay lint, formatter o validación de tipos configurados. Con versiones modernas de Node.js, estos comandos pueden mostrar avisos de deprecación provenientes de la cadena de dependencias bloqueada.

Aunque usa `--dryrun`, `npm test` ejecuta hooks y shortcodes que pueden actualizar CSS bajo `public/`; revisa el estado de Git después de usarlo.

## Convenciones del proyecto

- JavaScript CommonJS (`require` y `module.exports`) para configuración y utilidades.
- Archivos de contenido en Markdown con front matter YAML y expresiones Nunjucks.
- Componentes de bajo nivel en `components/` y composiciones consumibles en `modules/`.
- HTML de email basado en tablas, con un contenedor principal de 600 px y estilos responsivos opcionales.
- Bloques declarados con los paired shortcodes `setBlock` y `setVar`; el contenido interno usa la sintaxis delimitada `-:` / `:-` procesada por los módulos.
- Tokens Sass y clases utilitarias para color, tamaño de fuente, alineación, espaciado y visibilidad móvil.
- Nombres técnicos mayoritariamente en inglés y contenido de campaña en español.

No se encontraron reglas formales de formato, lint, imports, commits o ramas.

## Flujo de trabajo

El repositorio no define una guía de contribución específica. Un flujo mínimo compatible es:

1. Crea una rama de trabajo:

   ```bash
   git switch -c nombre-del-cambio
   ```

2. Modifica fuentes en `src/`, configuración o utilidades según corresponda.
3. Ejecuta la validación y la compilación:

   ```bash
   npm test
   npm run build
   ```

4. Revisa tanto el HTML generado como la previsualización en los clientes de correo objetivo.
5. Comprueba qué archivos se incluirán:

   ```bash
   git status --short
   git diff
   ```

6. Crea el commit y abre un pull request siguiendo las reglas del equipo, pendientes de documentación en este repositorio.

## Compilación y producción

Genera los HTML y CSS de producción:

```bash
npm run build
```

El resultado se escribe en `public/`. No existe un servidor de producción: son archivos estáticos destinados a revisión o integración con una plataforma de email. La carga a esa plataforma, la sustitución de variables de campaña y las pruebas de compatibilidad entre clientes no están automatizadas ni documentadas.

## Despliegue

No se encontraron workflows de CI/CD, Dockerfiles, infraestructura, configuración de hosting ni scripts de despliegue. El procedimiento de publicación está **pendiente de documentación** y debe aclarar también la advertencia «NO PUBLICAR» del README anterior.

## Seguridad

- No almacenes credenciales ni tokens en Markdown, Nunjucks, Sass o archivos generados.
- Revisa enlaces, teléfonos, correos y campos de personalización antes de distribuir cada campaña.
- Los HTML dependen de recursos remotos; valida el dominio, disponibilidad y autorización de cada imagen externa.
- `public/` puede contener datos de campañas históricas. Confirma su vigencia y autorización antes de publicarlo o compartirlo.
- La configuración de producción puede convertir referencias de imágenes locales en URLs del dominio indicado por la plantilla; verifica esas URLs antes del envío.

## Problemas conocidos o pendientes

- Aclarar el alcance de «NO PUBLICAR» y documentar aprobación, entrega y despliegue.
- Definir y fijar versiones soportadas de Node.js y npm.
- Actualizar la cadena de dependencias que emite avisos de deprecación en Node.js moderno.
- Incorporar pruebas con aserciones y verificaciones automatizadas de lint/formato si el proyecto continúa activo.
- Determinar cuáles archivos históricos de `public/` deben conservarse y dónde están sus fuentes.
- Normalizar nombres con caracteres acentuados: existen rutas visualmente iguales con distintas representaciones Unicode, lo que puede producir duplicados según el sistema de archivos.
- Documentar la plataforma de envío, la sintaxis exacta de sus variables de personalización y la matriz de clientes de correo soportados.

## Contribución

Antes de proponer cambios:

- parte de una rama dedicada;
- conserva la estructura de tablas requerida por los clientes de email;
- actualiza las fuentes, no solo los archivos de `public/`, cuando exista una fuente equivalente;
- ejecuta `npm test` y `npm run build`;
- revisa visualmente las salidas y evita incluir secretos o datos no autorizados;
- explica en el pull request qué plantillas y salidas fueron afectadas.

No se encontró un archivo `CONTRIBUTING.md` ni una plantilla de pull request.

## Licencia

`package.json` declara la licencia **ISC**. No se encontró un archivo `LICENSE` con el texto completo, por lo que conviene añadirlo para aclarar formalmente los términos de uso y distribución.

## Notas adicionales

- `package.json` identifica el paquete como `ap_emails_template`, mientras que la URL del repositorio usa el nombre `11ty-emails-v2` y el directorio de trabajo puede tener otro nombre.
- `public/` está versionado y también es el destino de compilación. Revisa el diff después de generar para no mezclar cambios de campañas no relacionadas.
- Las carpetas ignoradas `src/pending/` y `src/deprecated/` no existen actualmente en el árbol versionado.
