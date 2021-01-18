# Documento del Proyecto
## Decide-Pícaro-Visualización
* Grupo 2
* Curso 2020/2021
* Evolución y Gestión de la Configuración (EGC)
* Milestone de entrega: M3

## Miembros del equipo y esfuerzo realizado
* Franco Sánchez, Pablo: 10
* García Villalobos, Abraham: 10
* Guerrero Romero, Martín Arturo: 10
* Gutiérrez Prieto, Gabriel: 10
* Lopez, Thibaut: 10
* Soto Ponce, David: 10

## Enlaces de interés
* [Repositorio de código](https://github.com/pabfrasan/decide)
* [Sistema desplegado](https://picaro-decide.herokuapp.com/admin/)
* [Repositorio de documentación en OneDrive](https://uses0-my.sharepoint.com/:f:/g/personal/marguerom1_alum_us_es/ElA4RSxMBapKgKCt4ORk7AwBzZ0CFY3Cnbxa1-vPltaTNQ?e=5Y2EVo)

### 1. Resumen ejecutivo
Nuestro grupo, como equipo encargado de la parte de visualización, ha tenido como principal objetivo mostrar los resultados de las votaciones de una forma clara, concisa, bonita y vistosa. Además, para hacer la vista web más parecida a una web real, el equipo ha creado dos vistas en las que se puede: contactar con nosotros (el equipo de desarrollo), en la que se ofrecen otros datos de interés como la ubicación de nuestra empresa (ETSII) y el teléfono de nuestro teórico superior (David Benavides); así mismo, la otra vista muestra información de cada uno de los miembros del equipo de desarrollo y un botón que enlaza con su cuenta en GitHub. Respecto a mejorar la experiencia de los usuarios de nuestro proyecto, hemos buscado que nuestra página sea lo más accesible posible para la mayor cantidad y variedad de personas. Para ello, se ha implementado la internacionalización de todas las vistas en cuatro idiomas: español, inglés, francés y alemán.

Además de esto, nuestro equipo de desarrollo ha trabajado también en diferentes funcionalidades con respecto a la visualización de los datos de las votaciones. Algunas de estas funcionalidades son crear nuevas gráficas para mostrar los datos de las votaciones, implementar un modo oscuro a las distintas vistas, implementar cookies en la web, implementar un Bot que informe sobre las votaciones y sus estados en Telegram, entre otras.

#### Indicadores del proyecto
Para dejar constancia del trabajo realizado en este proyecto por parte de cada uno de los miembros del equipo, se planteará una tabla similar a la tabla propuesta en la guía de desarrollo del Documento del Proyecto con los indicadores pertinentes:

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
|:------------------:|:-----:|:-------:|:---:|:----:|:------:|:----------:|
| Franco Sánchez, Pablo | 67.5h| 84| 550| 6 | 9+10 | Bot de Telegram, pódium de las opciones más votada de una votación y página de home de visualización |
| García Villalobos, Abraham | 80.5h | 35 | 476 | 6 | 10+15 | Visualización de una gráfica de barras, exportación a formato PDF y PNG de la tabla y gráficas de los resultados |
| Guerrero Romero, Martín Arturo | 91h | 28 | 3081| 6 | 11+14 | Modo oscuro de la parte de visualización, internacionalización del proyecto y creación de nuevas vistas |
| Gutiérrez Prieto, Gabriel | 36h | 16 | 122 | 4 | 9+8 | Bot de Discord, gráfica de barras para todas las votaciones y gráfica en tiempo real para una votación. |
| Lopez, Thibaut | 48h | 26 | 1058 | 5 | 9+14 | Pregunta de la votación, enlace a Google Maps, formateo de la tabla en el pdf, envio de email, exportar a PNG todas las votaciones y tra-ducciones al francés. |
| Soto Ponce, David | 75.3h | 19 | 302 | 6 | 11+12 | Visualización de una gráfica circular y visualización del número de votos que tiene una votación no finalizada |

Para aportar evidencias sobre el número de horas que cada miembro del equipo ha dedicado en el proyecto se ha utilizado la herramienta Clockify, herramienta de seguimiento del tiempo para contabilizar la duración que ha tenido la realización de cada una de las tareas implementadas. Para mayor claridad de estos datos, se hizo uso de un espacio de trabajo (workspace) privado del equipo y se establecieron diferentes tareas (task).

![](https://github.com/pabfrasan/decide/blob/master/resources/Horas.png "")

Para aportar evidencias sobre el número de commits y líneas de código (LoC en la tabla, del inglés “Lines of Code”) se ha seguido la recomendación del profesor de prácticas, José A. Galindo, y hemos utilizado la herramienta ‘git-fame’. La instalación y uso de esta herramienta fue realizada por parte del miembro del equipo David Soto Ponce. Para ello se siguieron las instrucciones expuestas en el repositorio de GitHub del siguiente enlace: [git-fame](https://github.com/casperdcl/git-fame)

Para aportar evidencias sobre el número de issues y tests realizados por cada uno de los miembros del equipo, se ha hecho un seguimiento manual a través de la herramienta GitHub. En el caso de los test, hemos realizado un seguimiento de los commits en los que se han hecho dichos tests, mientras que en las issues hemos obtenido la información del tablero de issues de GitHub. Respecto a las issues, el primer valor representa el número de issues en la que el miembro del equipo es autor, mientras que el segundo valor representa el número de issues que le han asignado.

Por último, respecto a los incrementos realizados, en la tabla solo constan los de mayor dificultad realizados por cada uno de los miembros del equipo. A continuación se expone una lista más detallada de cada uno de los incrementos realizados por cada miembro del equipo:

* **Franco Sánchez, Pablo**: _Bot de Telegram_ que avisa a tiempo real sobre el inicio, finalización y recuento de las votaciones, _pódium_ de las tres opciones más votada de una votación que se está visualizando y una página de inicio de visualización en la que aparecen las votaciones del sistema.
* **García Villalobos, Abraham**: _Gráfica de barras_ sobre una votación finalizada, _exportación_ de la gráfica circular y la gráfica de barras en imagen formato PNG y _exportación_ de la tabla y ambas gráficas en archivo formato PDF.
* **Guerrero Romero, Martín Arturo**: _Modo oscuro_ de toda la parte de visualización, _internacionalización_ del proyecto y casi la totalidad de las traducciones, _vistas_ de contact us y about us y mejora del _CSS_ de la parte de visualización.
* **Gutiérrez Prieto, Gabriel**: _Bot de Discord_ que avisaría sobre el inicio, final y recuento de las votaciones (por desgracia se decidió que no se implementaría por las dificultades que proponía, aunque parte de su desarrollo está en la rama developVisualizerGabo con sus commits e incrementos) _gráfica de barras_ para mostrar el número de votos de las votaciones del sistema y _gráfica circular_ de las votaciones en curso.
* **Lopez, Thibaut**: Añadida la _pregunta_ de la votación al ver sus datos, enlace a _Google Maps_ en Contact Us, formateo de la tabla en el _pdf_, envio de _email_ en el Contact Us, _guardar imagen_ de la gráfica de VisualizerHome y la mayoría de _traducciones_ al francés.
* **Soto Ponce, David**: _Gráfica circular_ sobre una votación finalizada, _tabla_ del número de votos de una votación en curso y _volver_ (botón) en las diferentes vistas de visualización.

#### Integración con otros equipos
La integración inicial del equipo pícaro estaba formada por dos equipos: visualización (el nuestro) y votaciones. El motivo de esto fue el conocimiento previo entre algunos de los miembros de ambos grupos de trabajo.

Por otro lado, debido a motivos organizativos, el profesorado decidió que un equipo que no había encontrado con quién integrarse se uniese a la integración previa ya realizada por el equipo pícaro, dando finalmente el equipo actual: **decide-pícaro-autenticación**, **decide-pícaro-votación** y **decide-pícaro-visualización**. Esta integración sorpresa y de última hora nos cogió desprevenidos. Sin embargo, consideramos que la experiencia ha sido positiva, no habiendo existido ningún problema de comunicación ni en llegar a acuerdos. Esto también se aplica al equipo de votación. Todas las integraciones se han hecho de manera no presencial debido a la situación sanitaria actual.

* **Autenticación**: La integración con el subsistema de autenticación ha sido la más compleja, ya que hubo que integrar la internacionalización en los 4 idiomas soportados por el sistema, añadirle las cookies del modo oscuro, así como hacer una vista inicial común acorde en estilo con ambos subsistemas y que implementase todos los botones necesarios para que cumpliese su función.
* **Votación**: La integración con el subsistema de votación exigió hacer cambios en algunas de las gráficas de nuestro subsistema, sobre todo en aquellas que eran a tiempo real.

### 2. Descripción del sistema
La aplicación se basa en el framework de Python, Django. Más concretamente en un proyecto existente llamado Decide. El grupo de Pícaro ha cogido este proyecto para añadirle más funcionalidades.
 
Para conocer la arquitectura del sistema y como se monta ver el punto “4. Entorno de desarrollo”. Adicionalmente habrá que meter una variable de entorno con el token del bot de Telegram.
 
En este documento no entraremos en variables de entorno de los otros subgrupos de Pícaro, ya que lo explicaran en su respectiva documentación.
Incrementos añadidos al sistema:

**Página de home añadida**: antes para poder realizar la visualización de las votaciones se debía poner una url donde se elegía la votación por id (ej: http://localhost:8000/visualizer/1, para la votación de id 1). Entonces se decidió añadir una página principal de visualización (http://localhost:8000/visualizer), donde aparecerán todas las votaciones del sistema y se podrá seleccionar una en concreto, para ver más detalles.

**Página about us**: se ha añadido una página con los datos del equipo de visualización, tanto sus perfiles de GitHub.

**Página de contact us**: se ha añadido una página donde se podrá ver información relevante del equipo. También se podrá mandar un correo al email del equipo de visualización.

**Gráficas**: se han añadido varios tipos de gráficas para representar información de manera visual, así siendo más fácil leer los datos de una votación. Se han implementado estas graficas:
* Gráfica de barra para todas las votaciones: indica cuantos votos tiene cada votación.
* Grafica en tiempo real: muestra información de la votación en tiempo real.
* Gráfica circular: representa de manera sencilla las opciones más votadas.
* Gráfica de barras: ayuda a la representación de los datos.

**Bot de Telegram**: se ha implementado un bot de Telegram que notifica por un grupo los hitos más relevantes de una votación y también su resultado. Cuando un administrador le da a “Start” una votación, el bot notifica con “La votación <<Nombre de la votación>> ha comenzado”. Tiene una funcionalidad muy parecida para cuando las votaciones terminan. Luego, cuando se hace un recuento de los votos, de manera automática el bot notifica la votación con el número de votos de las opciones. El token del bot reside en las variables del sistema para que nadie pueda dar mal uso de este.

**Pódium**: en la vista de una votación se ha implementado un podio, en el cual se muestran las 3 opciones más votadas y el número de votos de estas opciones.

**Internalización**: se ha añadido internalización a la página en distintos idiomas. Ahora se puede elegir entre: inglés, español, francés y alemán.

**Dark mode**: se ha integrado un modo oscuro para las páginas de visualización. Este tiene cookies que permiten guardar este estado, haciendo que no haga falta cambiarlo nueva-mente durante la navegación.

**Exportaciones**: para que cada usuario pueda tener la información en cualquier momento, se ha facilitado la funcionalidad para exportar la información. Se realizan exportaciones PDF de toda la información de la votación (tabla con votos, gráficas) y también se pueden exportar individualmente las gráficas a PNG.

**Mejora del css**: se han realizado mejoras sustanciales al css de las páginas de visualización, con la intención de que las páginas sean más atractivas.

### 3. Visión global del proceso de desarrollo
En general, el proyecto se ha desarrollado de forma adecuada tanto a manera interna de cada uno de los subsistemas implicados como a nivel del sistema. Si bien es cierto que habría sido interesante estar integrados con más subsistemas durante el proceso de desarrollo, la inesperada integración del subsistema de autenticación cumplió en cierto modo este incremento de interés en el proyecto por parte de los implicados.

Respecto al desarrollo del proyecto, se debe diferenciar entre la parte organizativa, tanto a nivel interno como externo del subsistema Visualización, y la parte de implementación, tanto a nivel interno como en conjunto con el resto de los subsistemas (a nivel de la organización Pícaro).

En cuanto a la parte organizativa, el grupo se ha autogestionado el trabajo a realizar de manera democrática y plausible, teniendo siempre una estrecha comunicación entre los miembros del equipo y poniendo todos de su parte para la correcta evolución del proyecto. Para ello se han usado dos herramientas principalmente: WhatsApp para mantenernos informados constantemente de los cambios, avances, incidencias, problemas, etc. que surgieran y Discord para mantener reuniones, aplicar metodologías de trabajo como el trabajo en parejas y comentar dudas, técnicas o de otra índole, sobre algún punto del proceso de desarrollo del proyecto. Cabe añadir el uso de OneDrive para gestionar la documentación del trabajo, así como el uso de GitHub para la gestión del código fuente, incidencias, issues, etc.

Respecto al conjunto de los subsistemas nos hemos organizado también de manera democrática y plausible, manteniendo siempre una estrecha comunicación entre los miembros de los distintos subsistemas y poniendo estos de su parte para una correcta evolución del proyecto. Para ello se ha usado un grupo en la herramienta WhatsApp. Respecto a la gestión del código, decidimos tener un repositorio común en GitHub y gestionar nuestros avances (a nivel de subsistema) a través de una política de uso de ramas basándonos en la experiencia y técnicas estudiadas en asignaturas previas respecto al uso de estas. Esta gestión será explicada en mayor profundidad en el apartado 6. Gestión del código fuente. En dicho repositorio están todos los integrantes del sistema Pícaro. Para una mejor gestión de issues e incidencias se crearon tres proyectos, uno por cada subsistema implicado.

Para la gestión de las ramas comunes, en concreto, la rama master se estableció un protocolo claro de cómo y bajo qué circunstancias se podía hacer pull request. Una vez se integró todo el código desarrollado por los distintos subsistemas implicados en la rama principal, se lanzó una primera versión del sistema desarrollado en la rama master.

A nivel interno, también se prefijo un protocolo de uso de las ramas que íbamos a usar, así como el modo de usarlas. Todo ello, una vez más, está explicado en profundidad en el apartado 6. Gestión del código fuente.

Además de trabajar en GitHub, hemos hecho uso de tres herramientas más a nivel de la organización. Estas herramientas son: Travis, Codacy, Heroku. Estas están integradas con el repositorio de Github. Logrando una integración continua con Travis, que lanzará la aplicación y las pruebas de los distintos módulos, comprobando que todo funciona correctamente. Travis está configurado para hacer un despliegue en Heroku siempre que no haya fallo en la ejecución y estemos en la rama master. Además del despliegue en Heroku, Travis se coordinará con Codacy para hacer un estudio de la cobertura del código.

#### Ejemplo de cambio
En este subapartado se pone un ejemplo de una propuesta de cambio y el protocolo de actuación que se llevaría a cabo hasta su finalización del cambio propuesto en el sistema:
1. En primer lugar, se debe realizar una issue en el tablero del proyecto de Visualización en GitHub. Esta issue deberá contar con las etiquetas correspondientes, la persona o personas asignadas y la urgencia de la realización del cambio. Además, estará inicialmente en la columna “To do”.
2. El siguiente paso es mover la issue a la columna “In progress” y ejecutar el desarrollo del cambio en el código o documento pertinente por parte de la persona o personas asig-nadas. Una vez esté finalizado, se realiza un commit con la forma prefijada en el apartado 6. Gestión del código fuente, haciendo referencia a la issue del cambio. Lo siguiente es realizar un push a la rama developVisualizer y mover dicha issue a la columna de “Done”.
3. Algún miembro del equipo Visualización ajeno al desarrollo de dicho cambio puede comprobar la correcta realización del cambio. Para ello, debe mover la issue a la columna “Review”, realizar las comprobaciones pertinentes y, si da el visto bueno, cerrar la issue y moverla a la columna “Reviewed”.
4. Cuando el grupo Visualización considere suficiente los cambios realizados en su rama principal (developVisualizer), se pondrá en contacto con los otros subsistemas de Pícaro para establecer un día y hora en el que realizar el merge a la rama principal (master), como lo establece la política de merges preestablecida por los grupos de Pícaro.
5. Por último, una vez realizado todo este proceso se llevarán a cabo todas las tareas de integración continua de pruebas en Travis y despliegue en Heroku.

### 4. Entorno de desarrollo
Este grupo ha usado el entorno de desarrollo Python 3.9.0 y hemos usado Visual Studio Code ya que era el entorno de desarrollo integrado que nuestro profesor de prácticas usaba y nos parecía que era bastante cómodo y fácil de usar, además nos permitía trabajar con la terminal desde el propio entorno de desarrollo integrado. Antes de explicar cómo instalar nuestro sistema y subsistemas, debemos de asegurarnos que estamos trabajando sobre un sistema Linux como el sistema operativo Ubuntu, de forma nativa o con una máquina virtual. La opción más recomendada es trabajar en el sistema Linux nativo, pero si no se dispone de esa opción puede instalar una máquina virtual y siguiendo los siguientes pasos podrá configurarlo todo para poder instalar correctamente nuestro sistema: 

Primero deberá tener instalado una máquina virtual Ubuntu 20.4 Server en VirtualBox versión 6.0, para ello deberá de descargar VirtualBox 6.0 desde este enlace: https://www.virtualbox.org/wiki/Downloads . Luego, debe descargar la imagen de Ubuntu 20.4 Server desde este enlace: https://ubuntu.com/download/server y pinchando en la opción de instalación manual. Una vez descargados, hay que crear la máquina virtual en VirtualBox y configurarla de forma que tenga al menos 1GB de RAM y 40GB de disco, para asegurarnos que no vas a tener ningún problema de espacio. Una vez se ha creado, hay que añadirle la imagen de Ubuntu descarga anteriormente, para ello, debe ir a las propiedades de la máquina, almacenamiento y donde aparece controlador: IDE, debemos elegir como Unidad óptica, el archivo .iso descargado en el primer paso. 

El siguiente paso es arrancar la máquina virtual y tendrás que seguir los pasos de la instalación, recuerde dejar seleccionada la opción de instalar openSSH. Cuando haya acabado la instalación, debe retirar la Unidad óptica para que pueda arrancar con normalidad la máquina virtual. Una vez arrancada la máquina virtual deberemos descargarnos un cliente SSH genérico, como PuTTY desde este enlace: https://www.putty.org/ . Desde PuTTY deberemos abrir el puerto 8000 que es el puerto que usará nuestro sistema para lanzarse y se accederá por el puerto 8000 del sistema anfitrión y además, hay que indicar que el puerto 22 de la máquina virtual pertenece al puerto 2223 del sistema anfitrión. Habrá que añadir una entrada que sea Host:localhost Por:2223. El último paso es compartir una carpeta con la máquina virtual. Para esto debemos de habilitar esta opción en la máquina virtual que se hace en las opciones de la máquina virtual, en el apartado carpeta compartida. Una vez compartida, deberemos ingresar en la máquina virtual con nuestro cliente SSH e instalar las herramientas de VirtualBox con los siguiente comandos:
* sudo apt-get update
* sudo apt-get install virtualbox-guest-dkms 
* sudo apt-get install virtualbox-guest-utils

Una vez hecho eso, para que podamos acceder a la carpeta, añadimos nuestro usuario al grupo vboxsf con el comando: usermod -aG vboxsf egc reboot 
Tras el reinicio de la máquina virtual, en la carpeta del sistema anfitrión tendremos el mismo contenido que en la máquina virtual.

![](https://github.com/pabfrasan/decide/blob/master/resources/Captura_de_pantalla_para_documetacion.png "")

Para empezar a trabajar con el código tenemos que clonar el repositorio https://github.com/pabfrasan/decide en Visual Studio Code, para ello tenemos que clicar en este icono que se encuentra en la parte izquierda y pinchar sobre los tres puntos suspensivos que aparecen al darle al icono anterior. Ahora debería de salir la opción de clonar el repositorio, pinchando en clone y ahí ponemos la url anterior.

Hemos usado la versión de Visual Studio Code 1.52.1. Para instalar nuestro sistema y subsistemas relacionados para hacer funcionar el sistema al completo hay primero que instalar Python, para eso hay que descargar el ejecutable desde https://www.python.org/downloads/ y ejecutarlo. Una vez instalado Python, debemos clonar el repositorio donde está el sistema en una carpeta de nuestro pc, esto se puede hacer poniendo el comando “git clone https://github.com/pabfrasan/decide” en la terminal y en la carpeta en la que queremos clonarlo.

Después, debemos crear un espacio virtual con el siguiente comando “python3 -m venv <myenvname>” y cambiar a ese espacio virtual con el comando “source <myenvname>/bin/actívate”. Si ponemos el comando “deactivate” podremos salir de este espacio virtual. Ahora con el espacio virtual activo, debemos instalar el archivo requirements.txt, que nos instalará todas las herramientas que hacen falta para que el sistema funcione. Estas herramientas son: Django versión 2.0, pycryptodome versión 3.6.6, djangorestframework versión 3.7.7, django-cors-headers versión 2.1.0, requests versión 2.18.4, django-filter versión 1.1.0, psycopg2-binary versión 2.8.4, django-rest-swagger versión 2.2.0, coverage versión 4.5.2, django-nose versión 1.4.6, jsonnet versión 0.12.1, django-heroku y gunicorn. Una vez instaladas estas herramientas, debemos crear un archivo local_settings.py, cuya configuración puede ser parecida a esto: 

![](https://github.com/pabfrasan/decide/blob/master/resources/Captura_de_pantalla_para_documetacion_local_settings.png "")

Una vez creado el archivo, debemos crear la base de datos postgres con los comandos “sudo su -postgres”; “psql -c “create user decide with password ‘complexpassword’””; “psql -c “create database decidedb owner decide””. 

Una vez creada la base de datos debemos prepararla y para ello nos vamos a la carpeta del proyecto decide y ponemos el siguiente comando “./manage.py migrate”. A continuación, debemos crear el superusuario de nuestro sistema con el comando “. /manage.py createsuperuser” donde tendremos que poner el usuario y contraseña que queramos.  

Por último, debemos lanzar el sistema en local con el comando “. /manage.py runserver” y poner en nuestro navegador favorito http://localhost:8000. 
### 5. Gestión de incidencias
#### Gestión de incidencias internas
Para la gestión de incidencias internas, el equipo de visualización se reunión al completo el día 01/12/2020, en dicha reunión, tal y como se refleja en su acta, se desarrolló un protocolo de gestión de incidencias internas, en el protocolo se definieron los siguientes puntos:
* Todas las issues relacionadas con incidencias internas deben contener los labels “Visualizer” y “bug”.
* Todas la issues relacionadas con incidencias internas deben llevar como título algo descriptivo, pero poco extenso, a poder ser, cuya longitud no sea mayor a 60 caracteres, y en el caso de por imposibilidad de cumplir la extensión máxima acordada, debe informar al grupo vía WhatsApp con el título que desea poner y la razón por la cual no puede reducir la extensión de este.
* Todas la issues relacionadas con incidencias internas deben llevar descripción, esta solo se concluyó en que debe ser descriptiva y contener solo texto.
* Todas la issues relacionadas con incidencias internas deben ser asignadas a la persona cuya implementación ha generado esa incidencia.
* A la hora de comenzar a solucionar una incidencia interna, el miembro del equipo en-cargado de solucionar esa incidencia debe informar al resto del equipo vía WhatsApp y aclarar sobre que rama trabajará para solucionar esa incidencia.
* Cuando el miembro del equipo encargado de solucionar esa incidencia, la haya solucionado, esta solución deberá ser verificada y testeada por otro miembro diferente del equipo, el miembro encargado de la verificación será el encargado de cerrar la issue correspondiente a esa incidencia interna en GitHub. En el posible caso de que la solución no necesite verificación, ya que no se ha implementado nada nuevo, o ni siquiera se ha te-nido que arregla código, la misma persona encargada de solucionar la incidencia, podrá cerrar la issue correspondiente en GitHub, siempre y cuando, informe vía WhatsApp de su solución, y de porqué esta no necesita verificación o testeo.
* También se definieron las diversas situaciones en las que hay que crear una incidencia, estas son:
  + Al detectar que una determinada funcionalidad no funciona como debería, o no funcione para uno o varios escenarios concretos, esto puede ser detectado al revisar la funcionalidad implementada por otro compañero, en este caso el miembro que lo detecta es el encargado de crear la incidencia. Por otra parte, si un miembro del equipo distinto al encargado de realizar la verificación de una determinada implementación es el que detecta un fallo en esa determinada implementación, este no debe crear la incidencia, sino que debe avisar al encargado de realizar la revisión de dicha parte, para que este la vuelva a revisar y cree la incidencia al detectar ese fallo.
  + Si un miembro detecta un fallo en su entorno de desarrollo, por ejemplo, su máquina virtual no funciona correctamente, este debe consultarlo, con al menos otro integrante del equipo, para así comprobar si es un fallo de su en-torno de ejecución o de todos, en el caso de que sea solo en su entorno de desarrollo, debe crear el mismo la incidencia, y en el caso de que el mismo busque el porqué del error y le de solución a este, como ningún otro miembro del equipo ha intercedido en la solución de esta incidencia, y tampoco han sido necesario para comprobar que funciona ya que solo le fallaba al miembro que lo ha solucionado, el mismo miembro que lo ha solucionado es el encargado de cerrar la incidencia.
* Como prioridad a la hora de solucionar una incidencia, será el número de funcionalidades que imposibilite su correcto funcionamiento esa incidencia, por lo tanto, si la incidencia afecta a que no se puede lanzar el sistema, al imposibilitar el correcto funcionamiento de todas las funcionalidades, será de máxima prioridad, mientras que si la incidencia se refiere a que un botón no se ve correctamente pero sigue en funciona-miento, la prioridad de esta incidencia será mucho menor, ya que no imposibilita el funcionamiento de ninguna funcionalidad. A igualdad de funcionalidades cuyo funcionamiento se haya visto truncado por una determinada incidencia, se dará prioridad a la incidencia cuya fecha de apertura es anterior.

Ejemplo de resolución de una incidencia:

Enlace de esta incidencia: [Incidencia 71](https://github.com/pabfrasan/decide/issues/71)

Esta incidencia fue descubierta por Abraham García Villalobos, el cual abrió la incidencia asignando los labels “Visualizer” y “bug”, se puede comprobar que tanto el título como la descripción de la incidencia cumplen con los requisitos establecidos en el protocolo, Abraham en este caso le asignó la incidencia a Martín Arturo Guerrero Romero, ya que aunque el conflicto se debía a una mala visualización, esta mala visualización se producía en una parte implementada por Martín. Martín al ver la incidencia, aunque la descripción le ayudo a entender lo que pasaba, le pidió una información más descriptiva a Abraham vía WhatsApp, tras darle por esta vía toda la información que necesitaba, Martín soluciono lo errores y subió la solución en forma de commit, el cual adjunto en la descripción de la incidencia, y avisó a Abraham de que la incidencia ya había sido solucionada, moviendo esta a la columna Done. Abraham en este caso, es el encargado de verificar que la solución de la incidencia funciona correctamente, este miembro lo hace, y al revisar que esta bien solucionada la incidencia, la mueve a la columna Reviewed, y cierra el issue correspondiente a la incidencia.

#### Gestión de incidencias intergrupales
Para la gestión de incidencias internas, varios representantes de cada uno de los sistemas que componen la totalidad del grupo se reunieron el día 09/01/2021, en dicha reunión, tal y como se refleja en su acta, se desarrolló un protocolo de gestión de incidencias intergrupales, en el protocolo se definieron los siguientes puntos:
* Todas las issues relacionadas con incidencias intergrupales deben contener los labels del sistema que lo detectó (en nuestro caso “Visualizer”) y “Incidencia intergrupal”.
* Todas la issues relacionadas con incidencias internas deben llevar como título algo descriptivo (al leerlo se debe obtener una idea clara de la incidencia), pero poco extenso, a poder ser, cuya longitud no sea mayor a 10 palabras, y en el caso de por imposibilidad de cumplir la extensión máxima acordada, debe informar al grupo vía WhatsApp con el título que desea poner y la razón por la cual no puede reducir la extensión de este.
* Todas la issues relacionadas con incidencias internas deben llevar descripción, esta solo se concluyó en que debe ser descriptiva, contener solo texto y debe contener enlaces a commits que puedan clarificar lo sucedido.
* Todas la issues relacionadas con incidencias intergrupales deben ser asignadas a la persona cuya implementación ha generado esa incidencia, o en el caso de no saber quién es a una persona del sistema que ha producido la incidencia. También hay que avisar al sistema al que se le ha asignado la incidencia, por al menos una herramienta de comunicación externa.
* También se definieron las diversas situaciones en las que hay que crear una incidencia, estas son:
  + Al detectar que una determinada funcionalidad implementada por otro grupo no funciona como debería, o no funcione para uno o varios escenarios concretos, la persona que detecte ese fallo será la encargada de crear la incidencia. 
  + Se produce un conflicto entre dos funcionalidades de diferentes sistemas, el en-cargado de crear la issue correspondiente a la incidencia es la persona que detecta este conflicto, y los encargados de solucionar esta incidencia, serán las personas cuyas funcionalidades den conflicto.
  + Se produce algún error con alguno de los sistemas externos que se necesitan para el proyecto, como Heroku, TravisCI, etc. En este caso, la persona que detecta el error es la encargada de crear la incidencia, y esta será asignada a la persona encargada de desplegar dichos sistemas, ya se Travis o Heroku.
* Como prioridad a la hora de solucionar una incidencia, será el número de funcionalidades que imposibilite su correcto funcionamiento esa incidencia, por lo tanto, si la incidencia afecta a que no se puede lanzar el sistema, al imposibilitar el correcto funcionamiento de todas las funcionalidades, será de máxima prioridad, mientras que si la incidencia se refiere a que un botón no se ve correctamente pero sigue en funciona-miento, la prioridad de esta incidencia será mucho menor, ya que no imposibilita el funcionamiento de ninguna funcionalidad. A igualdad de funcionalidades cuyo funcionamiento se haya visto truncado por una determinada incidencia, se dará prioridad a la incidencia cuya fecha de apertura es anterior.

Ejemplo de resolución de una incidencia:

Enlace de esta incidencia: [Incidencia 108](https://github.com/pabfrasan/decide/issues/108)

Este incidencia fue descubierta por Pedro Coza, el cual abrió la incidencia asignando el label “Incidencia intergrupal”, se puede comprobar que tanto el título como la descripción de la incidencia cumplen con los requisitos establecidos en el protocolo, incluso Pedro incluyo en la descripción alguna posible solución para esta incidencia, Pedro en este caso le asignó la incidencia a Martín Arturo Guerrero Romero, ya que aunque el conflicto se debía a que un archivo daba conflicto, este conflicto se producía por un commit realizado por Martín. Martín al ver la incidencia, aunque la descripción le ayudo a entender lo que pasaba, le pidió una información más descriptiva a Pedro vía WhatsApp, tras darle por esta vía toda la información que necesitaba, Martín soluciono lo errores y subió la solución en forma de commit, el cual adjunto en la descripción de la incidencia, y avisó a Pedro de que la incidencia ya había sido solucionada, moviendo esta a la columna Done. Pedro en este caso, es el encargado de verificar que la solución de la incidencia funciona correctamente, este miembro lo hace, y al revisar que está bien solucionada la incidencia, cierra el issue correspondiente a la incidencia.

### 6. Gestión del código fuente
El código fuente con el que trabaja el equipo se encuentra en el repositorio de GitHub https://github.com/pabfrasan/decide.git y es accesible por todos los grupos que forman decide-pícaro. El código que se encuentra ahí es el de toda la plataforma de Decide y se obtuvo de su repositorio original https://github.com/EGCETSII/decide.git.  

Nuestro repositorio se encuentra dividido en varias ramas según el subsistema de la plataforma en el que se va a trabajar, y que permiten a los subgrupos trabajar de forma separada sobre su subsistema. Para el equipo de visualización, denotaremos tres importantes: 

* master: la rama más importante porque es aquella en la que convergen las ramas de todos los subgrupos y es desplegada, y por tanto accesible mediante Heroku. Es fundamental que esta rama no posea ningún fallo pues es la que establece si la plataforma funciona como es debido en todo momento o no. Es accesible mediante la url https://github.com/pabfrasan/decide/tree/master (al estar definida como la rama default del repositorio también es accesible por la url https://github.com/pabfrasan/decide).

* developVisualizer: esta es la rama dedicada al trabajo de nuestro equipo en concreto. Sirve para unificar las aportaciones de los miembros de nuestro subgrupo y para preparar un único bloque de modificaciones funcionales para ser unificadas a master. Esta rama solo debe ser modificada por los miembros de nuestro subgrupo, puesto que los otros equipos poseen su propia rama que cumple la misma función. Es accesible mediante la url https://github.com/pabfrasan/decide/tree/developVisualizer. 

* DevelopVisualizerNombre: (donde nombre corresponde al nombre de un desarrollador del equipo): esta es una rama personal y reservada a cada programador. Todos los miembros del equipo poseen una y son libres de aportar su código en ella. En principio, están reservadas al desarrollador al que hacen referencia, pero otro puede utilizarla si así lo permite su propietario; por ejemplo, en el caso de que el propietario necesite ayuda de otro programador para solucionar un fallo propio de su rama. Estas ramas son accesibles mediante las url https://github.com/pabfrasan/decide/tree/developVisualizerNombre sustituyendo “Nombre” por Abraham, David, Gabriel, Martin, Pablo y Thibaut. 

Los desarrolladores utilizan varias técnicas para realizar sus commits. Algunos trabajan localmente sus incrementos y tratan los fallos que puedan surgir, y solo suben su código cuando están seguros de que todo es funcional. Otros, usan su rama para almacenar su trabajo de forma segura y realizan varios commits durante el desarrollo de un incremento, porque actualizan poco a poco el código. En esta tabla puede verse que tipo de commits realiza cada desarrollador: 

| Desarrolladores | Único commit | Múltiples commits| 
|:------------------:|:-----:|:-------:|
| Franco Sánchez, Pablo |  | X |
| García Villalobos, Abraham | X | X |
| Guerrero Romero, Martín Arturo | X |  |
| Gutiérrez Prieto, Gabriel |  | X | 
| Lopez, Thibaut | X |  | 
| Soto Ponce, David | X | |

Una vez que sus incrementos son funcionales y sin fallos, los desarrolladores proceden a unir su rama personal con la rama developVisualizer. Una vez realizado esto, verifican que todo funciona como es debido en la rama del grupo. Si se encuentran fallos nuevos que han surgido por la unificación de las ramas, el mismo desarrollador cuyo incremento haya generado el fallo u otro distinto puede solucionarlo, subiendo la corrección directamente a esta rama.

Una vez que developVisualizer se encuentre funcional y sin fallos, el equipo notificará al resto de subgrupos de decide-pícaro para obtener permiso para poder unificar la rama con master. Durante una reunión a la que atenderán todos los subgrupos se supervisará la unificación para resolver los conflictos que puedan surgir entre los archivos de las dos ramas. Si algún fallo surge tras este proceso, cualquier desarrollador del equipo involucrado con los nuevos incrementos podrá solucionarlo subiendo las correcciones directamente a master. En caso de que los cambios necesarios sean demasiado importantes, o no se quiera modificar la rama por si se empeora su estado, se podrá crear una rama “hotfix” dedicada a la resolución de errores de master. 

Durante todos estos procesos se podrá usar Github online o desktop para llevar a cabo los commits o resolver los conflictos entre ficheros que puedan surgir al unir ramas. Cada desarrollador elegirá el método que encuentre más conveniente. 

### 7. Gestión de la construcción e integración continua
Las herramientas usadas para llevar esto a acabo son:
* GitHub
* Travis
* Codacy
* Heroku

GitHub servirá para mantener el código compartido y actualizado. También lo usará la herramienta de integración continua Travis. Siempre que se suba una rama a al repositorio, Travis la analizará ejecutando la aplicación y lanzando las pruebas. Adicionalmente des-plegará la aplicación en Heroku y usará Codacy para analizar la cobertura del código.

El fichero .travis.yml para configurar Travis es muy parecido al usado en las prácticas de esta asignatura. Aunque ha recibido ciertas modificaciones:
* Se ha añadido la instalación de geckodriver para lanzar las pruebas.
* Se ha añadido la instalación de Chrome para lanzar las pruebas
* Se ha modificado el lanzamiento de las pruebas para solo correr los del grupo pí-caro: autentificación, votación y visualización.

Primero en Travis definimos que clase de maquina queremos usar, en este caso Linux y de distribución Xenial. También se definen los servicios a usar (postgresql) y luego creamos la base de datos necesaria para lanzar el proyecto. Luego se indica que se va a usar Python 3.6 para el proyecto, se lanza la instalación de los requerimientos. A continuación, se configura geckodriver y chromedriver en el sistema. Se crea un local_settings.py Travis usando de base travis_local_settings.py. Llegados a este punto, la maquina de Travis ya es capaz de lanzar nuestra aplicación, por lo que se lanzarán test para los diferentes módulos trabajados en el grupo de Pícaro (authetication, visualizar, voting). Después de las pruebas se ejecuta el análisis de código de Codacy y por ultimo se hace un despliegue (solo si no hay errores y estamos en la rama master).

Heroku es la herramienta que utilizamos para mantener el código desplegado en la red. Solo esta desplegado el código que se encuentra en la rama master, que se desplegará automáticamente ya que Travis se encarga de ello. El despliegue se hará en: [enlace a la nuestra página de heroku](https://picaro-decide.herokuapp.com/). Incorporamos la herramienta de Codacy para mantener el código sano y ver su cobertura. Tenemos analizando las ramas principales de cada grupo y la rama máster.
Los indicadores de calidad que se han usado en el proyecto son: 
* __Cobertura__: con esta indicación podemos observar cuanto de nuestro código este cubierto por las pruebas y saber que partes necesitan ser probadas. 
* __Número de issues de Codacy__: indica los bugs o problemas más graves que pueda tener la aplicación. Teniendo este indicador, podremos solucionar estos fallos con más facilidad. 
* __Horas trabajadas__: tenemos en cuenta las horas que trabaja cada miembro del equipo, así se puede evaluar las horas empleadas en cada tarea. Además, también sirve para intentar equilibrar la carga de trabajo, evitando que algunos trabajen más que otros. 
* __Diario de equipo__: aquí residen todas las actas del equipo, se puede hacer un seguimiento de los acontecimientos más importantes del grupo. 
* __LoC (líneas de código)__: se ha usado como indicador las líneas de código, para poder ver aproximadamente cuanto código ha creado cada desarrollador. Aunque en algunos casos, al haber creado grandes ficheros (como html o internalización) hay que tener cuidado con esta métrica, ya que puede no ajustarse con otro tipo de programación (ej: backend) 

### 8. Gestión de liberaciones, despliegue y entregas
#### Gestión de liberaciones
Solo se ha realizado una única liberación que supone la versión final del proyecto. En ella, todos los incrementos de todos los subgrupos funcionan perfectamente en armonía en una única rama (master) y no existe ningún fallo. Tras esta liberación no se realizarán más puesto que el proyecto ya habrá acabado.

Además de esta liberación se pueden encontrar otras dos anteriores a la intervención de decide-pícaro en el sistema. Estas provienen por tanto del sistema original que se puede encontrar en el repositorio https://github.com/EGCETSII/decide.git.

El tipo de licencia que se ha elegido es AGPL-3.0 License, que es una licencia copyleft que ya poseía la plataforma original. Por lo tanto, por las especificaciones de este tipo de licencia y el hecho de que nuestro sistema tenga como base esa plataforma, es necesario que nuestro sistema también la posea. Para más datos acerca de AGPL-3.0, toda la información necesaria se encuentra en https://github.com/pabfrasan/decide/blob/master/LICENSE.

#### Gestión de despliegue 
Para que cada desarrollador pueda desplegar en local el sistema han seguido las instrucciones de instalación y usado las herramientas descritas en https://1984.lsi.us.es/wiki-egc/index.php/Instalaci%C3%B3n_de_Decide. Esto puede verse en la sección 4.

Respecto al despliegue en remoto del sistema, este está configurado para ser desplegado de 3 formas distintas si es requerido: mediante contenedores, máquinas virtuales y PaaS. Más concretamente, usaremos Docker, Vagrant y Heroku respectivamente. La configuración, las modificaciones a aplicar y las instalaciones a realizar se definieron en clase de prácticas y se pueden encontrar en la Wiki de la asignatura: https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_Contenedores, https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_M%C3%A1quinas_virtuales, https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_PaaS.

Sin embargo, para el despliegue continuo se ha utilizado únicamente Heroku y se han seguido nuevamente las instrucciones aportadas por los profesores disponibles en la Wiki en la URL https://1984.lsi.us.es/wiki-egc/index.php/Integraci%C3%B3n_Continua_y_Despliegue_Continuo. Para más información, el uso de Heroku se encuentra más desarrollado en la sección 7.
 
#### Gestión de entregas
Se han realizado 2 entregas correspondientes al Milestones M1 el día 30 de octubre de 2020 y al Milestones M3 el día 18 de enero de 2021. En el primero se entregó el Acta fundacional del proyecto y un vídeo en el que muestre cómo se han hecho las prácticas 1 y 2, y por lo tanto, el proyecto Decide está desplegado y pasa las distintas pruebas que se han visto en prácticas. En el segundo, se entregó el diario del equipo, la documentación del proyecto, el código del sistema y un vídeo que muestra los cambios ha hecho el equipo al proyecto y cómo se ha integrado con el resto de los miembros del proyecto. 

Además, se podrá realizar una nueva entrega correspondiente al Milestones M4 si así lo requiere el equipo. Para más información sobre este Milestones y los otros dos mencionados antes, véase https://1984.lsi.us.es/wiki-egc/index.php/Proyecto_-_20/21.

Respecto al nombrado de los entregables y sus elementos, cada entregable recibe el nombre del Milestones al que corresponde de la forma MX, y los archivos reciben los nombres que se les ha dado anteriormente en esta sección.


### 9. Ejercicio de propuesta de cambio
En este apartado proponemos un cambio que se podría realizar sobre el sistema y como se abordaría. El cambio que proponemos es la actualización de una de las funcionalidades añadidas recientemente, añadir el botón del modo oscuro en todas las vistas.

Lo primero que realizaría el grupo sería una reunión para asesorar el grado de desafío del cambio y por lo tanto como dividirlo y organizarse; esta parte comprende también el entender el alcance del cambio, es decir, intentar predecir si podría dar conflictos con los otros módulos de la aplicación. El equipo generaría una o varias tareas o issues dependiendo de lo decidido, en este caso tendríamos que crear dos issues, puesto que conocemos a priori que se dará un problema con las cookies y la otra será una tarea con el nombre de “Modo oscuro en todas las páginas”. Estas tareas se introducirán en la columna de “To do” del proyecto de visualización en GitHub. Como es obvio, se añadirían una descripción y las etiquetas de “visualizer” y “enhancement” como se describe en los otros apartados de gestión. Debido a la experiencia que algunos de los miembros tienen con esta tarea, se les asignará a ellos, en este caso a Martín la tarea del modo oscuro y a Abraham las cookies. Otros miembros como Thibaut y David también poseen cierta experiencia con este tema por ello se les asignaría como apoyo.

El siguiente paso sería comenzar a trabajar, en este caso nuestro cambio puede afectar a que los demás módulos puedan acceder a las páginas, pero este problema solo surgirá ya en el despliegue y no afectará a los módulos de los otros equipos. También se pueden prever los problemas que pueden surgir y para cuando puedan afectar a los demás, ya se habrán solucionado en local. Con esta estimación realizada, seguiremos el proceso de Martín, entendemos que el resto de los miembros siguen los mismos pasos o similares. Martín usaría su rama de GitHub, derivada de developVisualizer que a su vez es derivada de master. La rama estará actualizada para estar al mismo nivel que master. En este estado se desplazará la tarea a “In progress”. El miembro comenzaría a trabajar en su tarea mientras simultáneamente los demás trabajan en lo suyo. Una vez este miembro considerase oportuno hacer un commit, siguiendo las normas y las pautas para tomar esta decisión definidas en el apartado 6. Gestión del código fuente. En este caso Martín considera que haber conseguido que el botón sea funcional en otra de las páginas donde no se encuentra es un momento ideal para hacer commit y guardar su trabajo, este iría acompañado de su breve descripción en este caso “Oscuro en Home”. Los commits en nuestro equipo se hacen usando la extensión de Visual Studio Code o usando un cliente de escritorio.

Tras múltiples commits, la funcionalidad es acabada y se realiza un merge con la rama developVisualizer, para ello se siguen de nuevo las pautas estipuladas; se comprueba que la rama no ha sido actualizada con anterioridad, se avisa al equipo y se realiza la pull request. Si en ella se encuentran conflictos, serán corregidos por el autor, en caso de ser cambios sensibles o de mayor dificultad se convocaría una reunión del equipo. En este caso, Martín no encuentra ningún conflicto y hace su merge, uniendo a él la issue relacionada, las etiquetas mencionadas anteriormente y dejando una breve descripción de lo realizado. La tarea en este momento se pasará a “Done” en el proyecto de visualización.

Continuando con el proceso y con el caso de ejemplo, Thibaut que estaba asignado de apoyo para la tarea, toma el deber de comprobar que todo funciona correctamente, moviendo la tarea a “Review” y que no hay problemas con la funcionalidad, en caso de no haber, moverá la tarea a “Reviewed”. No obstante, en caso de haber algún problema, crearía una issue con las etiquetas de visualizer y bug, asignándosela a Martín ya que él es quien desarrollo la tarea. Martín repetiría el proceso de en proceso mencionado anteriormente y se coordinaría con Thibaut para resolver la incidencia interna. Finalmente, la incidencia tras ser resulta, pasaría a “Reviewed” con una explicación de como se ha resuelto y el commit asociado a su corrección. Thibaut volvería a revisar la issue original y tras darle el visto bueno también se movería a “Reviewed” con su pull request asociado.

Consideremos el proceso interno ya acabado, es decir, las tareas creadas ya están juntas en developVisualizer y funcionan sin dar conflicto con nada de lo anteriormente implementado. Incluso se han creado pruebas y se lanzan correctamente. El grupo considera que la rama está lista para unirse a master con el trabajo de los demás módulos; para ello se realiza un aviso general con antelación, donde se propone una reunión como se estipula en la documentación y en los acuerdos entre los equipos. El día de la reunión se recogerá en el acta y se discutirán brevemente los cambios realizados. Suponemos que para nuestro caso solo la rama general de visualización será unida a la central, en caso que los otros equipos también quisiesen unir se estipularía un orden en la reunión en base a los cambios. Se realizaría el merge pertinente y se procedería a lanzar en Travis el sistema. Si todo procede correctamente, Travis ejecutará las pruebas y desplegará en Heroku. En el caso de que las pruebas diesen problemas, se generaría una nueva incidencia interna para el equipo relacionado con ellas. Si fuese posible, se intentaría realizar otra unión con master mientras se siga en la reunión. Finalmente, si se consigue el despliegue en Heroku, se realizarán unas pruebas sencillas en la reunión para mostrar a todos los representantes que todo se ha realizado correctamente.

Finalmente, queda el seguimiento del código, para ello se realizarán algunas pruebas más sobre la versión desplegada y se revisará el informe de Codacy una vez haya acabado de procesar el código (debido a que a veces puede tardar bastante tiempo). Todas las correcciones que se realicen de este momento en adelante se valorarán de nuevo en reuniones consecutivas, iterando para mantener la limpieza del código. Si en algún momento alguna de estas correcciones llevase cierta complejidad o el contacto con los otros equipos, se tomarán las medidas adecuadas basándonos en los acuerdos y en la documentación.


### 10. Conclusiones y trabajo futuro
Tras la finalización del proyecto, el equipo de pícaro-visualización considera que no han sido sencillas las gestiones necesarias para la correcta realización del proyecto respecto al conjunto de grupos implicados. Los principales puntos de mejora son:

* Nos ha faltado organización respecto a plazos de entrega, tanto dentro del grupo como entre los distintos grupos, entorpeciendo esto la eficiencia del trabajo.
* Debido a una relajación inicial, la carga en los meses de diciembre y enero fue bastante grande, mayor de lo que habíamos previsto de antemano.
* El desconocimiento de Django, el uso de herramientas como Bootstrap, así como el funcionamiento de Decide nos hizo avanzar mucho más lentos al comienzo, lo que ha influido directamente en la proyección del progreso de desarrollo.

Por otro lado, algunos puntos positivos a destacar son:

* La comunicación entre los diferentes subsistemas siempre ha sido fluida, poniendo todos los grupos de su parte en las tareas relacionadas, ya fuesen respecto a integración, gestión de incidencias o de otra índole.
* La estrategia seguida en el repositorio de GitHub consideramos que ha sido bastante apropiada. Bien es cierto que hemos detectado algunos puntos de mejora pero en general estamos orgullosos de la utilización que se ha hecho de esta herramienta.

Para finalizar, concluimos que la realización del proyecto ha requerido una gran cantidad de tiempo por parte de cada uno de los individuos de los diferentes equipos o subsistemas, tanto en la comprensión como en la implementación, las pruebas y la integración entre los distintos subsistemas.
