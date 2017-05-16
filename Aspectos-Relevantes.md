# Aspectos Relevantes
## Inicio del proyecto
La idea del proyecto surge del interés en realizar un proyecto con posibilidades de ser utíl y que supusiese una aportación a mi pasión.
El hecho de jugar, ver, disfrutar y en definitiva, vivir el baloncesto me da la oportunidad de observar las necesidades que le pueden surgir a un jugador o equipo amateur o profesional que pueden ser resueltas mediante los conocimientos obtenidos en  el Grado de Ingeniería Informática
## Formación
La elección de usar Scala como lenguaje principal en el proyecto supone un desafio al tener que aprender el lenguaje desde cero, añadido a esto se requiere la adquisición de conocimientos básicos sobre principios de programación funcional.
En una rápida investigación en internet se descubre que el diseñador del lenguaje Martin Odersky ofrece un curso en la plataforma Coursera de Principios de programación funcional en Scala (https://www.coursera.org/learn/progfun1) en el cuál nos registramos e inscribimos gratuitamente, lo cual nos servirá para tener una fuente de información y conocimientos a aplicar en el proyecto
## Decisiones técnicas
### Uso del framework Play Scala
En un primer momento se busco usar el framework de desarrollo web en Scala más amigable y con mayor documentación y ejemplos disponibles, en un inicio se decidio por Lift, pero al sufrir ciertos problemas de compatibilidad con el framework de persistencia Slick se decide usar Play Scala el cual tiene una relación mas reconocida con Slick, esto se observa en el hecho de que la documentación oficial de Play Scala contiene páginas especificas que documentan el uso efectivo de Play Scala con Slick Ej. (https://www.playframework.com/documentation/2.5.x/PlaySlickMigrationGuide#toolbar)
### Versión de Scala y frameworks
Se decide usar las última versión estables de Scala y del resto de elementos y frameworks utilizados, al momento de empezar con el proyecto salia, uno o dos meses antes, la última versión estable del lenguaje, que incluía muchos cambios respecto a la anterior, de manera que el código que podría usarse como ejemplo en caso de encontrar algún obstáculo de difícil resolución escaseaba, lo cual supuso un tiempo bastante considerable de ensayo y error en ciertas operaciones de uso frecuente.
Otro de los problemas encontrados surgía a la hora de seguir trazas de errores ocurridos.
Uno de estos sucedía al intentar mostrar el mensaje de un error recogido, gracias a la comunidad de StackOverflow se descubre que en la librería de Google, más concretamente en el caso que nos ocupa, la clase com.google.inject.Inject el mensaje lanzado por la excepción de la misma era nulo en vez de una cadena vacía, por lo que daba un fallo al llamar a ex.GetMessage
Ejemplo:
 case ex: TimeoutException =>
        Logger.error("Error editando una categoría")
        InternalServerError(ex.getMessage)
    } 
Otro caso, es el error que surge al intentar obtener de un Option un elemento que es None, debido a la manera en la que funcionan los Futures y los Threads en Scala, la excepción que saltaba era un NoSuchELementException sin ningún tipo de información de donde sucede, por lo que encontrar al causante de esta excepción es una tarea a ciegas
En cuanto al framework de Slick, varias son las restricciones que impone sin vistas a ser arregladas en un futuro próximo, como es el hecho, por ejemplo, de limitar la capacidad de mapeo de una tabla a 22 campos, es decir, sólo es capaz de manejar tablas con 22 columnas o menos, esto provocó que hubiese que aumentar la complejidad de la estructura de la Base de Datos.
Otra restricción surgía al recuperar en mapeos, valores de tablas relacionadas, mediante metodos del framework en el mapeo de tabla de los modelos que usaban las claves foráneas, estos metodos se restringian a 2 claves foráneas por mapeo, por lo que la solución por la que se opto fue por la de encadenar múltiples joins que recuperasen la información necesaria a donde no llegase el mapeo de las clases del modelo que extienden de Table.
## Testing
Uno de los problemas que surgian a la hora de testear era que por defecto las consultas realizadas por ScalaTest cerraban la conexión a la base de datos cuando terminaban de ejecutarse, por lo que despues de investigar se consiguio forzar a usar una instancia unica de conexión a la base de datos que no se cerraba extendiendo las clases de tests con OneAppPerSuite, esto nos obligó a cambiar la forma de testear y las funcionalidades que perdiamos de cualquier otra manera de testeo eran totalmente desechables y despreciables para el correcto testeo del funcionamiento de nuestra aplicación asi que la decisión fue un completo éxito.
## Documentación
Para la documentación se decidió usar Markdown como formato de la misma y usar así las Wikis que ofrece el repositorio de GitHub
## Decisiones en la lógica de negocio
### Planificación
El planteamiento de la lógica de negocio en la parte de entrenamientos, tiene su base en la aplicación de varios de los conceptos teóricos mencionados en dicho apartado.
Partiendo del punto de que la carga y todo lo que tiene que ver con ella es uno de los conceptos mas importantes, toda decisión tomada es consecuente con esta base.
La entrada de la variable Intensidad a esta ecuación supone que para el correcto desempeño y evolución del rendimiento de un atleta, el uso del tiempo es vital y para reflejarlo en la aplicación se decidió por seguir una estructura de Plan, Sesión y Serie, siendo una Serie un Ejercicio con uno o varios Volúmenes asociados y las Sesiones y los Planes suponen la organización temporal de estos elementos.
 Lo que se intenta es que el resultado sea la fácil comprensión y visualización de la carga, su intensidad y distribución a lo largo del periodo de tiempo estipulado.
Otro de los conceptos importantes a este efecto es la inclusión de periodos de recuperación entre acciones deportivas, lo cuál se resolvió con la posibilidad de incluirlo en la aplicación como una Marca más o en las notas asociadas a la Serie, al Volumen o a la Marca, a discreción del usuario final.
### Factores de Rendimiento
Para intentar reflejar la información que representa este concepto, la decisión tomada fue la de aportar la mayor cantidad de información sobre el Ejercicio a realizar y de la manera más flexible posible.
Para ello se asociaron al Ejercicio las entidades de Entorno, Categoría y Tipo complementando todo ello con sus campos de Notas y/o Descripción.
En el caso del Entorno se engloban dentro del concepto de factores técnico-materiales, de los cuales, en principio, sólo nos interesa reflejar el de los complejos de actividades de entrenamiento y competición.
En los casos de Categoría y Tipo se decidió crear estas dos entidades para reflejar de manera flexible factores fenotípicos (como los distintos grados de proceso competitivo entre otros) así como otros factores o elementos añadibles a discreción del usuario final. 
