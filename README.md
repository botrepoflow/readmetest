::: {align="center"}
`<img src="docs/assets/gituby-banner.png" alt="Gituby — baúl de enlaces de escritorio" width="100%">`{=html}

```{=html}
<p>
```
`<strong>`{=html}Tu baúl personal de repositorios y enlaces
Git.`</strong>`{=html}`<br>`{=html} Guarda, organiza y encuentra tus
repositorios desde una aplicación de escritorio.
```{=html}
</p>
```
```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Vue-3-42b883?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3">`{=html}
`<img src="https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4">`{=html}
`<img src="https://img.shields.io/badge/Tauri-2-24c8db?style=flat-square&logo=tauri&logoColor=white" alt="Tauri 2">`{=html}
`<img src="https://img.shields.io/badge/Platform-Desktop-64748b?style=flat-square" alt="Desktop">`{=html}
```{=html}
</p>
```
:::

------------------------------------------------------------------------

## Gituby

Gituby es un baúl de enlaces de escritorio pensado para mantener tus
repositorios Git organizados y siempre a mano.

Cada repositorio se guarda como una tarjeta con su información y se abre
en tu navegador con un clic. Puedes agrupar enlaces en colecciones,
marcar favoritos, filtrar y buscar sin depender de una cuenta o de un
servicio externo.

**Tus datos permanecen en tu equipo.** Sin cuentas y sin permisos
innecesarios.

## Vista previa

::: {align="center"}
`<img src="docs/assets/gituby-preview.png" alt="Interfaz de Gituby mostrando repositorios organizados en tarjetas" width="100%">`{=html}
:::

## Funcionalidades

-   **Biblioteca de repositorios:** reúne tus enlaces en una sola vista.
-   **Colecciones:** organiza los repositorios por proyecto, categoría o
    cualquier criterio propio.
-   **Favoritos y clasificación:** marca enlaces importantes y conserva
    una sección para los que aún no has organizado.
-   **Búsqueda y filtros:** encuentra repositorios por nombre, etiqueta
    o lenguaje.
-   **Vista en tarjetas o lista:** cambia la presentación de tu
    biblioteca.
-   **Vista previa automática:** al añadir un enlace, Gituby intenta
    obtener su título, descripción e imagen.
-   **Importación y exportación:** crea copias de seguridad de tus
    colecciones y repositorios mediante JSON.
-   **Atajos de teclado:** realiza las acciones habituales sin salir del
    teclado.
-   **Tema visual:** cambia la apariencia desde la barra superior.

## Puesta en marcha

### Requisitos

-   Node.js 20 o superior.
-   Rust estable.
-   Dependencias de sistema necesarias para Tauri.

Consulta los [prerrequisitos oficiales de
Tauri](https://tauri.app/start/prerequisites/) para instalar las
dependencias correspondientes a tu sistema operativo.

### Instalación

Clona el repositorio y entra en el directorio del proyecto:

``` bash
git clone <URL_DEL_REPOSITORIO>
cd gituby
```

Instala las dependencias:

``` bash
npm install
```

### Desarrollo

Genera los iconos de Tauri a partir del icono de la aplicación. Este
paso solo es necesario la primera vez o cuando cambies el icono:

``` bash
npm run tauri icon app-icon.png
```

Inicia la aplicación de escritorio:

``` bash
npm run tauri dev
```

Para ejecutar únicamente la interfaz en el navegador:

``` bash
npm run dev
```

La interfaz estará disponible en `http://localhost:1420`.

### Verificación y compilación

Comprueba los tipos de TypeScript y Vue:

``` bash
npm run typecheck
```

Genera el instalador de escritorio:

``` bash
npm run tauri build
```

## Atajos de teclado

  -----------------------------------------------------------------------
  Atajo                               Acción
  ----------------------------------- -----------------------------------
  `Ctrl / ⌘ + K`                      Enfocar el buscador

  `Ctrl / ⌘ + N`                      Añadir repositorio

  `Ctrl / ⌘ + G`                      Buscar repositorios en GitHub y
                                      añadirlos

  `Ctrl / ⌘ + V`                      Pegar un enlace de GitHub o GitLab
                                      y crear una tarjeta en la colección
                                      activa

  `Ctrl / ⌘ + Enter`                  Guardar dentro del modal

  `Ctrl / ⌘ + clic`                   Seleccionar tarjetas

  `Ctrl / ⌘ + A`                      Seleccionar todos los elementos
                                      visibles

  Clic derecho                        Abrir el menú contextual de una
                                      tarjeta o colección

  `Esc`                               Cerrar modal, menú o selección
  -----------------------------------------------------------------------

## Configuración

Las opciones se encuentran en el botón de configuración de la
aplicación.

### Datos

Puedes exportar todas tus colecciones y repositorios a un archivo JSON o
importar una copia anterior.

Durante la importación:

-   Se omiten los repositorios que ya existen, comparando sus enlaces.
-   Se omiten las colecciones que ya existen, comparando sus nombres.
-   Se muestra el progreso de la operación.
-   Puedes cancelar o deshacer la importación.

### Tarjetas

Permite ocultar las descripciones o las etiquetas de las tarjetas. Este
ajuste solo modifica su presentación: las etiquetas continúan
disponibles para los filtros.

### Atajos

Consulta desde la aplicación la lista de combinaciones de teclado
disponibles.

## Notas de funcionamiento

-   La aplicación comienza con la biblioteca vacía; no incluye
    colecciones ni repositorios de demostración.
-   Los datos de versiones anteriores que pertenecían a una colección de
    ejemplo se limpian al iniciar. Los enlaces reales de esa colección
    pasan a **Sin clasificar**.
-   Al añadir un enlace, Gituby intenta obtener el título, la
    descripción y la imagen `og:image` mediante el plugin HTTP de Tauri,
    evitando las restricciones CORS del navegador.
-   En el modo de desarrollo web, la lectura de metadatos puede verse
    limitada por CORS. En ese caso, la interfaz permite introducir la
    información manualmente.
-   Se respeta la preferencia del sistema `prefers-reduced-motion`.

------------------------------------------------------------------------

::: {align="center"}
**Gituby** · Tu biblioteca de repositorios, en tu equipo.
:::
