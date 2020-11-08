## Descripción

Esta práctica se ha realizado bajo el contexto de la asignatura Tipología y ciclo de vida de los datos, perteneciente al Máster en Ciencia de Datos de la Universitat Oberta de Catalunya. En ella, se aplican técnicas de web scraping mediante el lenguaje de programación Python para crear un dataset con datos de las últimas 20 temporadas de la liga de futbol de 1ª División Española. Este dataset resultante se combina con datos recogidos de la api de AEMet referente a las temperaturas y precipitaciones de los últimos 20 años en España. El dataset resultante es una integración de estos dos dataset más otros dos (de pueblos y provincias) que sirven de nexo de unión.

## Equipo

Esta actividad ha sido realizada por **Ramón Cotillas Jiménez** y **Alejandro Ruiz Plaza**

## Ficheros

* **code/11codmun.xls:** Fichero con la relación de municipios y códigos por provincias. Fuente: https://www.ine.es/daco/daco42/codmun/codmun11/11codmunmapa.htm
* **code/Futbol.ipynb:** Notebook en python que contiene el código con el que se genera el dataset Partidos.csv.
* **code/Integration.ipynb:** Notebook en python que contiene el código con el que se integran los dataset intermedios y se genera el dataset final.
* **Partidos.csv:** Dataset Intermedio con datos futbolísticos.
* **Pruebas_Geopy.ipynb:** Notebook en python que contiene el código de prueba para usar la apy Geopy para integrar por ciudad y no por provincias, tal y como finalmente se ha hecho (se ha decidido conservar este notebook para que sirva de punto de partida a una posible mejora, y para que refleje el esfuerzo dedicado).
* **get_mediciones_clima_aemet_rango_fechas.ipynb:** Notebook en python que contiene el código para generar los ficheros JSON con la climatología.
* **get_mediciones_clima_aemet_rango_fechas_test.ipynb:** Este notebook de python contiene el código para generar los JSON, pero adaptado a la integración por ciudad (se ha decidido conservar este notebook para que sirva de punto de partida a una posible mejora, y para que refleje el esfuerzo dedicado).
* **mediciones_XXXX.json:** Archivos JSON intermedios con las mediciones de temperatura y precipitaciones por zona, provincia y fecha para el año del titulo en españa.
 



