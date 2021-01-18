# Documento del proyecto
## Decide-Picaro-Autenticacion
* Grupo 2 (Tarde)
* Curso Escolar: 2020/2021
* Asignatura: Evolución y Gestión de la Configuración
* Milestone en el que se entrega la documentación: M3
## Miembros del Equipo y Esfuerzo Realizado
* [ Aguilar Alhama, Andrés](https://github.com/Andagualh): 10
* [ Coza Mateos, Pedro](https://github.com/PedroCoza): 10
* [ Hernández Rodríguez, Iván](https://github.com/ivanhr3): 10
* [ Moreno Delgado, Pablo](https://github.com/pabmordel): 10
## Enlaces relacionados
* [Repositorio del codigo](https://github.com/pabfrasan/decide)
* [Despliegue grupal](https://picaro-decide.herokuapp.com/)
* [Despliegue interno](https://decide-picaro-authentication.herokuapp.com/)
* [Django Social Auth](https://github.com/python-social-auth/social-app-django)
* [Gunicorn](https://github.com/benoitc/gunicorn)
* [Django-Heroku](https://github.com/heroku/django-heroku)
* [simple-signup](https://github.com/sibtc/simple-signup)
* [BootStrap Snippet Register Form](https://bootsnipp.com/snippets/KAR5l)
## Resumen Ejecutivo
Nuestro grupo Decide-Part-Pícaro-Autenticación participa de manera activa en un proyecto orientado a mejorar y ampliar las funcionalidades de la plataforma Decide, un sistema de votación que se nos ha otorgado con una amplia capacidad de mejora. Nuestro grupo de trabajo se encargará de integrar y optimizar la funcionalidad de autenticación en el sistema, para posibilitar el registro de usuarios dentro de la plataforma. Para ello, se integrarán diversas opciones diferentes de registro junto a sus respectivas pruebas para comprobar el correcto funcionamiento de estas. Además, trabajaremos de forma coordinada con otros dos grupos de trabajo, que implementarán diferentes funcionalidades en el sistema. Estos dos equipos son Decide-Part-Pícaro-Visualización y Decide-Part-Pícaro-Votaciones, los cuales trabajaran en la implementación y mejora de la visualización y las votaciones del sistema tal como sus nombres indican respectivamente.

Dado un problema que escapaba de nuestro control, nuestro grupo se unió al resto más tarde de lo previsto, pues la asignación no se pudo hacer antes por dicho problema.

Nuestro grupo está compuesto de cuatro personas, puesto que por razones ajenas dos miembros del equipo tuvieron que abandonar la asignatura. Por ello, se adaptó el trabajo a realizar teniendo en cuenta el tiempo total de trabajo que se llevaría a cabo entre cuatro personas.

### Trabajo efectuado
Tal como se ha mencionado previamente, nuestro equipo ha trabajado en el incremento respectivo a la autenticación del proyecto. Por este motivo, se ha implementado en la plataforma la posibilidad de registrarse como usuario mediante el uso de un formulario. De este modo, se puede acceder a la plataforma con tus datos a través de tu cuenta personal. Además, para optimizar este sistema e implementar una verificación, el usuario que intente registrarse deberá indicar su dirección de correo electrónico, mediante la cual recibirá un link que al que deberá acceder para confirmar su identidad y finalizar con éxito la creación de su cuenta de usuario.
Por otra parte, también hemos incluido la opción de registrarse en el sistema mediante diversas redes sociales. Por ello, el usuario tendrá la opción de crear su cuenta en el sistema simplemente accediendo a una de las redes sociales disponibles. Respecto a esta forma de creación de cuenta de usuario, las redes sociales que se han implementado como verificación son Twitter y Facebook. Este incremento se ha llevado a cabo con objetivo de simplificarle al usuario el proceso de creación de cuenta, evitando rellenar el respectivo formulario y la confirmación por correo electrónico si así lo desease. Una vez el usuario ya posee una cuenta dentro del sistema, hemos implementado la posibilidad de que éste pueda modificar sus datos personales de usuario, así como enlazar su cuenta con una de las redes sociales mencionadas previamente. Del mismo modo, también podrá borrar su cuenta si así lo desea.

Además, se han incluido las vistas estéticas correspondientes a las funcionalidades implementadas en el sistema.

También se ha llevado a cabo la elaboración de múltiples pruebas con objetivo de poder comprobar el correcto funcionamiento de los incrementos efectuados de forma automatizada.

### Indicadores del Proyecto
En esta sección se muestra una tabla que incluye a los cuatro miembros del equipo de trabajo, donde se enumera y especifica la cantidad de trabajo individual llevada a cabo en el proyecto. En dicha tabla se muestran las horas, commits, líneas de código, tests, issues e incrementos realizados por cada miembro del equipo.
| Miembro del Equipo        | Horas | Commits   | LoC | Issues | Tests | Incremento |
| --------------------------|:-----:|:---------:|:---:|:------:|:------:|:-----------|
| [ Aguilar Alhama, Andrés](https://github.com/Andagualh)| 65 | 30 | 349 | 9 | 9 | 1 |
| [ Coza Mateos, Pedro](https://github.com/PedroCoza)| 65 |  22  | 536 | 9 | 1 | 1 |
| [ Hernández Rodríguez, Iván](https://github.com/ivanhr3)| 65 | 22 | 525 | 11 | 8 | 1 |
| [ Moreno Delgado, Pablo](https://github.com/pabmordel)| 65 | 23 | 324 | 7 | 8 | 1 |
| **TOTAL**| 260 | 97  | 1734|36 | 26 | 4 |

Para la recolección de las métricas Commits y LoC (Líneas de Código) se ha empleado la herramienta siguiente herramienta: [Git Fame](https://github.com/casperdcl/git-fame/) , las líneas de código que figuran en la tabla se han extraído usando la herramienta sobre el código de todos los subsistemas presente en la rama master a día 17 de enero de 2021 a las 19:30. El número de incidencias se puede comprobar en el repositorio filtrando por autor. El número de tests se puede comprobar usando el blame sobre el fichero tests.py o sobre cualquier otro fichero de pruebas.
### Integración con otros Equipos
A continuación, se describe con más detalle la integración efectuada por los dos equipos con los que se ha colaborado para realizar los diferentes incrementos en el sistema.

Decide-Part-Pícaro-Visualización: Este equipo ha llevado a cabo un incremento visual en el proyecto. Para ello, ha implementado diversas gráficas para representar las votaciones, así como un modo oscuro a las distintas vistas del sistema. Además ha implementado un bot para informar sobre las votaciones y sus estados en Telegram. De manera general, ha trabajado para crear una web con mayor atractivo visual y accesibilidad, internacionalizando las vistas en cuatro idiomas.

Decide-Part-Pícaro-Votación: Este equipo ha trabajado en el apartado de votación del sistema, la cual es la funcionalidad principal a la que esta web va orientada. Para ello ha optimizado el sistema de votación así como la cabina, en la que ha implementado diversas mejoras tales como un sistema de preferencia.

Dada las circunstancias particulares por la que pasó nuestro grupo de trabajo nos unimos tarde con estos equipos, los cuales ya habían comenzado a organizarse para empezar a trabajar. Aunque en un principio fue una dificultad añadida reajustar la organización de todos los equipos incluído el nuestro, el resultado final fue favorable pues nos compenetramos  y la comunicación entre todos fue positiva y muy productiva. Al final, pudimos coordinarnos para llevar a cabo el proyecto en conjunto afrontando las dificultades que esta unión tardía había podido producir.

## Descripción del Sistema
### Descripción funcional del sistema
El equipo se dispone a hacerse cargo de la parte de autenticación del sistema. En esta parte del proyecto, se controlan los accesos y permisos al sistema bajo unas credenciales de usuario determinadas. Esta coexiste con diversos módulos más encargados de otras tareas de la plataforma Decide, las cuales se nutrirán de la funcionalidad implementada en nuestro módulo.

Entre las funcionalidades a implementar, encontramos dos grandes grupos: uno correspondiente con las de registro de usuarios de diferentes maneras y usando diferentes plataformas; otro relativo al inicio de sesión de usuarios con cuenta existente.

Cabe destacar que, durante el desarrollo de estos incrementos, se ve mezclado a nivel funcional lo que aquí se separa en diversos grupos, adquiriendo un flujo de trabajo en el que algunas veces registros e inicios de sesión estarán mezclados en el mismo proceso.

Además, se ha implementado la edición del perfil de los usuarios, de manera que estos puedan modificar sus datos. También pueden eliminar por completo sus cuentas del sistema.

### Descripción arquitectónica del sistema
Respecto a la arquitectura del sistema, nuestra funcionalidad se encuentra encapsulada en la carpeta correspondiente a su módulo dentro de la totalidad de Decide. En esta, encontramos los archivos suficientes para que nuestro módulo pueda ejecutarse normalmente.

En la raíz de nuestro módulo, encontramos diversos archivos de extensión Python, en los que controlamos el flujo de nuestro sistema, a saber:

* **admin.py**: No se ha modificado.

* **apps.py**: No se ha modificado.

* **forms.py**: En este archivo se han definido los formularios que luego han sido instanciados durante la ejecución de la lógica de proyecto. Concretamente, son los formularios de registro y edición de perfil los que se encuentran en este archivo.


* **models.py**: en este archivo se crean los modelos de las entidades que el equipo necesite registrar en la base de datos. Para el tipo ‘usuario’, el equipo usa el modelo ya preestablecido en Django, “User”.


* **serializers.py**: No se ha modificado.


* **tests.py**: En este archivo se han descrito los diferentes tests que se han implementado, como los de creación o edición de usuarios, así como algunos test de modelo y autenticación.


* **tokens.py**: En este archivo, el equipo ha implementado la función encargada de generar el hash de verificación por email.


* **urls.py**: aquí controlamos el flujo de la aplicación a la hora de acceder por url a las distintas vistas de funcionalidad de nuestro subsistema. Todo lo que llegue mediante "…/authentication/…" pasará por este archivo, y ubicará los recursos necesarios que mostrar al cliente según lo que pida después de la segunda barra.


* **views.py**: aquí creamos los métodos que generan las vistas de nuestro sistema. Por lo general serán donde acaben las direcciones estipuladas en el apartado anterior, cargando el método que corresponda, y este los recursos necesarios, que ya pueden ser una simple respuesta HTTP, o un documento HTML con estilo que muestre un formulario de registro, por ejemplo.


Además, también podemos encontrar las carpetas "migrations" y "templates". A la primera no le hemos dado uso, pero en la segunda es donde hemos almacenado todos los archivos HTML que usa el proyecto (a excepción de lo relativo a la página de inicio, descrito más abajo), y desde donde el framework va cargando cada una de las vistas implementadas.


También podemos observar la carpeta "fixture", en la cual encontramos un único archivo llamado "loadTestUsers.json", donde se especifica la creación de usuarios de cara a los test de carga (más detalles al final de esta sección).


### Relaciones con el resto de los subsistemas
El nuestro es el subsistema de autenticación en Decide, una aplicación de voto electrónico. Aunque es posible hacer votaciones anónimas, en este contexto tiene mucho más sentido que los votantes tengan alguna identidad asociada.


Por nuestra parte, no hemos desarrollado ninguna característica que esté directamente relacionada con las funcionalidades que desarrollan los otros dos equipos, o implícita dentro de sus módulos.


En cualquier caso, nuestro equipo sí que ha desarrollado la página de inicio del sistema, para lo que se consideró que la mejor opción era hacerlo en el módulo "decide", módulo origen de la aplicación y el padre del resto. En esta sección se añadió un archivo simple de vistas y algunas plantillas HTML, además de agregar dos URL extra a las que ya traía de base.


### Cambios desarrollados para el proyecto
#### Funcionalidad añadida al sistema
* **Formulario de registro**: el sistema no contaba con un sistema de registro básico por formulario, la única manera posible era mediante el uso de la API de Django. Por esto, se implementó un formulario básico de registro que solicita los datos del usuario a registrar para posteriormente almacenarlo en la base de datos. El modelo de usuario utilizado para almacenar estos usuarios fue el modelo “User” otorgado por Django de serie. Para realizar este incremento y al mismo tiempo aprender como utilizar los forms y models en Django consultamos el siguiente código simple [Simple-Signup](https://github.com/sibtc/simple-signup), para el html del formulario de registro hemos usado la siguiente template: [BootStrap Snippet Register Form](https://bootsnipp.com/snippets/KAR5l)

* **Formulario de login**: La situación con el inicio de sesión era similar a la de registro de usuario. Por ello el equipo implementó un formulario de login mediante el cual lo usuarios puedan acceder a su sesión personal en el sistema.


* **Verificación por email**: Dado que el sistema global es una plataforma de voto electrónico, consideramos necesario que los usuarios realizasen una verificación por email a la hora de registrarse, con el objeto de aumentar la seguridad y fiabilidad de los usuarios que se registran nuevos. Para realizar la verificación por email consultamos el siguiente código simple [Simple-Signup](https://github.com/sibtc/simple-signup).

* **Login con Twitter**: Esta es la primera de las funcionalidades de inicio de sesión social que queríamos añadir al sistema. Mediante ella, el usuario puede usar una cuenta de Twitter existente para iniciar sesión, además de otorgar al sistema algunos permisos de publicación de tweets para aumentar la interacción social con la plataforma. Para la realización de este incremento decidimos emplear la siguiente librería: [Django Social Auth](https://github.com/python-social-auth/social-app-django).

* **Login con Facebook**: Similarmente a lo comentado en el apartado anterior, se añade la posibilidad de iniciar sesión con una cuenta existente de Facebook. Para la realización de este incremento decidimos emplear la siguiente librería: [Django Social Auth](https://github.com/python-social-auth/social-app-django).

* **Edición de perfil**: Los usuarios pueden acceder a su perfil, y desde este, a una vista de edición de este, donde pueden modificar algunos de sus datos personales.

* **Eliminación de perfil**: Los usuarios pueden acceder a la vista de su perfil, y desde este, a una que les permite borrar su cuenta tras introducir una confirmación escrita.

* **Vista de página principal**: Se ha agregado al sistema una vista de página de inicio en la ruta raíz de este. En ella, un usuario puede ver o bien los botones para iniciar sesión o registrarse, o bien el botón de ‘Mi perfil’ en caso de que ya tenga una sesión activa.
Para esto, el equipo ha tenido que desarrollar fuera de la carpeta del subsistema de autenticación, para mantener la forma más lógica para la URL, en la raíz del sistema como ya se ha comentado. Para ello, se optó por que la funcionalidad referente a este punto se implementase en la carpeta ‘decide’, de forma que Django lo ejecuta antes que cualquier otro módulo, consiguiendo el efecto que queremos.


#### Pruebas implementadas en el sistema

También se han añadido diversos algoritmos de pruebas alrededor de la funcionalidad a implementada. Concretamente, se han añadido pruebas unitarias, pruebas de carga, pruebas de modelo. Concretamente:
* **Pruebas unitarias**: en estas se ha comprobado el correcto funcionamiento de los distintos componentes que le dan funcionalidad al sistema. Por ejemplo, los controladores de registro, inicio de sesión, etcétera.

* **Pruebas de carga**: Para estas pruebas se ha diseñado un fichero que se encuentra en authentication/fixtures, y que se encarga de poblar la base de datos con los usuarios adecuados para que el test de carga funcione, además se recomienda que la base de datos esté vacía, dada la configuración de claves primarias que se ha otorgado a las entidades configuradas.
Para resetear la base de datos, ejecutamos la línea```./manage.py flush```. Para cargar estos datos, debemos ejecutar el comando
```./manage.py loaddata authentication/fixtures/loadTestUsers.json```. Estas pruebas se encargan de lanzar Locust, donde podemos configurar los parámetros para lanzarlas y que comprueben la carga que soporta el sisema para iniciar sesión, entrar en la página del perfil del usuario, y cerrar la sesión. Para ello podemos acceder a la carpeta _loadtest_ y ejecutar la siguiente instrucción, con Locust instalado en nuestro entorno: ```locust Auth```. Tras esto se puede acceder a la interfaz web de Loust para lanzar las pruebas de carga con diferentes parámetros.

* **Pruebas de modelo**: Con ellas nos aseguramos de que los modelos recogen correctamente los atributos y quedan almacenados en la base de datos como es debido. En nuestro caso, solo hemos implementado el modelo ‘Profile’ por encima de ‘User’, por tanto los test están limitados a comprobar el CRUD de una entidad de este tipo.

## Visión Global del Proceso de Desarrollo
Comenzamos señalando, que la comunicación con los otros dos equipos ha sido algo dificultosa dada los percances que han ocurrido a nuestro equipo. En un primer lugar nos componíamos de 6 miembros, pero durante el desarrollo del proyecto dos miembros han abandonado el equipo. Nuestro equipo comenzó interesado en elaborar un proyecto de tipo part (Junto a otros 2 equipos), por lo que nos pusimos en contacto con nuestro tutor para que nos ayudase a encontrar al menos otro equipo con el que colaborar. Finalmente, se decidió que nuestro equipo se integraría dentro de Decide-Picaro el cual contenía un equipo dedicado al desarrollo de cambios relacionados con el subsistema de cabina de votación y con el subsistema de visualización de resultados.  

Por nuestra parte, antes de la integración con Decide-Picaro, decidimos cual sería nuestra organización interna. Primero crearíamos un servidor de Discord donde alojar distinta información privada sobre el proyecto y donde poder convocar reuniones telemáticas gracias a la funcionalidad de chat de voz que integra. En nuestra primera reunión telemática, designamos una figura de Coordinador que se encargase de controlar y asignar las tareas del desarrollo. También se designó un rol de Secretario que se encargaría de actualizar el Diario del Equipo elaborando las actas de reunión. La figura del Coordinador también asumió los roles representativos frente a nuestra comunicación con el tutor y los otros equipos con los que pudiésemos colaborar. 

Nuestro equipo originalmente estaba interesado en trabajar en cambios con el subsistema de visualización de resultados, pero como producto de nuestra integración en Decide-Picaro debimos cambiar en que subsistema trabajaríamos. Para ello se convocó una reunión con los 5 restantes miembros del equipo Decide-Barbate-Visualización, nuestro anterior nombre antes de la integración, para decidir en qué subsistema trabajaríamos. Como resultado elegimos el subsistema de autenticación y pasamos a llamarnos Decide-Picaro-Autenticacion. 

Tras la reasignación del subsistema y nuestra integración en Decide-Picaro, se nos incluyó en un grupo de WhatsApp ya creado por los miembros de dicha organización en el que se realizaría un seguimiento y control del proyecto, así también podríamos formular algunas dudas rápidas sobre la asignatura. 

Cada equipo de Decide-Picaro contiene unas figuras que ejercen los roles representativos y que acuden siempre que exista una situación que lo requiera, dichas comunicaciones se han realizado a través de Discord.  

Tras haber sido incluidos en los canales de comunicación de Decide-Picaro, se nos incluyó también en el repositorio donde se aloja el código. Decide-Picaro ha optado por usar un único repositorio donde se alojan las distintas ramas. En él encontramos 3 tipos de ramas: La rama de producción o master, la rama de desarrollo de cada equipo que contiene los commits de todo ese equipo y las ramas personales donde cada miembro realiza sus tareas. Los equipos de Visualización y Autenticación, el nuestro, ha seguido la siguiente convención de nombrado para las ramas de desarrollo y las ramas personales: developSubsistema para las ramas de cada equipo y developSubsistemaNombre para las ramas personales; el equipo de la Cabina de Votación ha usado otra convención de nombrado similar. Nuestro equipo de cara a la defensa para el Milestone 3 por recomendación del tutor, decidió crear una rama llamada deployAuthenticationM3 que alojaría un despliegue en Heroku únicamente de los cambios realizados en el subsistema de autenticación.

En el repositorio GitHub también se han creado tableros Kanban, sin embargo, estos no han sido de gran uso para nuestro equipo dado que sólo alojan las tareas procedentes de incidencias. Nuestras tareas iniciales se encuentran en nuestro servidor de Discord y no se planea que se hagan públicas en un futuro. Se solicitó mediante proceso de incidencia un tablero conjunto para aquellas tareas que no afectasen a ningún subsistema, pero la solicitud parece haber sido rechazada. 

Con respecto a nuestra forma interna de añadir funcionalidades a la rama de desarrollo, nuestro equipo ha incorporado cambios a su rama mediante solicitudes Pull Request. Cuando una funcionalidad estaba terminada se abría dicha solicitud, se comprobaba que TravisCI pudiese compilar y desplegar los cambios correctamente y se aceptaba en caso de no surgir ningún problema. Si TravisCI no hubiese sido capaz de ejecutar su configuración con éxito, el revisor habría tenido que denegar el Pull Request. Durante las últimas etapas del desarrollo el servidor de integración continua alojado en Travis.com se quedó sin crédito y hubo que comprobar algunos pull requests válidos que estaban teniendo problemas en las pruebas. Todos los pull request que han sido aceptados con fallos figurando en Travis tienen un comentario o se han aprobado durante una reunión tras haber determinado que el fallo no estaba en el código sino en la configuración del servidor de integración continua.

Con respecto a nuestra forma externa de pasar a producción los cambios, se determinó en reunión que debíamos convocar a los representantes de otros equipos a la hora de realizar un Pull Request hacia la rama de producción. Así se revisó si los cambios realizados no ocasionaban algún conflicto, en caso de que surgiese un conflicto los representantes se encargarían de debatir como solucionarlo. 
### Herramientas usadas en el repositorio

El repositorio de GitHub está integrado con las siguientes 3 herramientas: 

1. Travis 
2. Codacy 
3. Heroku 
4. Zenhub (En desuso)

Travis realiza el despliegue y la ejecución de cada rama individual, sin embargo, las pruebas encargadas del despliegue continuo sólo se realizan en la rama master dado que las ramas de desarrollo no tienen permisos para ejecutarlas, esta es una desventaja con la que hemos tenido que lidiar desde que fuimos integramos en Decide-Picaro. Cada vez que se realiza un Push en una rama de desarrollo si se ejecutan las pruebas estipuladas en la configuración de Travis para comprobar que ninguno de los cambios interfiere con aquellos presentes en la rama de desarrollo del equipo. 

Codacy sufre del mismo problema que las pruebas de integración continua de Travis: Solamente ejecuta su análisis sobre la rama master debido a la configuración que Decide-Picaro realizó cuando hizo la configuración. Dado que no hemos podido realizar análisis de código en nuestras ramas, tampoco hemos tenido forma de saber si estamos siguiendo los patrones definidos por Decide-Picaro. El único patrón que nuestro equipo conoce es a la hora de escribir comentarios en el código, que solamente estipula que deben estar escritos en inglés o español; Codacy no comprueba este patrón. 

Heroku fue configurado antes de nuestra integración en Decide-Picaro para ser desplegado con el contenido de la rama de producción master. El despliegue externo se realiza de forma continua sobre la rama master. El despliegue interno se realiza desde la rama deployAuthenticationM3 y se realizará principalmente como alternativa de cara a la defensa M3.

Existen tableros Kanban de ZenHub, pero nuestro equipo a pesar de haber creado uno no lo ha empleado dado los problemas que se han dado al gestionar las incidencias usando ZenHub.

### Librerías de código

El equipo de autenticación ha empleado las siguientes librerías externas:
* Django-Heroku
* Social-Auth-App-Django
* Gunicorn

Las librerías Django-Heroku y Gunicorn se encargan de labores relacionadas con el despliegue mientras que la librería Social Auth App Django nos permite implementar los login mediante redes sociales fácilmente.

En los enlaces relacionados presentes en esta página wiki se pueden encontrar los enlaces al código fuente de dichas librerías.

### Protocolo de actuación para cambios

Para terminar, describiremos el protocolo de actuación para los cambios internos propuestos internamente: 

* Primero se realizará una incidencia siguiendo las líneas guías definidas en la gestión de incidencias. Dicha incidencia tendrá un miembro del equipo de autenticación asignado, así como las etiquetas correspondientes además de estar en la sección del tablero Kanban correcta. 

* A continuación, se realizará el código que atenderá la solicitud de dicha incidencia. Si este código no se pudiera realizar por alguna razón se deberá atender la incidencia con la razón justificada, rechazando así la propuesta. 

* En caso de que dicha propuesta pueda ser realizada, tras haber elaborado el código se realizará el commit pertinente con el formato definido en Gestión del Código fuente. El commit realizado deberá contener una referencia a la incidencia que atiende. Finalmente se hará push a la rama personal de la persona que ha atendido la incidencia y se hará un pull request a la rama developAuthentication. 

* La incidencia será atendida con un comentario que notifique que se ha realizado dicho cambio y cuál es el pull request asociado.  

* El pull request asociado deberá pasar las pruebas para las que Travis esté configurado. Tras haber atendido la incidencia de forma exitosa se moverá la tarea al apartado “Done” del tablero Kanban y finalmente se cerrará la incidencia. Si el pull request debiera rechazarse por alguna razón la tarea permanecerá en el apartado “Closed” del tablero Kanban y la incidencia deberá reabrirse si hubiera sido cerrada. 

* El cambio será incorporado a la rama master conjunta en el siguiente pull request programado en reunión, si fuera necesario realizarlo con urgencia a la rama master se deberá avisar al representante del equipo de autenticación. Cualquier API Key que se haya añadido debe comunicarse a la persona encargada del despliegue externo, dado que se almacenan en las variables de entorno.

Para las incidencias externas, se estipula que las incidencias deben tener un título de no más de 10 palabras y que sea claro. El cuerpo debe contener una explicación detallada y debe contener enlaces a commits o pull requests que muestren cual es el problema si aplicasen al caso. Hay que destacar que las incidencias realizadas hacia otros equipos no sólo conciernen problemas del código sino también sobre la configuración del repositorio y las herramientas asociadas dada la mala comunicación que nuestro equipo ha tenido con los otros equipos que forman parte de Decide-Picaro. 

### Despliegues

El procedimiento de despliegue se produce de dos maneras: 

* Existe un despliegue externo que cuenta con integración continua, en este caso se despliega la aplicación en Heroku tras hacer un push a la rama master del repositorio del proyecto. La URL de este despliegue puede encontrarse aquí: https://picaro-decide.herokuapp.com/ 
* Existe un despliegue interno que no cuenta con integración continua. En este caso se despliega manualmente desde la rama deployAuthenticationM3. El enlace de dicho despliegue puede encontrarse aquí: https://decide-picaro-authentication.herokuapp.com/ 

## Entorno del Desarrollo
En esta sección se explicarán los distintos entornos de desarrollo que los integrantes del equipo han usado para la implementación de la funcionalidad añadida a Decide.

Cabe aclarar que los entornos no han sido siempre estos, dado que al principio algunos de los integrantes optaron por ciertos entornos que luego han resultado ser insuficientes o incompletos, lo que hizo que estos integrantes tuvieran que cambiar su entorno por completo y prepararlo de nuevo.

Para presentar los entornos utilizados y ya que cada integrante utiliza uno diferente, se dividirá la sección en subsecciones según cada integrante con un entorno de desarrollo distinto. En cada uno de ellos se especificará un pequeño resumen de la situación de cada integrante, así como los componentes hardware y software de los que hacen uso cada uno para tener sus sistemas funcionando.

Todos los miembros del equipo comparten las mismas versiones, tanto de VSCode, como de Python; la versión 1.52.1 para el primero, y la 3.8.5 para el segundo.
### Entorno de Andrés Aguilar Alhama
Andrés Aguilar optó desde el principio por WSL (Windows Subsystem for Linux) en su máquina principal.
#### Hardware
* Tipo de dispositivo: ordenador portátil.
* Procesador: Intel Core i5-8300H.
* Memoria principal: 8GB DDR4 de memoria RAM.
* Memoria secundaria: un disco SSD de 256GB, y otro HDD de 1TB.
* Tarjeta gráfica: NVIDIA GTX 20.04.1 LTS.
#### Software
En el caso del software, la versión instalada en WSL fue Ubuntu 20.04.1 LTS.
### Entorno de Iván Hernández Rodríguez
Iván Hernández intentó configurar su sistema usando un servicio virtualizado de Ubuntu, ejecutándose en VirtualBox en su máquina habitual (portátil). Debido a los problemas que recibía de espacio una vez creada la memoria virtual, se vio obligado a cambiar a una Raspberry Pi, que también resultó ser insuficiente en cuanto a potencia, y por tanto acabó usando WSL.
#### Hardware
* Tipo de dispositivo: una ordenador portátil.
* Procesador: Intel Core i7-4770.
* Memoria principal: 16GB de memoria RAM.
* Memoria secundaria: un disco duro HDD de 1TB.
* Tarjeta gráfica: NVIDIA GeForce GTX 760.
#### Software
En cuanto al software, tras sufrir los problemas mencionados, Iván Hernández Rodríguez optó por llevar a cabo la instalación de Ubuntu base mediante el uso de WSL, siguiendo los pasos que se detallan en próximas líneas.
### Entorno de Pedro Coza Mateos
En el caso de Pedro Coza, se decantó por el uso de máquina virtual en un comienzo. Sin embargo, los numerosos problemas y el trabajo que daba par algunas tareas, sumado a un gran problema, hizo que cambiara de opción.
#### Hardware
Tipo de dispositivo: ordenador portátil.
* Procesador: Intel Core i7-6700HQ.
* Memoria principal: 8GB DDR4 de memoria RAM.
* Memoria secundaria: un disco de 128GB y otro de 1Tb, con una partición de 100GB.
* Tarjeta gráfica: NVIDIA GeForce GTX 960M 4GB.
#### Software
Al principio usaba Windows con máquina virtual, al igual que Iván Hernández. El problema vino también de parte del espacio en disco. El tamaño asignado a la memoria virtual asociada a la imagen virtual era insuficiente. Tras probar algunos mecanismos de ampliación de este sin resultado, se decidió por el uso de Ubuntu nativo aprovechando una partición ya existente en el disco principal de su máquina con Ubuntu 18.04 LTS instalada.
### Entorno de Pablo Moreno Delgado
El caso de Pablo Moreno es muy similar al de Pedro Coza. También empezó ejecutando el sistema en máquina virtual, para que al paso del tiempo los quehaceres que esta daba solo propiciaran que este integrante se cambiase de entorno, aunque todo en la misma máquina.
#### Hardware
Tipo de dispositivo: ordenador portátil.
* Procesador: AMD Ryzen 7.
* Memoria principal: 8GB de RAM.
* Memoria secundaria: un disco SSD de 128GB, y otro HDD de 1TB con una partición de 100GB.
* Tarjeta gráfica: Radeon RX Vega 10 Graphics.
#### Software
En el caso de Pablo Moreno, análogamente a algunos de sus compañeros, se optó por la instalación limpia de Ubuntu 20.04.1 LTS en la partición creada sobre el disco duro de mayor tamaño para tal efecto.
### Procesos de instalación
Los procesos de instalación que los integrantes del equipo han tenido que seguir se han dividido en dos grupos, según se ha usado Ubuntu en WSL o en una partición nueva del disco duro.
#### Instalación de Ubuntu en partición
Los integrantes que han optado por el uso de Ubuntu para el desarrollo de Decide lo han hecho instalando una versión limpia de este en los diferentes dispositivos que han usado para el desarrollo. Los miembros han seguido los siguientes pasos para tener listos sus entornos de desarrollo en los portátiles:
* Descargar una imagen base de Ubuntu desde la página oficial.
* Grabar esa imagen (.iso) en un USB mediante el uso de alguna herramienta para tal efecto.
* Arrancar su máquina desde el USB, cargando el contenido de este.
* Ejecutar el instalador de Ubuntu.
* Gestionar las particiones de la máquina, así como aquella en la que se instala en nuevo sistema operativo.
* Proceder a la instalación de Ubuntu.
#### Instalación de Ubuntu en WSL
Andrés Aguilar Alhama e Iván Hernández Rodríguez han sido los integrantes del equipo que han optado por Windows Subsytem for Linux. Para llegar a tener Ubuntu corriendo como tal, ha tenido que dar los pasos descritos en la [instalación simplificada de Microsoft](https://docs.microsoft.com/es-es/windows/wsl/install-win10#simplified-installation-for-windows-insiders). Además, ha sido necesaria la instalación de una [extensión de VSCode](https://github.com/Microsoft/vscode-remote-release) para gestionar las conexiones entre Ubuntu y Windows, y también fue necesario que descargaran la iso de Ubuntu desde la [tienda de Microsoft](https://www.microsoft.com/en-us/p/ubuntu-2004-lts/9n6svws3rx71?activetab=pivot:overviewtab).


## Gestión de Incidencias
En este documento se describirá de forma detallada el proceso de gestión de incidencias que se ha seguido a lo largo del desarrollo del proyecto. Serán considerados incidencias todos aquellos inconvenientes o problemas que surjan cuya solución dependa del trabajo de una persona ajena, ya sea de dentro o fuera del equipo. Dentro de estas incidencias diferenciaremos los dos tipos diferentes: las incidencias internas y las incidencias externas. Están catalogadas como incidencias internas aquellas que se han dado y que se relacionan con el propio equipo de trabajo, por lo que se espera que la solución sea ejecutada por el propio equipo. En cambio las incidencias externas serán aquellas que deben ser gestionadas con el resto de equipos de trabajo involucrados en el proyecto, pues involucran de alguna forma a otros equipos. De esta forma, a continuación se definirán las pautas y metodología que se ha seguido para la gestión de ambas incidencias.

## Incidencias internas
Las incidencias internas se darán siempre que un miembro del equipo de trabajo descubra una carencia, fallo o un requisito faltante en una parte del proyecto elaborada por otro miembro del equipo. Por ello, el primer individuo tendrá que crear una incidencia para reportar y explicar de forma detallada qué necesita para continuar su parte del trabajo. Además, también será motivo de creación de incidencias cuando el trabajo de una persona haya sido interrumpido u obstaculizado por el trabajo de otro miembro del equipo mediante, por ejemplo, un pull request.

Para la gestión de las incidencias internas se hará uso de la plataforma de Github. Gracias a la funcionalidad que implementa dicha plataforma, se facilita la creación de “Issues”, las cuales podrán ser vistas por todos los miembros del equipo y explicarán de forma detallada la incidencia que se quiere reportar. Con objetivo de seguir una metodología que ayude a la comprensión y a identificar todos los rasgos importantes de las incidencias, se deben seguir ciertas pautas a la hora de su creación, las cuales se explican a continuación.

Las incidencias internas deben constar de un título breve y conciso que ayude a identificar el motivo de la incidencia. Además, dicho título debe comenzar con un identificador único compuesto del número de incidencia (que seguirá el orden natural respecto a la última incidencia interna reportada) acompañada de una letra identificativa de su prioridad. La prioridad de una incidencia será determinada a criterio propio propia persona que abra la incidencia, siguiendo la siguiente definición:

* Prioridad baja (B): la incidencia no bloquea el trabajo que se está desarrollando en este momento, pero debe ser solventada para evitar posibles conflictos o incoherencias.
* Prioridad media (M): la incidencia está bloqueando alguna parte del trabajo que se está desarrollando actualmente, por lo que conviene solventarla sin demora para poder continuar trabajando con normalidad.
* Prioridad alta (A): la incidencia bloquea por completo el trabajo en desarrollo y por lo tanto debe ser solventada con la máxima celeridad posible.

De este modo, el identificador estará finalmente compuesto por el siguiente patrón:

`I-XXX-Y`

Siendo “XXX” el número de incidencia interna definido cronológicamente e “Y” la letra correspondiente a la prioridad estipulada de dicha incidencia.

En cambio, si la incidencia en cuestión trata sobre la elaboración o modificación de un documento de texto en lugar de corresponder a un trabajo de código o configuración, deberá seguir el siguiente esquema:

`I-DOC-XXX-Y`

Siendo “XXX” e “Y” las mismas variables descritas anteriormente, pero incluyendo en el título de la incidencia las iniciales “DOC” para indicar que se trata de un documento de texto.

Por otra parte, las incidencias deben poseer una clara y concisa descripción que explique el motivo de la misma y a ser posible una propuesta para su solución. De este modo todos los miembros del grupo conocerán en detalle el motivo de la incidencia, y gracias a las funcionalidades existentes en la plataforma de GitHub, podrán comentar en dicha incidencia para proponer soluciones o para confirmar que esta ya ha sido solventada.

En el proceso de creación de incidencia, esta deberá ser asignada al proyecto de “Pícaro Autentificación” y una vez que esté creada podrá ser asignada a un estado. Existen tres estados posibles: “To do”, “In Progress” y “Done”. Al crear la incidencia, esta deberá ser asignada al estado “To do”. Una vez que el responsable asignado a la incidencia comience a trabajar en ella, el mismo cambiará el estado a “In Progress” y una vez que finalice la solución de la misma, cambiará el estado finalmente a “Done”.

Durante el proceso de creación de incidencia, esta será asignada mediante las mecánicas que proporciona el propio GitHub al miembro del equipo que está trabajando en esa parte del proyecto. En el peculiar caso de que al abrir la incidencia por algún motivo no se sepa quién es el responsable al que se debería asignar, esta quedará sin asignación y puesto que es visible por todo el equipo, el responsable de dicha incidencia deberá asignarse individualmente a ella.

Por otra parte, al crear la incidencia GitHub ofrece la posibilidad de otorgarle etiquetas para que puedan ser catalogadas. Es conveniente usar las etiquetas que correspondan de la lista existente, por ejemplo en el caso de las internas, siempre poseerán la etiqueta de “Autentificación”, acompañadas del tipo de incidencia que se trata.

Mediante los recursos que nos proporciona el propio GitHub podremos definir el estado de las incidencias, las cuales pueden encontrarse abiertas o cerradas. Al crear una incidencia, esta aparecerá automáticamente como “abierta” (Open), tal como podremos observar mediante un pequeño símbolo de exclamación verde junto al título o mediante la propia palabra “Open” bajo el título si se observa la incidencia en detalle. Una vez que un miembro del equipo comente en la incidencia para reportar que ya ha sido solucionada, este deberá cambiar el estado de la incidencia a “cerrada” (Closed) mediante el botón de la plataforma habilitado para ello, y así dar por solucionada la incidencia en cuestión. En el comentario en el que se indica que la incidencia ha sido solventada, es conveniente indicar, si procede, el commit o pull request que posee la solución llevada a cabo.

A continuación, podemos observar un ejemplo de una incidencia existente en el proyecto:

https://github.com/pabfrasan/decide/issues/99

## Incidencias intergrupales
Para llegar a un acuerdo sobre el protocolo a seguir a la hora de crear una incidencia intergrupal, los tres equipos de trabajo del proyecto convocaron una reunión donde dos representantes de cada uno de los mismos debatirían y acordarían el procedimiento a seguir a la hora de la creación de  la misma. Para ello, se usará la plataforma de GitHub y la funcionalidad de Issues proporcionada por éste, al igual que en las incidencias internas.

Los requisitos para abrir una incidencia intergrupal son similares a los usados para crear incidencias internas. Si se notifica alguna carencia en el funcionamiento de una parte del proyecto implementada por otro grupo, será razón para abrir una incidencia intergrupal. Por otra parte, también lo será si se produce algún tipo de conflicto entre dos implementaciones llevadas a cabo por diferentes equipos. Además, será de nuevo motivo de incidencia si se produce algún error con un sistema externo relacionado con el proyecto, tales como Travis o Heroku.
En primer lugar a la hora de crear una incidencia intergrupal, se deberá escribir un título claro y conciso que resuma el conflicto en cuestión. En principio dicho título no debería tener más de diez palabras, si esto por alguna razón no pudiera cumplirse, deberá comunicarse con el resto del equipo para explicar la razón por la cual dicho título debe poseer tal tamaño.

En segundo lugar, las incidencias intergrupales deben tener una descripción detallada y concisa que explique la razón por la que se ha abierto dicha incidencia, y si fuera posible, proponiendo una solución. Además, en ciertos casos será conveniente mencionar el commit o pull request en el que se da la incidencia reportada para facilitar la referencia.

En tercer lugar, estas incidencias deberán hacer uso de las etiquetas (Labels) implementadas en GitHub, remarcando el equipo al que se le está enviando dicha incidencia (Autentificación, Visualización o Votación según corresponda) y que se trata de una incidencia intergrupal haciendo uso de la etiqueta destinada para ello. Además, será conveniente añadir la etiqueta que indica el tipo de incidencia que es (bug o enhancement, por ejemplo).

El proceso de asignación de incidencia es el mismo que en las incidencias internas; se asignará el responsable de solucionar la incidencia en caso de que se conozca quién es el encargado de ella, pero si no fuera así, se dejará sin asignar y el propio responsable se asignará a ella.
Por último se proporciona un ejemplo de incidencia intergrupal llevado a cabo por uno de los miembros de nuestro equipo:
https://github.com/pabfrasan/decide/issues/108

## Gestión del Código Fuente
Procederemos dividiendo la gestión del código fuente en gestión externa y gestión interna, dado que en la reunión de todos los grupos de cada módulo se decidió que cada uno trabajase de forma autónoma en su rama develop correspondiente. También se decidió que, para unir los distintos módulos en el mismo sistema, se debía celebrar una reunión con un representante de cada grupo donde se supervisará y realizará dicha unión.

Para gestionar el código ágilmente, se integrará el repositorio en el ciclo de integración continua. Para más información al respecto, se puede observar el documento en el que se explica la gestión de integración continua del grupo.

### _Gestión externa del código fuente_
Para la gestión externa, tras llegar a un acuerdo en una reunión de la organización con al menos un representante de cada grupo, se decidió crear un repositorio general de la organización (https://github.com/pabfrasan/decide) en el cual cada equipo trabajará en una rama develop de su módulo. Para organizarnos individualmente, cada equipo tendrá su Project donde podrán administrar las distintas incidencias o features que el equipo deba gestionar (https://github.com/pabfrasan/decide/projects).

Con el objetivo de simplificar el máximo posible la integración de los distintos proyectos de los equipos, se decidió seguir una estructura Git-Flow, donde la estructura general sea master-developModulo-developModuloUvus, donde ‘Modulo’ es el nombre del módulo del equipo asociado y ‘Uvus’ es el usuario virtual de la universidad de Sevilla a quien pertenece dicha rama individual dentro del módulo. De esta manera, cada equipo trabajará independientemente en su rama develop correspondiente integrando los distintos cambios propuestos para su módulo, donde se podrán probar dichos cambios sin afectar al resto de módulos o al trabajo del resto de equipos. 

Por otro lado, para las uniones de trabajo a la rama master, se llegó a un consenso en una reunión entre los distintos equipos. En dicha reunión se estipuló que para unir los cambios de la rama developModulo a la rama master se debía convocar primero una reunión con al menos un representante de cada equipo. En ella se unirán los cambios de las ramas developModulo a la rama master, siendo esta unión supervisada en dicha reunión y asegurándose de que dicha unión no afectaba a ningún módulo, así como que las diferentes features implementadas seguían funcionando sin problemas. 

También se tendrá en cuenta la integración continua, por lo que para que dicha unión se pueda mantener, Travis debería haber pasado todos los test de manera satisfactoria. 

En caso de que existiesen problemas, dicha unión sería revertida y se tendría que repetir la reunión cuando estos errores fueran solventados. Tras dicha reunión el representante de cada equipo deberá informar a su equipo de la unión realizada y de los cambios que esta pueda suponer al trabajo realizado. Si se detectasen fallos después de dicha unión estos serán tratados a través de una incidencia externa.

### _Gestión interna del código fuente_
Respecto a la gestión del código fuente para nuestro grupo, se decidió en consenso que para una gestión eficiente del código seguiremos un patrón que estipulamos en una reunión de equipo.

Para nuestro proyecto nos basamos también en lo usado para la organización externa, creando una rama ‘’developAuthentication’’ para realizar los commits de nuestras ramas personales, las cuales siguen el patrón ‘’developAuthenticationUVUS’’ donde UVUS es el usuario virtual de la universidad de Sevilla del alumno en sí.  Por lo tanto, la unión de nuestro código con el de la organización se hará desde la rama develop del equipo.

Respecto a las tareas, fueron realizadas sin seguir un formato previamente designado. Tras llegar a un consenso sobre las tareas a realizar sobre el proyecto, estas eran asignadas en reuniones de equipo para asegurar el entendimiento de estas por parte del equipo al completo. Posteriormente, eran revisadas por el equipo para comprobar que no se producían fallos en el sistema al aplicar un nuevo cambio.

En relación a las uniones de nuestras ramas personales con la rama develop del equipo, se decidió que estas se realizarían cuando se identificara que dicho cambio afectaba potencialmente a la continuación del proyecto o se detecte un potencial avance. De este modo el equipo de proyecto buscaba incidir lo mínimo posible en el sistema, reduciendo al mínimo los conflictos que pudieran suceder al unir dichas partes. Para ello, se determino que se debía crear un pull request el cual sería revisado por un compañero antes de autorizar dicha unión.

Para los commits, el equipo de proyecto decidió definir una plantilla base para realizarlos, de forma que se pudiera visualizar rápidamente el contenido de este. Dicha plantilla es la siguiente:

1. [Tipo][Título del commit]
2. [Descripción del commit]
3. (Incidencia referenciada)

Donde las distintas partes de la plantilla se corresponden con:

* **Título del commit:** Obligatorio.
* **Tipo:** Obligatorio. Puede ser fix/feature/test/doc.
* **Descripción del commit:** Obligatorio.
* **Referencia a una incidencia, si existiese:** Opcional.

Es posible observar ejemplos de commits realizados en la rama ‘’developAuthentication’’ del repositorio de la organización (https://github.com/pabfrasan/decide/commits/developAuthentication).

## Gestión de la construcción e integración continua
Para la gestión de la construcción y la integración continua las herramientas usadas han sido: 

* GitHub 
* TravisCI 
* Heroku 
* Codacy 

La configuración de las herramientas de Integración Continua se realizó antes de la integración de nuestro equipo en Decide-Picaro aunque ha sido modificada posteriormente, este documento esta escrito a día 17 de enero de 2021 a las 20:00 y es posible que haya sufrido modificaciones. La configuración de las herramientas de gestión continua ha sido realizada por [Franco Sánchez, Pablo](https://github.com/pabfrasan). Al haber desarrollado todos nuestros incrementos sobre un proyecto en Django, no existe mucha diferencia entre la configuración de integración continua procedente del proyecto original Decide y la que emplea nuestro proyecto. 

Comenzando con la configuración de Travis, fue modificada respecto a aquella presente en decide para funcionar en nuestro proyecto e integrarse con Heroku.

```
dist: xenial
services:
- postgresql
addons:
  postgresql: '9.4'
before_script:
- psql -U postgres -c "create user decide password 'decide'"
- psql -U postgres -c "create database decidedb owner decide"
- psql -U postgres -c "ALTER USER decide CREATEDB"
language: python
python:
- '3.6'
install:
- pip install -r requirements.txt
- pip install codacy-coverage
script:
- wget https://github.com/mozilla/geckodriver/releases/download/v0.27.0/geckodriver-v0.27.0-linux64.tar.gz
- tar -xzf geckodriver-v0.27.0-linux64.tar.gz
- chmod +x geckodriver 
- sudo cp geckodriver /usr/bin/
- rm geckodriver-v0.27.0-linux64.tar.gz
- sudo chmod 755 chromedriver
- sudo mv chromedriver /usr/local/bin
- wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add - 
- sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'
- sudo apt update
- sudo apt install google-chrome-stable
- cd decide
- cp travis_local_settings.py local_settings.py

- coverage run --branch --source=. ./manage.py test authentication --keepdb
- coverage run --branch --source=. ./manage.py test visualizer --keepdb
- coverage run --branch --source=. ./manage.py test voting --keepdb

- coverage xml
- python-codacy-coverage -r coverage.xml
deploy:
  provider: heroku
  app: picaro-decide
  strategy: git
```

La configuración de Travis primero define y ejecuta un servicio postgres en el servidor para la base de datos, crea un usuario llamado “decide” y una base de datos llamada “decide” para el que el usuario creado tiene los permisos. Posteriormente se establecen los parámetros de configuración de la versión de Python y los comandos de instalación de dependencias (En nuestro caso, aquellas que figuran en requirements.txt y las de análisis de Codacy. 

Tras la instalación de dependencias se procede a establecer la configuración local de Django (Rutas de ejecución) desde el fichero travis_local_settings.py, ya preparado para funciona sobre una máquina del servidor de integración continua. Se define después la configuración de Chromedriver que TravisCI necesita para pasar los tests UI, así como la instalación de Google-Chrome para la ejecución de dichos tests.

Posteriormente, se corre un análisis de cobertura de tests sobre los subsistemas que han recibido mejoras (Autenticación, Visualización y Votación). 

El último apartado de la configuración de Travis corresponde a las instrucciones de despliegue una vez que se ha ejecutado el script asignado a Travis. El despliegue requiere un proveedor, en nuestro caso Heroku, una app de Django que ejecutar, en nuestro caso Decide-Picaro, y la estrategia a seguir, git para nuestro proyecto.

```
% prepara el repositorio para su despliegue. 
release: sh -c 'cd decide && python manage.py migrate'
% especifica el comando para lanzar Decide
web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'
```

El procfile define la configuración de despliegue en el apartado “release:” accederá al fichero necesario para ejecutar el proyecto (/decide/decide/) y realizará una migración que creará las relaciones de los modelos sobre la base de datos de despliegue.  

El apartado de configuración “web:” se encarga de la ejecución del servidor web que aloja el proyecto desde el fichero `decide.wsgi`, notar que tiene activada su función de logging. El logging de la ejecución se puede consultar mediante el comando `heroku logs --tail` cuando se introduce en Heroku CLI (Debe estar autenticado).

La configuración de Codacy no está personalizada, al menos no se nos ha comunicado, por lo que usará las métricas y patrones que contenga por defecto. 

Como último punto, nuestro equipo posee una aplicación en Twitter y otra en Facebook que permite gestionar el log in. Es importante dado que Twitter y Facebook requiere establecer una URL de callback para funcionar correctamente, por lo que cuando se cambie de debug a producción deberemos establecer dicha URL a la url de Oauth del despliegue en Heroku. También se utiliza la API de Gmail para verificar los correos electrónicos de los nuevos registrados, su URL de acceso también debe ser configurada en su respectiva aplicación.

No se han establecido indicadores de calidad por parte de Decide-Picaro. 

## Gestión de liberaciones, despliegue y entregas

En esta sección se definirá un plan de gestión en el que trataremos los distintos aspectos que se deberían tener en cuenta a la hora de realizar las liberaciones, el despliegue y las entregas del proyecto.

### Gestión de liberaciones

En primer lugar, el equipo de proyecto convocará una reunión de cierre de proyecto en el que se verifique que se han cumplido todos los implementos funcionales que se pensaba llevar a cabo, así como que el funcionamiento del sistema asociado a la parte del módulo authentication es completamente correcto. Tras esto ya se podrá llevar a cabo la reunión con el resto de los grupos en la que se realice la correspondiente unión del código a la rama master.

En cuanto a la liberación del sistema decide-picaro-authentication esta se realizará cuando todos los módulos del sistema hayan integrado sus implementaciones en el proyecto grupal, con su respectiva unión a la rama master. Tras dicha integración y antes de liberarse el sistema, será imprescindible cambiar las url de callback de las APIs de Facebook y twitter, pues de otra forma el log in no funcionaría para dichas redes sociales. También se deberá a pasar a producción el sistema de verificación de usuario vía email, pues durante preproducción se ha usado un sistema debug en el que las urls de verificación aparecían por consola en lugar de enviar un email.

Esto conllevaría realizar la correspondiente reunión para la unión a master con al menos dos representantes de cada grupo, en la que se confirme y autorice dicha unión. Tras esto sería posible realizar el pertinente despliegue en Heroku en el que el proyecto quede debidamente liberado y pueda ser usado por cualquier persona que lo necesite.

### Licencia del Proyecto

El sistema decide se encuentra bajo una licencia copyleft GNU Affero General Public License v3.0, es una licencia que permite el uso comercial, modificación del código, distribución del código y uso tanto privado como en patentes.

El código consultado para la realización del formulario de registro emplea la siguiente licencia:

* Licencia MIT: Se permite gratuitamente el uso comercial, modificación, distribución y uso privado del código siempre y cuando se cite en las grandes porciones de código que hayan podido ser usadas la siguiente información:

```
MIT License

Copyright (c) 2016 Simple is Better Than Complex

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

* El snippet usado para los html y javascript de parte de los incrementos de nuestro equipo también se encuentran bajo una licencia MIT que estipula que debe añadirse el siguiente aviso:

```
Copyright (c) 2013 Bootsnipp.com

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
```

Por tanto las licencias empleadas por los incrementos de nuestro sistema usan licencias Open-Source que permiten gratuitamente el uso y modificación del software aportado, en el caso de la licencia MIT hay que añadir el mensaje de permiso tal y como se estipula sobre las grandes porciones que hayan sido usadas y modificadas. Las licencias MIT son compatibles con las licencias GPL tales como AGPL, pero sólo si se introducen partes bajo licencia MIT debidamente referenciadas dentro de un proyecto AGPL.

Visto esto, los incrementos realizados por el equipo de proyecto se encontrarían bajo una licencia GNU AGPL 3.0 al igual que los cambios del subsistema Decide, dado que uno de los términos de la licencia es precisamente no poder cambiar la licencia. Sin embargo las porciones de código sobre las que se han comentado en este apartado están cubiertas por sus respectivas licencias MIT.

### Gestión de despliegue

Para el implemento de las distintas funcionalidades del sistema y la aplicación de pruebas necesarias, el equipo de proyecto ha seguido un **despliegue en local** haciendo uso de un entorno virtual de Python con el conjunto de requerimientos necesarios para la ejecución del sistema. Esta información se encontrará detallada en la sección ‘’Entorno de desarrollo’’ en la que se detalla el uso que le ha dado el equipo y su configuración.

Respecto a los despliegues en remoto, el equipo de proyecto decidió que estos se realizarían haciendo uso de la plataforma Heroku, en la que para conseguir un despliegue correcto se precisó modificar algunas configuraciones. El equipo de proyecto decidió que se efectuarían dos despliegues en remoto, uno para nuestro módulo autentificación en solitario y otro conjunto con el resto de los grupos. De esta manera, el despliegue podrá ser probado en nuestro módulo antes de integrarse con el resto de los grupos. También, en caso de que se debiera realizar cualquier cambio en una posible defensa y hubiese que desplegar dicho cambio, evitaríamos el proceso burocrático de despliegue general impuesto para todos los grupos, en el que se debe efectuar una reunión con al menos un miembro de cada equipo para poder unir los cambios a la rama master (en la cual se encuentra en despliegue grupal).

Respecto al **despliegue remoto interno**, está administrado por [ Aguilar Alhama, Andrés](https://github.com/Andagualh) y se ha establecido de cara al M3 por recomendación del tutor del proyecto. Para el despliegue interno se realiza manualmente desde la rama deployAuthenticationM3. Para desplegar manualmente de esta forma debemos ejecutar el comando `git push heroku deployAuthenticationM3:master` en Heroku CLI (Siempre que estemos autenticados). El fichero Procfile es básicamente el mismo que está presente en la rama master y no cuenta con ninguna modificación notoria. En caso de encontrar un error al desplegar, será seguramente por la ejecución del collectstatic. Para solucionarlo podemos desactivar temporalmente la ejecución de este comando usando `heroku config:set DISABLE_COLLECTSTATIC=1`, desplegamos sin problemas y reactivamos la configuración con el siguiente comando: `heroku config:unset DISABLE_COLLECTSTATIC.` Básicamente lo que hemos hecho es establecer una variable de entorno en Heroku que ignora la ejecución del collectstatic. Tras haber reactivado la variable corremos desde Heroku CLI el comando nosotros mismos: `heroku run 'cd decide && python manage.py collectstatic'`, la razón de este fallo puede residir en haber utilizado WSL para este despliegue. Las API Keys y la configuración de correo electrónico que empleamos se han añadido como variables de entorno en Heroku.

El **despliegue remoto externo**, el del grupo de proyecto completo, ha sido realizado por [Franco Sánchez, Pablo](https://github.com/pabfrasan) del equipo de Visualización. Es un despliegue de integración continua y se realiza siempre que se realiza un Push a master. Este despliegue esta definido en el fichero `travis.yml` y se trata en el apartado de Gestión de la Integración Continua. Es el encargado de este despliegue quien tiene que añadir las API Keys y la configuración de correo necesarias para las funcionalidades desde el dashboard de Heroku como variables de entorno.

Respecto al despliegue por contenedores o máquinas virtuales, se ha optado por usar el despliegue por contendores usando Docker. La configuración de Docker ha sido realizada por [Franco Sánchez, Pablo](https://github.com/pabfrasan) y modificada por [ Aguilar Alhama, Andrés](https://github.com/Andagualh), observamos el script de despliegue de Docker:

```
version: '3.4'

services:
  db:
    restart: always
    container_name: decide_db
    image: postgres:10.15-alpine
    volumes:
      - db:/var/lib/postgresql/data
    networks:
      - decide
    environment:
      - POSTGRES_PASSWORD=postgres
  web:
    restart: always
    container_name: decide_web
    image: decide_web:latest
    env_file: 
      .env
    build: .
    command: ash -c "python manage.py migrate && gunicorn -w 5 decide.wsgi --timeout=500 -b 0.0.0.0:5000"
    expose:
      - "5000"
    volumes:
      - static:/app/static
    depends_on:
      - db
    networks:
      - decide
  nginx:
    restart: always
    container_name: decide_nginx
    image: decide_nginx:latest
    build:
        context: .
        dockerfile: Dockerfile-nginx
    volumes:
      - static:/app/static
    ports:
      - "8000:80"
    depends_on:
      - web
    networks:
      - decide

volumes:
  static:
    name: decide_static
  db:
    name: decide_db

networks:
  decide:
    driver: bridge
    ipam:
     driver: default
     config:
       - subnet: 10.5.0.0/16
```
El fichero de construcción crea un contenedor de docker con la aplicación decide, notar que obtiene las variables de entorno necesarias desde un fichero llamado ".env" que está fuera del control de versiones (Dado que contiene información sensible).

Y el Dockerfile:

```
from python:alpine

RUN apk add --no-cache git postgresql-dev gcc libc-dev
RUN apk add --no-cache gcc g++ make libffi-dev zlib-dev jpeg-dev python3-dev build-base

RUN pip install gunicorn
RUN pip install psycopg2
RUN pip install ipdb
RUN pip install ipython

WORKDIR /app

RUN git clone https://github.com/pabfrasan/decide .
RUN pip install -r requirements.txt

WORKDIR /app/decide

# local settings.py
ADD docker-settings.py /app/decide/local_settings.py

RUN ./manage.py collectstatic

#CMD ["gunicorn", "-w 5", "decide.wsgi", "--timeout=500", "-b 0.0.0.0:5000"]
```

Se han añadido las librerías zlib-dev y jpeg-dev a la instalación para poder instalar Tally apropiadamente. Este script ejecuta los comandos de instalación de dependencias necesarias para el despliegue con Docker, copia el local_settings.py desde docker-settings.py y corre un collectstatic antes de lanzar la aplicación.

### Gestión de entregas
La primera entrega del proyecto fue gestionada en el Milestone 0 con la inscripción del equipo en el formulario del proyecto, con fecha limite del **30/10/2020**.

La segunda entrega del proyecto fue el Milestone 1 donde se requería elegir una serie de incrementos a realizar y un vídeo donde se mostrase la correcta ejecución del proyecto decide, dicho vídeo debe mencionar los incrementos que se realizarán en Decide. Este entregable tuvo una fecha límite del **6/11/2020**.

Las entregas que contuviesen código no tuvieron que ser gestionadas hasta llegada la fecha final del Milestone 3, cuyo final estaba definido **con fecha 18/01/2021 a las 09:59**. Por lo tanto todos los implementos funcionales, así como la pertinente documentación deben estar preparadas y subidas antes de dicha fecha. Tras la fecha señalada no se podrá realizar ningún tipo de cambio en el repositorio o la documentación indexada en la entrega.

Para inscribirse a dicho Milestone y por consecuente tener derecho a realizar la defensa, fue necesario rellenar un formulario en el que se especificara toda la información necesaria sobre los ítems de dicha entrega, así como la información general del grupo, los implementos funcionales realizados.

Los ítems que deberán entregarse al final del Milestone 3 son los siguientes:
* Video de un máximo de 10 minutos en el que se expliquen los diferentes aspectos que se han implementado en el proyecto, así como una breve explicación de como se ha integrado nuestro grupo con el resto de los integrantes de decide-picaro.
* El equipo debe haber realizado la entrega, a través del formulario en el que se gestiona (https://forms.office.com/Pages/ResponsePage.aspx?id=TmhK77WBHEmpjsezG-bEadj6A5PJ10FFncK8Z2xtIq5UMVJIOVMwSE9EOUgxNjVBTUJaOVY0MkNDRyQlQCN0PWcu).
* Cada miembro del equipo deberá haber preparado una maquina con el entorno de desarrollo y despliegue listo para trabajar de manera individual. El despliegue será local y remoto, por lo que estará listo para trabajar de manera individual.

Tras la finalización y entrega del Milestone 3, si existiesen miembros del equipo que no quisieran presentarse al Milestone 4, el resto de los miembros que si quieran presentarse a dicho Milestone 4 para realizar mejoras al proyecto, podrán hacerlo aunque para ello tendrán que dejar claro cuál ha sido su trabajo desde el Milestone 3 en el que se han centrado para mejorar el proyecto. Para esto utilizarán los mecanismos que resulten más sencillos (los cuales podrían ser un fork de los repositorios, documentación, etc.) dejando clara la diferencia entre lo entregado en el Milestone 3 respecto del Milestone 4 en el correspondiente archivo de control de cambios.

## Ejercicio de propuesta de cambio

El ejercicio de propuesta de cambio de cara a la defensa del Milestone 3 ha quedado definido por el equipo de proyecto como ''Implementar un login social con GitHub''. Para conseguirlo se seguirá el siguiente proceso de trabajo:
* Se abre incidencia a la cual se asigna un miembro concreto, que será el que vaya a implementar el cambio.
* Se implementa el código de dicho cambio.
* Se hace el commit siguiendo el formato adecuado.
* Se hace push a rama personal.
* Se hace pull request a la rama developAuthentication o en su defecto a la que se deba.
* Se indexa dicho pull request en la incidencia.
* Si pasa las pruebas de travis en integración continua, se mueve la incidencia a 'Done' y se cierra.
* Si el pull request debiera rechazarse por alguna razón la tarea permanecerá en el apartado “Closed” del tablero Kanban y la incidencia deberá reabrirse si hubiera sido cerrada.
* Se realiza la pertinente reunión si hubiera que integrar dicho cambio en la rama master.
* Se redespliega con dicho cambio y se comprueba que todas las variables de entorno están configuradas correctamente.

## Conclusiones y trabajo futuro

Tras dar por finalizado el proyecto y realizar una sesión retrospectiva del trabajo, podemos afirmar que la integración con otros grupos ha sido excesivamente difícil debido a los puntos que se exponen a continuación:
* Se ha carecido de una organización eficiente de cara a las distintas entregas de los diferentes Milestone, produciéndose normalmente esta organización en los días previos a la finalización del Milestone.
* Debido al previo desconocimiento del funcionamiento, tanto del sistema decide como de las herramientas y tecnologías implicadas en el desarrollo, se empezó a trabajar eficazmente en el proyecto con bastante retraso, siendo el equipo avisado de ello en la defensa del Milestone 2.
* El abandono de dos miembros del equipo, el cual acabó formándose de solo 4 miembros, hizo que la planificación acordada cambiara completamente, teniendo esta que ser repetida después del Milestone 1.
* El cambio de subsistema de visualización a autentificación, provocó que el equipo tuviera que reelaborar los cambios que iba a implementar en el sistema. Este cambio de subsistema se produjo al ser el equipo introducido en un grupo con otros 2 equipos con los que integrarse, dado que el subsistema que habíamos elegido ya se encontraba asignado a uno de los grupos que componían dicho equipo.
* La carga de trabajo se realizó de una manera inconsistente a lo largo del proyecto, encontrándose prácticamente la plenitud de horas de trabajo al final del proyecto.
* Sin embargo, un punto positivo a destacar del equipo de proyecto ha sido la proactividad del mismo a la hora de comunicarse internamente y resolver la gran cantidad de conflictos que han ido apareciendo durante el proyecto.
* Otro punto positivo a destacar sería la buena organización a la hora del trabajo, en la cual se ha seguido a rajatabla la estrategia de branching y merging impuesta en los inicios del proyecto. De esta forma se han podido resolver a priori muchos errores y conflictos.

Como conclusión, podemos quedarnos como punto positivo con la resolución de conflictos del equipo de proyecto, solucionando cualquier problema que surgía durante el proyecto. Respecto a un punto negativo sería la organización, debido a la gran cantidad de tiempo que se ha dedicado en comprender, implementar y probar el sistema y sus herramientas, así como el integrarse con el resto de subsistemas.

Respecto a trabajo futuro, el equipo de proyecto que quisiera continuar trabajando en el módulo de autentificación debería plasmar su atención en los siguientes apartados:
* Realizar todos los login posibles con todas las redes sociales que falten en el sistema, de forma que tanto el registro como el login de usuario resulte lo más sencillo posible.
* Implementar más funcionalidad para el usuario, como podría ser  una función ''recuperar contraseña'' en caso de que el usuario haya olvidado su contraseña.
* Implementar la posibilidad de cambio de email en un usuario ya registrado, junto con su correspondiente confirmación del nuevo email.
* Definir un perfil más grande para el usuario, en el que se almacene todo tipo de información de contacto que pudiera hacer falta en un futuro (descripción del usuario, dirección postal, teléfono...).