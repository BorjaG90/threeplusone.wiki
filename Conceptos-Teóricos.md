# Conceptos teóricos
En este apartado se exponen conceptos teóricos relacionados con el proyecto.
La estructura consiste en la definición del concepto y su relación con el proyecto.
## Entrenamiento
El entrenamiento es un proceso sistemático dirigido al perfeccionamiento deportivo que sirve para el óptimo desarrollo de las capacidades.
En la evolución del entrenamiento, una parte importante es la aplicación de cargas al deportista y la fatiga producida por estas.
Tras un periodo de recuperación, se produce una adaptación y una mejora del rendimiento.
Este es uno de los conceptos clave del apartado de Entrenamientos de nuestro proyecto, pues las diferentes opciones ofrecidas al usuario corresponden a conceptos englobados en este y detalladas a continuación.
## Rendimiento deportivo
Es la unidad entre la ejecución y el resultado de una sucesión de acciones deportivas, medibles y valorables en base a normas precisas y socialmente estables.
El rendimiento deportivo es el objeto final de nuestro proyecto, incidir en la evolución del mismo en el individuo que es usuario u objeto de la aplicación.
## Intensidad
La intensidad de carga se caracteriza por el valor de cada estímulo y por el trabajo realizado por unidad de tiempo.
El grado de intensidad influye en la dirección del desarrollo de la condición física, debiendo progresar su valor absoluto en transiciones de periodos de tiempo prefijados.
La determinación y distribución de la carga en los ciclos de entrenamiento sólo es posible si se relaciona con un volumen de carga en proporciones que dependen del nivel del atleta.
## Densidad de la carga
Se define como la relación temporal entre el esfuerzo y la fase de recuperación dentro de una sesión de entrenamiento.
La carga y la recuperación se equilibran mejor, armonizándose a través de la intensidad de carga.
Estos dos conceptos anteriormente citados mantienen la relación en la aplicación mediante la libre adición de múltiples registros que permiten guardar información adicional de la ejecución de una acción deportiva. 
## Planificación del entrenamiento
La planificación es el proceso a seguir para poder definir las líneas de orientación del entrenamiento a corto o largo plazo.
Su éxito esta determinado por el estudio precedente a su elaboración, a la ejecución y a la permanente evaluación.
## Proceso Competitivo
Es una forma independiente de la preparación deportiva que influye sobre la maestría técnica, táctica e influye también sobre el desarrollo de cualidades especificas motrices, morales, emocionales, intelectuales, volitivas, etc.
La necesidad, en el desempeño profesional, de identificar acciones deportivas englobadas en la influencia de este concepto, obliga a que sea posible registrarlo en nuestra aplicación, como categoría por ejemplo.
## HTML5
Es la quinta revisión del estándar del lenguaje HTML publicada en su versión final el 28 de Octubre de 2014.
En esta revisión se introducen nuevos elementos semánticos, nuevos atributos de elementos de formulario, elementos gráficos y elementos multimedia. HTML además incluye nuevas etiquetas para visualizar estos contenidos. Con la utilización de HTML5 se reduce la dependencia de plugins que hay que tener instalados para poder ver una página web correctamente. 
Nuestro proyecto genera salida en formato HTML y se usarán elementos exclusivos de HTML5 de formulario y gráficos (como <svg> o <input type=”date”>).
## Hoja de Estilos (CSS)
Las hojas de estilos en cascada (Cascading Style Sheets) son conjuntos de reglas asociadas a archivos de texto que describen cómo se van a visualizar los elementos de una página web. Mediante CSS se puede colocar y definir con precisión la apariencia de estos elementos. 
Una CSS puede ser interna, externa o en línea, y una página web puede hacer referencia a una o varias hojas de estilo a la vez.
Se van a utilizar CSS/Hojas de estilo en cascada externas para dar estilo a los documentos HTML que generemos en nuestro proyecto.
## Navegador Web
Un navegador web es un software que permite al usuario navegar a través de páginas web que obtiene desde un servidor, siendo visualizadas en una pantalla y pudiendo interactuar con el servidor web a través de las mismas.
El protocolo usado para la comunicación entre servidor web y navegador es HTTP, aunque la mayoría de los navegadores también soportan otros protocolos como FTP, Gopher o HTTPS.
Algunos de los navegadores web más populares son Google Chrome, Mozilla Firefox, Safari o Internet Explorer.
El uso de 3+1 se hace a través de un Navegador Web. Durante el desarrollo de la aplicación se ha ido probando la visualización de las páginas HTML en diferentes navegadores, aunque el que  se ha utilizado finalmente ha sido Chrome debido a que es el unico navegador que soporta los input de tipo “date”.
## Servidor Web
Un servidor web es un programa que gestiona una aplicación en el lado del servidor, realizando conexiones bidireccionales o unidireccionales y síncronas o asíncronas con el cliente y generando una respuesta con el cliente en cualquier lenguaje. El código que recibe el cliente suele ser compilado y ejecutado por un navegador web. Como hemos mencionado anteriormente, para la transmisión de estos datos se utiliza el protocolo HTTP.
En nuestro caso hemos utilizado como servidor Lightbend Activator.
## Página Web dinámica
Las páginas web dinámicas son aquellas en las que la información visualizada se muestra a partir de peticiones del usuario. Esto quiere decir que el usuario interactúa con la página y los contenidos de esta se actualizan según el usuario visita el sitio.
Las páginas web estáticas por el contrario ofrecen menos contenido y se suelen utilizar para sitios en los que los contenidos no se actualizan en el tiempo, únicamente muestran contenidos fijos.
Las páginas web dinámicas pueden ser desarrolladas en diferentes lenguajes y técnicas de programación, y para modificar contenidos no es necesario entrar al servidor donde está alojada la página. Este tipo de páginas permiten funcionalidades como el acceso a bases de datos, foros, comentarios, etc. Por ello suelen ser utilizadas para que el usuario pueda alterar el diseño, contenidos o la presentación de la página.
Nuestra aplicación consiste en páginas webs dinámicas ya que se trata de un sitio en el que va a haber actualizaciones de datos muy frecuentes.
## Testing
El testing o pruebas de software son un conjunto de actividades que se realizan para obtener información sobre la calidad de una aplicación desarrollada. El principal objetivo del testing es detectar posibles errores o bugs durante el uso de la aplicación. 
Estas actividades se suelen implementar en el proceso de validación y verificación del software, aunque dependiendo del tipo de pruebas pueden ser implementadas en cualquier otro momento del proceso de desarrollo.
Existen dos tipos de pruebas de software
- Pruebas estáticas/inspecciones de código: se realizan sin ejecutar el código de la aplicación. Se refieren a la revisión de la documentación y el código fuente en busca de fallos.
- Pruebas dinámicas: se ejecuta el código de la aplicación para testar su correcto funcionamiento. Con estas pruebas es posible medir con mayor precisión el comportamiento de la aplicación. 
Las pruebas de software pueden ser manuales o automáticas. En nuestro caso se han realizado pruebas de ambos tipos a medida que se ha ido desarrollando la aplicación. Estas pruebas se refieren a los archivos que se encuentran en el paquete test, donde se han realizado pruebas de integración y de aplicación, el Lightbend Activator nos hace la función de tester devolviéndonos los resultados en un formato visual agradable 
## Control de versiones
El control de versiones es un sistema que registra los cambios realizados sobre un archivo o conjunto de archivos a lo largo del tiempo, de modo que puedas recuperar versiones específicas más adelante.
A la hora de desarrollar software, un sistema de control de versiones permite revertir el proyecto entero a un estado anterior, comparar cambios durante su desarrollo, ver quién realizó los cambios, etc.; además de poder recuperar los archivos fácilmente en caso de pérdida.
Algunos de los sistemas más conocidos son CVS, Subversion, Git o SourceSafe.
Para el control de versiones de este proyecto se ha utilizado el siguiente repositorio en Git: https://github.com/BorjaG90/threeplusone.git