## Descripción:

Esta práctica se ha realizado bajo el contexto de la asignatura Tipología y ciclo de vida de los datos, perteneciente al Máster en Ciencia de Datos de la Universitat Oberta de Catalunya. En ella, se aplican técnicas de web scraping mediante el lenguaje de programación Python para crear un dataset con datos de las últimas 20 temporadas de la liga de futbol de 1ª División Española. Este dataset resultante se combina con datos recogidos de la api de AEMet referente a las temperaturas y precipitaciones de los últimos 20 años en España. El dataset resultante es una integración de estos dos dataset más otros dos (de pueblos y provincias) que sirven de nexo de unión.

## Equipo:

Esta actividad ha sido realizada por **Ramón Cotillas Jiménez** y **Alejandro Ruiz Plaza**

## Ficheros:

* **code/11codmun.xls:** Fichero con la relación de municipios y códigos por provincias. Fuente: https://www.ine.es/daco/daco42/codmun/codmun11/11codmunmapa.htm
* **code/Futbol.ipynb:** Notebook en python que contiene el código con el que se genera el dataset Partidos.csv.
* **code/Integration.ipynb:** Notebook en python que contiene el código con el que se integran los dataset intermedios y se genera el dataset final.
* **code/Partidos.csv:** Dataset Intermedio con datos futbolísticos.
* **code/Pruebas_Geopy.ipynb:** Notebook en python que contiene el código de prueba para usar la apy Geopy para integrar por ciudad y no por provincias, tal y como finalmente se ha hecho (se ha decidido conservar este notebook para que sirva de punto de partida a una posible mejora, y para que refleje el esfuerzo dedicado).
* **code/get_mediciones_clima_aemet_rango_fechas.ipynb:** Notebook en python que contiene el código para generar los ficheros JSON con la climatología.
* **code/get_mediciones_clima_aemet_rango_fechas_test.ipynb:** Este notebook de python contiene el código para generar los JSON, pero adaptado a la integración por ciudad (se ha decidido conservar este notebook para que sirva de punto de partida a una posible mejora, y para que refleje el esfuerzo dedicado).
* **code/mediciones_XXXX.json:** Archivos JSON intermedios con las mediciones de temperatura y precipitaciones por zona, provincia y fecha para el año del titulo en España.
* **code/provinces_es.csv:** Fichero con la relación de provincias y sus códigos. Fuente: https://gist.github.com/JustDevZero/139ad12e822c79496769
* **docs/M2851_prac1_final.pdf:** Memoria de la práctica con las respuestas a los apartados solicitados en la asignatura.
* **result/csv/stats_and_clima_1div_es_2000_2020.csv:** Dataset Final resultado de combinar los datasets intermedios. 
 
## Recursos:

* Subirats, L., Calvo, M. (2018). Web Scraping. Editorial UOC.
* Masip, D. El lenguaje Python. Editorial UOC.
* Lawson, R. (2015). Web Scraping with Python. Packt Publishing Ltd. Scraping the Data.



