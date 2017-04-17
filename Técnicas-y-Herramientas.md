# Técnicas y herramientas
En este apartado se exponen las diferentes técnicas y herramientas que se han utilizado para el desarrollo del proyecto.
## Metodologías
Las metodologías ágiles consisten en unas técnicas para la gestión de proyectos que permiten adaptar la forma de trabajo a las condiciones del proyecto, consiguiendo flexibilidad e inmediatez durante el desarrollo del mismo.
Mediante el uso de estas metodologías es posible construir el producto al mismo tiempo que se modifican y aparecen nuevos requisitos. De esta manera además de ahorrar tiempo, se trabaja con mayor velocidad y eficiencia.
### Scrum
Scrum es una metodología ágil que establece un modo de trabajo para la gestión de un proyecto. Partiendo de una visión general de lo que se desea obtener, se especifican y detallan las partes de mayor prioridad.
Se sigue un proceso iterativo e incremental a través de iteraciones (sprints) y revisiones entre los miembros del proyecto. Cada iteración finaliza con la entrega de una parte operativa del producto. En cada reunión se evalúa el trabajo realizado hasta ese punto y se determinan las nuevas tareas a realizar.

[Ilustración 1: Proceso de Scrum]
Durante este proyecto se han realizado reuniones cada 1-3 semanas con el tutor, y a medida que se iba avanzando con el proyecto se iban actualizando las versiones del código al repositorio.
## Patrones de diseño
### Modelo Vista-Controlador
El modelo–vista–controlador (MVC) es un patrón de arquitectura de software, que separa los datos y la lógica de negocio de una aplicación de la interfaz de usuario y el módulo encargado de gestionar los eventos y las comunicaciones [2].
Este patrón de diseño sirve para reducir el esfuerzo de programación necesario en la implementación de sistemas múltiples y sincronizados de los mismos datos. Define tres elementos:
Modelo: representa y maneja los datos del programa. No tiene conocimiento específico de las vistas ni de los controladores.
Vista: maneja la representación gráfica de los datos representados por el modelo, interactuando con él.
Controlador: delegados de las vistas, reciben los eventos de las vistas y actualizan el modelo.
La conexión entre el modelo y sus vistas es dinámica (se produce en tiempo de ejecución).

[Ilustración 2: Arquitectura MVC [3]]
## Control de versiones
- Git
	- Git es un software de control de versiones diseñado por Linus Torvalds, pensando en la eficiencia y la confiabilidad del mantenimiento de versiones de aplicaciones cuando éstas tienen un gran número de archivos de código fuente [4]. Se trata de es un sistema de control de versiones distribuido, gratuito y de código abierto, diseñado para manejar cualquier tipo de proyecto con velocidad y eficiencia.
Se ha utilizado en este proyecto con el fin de mantener una copia de seguridad ante versiones anteriores del proyecto en caso de fallos o perdida de la información.
Página web de la herramienta:
https://git-scm.com/

- Otras Herramientas consideradas:
	Al inicio del proyecto se consideraron otras herramientas de control de versiones además de Git. Estas alternativas son:
	- Subversion
	Se trata de un sistema de control de revisiones que se basa en un repositorio central: es como un servidor de archivos que recuerda todos los cambios que se han hecho a los archivos y directorios.
Página web de la herramienta:
http://subversion.apache.org/

## Hosting del repositorio
- GitHub
	- GitHub es una plataforma de desarrollo colaborativo de software para alojar proyectos utilizando el sistema de control de versiones Git. El código se almacena de forma pública, aunque también se puede hacer de forma privada, creando una cuenta de pago.
Página web de la herramienta:
https://github.com/

- Otras Herramientas consideradas: 
	- BitBucket
Bitbucket es un gestor de código Git y Mercurial para equipos que ofrece cuentas gratuitas y comerciales. Permite la creación de repositorios privados.
Página web de la herramienta:
https://bitbucket.org/

## Lenguaje de Programación
- Scala
 Scala es un lenguaje de programación multiparadigma diseñado para integrar características de la programación orientada a objetos y de la programación funcional. La implementación actual corre en la máquina virtual de Java y es compatible con las aplicaciones Java existentes.
Scala es un lenguaje de programación orientado a objetos puro, en el sentido de que cada valor es un objeto. En Scala las funciones son valores de primera clase, soportando funciones anónimas, orden superior, funciones anidadas y currificación.
En otros lenguajes los objetos y las funciones son dos conceptos distintos, pero en Scala están entrelazados, por ejemplo, una función valor es un objeto. Este aspecto es muy útil en cuanto a la escalabilidad de las aplicaciones.
La plataforma web 3+1 ha sido desarrollada utilizando este lenguaje, versión 2.11.8.
Página web de la herramienta:
https://www.scala-lang.org/

## Frameworks de desarrollo Web
- Play Framework
Play es un entorno de desarrollo web de código abierto para Java y Scala. Puede utilizarse para desarrollar sitios y aplicaciones en ambos lenguajes, ya que Scala puede importar y utilizar librerías de Java sin problemas.
Su principal objetivo es optimizar la productividad de los desarrolladores mediante el uso de convenciones sobre la configuración, la recarga de código de manera inmediata y la visualización de errores en el navegador.
Se ha utilizado la versión 2.5.12 de Play para el desarrollo de la aplicación.
Página web de la herramienta:
https://www.playframework.com/

- Otras Herramientas consideradas:
	- Lift
Lift es un framework para web gratuito y de código abierto que está diseñado para el lenguaje de programación Scala. Lift se basa principalmente en el llamado "View First" (diseñador amigable) enfoque para el desarrollo de páginas web.
Página web de la herramienta:
https://www.liftweb.net/

## Frameworks de Persistencia
- Slick
Slick es un framework de persistencia para Scala. Permite trabajar con datos almacenados de manera similar a si se estuvieran utilizando colecciones de Scala, mientras que al mismo tiempo ofrece un control total sobre cuándo se produce un acceso a la base de datos y qué datos se transfieren.
Permite realizar las consultas de base de datos en Scala en lugar de en SQL, y cuenta con un compilador de consultas extensible que puede generar código para diferentes backends.
Se ha utilizado la versión 3.1.0 de Slick.
Página web de la herramienta:
http://slick.lightbend.com/

- Otras Herramientas consideradas:
	- ScalikeJDBC
ScalikeJDBC es una biblioteca de acceso a bases de datos SQL basada en SQL para desarrolladores de Scala. Esta biblioteca además de envolver las API de JDBC, proporciona otras API flexibles y fáciles de usar. Versión???
Página web de la herramienta:
http://scalikejdbc.org/
	- Squeryl
Squeryl es un API de base de datos fuertemente tipado y declarativo para manipular objetos de base de datos mediante Scala.
Página web de la herramienta:
http://squeryl.org
## Gestión del proyecto
- ZenHub
ZenHub es una plataforma de gestión de proyectos que integrada en Github funciona como una aplicación nativa en su interfaz.
Esta plataforma permite al programador controlar sus proyecto utilizando paneles de trabajo, conectar con varios repositorios en el panel de tareas y ver todos los temas que requieran atención o tareas que estén pendientes.
Página web de la herramienta:
https://www.zenhub.com/

- Herramientas consideradas:
	- Trello
Trello es un software de administración de proyectos. Empleando el sistema kanban, para el registro de actividades con tarjetas virtuales organiza tareas, permite agregar listas, adjuntar archivos, etiquetar eventos, agregar comentarios y compartir tableros.
Página web de la herramienta:
https://trello.com/

## Entorno de desarrollo integrado (IDE)
- IntelliJ Idea + plugin Scala
IntelliJ IDEA es un ambiente de desarrollo integrado (IDE) para el desarrollo de aplicaciones. Este entorno de desarrollo analiza el código buscando conexiones entre los archivos e idiomas del proyecto y, con esta información, proporciona ayuda en profundidad al programador, navegación rápida, análisis inteligente de errores y refactorización. Versión???
El Plugin de Scala convierte IntelliJ IDEA en un entorno de desarrollo con todas las funcionalidades para Scala. Además de incluir soporte para este lenguaje, resaltado de errores y depuración, este plugin admite diferentes frameworks como el entorno Play que se ha utilizado para este proyecto.
Página web de IntelliJ IDEA:
https://www.jetbrains.com/idea/
Página web del Plugin Scala:
https://plugins.jetbrains.com/idea/plugin/1347-scala

## Documentación
- Herramienta elegida: OpenOffice Writer, Haroopad
Apache OpenOffice es una suite ofimática libre de código abierto y distribución gratuita que incluye herramientas como procesador de textos, hoja de cálculo, presentaciones, herramientas para el dibujo vectorial y base de datos. Se encuentra disponible en varios idiomas y funciona en todos los sistemas comunes. Almacena todos sus datos en un formato que es un estándar internacional y puede también leer y escribir archivos producidos por otros paquetes de oficina. Puede ser descargado y utilizado completamente sin cargo para cualquier propósito.
Página web de la herramienta:
https://www.openoffice.org/es/

## Testing
- Scalatest
ScalaTest es una de las herramientas más utilizadas para realizar pruebas unitarias en aplicaciones Scala. Esta herramienta incluye una extensa variedad de características, pero no es tan complicado de utilizar debido a que se utiliza de manera muy similar a otros frameworks de pruebas. ScalaTest permite hacer pruebas de código Java y JavaScript además de Scala.
Página web de la herramienta:
http://www.scalatest.org/
- Herramientas consideradas:
	- Junit
Junit es la herramienta utilizada para realizar pruebas unitarias en aplicaciones Java. Esta herramienta permite crear tests unitarios de manera sencilla y rápida.
Página web de la herramienta:
http://junit.org/junit4/

## Servicios de integración continua
## Sistemas de construcción automática del software
## Librerías
## Otras herramientas