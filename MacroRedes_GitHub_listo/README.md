# Macro-redes regionales de salud para campañas preventivas territoriales en el Perú

## Objetivo del proyecto
Diseñar e implementar un sistema reproducible de integración territorial y *clustering* espectral (mediante la matriz Laplaciana $L = D - A$ y $L_{\text{sym}}$) sobre establecimientos de salud activos de **RENIPRESS (SUSALUD, octubre 2026)** y defunciones registradas de **SINADEF (MINSA, 2023)**, con el fin de identificar macro-redes funcionales que orienten campañas preventivas y vigilancia epidemiológica.

## Descripción de los cuadernos incluidos
- **`MacroRedes_Campanas_Preventivas.ipynb`**: cuaderno principal autocontenido que abarca marco conceptual con ecuaciones formales, arquitectura orientada a objetos (POO), exploración inicial y limpieza antes y después, estadísticos descriptivos, matriz de covarianza, distribuciones empíricas, dos ejemplos numéricos propios (grafo conexo de 5 nodos y desconectado de 4 nodos), integración `many_to_one` por UBIGEO, grafo disperso con `BallTree`/CSR, valor de Fiedler, *clustering* espectral ($K = 6$), evaluación de estabilidad, tabla conciliada de campañas preventivas y tablero interactivo Dash.

## Obtención de datos oficiales
Debido al tamaño del archivo de SINADEF (`383.5 MB`), los archivos originales de `data/raw/` no se versionan en el repositorio. Para reproducir el cuaderno, los archivos oficiales se obtienen desde el Portal Nacional de Datos Abiertos y se ubican en `data/raw/`:
1. `RENIPRESS_30-10-2026.csv` — [Portal Nacional de Datos Abiertos (RENIPRESS)](https://www.datosabiertos.gob.pe/dataset/registro-nacional-de-entidades-prestadoras-de-servicios-de-salud-renipress)
2. `fallecidos_sinadef.csv` — [Portal Nacional de Datos Abiertos (SINADEF)](https://www.datosabiertos.gob.pe/dataset/informaci%C3%B3n-de-fallecidos-del-sistema-inform%C3%A1tico-nacional-de-defunciones-sinadef-ministerio)

## Resultados principales

- 19.860 establecimientos analizados y seis macro-redes propuestas.
- Grafo conexo con 191.915 aristas; coeficiente Silhouette de 0,6905 y ARI de 1 en las ejecuciones comparadas.
- Las agrupaciones son propuestas de planificación; no representan redes oficiales ni prueban beneficios clínicos.
- La mortalidad corresponde a 2023 y la infraestructura a octubre de 2026. Las proporciones de defunciones no son tasas poblacionales.

## Estructura del repositorio

```text
MacroRedes_Campanas_Preventivas.ipynb
README.md
requirements.txt
.gitignore
data/
  Diccionario_Datos_SINADEF.xlsx
  Diccionario_de_datos_RENIPRESS.pdf
  raw/
    README.md
```

Los resultados guardados del notebook se pueden consultar sin descargar las bases. Las figuras interactivas pueden requerir una ejecución local o en Colab. Para reproducir los resultados exactos, utilizar las mismas versiones de los CSV del proyecto; las fuentes públicas pueden actualizarse.

## Ejecución rápida
- **Google Colab:** suba esta carpeta con `data/raw/` a `Mi unidad` de Google Drive, abra `MacroRedes_Campanas_Preventivas.ipynb` y seleccione **Entorno de ejecución → Ejecutar todo**.
- **VS Code (local):** abra la carpeta raíz del repositorio, descargue ambos CSV y colóquelos en `data/raw/`. Seleccione el intérprete de Python del notebook y, en la terminal del mismo entorno, instale las dependencias:

  ```bash
  python -m pip install -r requirements.txt
  ```

  Abra el notebook y presione **Run All**. La sección 2 verifica las dependencias y el cuaderno también incluye la instalación de `nbformat`.

