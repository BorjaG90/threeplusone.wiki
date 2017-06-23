# Técnicas y herramientas
En este apartado se exponen las diferentes técnicas y herramientas que se han utilizado para el desarrollo del proyecto.
## HTML5
Es la quinta revisión del estándar del lenguaje HTML publicada en su versión final el 28 de Octubre de 2014.
En esta revisión se introducen nuevos elementos semánticos, nuevos atributos de elementos de formulario, elementos gráficos y elementos multimedia. HTML además incluye nuevas etiquetas para visualizar estos contenidos. Con la utilización de HTML5 se reduce la dependencia de plugins que hay que tener instalados para poder ver una página web correctamente.
Nuestro proyecto genera salida en formato HTML y se usarán elementos exclusivos de HTML5 de formulario y gráficos .
## Hoja de Estilos (CSS)
Las hojas de estilos en cascada (Cascading Style Sheets) son conjuntos de reglas asociadas a archivos de texto que describen cómo se van a visualizar los elementos de una página web. Mediante CSS se puede colocar y definir con precisión la apariencia de estos elementos.
Una CSS puede ser interna, externa o en línea, y una página web puede hacer referencia a una o varias hojas de estilo a la vez ii.
Se van a utilizar CSS/Hojas de estilo en cascada externas para dar estilo a los documentos HTML que generemos en nuestro proyecto.
## Navegador Web
Un navegador web es un software que permite al usuario navegar a través de páginas web que obtiene desde un servidor, siendo visualizadas en una pantalla y pudiendo interactuar con el servidor web a través de las mismas.
El protocolo usado para la comunicación entre servidor web y navegador es HTTP, aunque la mayoría de los navegadores también soportan otros protocolos como FTP, Gopher o HTTPS.
Algunos de los navegadores web más populares son Google Chrome, Mozilla Firefox, Safari o Microsoft Edge iii.
El uso de 3+1 se hace a través de un Navegador Web. Durante el desarrollo de la aplicación se ha ido probando la visualización de las páginas HTML en diferentes navegadores, aunque el que  se ha utilizado finalmente ha sido Chrome debido a que es el unico navegador que soporta los input de tipo “date”.
##Servidor Web
Un servidor web es un programa que gestiona una aplicación en el lado del servidor, realizando conexiones bidireccionales o unidireccionales y síncronas o asíncronas con el cliente y generando una respuesta con el cliente en cualquier lenguaje. El código que recibe el cliente suele ser compilado y ejecutado por un navegador web iv. Como hemos mencionado anteriormente, para la transmisión de estos datos se utiliza el protocolo HTTP.
En nuestro caso hemos utilizado como servidor Lightbend Activator.
## Página Web dinámica
Las páginas web dinámicas son aquellas en las que la información visualizada se muestra a partir de peticiones del usuario. Esto quiere decir que el usuario interactúa con la página y los contenidos de esta se actualizan según el usuario visita el sitio.
Las páginas web estáticas por el contrario ofrecen menos contenido y se suelen utilizar para sitios en los que los contenidos no se actualizan en el tiempo, únicamente muestran contenidos fijos.
Las páginas web dinámicas pueden ser desarrolladas en diferentes lenguajes y técnicas de programación, y para modificar contenidos no es necesario entrar al servidor donde está alojada la página. Este tipo de páginas permiten funcionalidades como el acceso a bases de datos, foros, comentarios, etc. Por ello suelen ser utilizadas para que el usuario pueda alterar el diseño, contenidos o la presentación de la página.
Nuestra aplicación consiste en páginas webs dinámicas ya que se trata de un sitio en el que va a haber actualizaciones de datos muy frecuentes.
![Diferencias entre página estática y dinámica](https://raw.githubusercontent.com/BorjaG90/threeplusone/master/docs/memoria/2.png)
## Control de versiones
El control de versiones es un sistema que registra los cambios realizados sobre un archivo o conjunto de archivos a lo largo del tiempo, de modo que puedas recuperar versiones específicas más adelante i.
A la hora de desarrollar software, un sistema de control de versiones permite revertir el proyecto entero a un estado anterior, comparar cambios durante su desarrollo, ver quién realizó los cambios, etc.; además de poder recuperar los archivos fácilmente en caso de pérdida.
![Funcionamiento del control de versiones](https://raw.githubusercontent.com/BorjaG90/threeplusone/master/docs/memoria/3.png)
lgunos de los sistemas más conocidos son CVS, Subversion, Git o SourceSafe.
Para el control de versiones de este proyecto se ha utilizado el siguiente repositorio en Git: https://github.com/BorjaG90/threeplusone.git
## Metodologías ágiles
Las metodologías ágiles consisten en unas técnicas para la gestión de proyectos que permiten adaptar la forma de trabajo a las condiciones del proyecto, consiguiendo flexibilidad e inmediatez durante el desarrollo del mismo.
Mediante el uso de estas metodologías es posible construir el producto al mismo tiempo que se modifican y aparecen nuevos requisitos. De esta manera además de ahorrar tiempo, se trabaja con mayor velocidad y eficiencia.
### Scrum
Scrum es una metodología ágil que establece un modo de trabajo para la gestión de un proyecto. Partiendo de una visión general de lo que se desea obtener, se especifican y detallan las partes de mayor prioridad. 
Se sigue un proceso iterativo e incremental a través de iteraciones (sprints) y revisiones entre los miembros del proyecto. Cada iteración finaliza con la entrega de una parte operativa del producto. En cada reunión se evalúa el trabajo realizado hasta ese punto y se determinan las nuevas tareas a realizar.
![Proceso de Scrum](https://raw.githubusercontent.com/BorjaG90/threeplusone/master/docs/memoria/4.png)
Durante este proyecto se han realizado reuniones cada 1-3 semanas con el tutor, y a medida que se iba avanzando con el proyecto se iban actualizando las versiones del código al repositorio.
## Patrones de diseño
### Patrón Modelo vista controlador (MVC)
El patrón modelo–vista–controlador (MVC) es un patrón de arquitectura de software, que separa los datos y la lógica de negocio de una aplicación de la interfaz de usuario y el módulo encargado de gestionar los eventos y las comunicaciones.
Este patrón de diseño sirve para reducir el esfuerzo de programación necesario en la implementación de sistemas múltiples y sincronizados de los mismos datos. Define tres elementos:
- Modelo: representa y maneja los datos del programa. No tiene conocimiento específico de las vistas ni de los controladores.
- Vista: maneja la representación gráfica de los datos representados por el modelo, interactuando con él.
- Controlador: delegados de las vistas, reciben los eventos de las vistas y actualizan el modelo.
La conexión entre el modelo y sus vistas es dinámica (se produce en tiempo de ejecución)
![Arquitectura MVC ](https://raw.githubusercontent.com/BorjaG90/threeplusone/master/docs/memoria/5.png)
## Control de versiones
### Git
Git es un software de control de versiones diseñado por Linus Torvalds, pensando en la eficiencia y la confiabilidad del mantenimiento de versiones de aplicaciones cuando éstas tienen un gran número de archivos de código fuente i. Se trata de un sistema de control de versiones distribuido, gratuito y de código abierto, diseñado para manejar cualquier tipo de proyecto con velocidad y eficiencia.
Se ha utilizado en este proyecto con el fin de mantener una copia de seguridad ante versiones anteriores del proyecto en caso de fallos o perdida de la información.
Página web de la herramienta:
https://git-scm.com/
### Alternativas estudiadas
Al inicio del proyecto se consideraron otras herramientas de control de versiones además de Git. Estas alternativas son:
#### Subversion
Se trata de un sistema de control de revisiones que se basa en un repositorio central: es como un servidor de archivos que recuerda todos los cambios que se han hecho a los archivos y directorios.
Página web de la herramienta:
http://subversion.apache.org/
## Hosting del repositorio
### GitHub
GitHub es una plataforma de desarrollo colaborativo de software para alojar proyectos utilizando el sistema de control de versiones Git. El código se almacena de forma pública, aunque también se puede hacer de forma privada, creando una cuenta de pago i.
Página web de la herramienta:
https://github.com/
Enlace al repositorio: 
https://github.com/BorjaG90/threeplusone.git
### Alternativas estudiadas
#### BitBucket
Bitbucket es un gestor de código Git y Mercurial para equipos que ofrece cuentas gratuitas y comerciales. Permite la creación de repositorios privados.
Se descartó esta opción por la ventaja que supone la integración de ZenHub con GitHub.
Página web de la herramienta:
https://bitbucket.org/
## Lenguaje de programación
### Scala
Scala es un lenguaje de programación multiparadigma diseñado para integrar características de la programación orientada a objetos y de la programación funcional. La implementación actual corre en la máquina virtual de Java y es compatible con las aplicaciones Java existentes.
Scala es un lenguaje de programación orientado a objetos puro, en el sentido de que cada valor es un objeto. En Scala las funciones son valores de primera clase, soportando funciones anónimas, orden superior, funciones anidadas y curryfing i.
En otros lenguajes los objetos y las funciones son dos conceptos distintos, pero en Scala están entrelazados, por ejemplo, una función es tratada como un objeto. Este aspecto es muy útil en cuanto a la escalabilidad de las aplicaciones.
La plataforma web 3+1 ha sido desarrollada utilizando este lenguaje, versión 2.11.8.
Página web de la herramienta:
https://www.scala-lang.org/
## Frameworks de desarrollo Web
### Play Framework
Play es un entorno de desarrollo web de código abierto para Java y Scala. Puede utilizarse para desarrollar sitios y aplicaciones en ambos lenguajes, ya que Scala puede importar y utilizar librerías de Java sin problemas.
Su principal objetivo es optimizar la productividad de los desarrolladores mediante el uso de convenciones sobre la configuración, la recarga de código de manera inmediata y la visualización de errores en el navegador.
Se ha utilizado la versión 2.5.12 de Play para el desarrollo de la aplicación.
Página web de la herramienta:
https://www.playframework.com/
### Alternativas estudiadas
#### Lift
Lift es un framework para web gratuito y de código abierto que está diseñado para el lenguaje de programación Scala. Lift se basa principalmente en el enfoque llamado "View First" (diseñador amigable) para el desarrollo de páginas web.
Se descartó por su mayor complejidad al instalarlo y por la mayor oferta de herramientas por parte de Play Scala
Página web de la herramienta:
https://www.liftweb.net/
## Frameworks de persistencia
### Slick
Slick es un framework de persistencia para Scala. Permite trabajar con datos almacenados de manera similar a si se estuvieran utilizando colecciones de Scala, mientras que al mismo tiempo ofrece un control total sobre cuándo se produce un acceso a la base de datos y qué datos se transfieren i.
Permite realizar las consultas de base de datos en Scala en lugar de en SQL, y cuenta con un compilador de consultas extensible que puede generar código para diferentes backends.
Se ha utilizado la versión 3.1.0 de Slick.
Página web de la herramienta:
http://slick.lightbend.com/
### Alternativas estudiadas
#### ScalikeJDBC
ScalikeJDBC es una biblioteca de acceso a bases de datos SQL basada en SQL para desarrolladores de Scala. Esta biblioteca además de envolver las API de JDBC, proporciona otras API flexibles y fáciles de usar.
Página web de la herramienta:
http://scalikejdbc.org/
#### Squeryl
Squeryl es un API de base de datos fuertemente tipado y declarativo para manipular objetos de base de datos mediante Scala.
Página web de la herramienta:
http://squeryl.org
## Gestión del proyecto
### ZenHub
ZenHub es una plataforma de gestión de proyectos que integrada en Github funciona como una aplicación nativa en su interfaz.
Esta plataforma permite al programador controlar sus proyecto utilizando paneles de trabajo, conectar con varios repositorios en el panel de tareas y ver todos los temas que requieran atención o tareas que estén pendientes.
Página web de la herramienta:
https://www.zenhub.com/
### Alternativas estudiadas
#### Trello
Trello es un software de administración de proyectos. Empleando el sistema Kanban, para el registro de actividades con tarjetas virtuales organiza tareas, permite agregar listas, adjuntar archivos, etiquetar eventos, agregar comentarios y compartir tableros ii.
Se descartó por que sus funcionalidades son recogidas en GitHub mediante ZenHub.
Página web de la herramienta:
https://trello.com/
## Entorno de desarrollo integrado (IDE)
### IntelliJ Idea + Plugin Scala
IntelliJ IDEA es un entorno de desarrollo integrado (IDE) de aplicaciones. Este entorno de desarrollo analiza el código buscando conexiones entre los archivos e idiomas del proyecto y, con esta información, proporciona ayuda en profundidad al programador, navegación rápida, análisis inteligente de errores y refactorización. Versión 2017.1.2
El Plugin de Scala convierte IntelliJ IDEA en un entorno de desarrollo con todas las funcionalidades para Scala. Además de incluir soporte para este lenguaje, resaltado de errores y depuración, este plugin admite diferentes frameworks iii como el entorno Play que se ha utilizado para este proyecto.
Página web de IntelliJ IDEA:
https://www.jetbrains.com/idea/
Página web del Plugin Scala:
https://plugins.jetbrains.com/idea/plugin/1347-scala
## Documentación
### Open Office
Apache OpenOffice es una suite ofimática libre de código abierto y distribución gratuita que incluye herramientas como procesador de textos, hoja de cálculo, presentaciones, herramientas para el dibujo vectorial y base de datos. Se encuentra disponible en varios idiomas y funciona en todos los sistemas comunes. Almacena todos sus datos en un formato que es un estándar internacional y puede, también, leer y escribir archivos producidos por otros paquetes ofimáticos. Puede ser descargado y utilizado completamente sin cargo para cualquier propósito.
Página web de la herramienta:
https://www.openoffice.org/es/