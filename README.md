# PIB Predictivo RD

Estimación del crecimiento del PIB y alerta temprana de desaceleración económica en República Dominicana.

Proyecto final del módulo de Python · Samsung Innovation Campus

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Javier-Salcedo-profesor005/RD-B---Equipo-1---Predictivo-RD/blob/main/01_preparacion_datos.ipynb)

## De qué trata

El dato oficial del PIB se publica tiempo después de que termina cada trimestre. En este proyecto usamos Python y
datos públicos para estimar ese crecimiento antes de que salga el dato oficial y para avisar, con reglas sencillas,
si la economía se está frenando.

Es un trabajo académico. Las estimaciones no sustituyen las cifras oficiales del Banco Central.

## Objetivos

Leer y ordenar datos económicos oficiales, analizarlos con gráficas, estimar el crecimiento trimestral del PIB con
un modelo estadístico sencillo y presentar los resultados de forma que cualquier persona pueda entenderlos.

## Fuentes de datos

Los archivos están en `data/raw/`, tal como se descargaron.

| Dato | Institución | Archivo |
|---|---|---|
| PIB real trimestral | Banco Central (BCRD) | `pib_2018.xlsx` |
| IMAE mensual | BCRD | `imae_2018.xlsx` |
| Remesas | BCRD | `Remesas_6.xlsx` |
| Llegadas de pasajeros por aeropuertos | Ministerio de Turismo | `1. Flujo migratorio.xlsx` |
| Recaudación de impuestos | DGII | `Recaudación-Efectiva,DGII,2017-2026.xlsx` |
| Personas ocupadas (formal e informal) | BCRD, encuesta ENCFT | `2_1_Sectores_Rama.xlsx` |
| Pobreza monetaria | Oficina Nacional de Estadística (ONE) | `población-por-condición-de-pobreza-monetaria.xlsx` |

En la carpeta hay otros archivos descargados de las mismas instituciones (PIB por actividad y por gasto, crédito,
líneas de pobreza) que el cuaderno no utiliza.

## Herramientas

Python con `pandas`, `numpy`, `matplotlib` y `openpyxl`. No usamos inteligencia artificial.

## El modelo, en pocas palabras

El IMAE es un indicador mensual del Banco Central. Al revisar los datos vimos que el promedio de sus tres meses es
igual al PIB del trimestre. Por eso:

- Si el trimestre ya tiene sus **tres meses** de IMAE, el crecimiento del PIB se calcula directamente. Eso no es una
  predicción.
- Si solo tiene **uno o dos meses**, usamos una **regresión lineal múltiple**:

  `PIB estimado = a + b × (IMAE de los meses disponibles) + c × (PIB del trimestre anterior)`

Para saber si el modelo sirve, lo probamos con datos del pasado: para cada trimestre desde 2015 calculamos la fórmula
usando solo los trimestres anteriores, estimamos y comparamos con el dato oficial. El error promedio (MAE) se compara
con el de un método muy simple: suponer que el PIB crece igual que el trimestre anterior. Los resultados están en la
sección 6 del cuaderno.

## Cómo ejecutarlo en Google Colab

1. Abre `01_preparacion_datos.ipynb` en Colab (con el botón de arriba o desde GitHub).
2. Elige **Entorno de ejecución → Ejecutar todo**.

El cuaderno descarga los datos del repositorio por su cuenta, muestra el análisis y las gráficas, y al final genera y
descarga `dashboard.html`.

Para ejecutarlo en una computadora, basta abrir el cuaderno desde la carpeta del proyecto con Jupyter o VS Code.

## El dashboard

`dashboard.html` es una página que resume el proyecto: el último crecimiento oficial del PIB, las estimaciones, el
estado de la alerta, la gráfica del PIB oficial frente al estimado, los indicadores económicos, empleo y pobreza, y
las limitaciones. Se abre con doble clic en cualquier navegador y no necesita internet. Lo genera el cuaderno con
los resultados calculados.

## Estructura

```text
01_preparacion_datos.ipynb   Cuaderno con todo el proyecto
dashboard.html               Resumen visual generado por el cuaderno
data/raw/                    Archivos originales
data/processed/              Tablas limpias que genera el cuaderno
```

## Integrantes

Equipo 1 · RD-B - Economistas:

Jean Carlos
Luis Arias
Yameli Martínez
Willensón Guillén