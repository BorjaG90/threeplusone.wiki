# MANUAL DEL PROGRAMADOR
En este anexo se describe la documentación técnica de programación, que incluye instalación del entorno de desarrollo, estructura de la aplicación, obtención, configuración, compilación y ejecución
## Estructura de Directorios
- / - Directorio raíz de la aplicación que contiene el fichero README y el fichero build.sbt que indica las dependencias y configuraciones necesarias para compilar el proyecto
- /app/ – Módulo de la aplicación
- /app/mcgrady/ - Módulo correspondiente al sistema de gestión de partidos
- /app/kobe/ - Módulo correspondiente al sistema de gestión de entrenamientos
- /conf – Directorio que contiene archivos de configuración relacionados con la conexión a la base de datos, el enrutamiento y el paso de mensajes
- /project – Directorio que contiene más archivos de configuración para la compilación del proyecto y su desarrollo en distintos IDEs
- /public – Directorio que contiene recursos de la aplicación como imágenes, hojas de estilos y _scripts_
- /test – tests de aplicación y de integración
## Manual de Instalación
El siguiente manual tiene como fin explicar como replicar el entorno de desarrollo de la aplicación.

A continuación se explica como instala y configurar los distintos elementos, obtener el código fuente del proyecto, compilarlo y ejecutarlo.

En este caso mostraremos como realizarlo para sistemas operativos basados en Ubuntu.
### Java 1.8
Realizaremos la instalación de este componente mediante la terminal con las siguientes instrucciones:

`$ sudo add-apt-repository ppa:webupd8team/java`

Con este comando añadimos el repositorio a los repositorios de Ubuntu.

`$ sudo apt-get update`

Para actualizar los repositorios del Sistema Operativo.

`$ sudo apt-get install oracle-java8-installer`

Ejecutando esta línea comenzara la instalación de Java, durante la cual nos pedirá aceptar sus términos, condiciones y licencias que, por si hubiera alguna dificultad, se realiza mediante tabulación e Intro para seleccionar y aceptar el botón de la terminal:

Para comprobar que esta correctamente instalado:

`$java -version`
### MySql 5
Siguiendo con la tónica anterior, instalaremos la última versión disponible de Mysql mediante la terminal.

`$ sudo apt-get update `

`$ sudo apt-get install mysql-server `

Con esta instrucción comenzamos la instalación de MySql, tendremos que aceptar la instalación de dependencias adicionales (si se da el caso) y durante la instalación nos pedirá introducir la clave del usuario root de MySql y confirmarla:

Al finalizar la instalación continuaremos con el siguiente comando:

`$ sudo mysql_secure_installation`

Este comando ejecuta el script de seguridad en el que nos pedirá la contraseña del administrador que hemos introducido previamente y nos realizará una serie de preguntas de Y/n.

En nuestro caso hemos instalado el plugin de validación de contraseñas, configurada al nivel 2, no hemos cambiado la contraseña del administrador, hemos eliminado los usuarios anónimos, permitimos que el administrador se conecte remotamente, eliminamos la base de datos de test, y recargamos los privilegios sobre las tablas.

Una vez finalizado el script ejecutamos la instrucción:

`$ mysqld --initialize`

Para que se cree el directorio de datos de MySql si es que no estaba creado ya, como es nuestro caso, que entonces da un error:

Por último, para comprobar que nuestra instalación es correcta y funciona, usaremos el siguiente comando:

`$ systemctl status mysql.service`

Que comprobara que el servicio esta activo y nos dará información sobre el mismo:

De no estar el servicio levantado, lo iniciamos mediante:

`$ sudo systemctl mysql start `

Y por último, podemos comprobar la versión que tenemos instalada mediante:

`$ mysqladmin -p -u root version`

Veremos esta información después de introducir la contraseña de administrador.

La aplicación usará un usuario especifico para conectarse a la base de datos llamado tpo el cual crearemos de la siguiente manera:

`$CREATE USER 'tpo'@'localhost' IDENTIFIED BY 'tpo2017TFG'; `

`$GRANT ALL PRIVILEGES ON * . * TO 'tpo'@'localhost';`

`$FLUSH PRIVILEGES;`
### Lightbend Activator + SBT
Para instalar Lightben Activator solo tenemos que descargar el comprimido que se encuentra en la dirección: http://www.lightbend.com/activator/download

Para poder ejecutar Lightbend Activator necesitamos que se encuentre en  una carpeta con permisos de ejecución, por lo que crearé una carpeta llamada Apps en mi $HOME:

`$ mkdir Apmkdir $HOME/Apps`

`$ sudo chmod 777 $HOME/Apps`

Una vez hecho esto descomprimimos el zip de Activator a esa carpeta
unzip $HOME/Descargas/typesafe-activator-1.3.12.zip -d $HOME/Apps

Una vez descomprimido el fichero, podemos entrar a la estructura de directorios y en la carpeta bin podremos encontrar los ejecutables de activator tanto para Windows, Linux y Mac.

En nuestro caso para ejecutar activator usaremos el activator-dist, pero antes añadiremos esta ruta al path de manera permanente para poder ejecutar la aplicación desde el terminal:

`$ gedit $HOME/.profile`

Abrimos el fichero .profile de nuestro usuario y al final añadiremos la siguiente linea

`$ export PATH=$PATH:$HOME/Apps/activator-dist-1.3.12/bin`

Y después de esto solo tenemos que ejecutar:

`$ activator-dist ui`

Para ejecutar la interfaz gráfica de Activator, la cual se encuentra disponible en la dirección http://localhost:8888/

### Git
Para hacer uso del repositorio se necesita tener instalado el gestor de versiones Git

`$ sudo apt install git`

Una vez instalado clonaremos el proyecto en una carpeta especifica, al gusto del programador, en mi caso:

`$ mkdir $HOME/Repositorios`

`$ mkdir $HOME/Repositorios/Scala`

`$ mkdir $HOME/Repositorios/Scala/TFG`

`$ cd $HOME/Repositorios/Scala/TFG`

`$ git clone https://github.com/BorjaG90/threeplusone.git`
### Ejecutar la aplicación
Para ejecutar nuestra aplicación buscaremos la carpeta del proyecto desde la interfaz de Activator.

En la parte derecha de la pantalla principal tenemos un marco donde pone Open existing app y el símbolo de una carpeta, que es donde haremos click para navegar por la estructura de carpetas y encontrar nuestro proyecto:

Cuando nos ubiquemos en la carpeta donde cuelgan bin, project, public y demas carpetas del proyecto pulsaremos choose y entraremos en la pantalla del proyecto (si es la primera vez tardara un poco ya que compilara el proyecto, cargara dependencias, etc...):

En esta pantalla es donde podemos desarrollar, compilar, testar y ejecutar nuestro proyecto:

