### Actualización
La discrepancia en el número de negativos descrita en la sección "Posibles Errores" ha sido corregida en la base de datos publicada el 20 de Marzo.


### Referencias

**Base de datos**: el archivo CSV publicado el 14/Marzo/2020 por la DGE en la url
https://www.gob.mx/salud/documentos/datos-abiertos-152127

**Diccionario**: los archivos XLS publicados por la DGE en la url
https://www.gob.mx/salud/documentos/datos-abiertos-152127

**Mapa**: mapa publicado en la misma fecha (14/Marzo/2020) también por la DGE en la url
https://ncov.sinave.gob.mx/mapa.aspx

**CTD**: se refiere al Comunicado Técnico Diario publicado en la misma fecha por la DGE en la url
https://www.gob.mx/salud/documentos/coronavirus-covid-19-comunicado-tecnico-diario-238449 

### Observaciones 
El número total de casos positivos, casos sospechosos, y defunciones, coinciden para las tres fuentes (Base de datos, mapa y CTD) con las siguientes cantidades totales:

* Confirmados: 5,399
* Sospechosos: 10,792
* Defunciones: 406

El mapa, CTD, y la base de datos coinciden también en las cantidades de defunciones por entidad federativa.

El mapa y la base de datos coinciden en las cantidades de casos confirmados y casos sospechosos por entidad federativa. El CTD no incluye casos confirmados o sospechosos de manera desagregada por entidad federativa.

### Posibles Errores

El mapa y el CTD coinciden en el número total de casos negativos hasta la fecha en cuestión: 
_**23,900**_

La base de datos, sin embargo, contiene **_25,402_** casos negativos. 
Identificamos a los casos negativos por tener el valor "2" en el campo "RESULTADO", como se indica en el diccionario de datos.


### Posibles Mejoras
* No se incluye un campo para la fecha en la que se reciben los resultados del laboratorio. Este valor sería de gran utilidad ya que los casos "nuevos", defunciones "nuevas", tanto para las conferencias de prensa de nuestro país, como para la práctica en [otros países](https://github.com/CSSEGISandData/COVID-19) se basan en la fecha en la que se recibe/publica el resultado de laboratorio, y no la fecha de inicio de síntomas, ni la fecha de ingreso a unidad de atención médica.

* El campo "FECHA_ACTUALIZACIÓN" que se define en el Diccionario como: "La base de datos se alimenta diariamente, esta variable permite identificar la fecha de la ultima actualización.", contiene la fecha de actualización de todo el archivo. Este campo sería útil si indicara la fecha de actualización de ese registro en específico, de tal manera que permitiría identificar fácilmente a los registros de la base de datos que fueron modificados en el día en cuestión.

– Mario Romero (mario@romero.fm)