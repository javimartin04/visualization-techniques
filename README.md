# Visualization Techniques · Trabajo en grupo

## Objetivo

Crear al menos cinco visualizaciones a partir de un mismo conjunto de datos para explorarlo y comunicar los hallazgos.

## Datos

El conjunto de datos seleccionado es el estudio n.º 3584 del Centro de Investigaciones Sociológicas (CIS), *Preelectoral elecciones generales 2026*. La ficha técnica indica que se realizaron 45.074 entrevistas.

El archivo [`MD3584.zip`](MD3584.zip) contiene los microdatos, la ficha técnica (`FT3584.pdf`), el cuestionario (`cues3584.pdf`) y el libro de códigos (`codigo3584.pdf`). Tras descomprimir `MD3584.zip`, descomprime el `3584_csv.zip` que contiene para acceder a `3584_num.csv` (valores codificados) y `3584_etiq.csv` (valores etiquetados). Puedes guardar los archivos descomprimidos en `datos-locales/`, que Git ignora.

La ficha técnica indica qué ponderación aplicar según el ámbito del análisis (`PESO` para el total nacional, `PESOPROV` para las provincias y `PESOCCAA` para las comunidades autónomas).

## Entrega

- **Informe.** Incluid los nombres del equipo, el conjunto de datos y su fuente, la descripción de los datos y de las variables utilizadas, y las transformaciones aplicadas.
- **Para cada visualización.** Indicad qué pregunta responde, por qué elegisteis ese tipo de gráfico y cada canal visual (tamaño, forma, color, etc.), si responde por completo a la pregunta y qué visualización alternativa podría cubrirla y con qué limitaciones.
- **Presentación en clase.** Cubrid el contenido del informe en un máximo de diez minutos. El formato es libre.
- **Archivo final.** Entregad una carpeta comprimida con el informe, las diapositivas, los datos y el código.

El [enunciado original](readme_proyecto.txt) incluye todos los requisitos.

## Trabajo en equipo

Trabajad directamente en `main`. Antes de empezar, ejecutad `git pull --ff-only`. Acordad quién edita cada archivo y subid vuestros commits con `git push`.

