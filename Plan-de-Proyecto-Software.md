# Plan de proyecto software
## Introducción
## Planificación temporal
### Sprint 0 (02/02/2017-16/02/2017)
En este sprint se presento la idea del proyecto y se marcaron las pautas para establecer el desarrollo de la misma.

Como objetivos se marcó el aprendizaje del lenguaje Scala, y de los diferentes frameworks a utilizar, lo cual se realiza con el comienzo de un proyecto en el que se van aglutinando los conocimientos según se van adquiriendo aplicados a un ejemplo muy simple cercano a la idea del proyecto.
El establecimiento de las herramientas del entorno de desarrollo y gestión del proyecto.
Y por último comenzar a definir la estructura básica del proyecto, funcionalidades a conseguir y requisitos básicos
### Sprint 1 (17/02/2017-23/02/2017)
En este sprint se realiza el primer prototipado de la aplicación y se presentan las primeras versiones del modelo Entidad-Relación de la aplicación.

En el apartado de aprendizaje se consiguen resolver problemas varios sobre el funcionamiento Relacional del framework de persistencia y relacionados con el propio lenguaje
### Sprint 2( 24/02/2017-02/03/2017)
En este sprint se continua con el modelado Entidad-Relación y con el modelado Relacional, se cuenta con la ayuda del doctorando por la Universidad de León Miguel Aranzana Juarros que nos clarifica y expone conceptos sobre ejercicios y su area de influencia y aplicabilidad, para reflejar luego con mayor detalle y en mayor amplitud toda la gama de ejercicios y entrenamientos posibles que un usuario quiera incluir
### Sprint 3 (11/03/2017-16/03/2017)
En este sprint se ultiman los modelos Entidad-Relación y Relacional, simplificándolos lo máximo posible sin perder flexibilidad

También se añaden tests al proyecto de aprendizaje, con lo cual se da por cerrada la tarea de Aprendizaje, habiendo realizado una aproximación a la mayoría de aspectos a tocar en el proyecto final
### Sprint 4 (17/03/2017-24/03/2017)
Comienzo con el desarrollo de las interfaces de gestión básica de las diferentes entidades, realizando las funciones básicas (Añadir, Modificar, Borrar y Mostrar)
### Sprint 5 (25/03/2017-31/03/2017)
Se continua con el desarrollo de las interfaces de gestión básica
### Sprint 6 (1/04/2017-7/04/2017)
Por limitaciones del framework de persistencia Slick, se modifica la estructura de la BD, añadiendo tablas intermedias reduciendo el número de claves foráneas en cada tabla y se modifica la identificación de tablas que tenían relación en identificación
### Sprint 7 (8/04/2017-21/04/2017)
Se termina el desarrollo de las páginas de gestión básica de Ejercicios, Series y Registros de manera simple
### Sprint 8(22/04/2017-26/04/2017)
Se avanza en la documentación y en la wiki en paralelo
Se modifican los estilos de la página
### Sprint 9(27/04/2017-10/05/2017)
Se realiza el formulario gráfico de entrada del ejercicio de lanzamiento o "ShotChart"
Se añaden filtros de claves foráneas en Partidos
Se elimina Number de la tabla Player y se añade en Contracts, se modifican todos los formularios asociados
### Sprint 10(11/05/2017-18/05/2017)
Se añaden los ids de Competition y Group a Inscriptions en la BD para facilitar filtrados y búsquedas y se modifican los formularios asociados
Se detecta un error general en campos vacíos que pueden ser nulos, se modifican Controladores y DAOs, de manera que estos campos sean listados dinámicamente y no enviados por el controlador, reduciendo el tiempo de carga y evitando errores en la visualización
Añadido filtrado por claves foráneas de Inscriptions
## Sprint 11(19/05/2017-24/05/2017)
Se crean las páginas de visualización de Competiciones, Equipos y Partidos que muestran estadísticas agrupadas de cada elemento y elementos relacionados de una manera mas ordenada.
## Sprint 12(25/05/2017-01/06/2017)
Se da un impulso a la documentación y se realizan enlaces a la visualización de partidos y modificación de estilos, tambien se añaden restricciones a los campos de tipo fecha.
## Sprint 13(02/06/2017-08/06/2017)
Se añaden sesiones a la aplicación, de manera que redirige a la página de Login si no se ha ingresado previamente en la misma, se terminan las restricciones de campos de tipo númerico y restricciones sobre el formulario de lanzamiento de tiro.
Se continua con la documentación.