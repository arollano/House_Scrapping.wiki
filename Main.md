# Práctica 1: Web scraping

## Descripción

Esta práctica como parte de la asignatura _Tipología y ciclo de vida de los datos_, del Máster en Ciencia de Datos de la Universitat Oberta de Catalunya, tiene un objetivo académico, de familiarización con web scrapping. 

Por ende, se aplicaran técnicas de web scraping mediante el lenguaje de programación Python para extraer así datos de los pisos en venta disponibles en la web [pisos.com](https://www.pisos.com/) y generar un dataset asociado. Toda la información sobre el dataset puede encontrarse en el documento pdf del repositorio.

## Miembros del equipo

La actividad ha sido realizada de por **Ignacio Fernández** & **Alba Rollano**.

## Ficheros del código fuente

* **aux.py**: contiene las funciones que permiten la implementación de web scrapping.
* **main.py**: archivo principal que importa aux.py, iniciando la ejecución del scrapping.
* **.csv**: contiene un ejemplo de la base de datos. El fichero final se encuentra subido en Zenodo.

Para ejecutar el código, es necesario ejecutar el archivo main.py. Se recomienda ejecutarlo en segundo plano, ya que escanea un torno a 1400 ciudades dentro de la web y el procesado le cuesta algunas horas:

`nohup python main.py &`

Las respuestas a las preguntas planteadas se encuentran en el archivo **Práctica 1 - Web Scrapping.pdf** que se encuentra en el directorio principal del repositorio.

## Recursos

1. Lawson, R. (2015). _Web Scraping with Python_. Packt Publishing Ltd. Chapter 2. Scraping the Data.
2. Masip,D. (2010). _El lenguaje Python_. Editorial UOC
3. Subirats,L., Calvo,M. (2019). _Web Scraping_. Editorial UOC

## Doi & Dataset

El resulto del scrapping genera un dataset que se encuentra subido a Zenodo con el siguiente DOI: 10.5281/zenodo.4263693. 

El enlace al dataset es el siguiente:
https://zenodo.org/record/4263693#.X6len8hKiUm