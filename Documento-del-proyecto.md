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

## Resumen ejecutivo
Desde el equipo de cabina (booth) decidimos desde un principio desarrollar diferentes versiones de la cabina previamente desarrollada por la empresa Wadobo. Para esto decidimos realizar dos nuevas implementaciones de la misma, una usando el framework de desarrollo de aplicaciones web Angular y otra en forma de bot de Telegram.

Debido a que el objetivo era desarrollar dos aplicaciones totalmente independientes de la cabina original y que no van a desarrollarse usando la herramienta original (Django), optamos por realizar nuestras nuevas implementaciones en repositorios diferentes, uno para la aplicación de Angular y otro para el bot de Telegram.

#### Aplicación Angular

Se accede a través de la url de la aplicación desplegada en Heroku, en lugar de la anterior url usada en la versión de Django de Decide. La aplicación ahora sirve páginas dinámicas en lugar de las páginas estáticas devueltas por Django. Además de esto, los usuarios autenticados en el sistema, pueden ver las votaciones en las que está censados, no teniendo que cambiar de votación de la forma antigua (cambiando la url).

Además de lo anterior, en esta aplicación se han integrado varios cambios de otros susbsistemas, como los distintos tipos de autenticación implementados por el equipo de autenticación o diversos cambios en lo referente a las votaciones, como por ejemplo el uso de los nuevos atributos de las votaciones (partido político, provincia...) o los nuevos tipos de votaciones (permitiendo alguna de ellas la selección múltiple de opciones).

#### Bot de Telegram

Se ha generado un bot de Telegram usando el lenguaje Python que permite realizar funciones de votación sobre el sistema Decide. Esto incluye el autenticarse mediante usuario y contraseña, obtener las votaciones en las que está censado el usuario autenticado y realizar votaciones simples.

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

| Miembro del equipo                                                             | Horas | Commits | LoC   | Test | Issues | Incremento                             |
| ------------------------------------------------------------------------------ | ----- | ------- | ----- | ---- | ------ | -------------------------------------- |
| [Bueno Menéndez, Rubén](https://github.com/rubbuemen)                          | 75    | 42      | YY    | ZZ   | II     | Descripción breve                      |
| [de los Reyes García, José Manuel](https://github.com/JMdelosReyes)            | 80    | 31      | 15644 | 10   | 16     | Desarrollo de la aplicación en Angular |
| [Martínez Andrades, Christian](https://github.com/Christian-martinez-andrades) | 75    | 31      | YY    | ZZ   | II     | Descripción breve                      |
| [Mohamed Pérez, Abdelha](https://github.com/AbdelahMP)                         | 70    | 16      | YY    | ZZ   | II     | Descripción breve                      |
| **TOTAL**                                                                      | tHH   | tXX     | tYY   | tZZ  | tII    | Descripción breve                      |

En la tabla puede verse la siguiente información sobre la contribución de cada miembro del equipo al proyecto: 
  * Commits: Commits hechos por cada miembro.
  * LoC (Líneas de código): Líneas de código generadas por cada miembro.
  * Test: Tests generados por cada miembro.
  * Issues: Issues internas gestionadas por cada miembro del equipo.
  * Incremento: Principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos

Desde el principio tomamos la decisión de integrarnos con todos los equipos posibles de decide-moltres que nos permitiera nuestro subsistema. En este caso, al tener el subsistema Cabina, nos hemos integrado con los subsistemas Votación y Autenticación, ya que son los equipos con los que estamos directamente relacionados

* [Autenticación](https://github.com/decide-moltres/decide-Auth): Implementación de los métodos de autenticación añadidos por el equipo de autenticación en la cabina de Angular. Estos métodos los han ido añadiendo en la aplicación Decide en Django, por lo que nosotros desde la aplicación Angular hacíamos uso de esos métodos mediante la api proporcionada.
* [Votación](https://github.com/decide-moltres/decide-votacion): Uso de las apis generadas por el equipo de votación y uso de su nuevo modelo y tipos de votación. El equipo de votación ha ido modificando los modelos de votación y las apis disponibles en su módulo de Django, mientras que nosotros hemos ido modificando en la aplicación Angular teniendo en cuenta dichos cambios (nuevos atributos en los modelos, nuevos tipos de votación, etc.).


### Descripción del sistema (1.500 palabras aproximadamente)
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo

Junto a los demás subsistemas, cabe señalar que los que han mostrado mayor interés en la visión global del proceso de desarrollo han sido principalmente para nuestra integración: autenticación y votación, aunque cabe destacar también el interés en la comunicación de visualización y censo.

Hubiera sido interesante tener otros subsistemas en el desarrollo, pero como no ha habido grupos para estos desde el primer momento, entonces hemos debido utilizar lo proporcionado de base.

En cuanto al desarrollo del proyecto, tendriamos que diferenciar entre una parte de organización, tanto interna de nuestro subsistema Cabina como con el resto de los subsistemas de nuestra organización (Moltres). Por otro lado, tendríamos que diferenciar una parte de desarrollo de código interna y en conjunto con el resto de susbistemas de nuestra organización.

Respecto a la organización interna, decidimos asignar un project manager que se encargase de repartir de manera equitativa y organizada el trabajo a realizar. Se realizó un grupo de WhatsApp para los miembros de Cabina en donde llevabamos un seguimiento y control del proyecto, junto a dudas de este.

Entre todos los subsistemas nos hemos organizado de manera que hubiera un lider con el que comunicarse en cada subsistema (en nuestro caso, el project manager), y así evitar conflictos o desacuerdos debido a problemas de comunicación. Dicha comunicación se ha realizado a través de un grupo en común en Telegram.
Decidimos que lo más adecuado sería tener una organización en GitHub en común con el resto de subsistemas, en donde habría un repositorio común bifurcado del repositorio base y por otro lado, cada subsistema tendríamos nuestros propios repositorios, ya sean clonados o creados desde cero como ha sido en nuestro caso para nuestro proyecto en Angular y para el bot de Telegram. En dicha organización, aparecemos todos los miembros de Moltres divididos en equipos correspondientes a los subsistemas.
Por otro lado, cada subsistemas ha gestionado los problemas creando un tablero kanban del proyecto particular. En nuestro caso, tenemos uno llamado [Cabina](https://github.com/orgs/decide-moltres/projects/2), el cual ha permanecido privado durante el desarrollo pero ahora está público para su posible visualización por ajenos. Además, tenemos todos los de la organización Moltres un proyecto en común donde solicitamos las incorporaciones que necesitamos o problemas que se dan y que afectan al desarrollo en común.

La forma en la que se ha trabajado en el repositorio bifurcado en común con el resto de susbistemas, ha sido teniendo una rama por subsistema y a parte otra de desarrollo, de manera que cuando se quería incoporar un nuevo cambio a esta rama, habría que realizar un "pull request", el cual sería aceptado por un acuerdo previo por dos representantes de otro subsistema diferente al que realizó dicho "pull request". Finalmente, cuando se ha realizado toda la integración del proyecto, se lanzó una versión en la rama principal "master".

Para la forma en la que hemos trabajado internamente los del subsistema Cabina, hemos decidido desarrollar el código en una rama de desarrollo, de manera que cuando teníamos una gran parte implementada, incorporábamos dicho trabajo a la rama principal "master". El resto de susbistemas ha sido libre de trabajar con la estrategia de ramas que quisieran.

Además de trabajar con GitHub, hemos hecho uso de tres herramientas adicionales entre toda la organización. Estos son: 

1. [Travis (haga click para ver todos los repositorios incorporados de la organización)](https://travis-ci.org/decide-moltres)
2. [Codacy (haga click para ver todos los repositorios incorporados de la organización)](https://app.codacy.com/gh/decide-moltres)
3. [Heroku (haga click para ver la aplicación en común)](https://egc-decide-moltres.herokuapp.com/admin)

Como podemos observar, para *Travis* cada subsistema tiene configurado sus propios repositorios y además el repositorio en común para realizar la integración continua. En nuestro caso particular tanto para nuestro repositorio en Angular como para nuestro bot de Telegram, se realizará el conjunto de pruebas cada vez que se haga un "push" a la rama principal master unicamente. De esta forma verificamos si se superan con éxito.

De la misma manera, para *Codacy* cada subsistema tiene configurado sus propios repositorios y aunque acordamos al principio todos los subsistemas de la organización tener en común una serie de patrones a seguir, decidimos descartarlo a posteriori debido a inconsistencias, por lo que cada subsistema decidimos por nuestra cuenta los patrones a llevar a cabo. Nosotros explicamos los patrones que hemos seguido en la sección de Gestión de la construcción e integración continua.

En el caso de *Heroku*, toda la organización comparte un proyecto único desplegado sobre la rama principal "master", en la que se encontrará todo el desarrollo en conjunto con los otros subsistemas.
Además, nosotros en particular, tenemos un despliegue realizado para nuestra aplicación en Angular: https://decide-angular.herokuapp.com/

Por último, se pone un ejemplo del protocolo de actuación llevado a cabo para el cambio propuesto al sistema, como es la realización de la aplicación base hecha en Python con Django pasada a una aplicación hecha en TypeScript con Angular:

1. En primer lugar, se realiza una "issue" en el tablero kanban del proyecto Cabina, con las etiquetas correspondientes asignadas, la persona correspondiente asignada y el milestone objetivo.
2. Después, se desarrolla el código pertinente a dicho "issue" y cuando está finalizado, se realiza un commit con el formato acordado (ver Gestión del Código) haciendo referencia al "issue". Finalmente se realiza un push a la rama develop.
3. Se pasa dicha "issue" a revisión para que el resto de componentes del equipo de Cabina puedan comprobar su correcta implementación y cuando está revisado, se cierra y se mueve a "Hecho".
4. Tras realizar la incorporación y revisión de un número determinado de issues, se realiza un "merge" a la rama principal "master". Tras esto se realizará la toda la integración continua de pruebas en Travis y el despliegue en Heroku.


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