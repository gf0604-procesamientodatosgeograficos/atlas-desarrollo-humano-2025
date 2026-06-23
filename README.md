# Atlas de Desarrollo Humano Cantonal de Costa Rica (edición 2025)

> 🔗 **[Ver la aplicación en vivo](https://mfvargas.shinyapps.io/atlas-desarrollo-humano-2025/)**

Aplicación web interactiva desarrollada con [Shiny](https://shiny.posit.co/) y
[Quarto Dashboards](https://quarto.org/docs/dashboards/) que presenta el **Índice de
Desarrollo Humano (IDH)** cantonal de Costa Rica y sus componentes, con base en la
edición 2025 del [Atlas de Desarrollo Humano Cantonal](https://www.undp.org/es/costa-rica/atlas-de-desarrollo-humano-cantonal-costa-rica)
del Programa de las Naciones Unidas para el Desarrollo (PNUD), que incluye datos hasta 2023.

La persona usuaria elige un **indicador**, una **provincia** y un **año**; el mapa
de coropletas, el gráfico, la tabla y las cajas de valor se actualizan reactivamente.
Los indicadores disponibles son:

- Índice de Desarrollo Humano (IDH)
- Índice de Esperanza de Vida (IEV) y esperanza de vida (años)
- Índice de Conocimiento (IC) y sus componentes (años promedio y años esperados de escolaridad)
- Índice de Bienestar Material (IBM) e ingreso promedio estimado

Es un ejemplo del libro del curso **GF-0604 Procesamiento de datos geográficos**
(Escuela de Geografía, Universidad de Costa Rica). Está inspirada en la
[aplicación interactiva del Atlas de Desarrollo Humano](https://github.com/gf0604-procesamientodatosgeograficos/aplicacion-interactiva-atlas-desarrollo-humano)
basada en una edición anterior, con la estructura y el código alineados a la
[aplicación de riqueza de félidos](https://github.com/gf0604-procesamientodatosgeograficos/2026-i-aplicacion-riqueza-felidos).

## Aplicación publicada

<https://mfvargas.shinyapps.io/atlas-desarrollo-humano-2025/>

## Datos

Los conjuntos de datos están incluidos en este mismo repositorio (carpeta `datos/`),
de modo que es **reproducible** por sí solo (código + datos):

- `datos/cantones.gpkg`: polígonos de los 84 cantones (IGN, EPSG:4326), **sin simplificar**.
  La simplificación se realiza en la aplicación, solo para el despliegue del mapa.
- `datos/indice-desarrollo-humano-2025.xlsx`: indicadores del Atlas por cantón y año
  (2010–2023), una hoja por indicador.

## Desarrollo

```sh
# Ejecutar la aplicación localmente (servidor Shiny)
quarto preview index.qmd
```

En RStudio, abra `index.qmd` y presione **Run Document**.

## Publicación en shinyapps.io

Una aplicación Shiny **no** puede publicarse como página estática en GitHub Pages,
porque necesita un servidor de R en ejecución. Se publica en
[shinyapps.io](https://www.shinyapps.io/) (cuenta `mfvargas`, app `atlas-desarrollo-humano-2025`).

El despliegue es manual y requiere el *token* y el *secret* de la cuenta:

```r
# 1. Pre-renderizar la aplicación (shinyapps espera el HTML ya generado)
quarto::quarto_render("index.qmd")

# 2. Configurar la cuenta de shinyapps.io
rsconnect::setAccountInfo(name = "mfvargas", token = "<TOKEN>", secret = "<SECRET>")

# 3. Desplegar el directorio (incluye datos/ y el HTML pre-renderizado)
rsconnect::deployApp(
  appName     = "atlas-desarrollo-humano-2025",
  forceUpdate = TRUE
)
```

> **Nota:** instale todas las dependencias del `.qmd` (incluido `bsicons`) en el mismo
> entorno desde el que se despliega, para que entren en el *bundle*. El plan gratuito
> de shinyapps.io permite un máximo de 5 aplicaciones.
