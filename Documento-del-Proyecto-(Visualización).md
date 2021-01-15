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
| Franco Sánchez, Pablo | 65 | 13 | 260 | 6 | 6 | Bot de Telegram y pódium de las opciones más votada de una votación |
| García Villalobos, Abraham | 65 | 13 | 260 | 6 | 6 | Visualización de una gráfica de barras y exportación a formato PDF y PNG de la tabla y gráficas de los resultados |
| Guerrero Romero, Martín Arturo | 65 | 13 | 260 | 6 | 6 | Modo oscuro de la parte de visualización, internacionalización del proyecto y creación de nuevas vistas |
| Gutiérrez Prieto, Gabriel | 70 | 14 | 280 | 7 | 7 | Bot de Discord |
| Lopez, Thibaut | 65 | 13 | 260 | 6 | 6 | Envío de correos |
| Soto Ponce, David | 65 | 13 | 260 | 6 | 6 | Visualización de una gráfica circular y visualización del número de votos que tiene una votación no finalizada |

Para aportar evidencias sobre el número de horas que cada miembro del equipo ha dedicado en el proyecto se ha utilizado la herramienta Clockify, herramienta de seguimiento del tiempo para contabilizar la duración que ha tenido la realización de cada una de las tareas implementadas. Para mayor claridad de estos datos, se hizo uso de un espacio de trabajo (workspace) privado del equipo y se establecieron diferentes tareas (task).
Para aportar evidencias sobre el número de commits y líneas de código (LoC en la tabla, del inglés “Lines of Code”) se ha seguido la recomendación del profesor de prácticas, José A. Galindo, y hemos utilizado la herramienta ‘git-fame’. La instalación y uso de esta herramienta fue realizada por parte del miembro del equipo David Soto Ponce. Para ello se siguieron las instrucciones expuestas en el repositorio de GitHub del siguiente enlace: [git-fame](https://github.com/casperdcl/git-fame)

Para aportar evidencias sobre el número de issues y tests realizados por cada uno de los miem-bros del equipo, se ha hecho un seguimiento manual a través de la herramienta GitHub. En el caso de los test, hemos realizado un seguimiento de los commits en los que se han hecho di-chos tests, mientras que en las issues hemos obtenido la información del tablero de issues de GitHub.
Por último, respecto a los incrementos realizados, en la tabla solo constan los de mayor dificultad realizados por cada uno de los miembros del equipo. A continuación se expone una lista más detallada de cada uno de los incrementos realizados por cada miembro del equipo:

* **Franco Sánchez, Pablo**: Bot de Telegram que avisa a tiempo real sobre el inicio, finalización y recuento de las votaciones y pódium de las tres opciones más votada de una votación que se está visualizando.
* **García Villalobos, Abraham**: Gráfica de barras sobre una votación finalizada, exportación de la gráfica circular y la gráfica de barras en imagen formato PNG y exportación de la tabla y ambas gráficas en archivo formato PDF.
* **Guerrero Romero, Martín Arturo**: Modo oscuro de toda la parte de visualización, inter-nacionalización de todo el proyecto, vistas de “_contact us_” y “_about us_” y mejora del CSS de la parte de visualización.
* **Gutiérrez Prieto, Gabriel**: Bot de Discord
* **Lopez, Thibaut**: Envío de los datos del formulario de contacto por correo y ubicación de la empresa en ‘_Google Maps_’.
* **Soto Ponce, David**: Gráfica circular sobre una votación finalizada, tabla del número de votos de una votación en curso y volver (botón) en las diferentes vistas de visualización.

#### Integración con otros equipos
La integración inicial del equipo pícaro estaba formada por dos equipos: visualización (el nuestro) y votaciones. El motivo de esto fue el conocimiento previo entre algunos de los miembros de ambos grupos de trabajo.
Por otro lado, debido a motivos organizativos, el profesorado decidió que un equipo que no había encontrado con quién integrarse se uniese a la integración previa ya realizada por el equipo pícaro, dando finalmente el equipo actual: **decide-pícaro-autenticación**, **decide-pícaro-votación** y **decide-pícaro-visualización**. Esta integración sorpresa y de última hora nos cogió desprevenidos. Sin embargo, consideramos que la experiencia ha sido positiva, no habiendo existido ningún problema de comunicación ni en llegar a acuerdos. Esto también se aplica al equipo de votación. Todas las integraciones se han hecho de manera no presencial debido a la situación sanitaria actual.

### 2. Descripción del sistema
### 3. Visión global del proceso de desarrollo
#### Ejemplo de cambio
En este subapartado se pone un ejemplo de una propuesta de cambio y el protocolo de actuación que se llevaría a cabo hasta su finalización del cambio propuesto en el sistema:
1. En primer lugar, se debe realizar una issue en el tablero del proyecto de Visualización en GitHub. Esta issue deberá contar con las etiquetas correspondientes, la persona o personas asignadas y la urgencia de la realización del cambio. Además, estará inicialmente en la columna “To do”.
2. El siguiente paso es mover la issue a la columna “In progress” y ejecutar el desarrollo del cambio en el código o documento pertinente por parte de la persona o personas asig-nadas. Una vez esté finalizado, se realiza un commit con la forma prefijada en el aparta-do 6. Gestión del código fuente, haciendo referencia a la issue del cambio. Lo siguiente es realizar un push a la rama ‘developVisualizer’ y mover dicha issue a la columna de “Done”.
3. Algún miembro del equipo Visualización ajeno al desarrollo de dicho cambio puede comprobar la correcta realización del cambio. Para ello, debe mover la issue a la columna “Review”, realizar las comprobaciones pertinentes y, si da el visto bueno, cerrar la issue y moverla a la columna “Reviewed”.
4. Cuando el grupo Visualización considere suficiente los cambios realizados en su rama principal (developVisualizer), se pondrá en contacto con los otros subsistemas de Pícaro para establecer un día y hora en el que realizar el merge a la rama principal (master), como lo establece la política de merges preestablecida por los grupos de Pícaro.
5. Por último, una vez realizado todo este proceso se llevarán a cabo todas las tareas de in-tegración continua de pruebas en ‘Travis’ y despliegue en ‘Heroku’.

### 4. Entorno de desarrollo
### 5. Gestión de incidencias
#### Gestión de incidencias internas
#### Gestión de incidencias intergrupales
### 6. Gestión del código fuente
### 7. Gestión de la construcción e integración continua
### 8. Gestión de liberaciones, despliegue y entregas
### 9. Ejercicio de propuesta de cambio
### 10. Conclusiones y trabajo futuro