El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases.

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1 o 2, mañana o tarde), curso académico, nombre del proyecto (deliberaciones, almacenamiento,...) e ID de ópera. Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

Debe ser un documento visual en el formato que elija el grupo. Puede ser una presentación, puede ser un vídeo, pueden ser una mezcla de diferentes estilos.

A pesar de ser un documento visual, debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

Tenga en cuenta los siguientes comentarios generales: 

* Siempre enumerar las secciones y subsecciones o en su caso use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_
* Todas las figuras deben tener una leyenda y deben ser referenciadas y explicadas en el cuerpo del texto del documento.
* Evitar repetir la misma información en varios sitios. En un informe técnico se debe intentar contar las cosas en un solo sitio salvo el resumen, introducción y conclusiones en donde es frecuente repetir información y, en caso de tener que repetir algo para aclarar la lectura del texto se debe poner una referencia al sitio principal donde se dan detalles del asunto en cuestión. Ejemplo: Como se explica en la Sección X.Y, el entorno de desarrollo que se usa en el proyecto es ZZZZ.

* Debe quedar clara, en cada bloque, la diferencia entre:
  * el proceso abstracto de gestión definido
  * la herramienta que da soporte e implementa  dicho proceso y cómo se usa dicha herramienta
  * la posible descripción de la instalación de dicha herramienta si es que fuera relevante y necesario. En muchos casos podría ser más práctico poner un vídeo y poner un enlace al mismo describiendo estos pasos.
  * evidencias de que ha seguido el proceso descrito con las herramientas descritas en su propio proyecto 
  * lecciones aprendidas si las hubiera. En este apartado se pueden poner reflexiones y lecciones aprendidas. Se hizo algo de una forma y se ha visto que, tal vez, hubiera sido mejor hacerlo de otro modo. 

En el proceso abstracto se define la norma de uso del proceso sin especificar nada concreto con respecto a una herramienta determinada (e.g. Git). En la parte de cómo dar soporte a ese proceso con una herramienta determinada se especifican detalles de cómo dar soporte al proceso abstracto con la herramienta. Por último, en las evidencias se deben enlazar a partes del repositorio de su proyecto donde se pueda ver que ha seguido los procesos y herramientas descritos. Recuerde que **Las herramientas son medios que dan soporte a un proceso, no son el proceso**.

* Pensar en todo momento que el documento debería ser comprensible por otros compañeros vuestros que no hayan hecho el 
trabajo. En muchos los casos esto no suele ser así y el documento suele dar por asumidos muchos conocimientos y  no pone referencias a dónde buscar más información.

# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

## Índice

1. 

2.

## Resumen ejecutivo (800 palabras aproximadamente)
Desde el equipo de cabina (booth) decidimos desde un principio desarrollar diferentes versiones de la cabina previamente desarrollada por la empresa Wadobo. Para esto decidimos realizar dos nuevas implementaciones de la misma, una usando el framework de desarrollo de aplicaciones web Angular y otra en forma de bot de Telegram.

Debido a que el objetivo era desarrollar dos aplicaciones totalmente independientes de la cabina original y que no van a desarrollarse usando la herramienta original (Django), optamos por realizar nuestras nuevas implementaciones en repositorios diferentes, uno para la aplicación de Angular y otro para el bot de Telegram.

#### Aplicación Angular

Se accede a través de la url de la aplicación desplegada en Heroku, en lugar de la anterior url usada en la versión de Django de Decide. La aplicación ahora sirve páginas dinámicas en lugar de las páginas estáticas devueltas por Django. Además de esto, los usuarios autenticados en el sistema, pueden ver las votaciones en las que está censados, no teniendo que cambiar de votación de la forma antigua (cambiando la url). Además, en las votaciones de tipo "Senate" se permite la respuesta múltiple.

#### Bot de Telegram

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Bueno Menéndez, Rubén](https://github.com/rubbuemen) | HH | XX | YY | ZZ | II | Descripción breve 
[de los Reyes García, José Manuel](https://github.com/JMdelosReyes) | HH | XX | YY | ZZ | II | Descripción breve 
[Martínez Andrades, Christian](https://github.com/Christian-martinez-andrades) | HH | XX | YY | ZZ | II | Descripción breve
[Mohamed Pérez, Abdelha](https://github.com/AbdelahMP) | HH | XX | YY | ZZ | II | Descripción breve 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos

Desde el principio tomamos la decisión de integrarnos con todos los equipos posibles de decide-moltres que nos permitiera nuestro subsistema. En este caso, al tener el subsistema Cabina, nos hemos integrado con los subsistemas Votación y Autenticación.

* [Autenticación](https://github.com/decide-moltres/decide-Auth): Implementación de los métodos de autenticación implementados por el equipo de autenticación en la cabina de Angular. 
* [Votación](https://github.com/decide-moltres/decide-votacion): Uso de las apis generadas por el equipo de votación y uso de su nuevo modelo y tipos de votación.

### Descripción del sistema (1.500 palabras aproximadamente)
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. 

### Entorno de desarrollo (800 palabras aproximadamente)
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Gestión de incidencias
El proceso de gestión de incidencias (issues) que hemos seguido en nuestro subsistema (cabina) puede diferenciarse en tipos, gestión de incidencias internas y gestión de incidencias externas. En cualquier caso, estas incidencias son gestionadas mediante las issues de GitHub.

#### Gestión de incidencias internas

Por lo general, las incidencias son creadas por los responsables de cada uno de los dos proyectos, aunque no es algo obligatorio y, dado el caso, cualquier miembro del equipo puede crear alguna incidencia.

Dado que tenemos dos proyectos y, por lo tanto, dos repositorios distintos (decide-cabina-angular y decide-cabina-telegram), decidimos crear un proyecto en GitHub llamado Cabina en el que poner todas las issues referentes a estos proyectos/repositorios. Las issues referentes a cada uno de estos repositorios pueden diferenciarse mediante el uso de las siguientes etiquetas/tags:

- ```Angular```: La issue hace referencia al proyecto Angular.
- ```Telegram```: La issue hace referencia al proyecto del bot de Telegram.

En cuanto a la fecha en la que tiene que estar lista una issue se han usado como etiquetas/tags los diferentes milestones de la asignatura, siendo estos:

- ```M1```: Sistema funcionando con incremento.
- ```M2```: Taller de automatización.
- ```M3```: Entrega y defensa de proyectos.

Para poder diferenciar el tipo de una issue hemos usado las siguientes etiquetas/tags:

- ```feat```: Hace referencia a una nueva característica o funcionalidad.
- ```config```: Hace referencia a una issue de configuración.
- ```docs```: La issue es de documentación.
- ```fix```: Algo no funciona correctamente o falla directamente.
- ```refactor```: Cambio en el código sin cambiar su funcionalidad.
- ```test```: Issue haciendo referencia a testing.

En cuanto a las prioridades de las issues, se han gestionado mediante el uso de las siguientes etiquetas/tags:

- ```priority:low```: La issue no es demasiado importante.
- ```priority:medium```: La issue tiene cierta importancia y es mejor que se resuelva rápido.
- ```priority:high```: La issue debe resolverse lo antes posible.

Finalmente, cada issue debe tener al menos un miembro del equipo asignado en función de la dificultad o prioridad de la misma.

Una vez que las issues son creadas estas deben ser referenciadas en el footer de los commits relacionados con las mismas, de forma que haya trazabilidad entre issues y commits, tal y como se indica en la plantilla de los commits.

#### Gestión de incidencias externas

En cuanto a las incidencias internas, se ha usado un proyecto de GitHub enlazado al [repositorio general de la organización](https://github.com/decide-moltres/decide). En dicho proyecto (Decide-Moltres) se han definido unas etiquetas que nos permitieran saber qué subsistemas estaban involucradas en la misma. Estas etiquetas de los subsistemas son:

- ```Cabina```: Grupo Cabina.
- ```Votación```: Grupo Votación.
- ```Autentificación```: Grupo Autentificación.
- ```Censo 1```: Grupo Censo.
- ```Censo 2```: Grupo Censo 2.
- ```Visualización```: Grupo Visualización.

Igualmente, al crear las issues estas eran asignadas a, al menos, un miembro de cada uno de los miembros de los subsistemas involucrados.

Para asegurar la homogeneidad de las issues externas hemos usado plantillas para las mismas. Estas plantillas han sido:

##### Plantilla para Bug

Como su nombre indica, estas issues son creadas en caso de encontrar un error o mal funcionamiento en el repositorio general de la organización.

```
---
name: Bug report
about: Create a report to help us improve
title: "[BUG]"
labels: bug
assignees: ''

---
name: Bug report
about: Create a report to help us improve
title: ''
labels: ''
assignees: ''

---

**Describe the bug**
A clear and concise description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

**Expected behavior**
A clear and concise description of what you expected to happen.

**Screenshots**
If applicable, add screenshots to help explain your problem.

**Desktop (please complete the following information):**
 - OS: [e.g. iOS]
 - Browser [e.g. chrome, safari]
 - Version [e.g. 22]

**Smartphone (please complete the following information):**
 - Device: [e.g. iPhone6]
 - OS: [e.g. iOS8.1]
 - Browser [e.g. stock browser, safari]
 - Version [e.g. 22]

**Additional context**
Add any other context about the problem here.
```

En esta plantilla podemos observar los siguientes apartados a rellenar:

- ```Descripción```: Descripción general del problema.
- ```Cómo reproducir el error```: Pasos necesarios para replicar el error.
- ```Comportamiento esperado```: Qué es lo que tiene que pasar.
- ```Entorno```: Entorno en el que se ha producido el error (navegador, móvil...).
- ```Contexto adicional```: Cualquier otro dato que pueda ser de utilidad.

##### Plantilla para Feature

Tipo de issue usada en el caso de querer solicitar que se añada alguna nueva funcionalidad al sistema, seguramente entre diferentes subsistemas.

```
---
name: Feature request
about: Suggest an idea for this project
title: ''
labels: ''
assignees: ''

---

**Is your feature request related to a problem? Please describe.**
A clear and concise description of what the problem is. Ex. I'm always frustrated when [...]

**Describe the solution you'd like**
A clear and concise description of what you want to happen.

**Describe alternatives you've considered**
A clear and concise description of any alternative solutions or features you've considered.

**Additional context**
Add any other context or screenshots about the feature request here.
```

En esta plantilla podemos observar los siguientes apartados a rellenar:

- ```Relación con un problema```: Descripción del problema si la issue está relacionada con uno.
- ```Solución deseada```: Solución preferible del creador de la issue.
- ```Alternativas```: Alternativas que se le ocurran al creador de la issue.
- ```Contexto adicional```: Cualquier otro dato que pueda ser de utilidad.

Ejemplo de issue siguiendo este patrón:

[Añadir api que devuelva las votaciones de un usuario dado](https://github.com/decide-moltres/decide/issues/2)

### Gestión del código fuente (1.500 palabras aproximadamente)
se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Guía de cómo y cuándo hacer _commits_: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías. 
* _Usage model_ del repositorio: ¿cómo se gestiona el repositorio tanto del proyecto general como de su subproyecto?

### Gestión de la construcción e integración continua (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso de integración continua que usa
* Herramientas que está usando para dar soporte a ese proceso
* Cuáles son los (al menos) 5 indicadores de calidad de los builds que ha utilizado para guiar su proceso. De detalles sobre este aspecto. 

### Gestión de liberaciones, despliegue y entregas (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables

### Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega