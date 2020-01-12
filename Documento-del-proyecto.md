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
| [Bueno Menéndez, Rubén](https://github.com/rubbuemen)                          | 75    | 42      | YY    | 9   | II     | Descripción breve                      |
| [de los Reyes García, José Manuel](https://github.com/JMdelosReyes)            | 80    | 31      | 15644 | 10   | 16     | Desarrollo de la aplicación en Angular (desarrollo, testing y despliegue)|
| [Martínez Andrades, Christian](https://github.com/Christian-martinez-andrades) | 75    | 32      |  857  | 6   | 12     | Desarrollo de la aplicación en Angular (desarrollo, testing) y Telegram (desarrollo, testing y despliegue)                     |
| [Mohamed Pérez, Abdelha](https://github.com/AbdelahMP)                         | 70    | 16      | 496    | 9   | 13     | Desarrollo de la aplicación en Angular (desarrollo, testing) y Telegram (desarrollo y testing)                      |
| **TOTAL**                                                                      | 300   | tXX     | tYY   | 34  | tII    | Descripción breve                      |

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


### Descripción del sistema 
En este apartado explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Decide-Cabina-Moltres cuenta con dos proyectos, uno desarrollado en Angular y otro en Python.  Estos proyectos están fuera del proyecto en Django de Decide dado que la funcionalidad esencial de nuestro sistema es aportar una interfaz de votación al usuario diferente a la ya existente en el proyecto Decide original.
#### Decide-Cabina-Angular
Primero se detallará todo lo correspondiente con respecto al proyecto de Angular. Este proyecto se comunica mediante llamadas HTTP a la API de Decide, la cual tiene los métodos necesarios para la realización de una votación completa. Para la realización de funcionalidades en angular es necesaria la creación de modelos, componentes y servicios en TypeScript. 
Los modelos solo contarán con su constructor y los métodos extra necesarios. En nuestro caso, solo ElGamal posee métodos extra. 
Para poner un ejemplo de modelo se mostrará option.model.ts:
```
export class Option {
  constructor(
    public numb: number,
    public option: string,
    public selected: boolean) { }
}
```

Una componente cuenta con:
- ```<component-name>.component.css```: archivo css de la componente (estilos).  Al usar Bootstrap estos archivos no se han usado dado que van implícitos en el html. 
- ```<component-name>.component.html```: html (parte visual) de la componente
Como ejemplo de este tipo de archivo se mostrará el header.component.html dado que no contiene demasiado Bootstrap por lo que es más legible y a su vez contiene elementos propios de Angular como *ngIf:
```
<nav class="navbar navbar-expand-sm navbar-dark bg-dark">
  <a class="navbar-brand" routerLink="">Decide Moltres Cabina</a>
  <button class="navbar-toggler" (click)="isShown = !isShown" type="button" data-toggle="collapse" data-target="#smallNav">
    <span class="navbar-toggler-icon"></span>
  </button>

  <div class="collapse navbar-collapse" [ngClass]="{ 'show': isShown }" id="smallNav">
    <ul class="navbar-nav">
      <li class="nav-item" *ngIf="isLogged"><a class="nav-link" (click)="isShown = false" routerLink="votings">Votings</a></li>
    </ul>
    <ul class="navbar-nav ml-auto">
      <li class="nav-item" *ngIf="!isLogged"><a class="nav-link" (click)="isShown = false" routerLink="login">Login</a></li>
      <li class="nav-item" *ngIf="isLogged"><a class="nav-link" href="#" (click)="onLogout($event)">Logout</a></li>
    </ul>
  </div>
</nav>
```
- ```<component-name>.component.spect.ts```: corresponde al test de la componente. 
Se mostrará como ejemplo el header.component.spect.ts pero solo la parte del “it”, que es donde quedan definidos realmente los test, dado que el resto es configuración:
```
  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should have', () => {
    const navbarBrand = element.querySelector('.navbar-brand');
    const loginName = element.querySelector('.nav-item');
    expect(navbarBrand.textContent).toContain('Decide Moltres Cabina');
    expect(loginName.textContent).toContain('Login');
  });
```
- ```<component-name>.component.ts```: archivo TypeScript de la componente
Como ejemplo se mostrará el ```header.component.ts```. 
```
@Component({
  selector: 'app-header',
  templateUrl: './header.component.html',
  styleUrls: ['./header.component.css']
})
export class HeaderComponent implements OnInit {

  isLogged: boolean;
  isShown = false;

  constructor(private authService: AuthenticationService, private router: Router) { }

  ngOnInit() {
    this.authService.statusChanged.subscribe(res => {
      this.isLogged = res;
    });
  }

  onLogout(event: Event) {
    event.preventDefault();
    this.authService.logout().subscribe(res => {
      this.authService.removeToken();
      this.authService.changeLoggedStatus(false);
      this.router.navigate(['']);
      this.isShown = false;
    }, error => {
      console.log(error);
    });
  }
}
```
Las funciones ```“on. . . “``` son las que definen el comportamiento de la aplicación funcionando como controladores ante las peticiones que provienen de la vista. 

Un servicio cuenta con:
- ```<service-name>.service.ts```: archivo TypeScript del servicio. 
Como ejemplo se mostrará la llamada del login del servicio ```login.service.ts```:
```
@Injectable({
  providedIn: 'root'
})
export class AuthenticationService {

  isLogged: boolean;
  statusChanged = new EventEmitter<boolean>();

  constructor(private http: HttpClient) { }

  login(username: string, password: string) {
    if (username !== '' && password !== '') {
      return this.http.post(`${environment.apiUrl}authentication/login/`, {
        username,
        password,
      });
    }
  }
```
- ```<service-name>.service.spect.ts```: corresponde al test del servicio
  
Este test no varía con respecto al de las componentes. 

Nota: (para más información consultar [angular info](https://angular.io/docs).

La funcionalidad completa del proyecto abarca los siguientes pasos:
- Realizar un Login en la plataforma mediante el usuario y contraseña. Además, se realizó la integración con el subsistema de autentificación de manera que es posible realizar el login mediante Facebook, Google, Github, Reddit y Spotify.  Para realizar esta funcionalidad fue necesaria la creación de una componente Login junto con un servicio de autentificación que contiene las llamadas necesarias a la API Decide.
- Una vez logeado es posible visualizar todas las votaciones en las que el usuario está censado. La consulta necesaria junto con los métodos y su endpoint en la API Decide no estaban implementadas por lo que fue necesario una integración con el subsistema de votación para que nos habilitasen estas necesidades y poder obtener las votaciones con la restricción de que pertenezcan al usuario loggeado. Por otro lado, tras obtener la visualización de las votaciones será posible seleccionar una de ellas para proceder a la votación de esta. 
- Al ser seleccionado una votación podremos ver la pregunta de la votación junto con las opciones. Para esta funcionalidad fue necesario realizar cambios para así integrarnos con el subsistema de votación en la posibilidad de realizar selección múltiple dependiendo del tipo de votación.
- Por último, se podrá enviar la opción seleccionada.  Esta opción/es será encriptada de la misma manera que el decide de Django.  Para realizar esta encriptación fue necesario traducir el código de las entidades y métodos usados en el Django Decide y realizar el cambio a String de uno de los parámetros de encriptación dado que Angular no recogía el número obtenido por ser demasiado grande y lo representaba con potencias de 10.  Esto suponía que el encriptado no se realizase correctamente y al parar la votación y realizar el recuento no se realizase correctamente.  Tras consultar con los otros subsistemas si este cambio resultaba perjudicial en sus respectivas tareas y verificar que no les influían se estableció el cambio anteriormente mencionado como la solución al problema supuesto en la encriptación. 
  
Para finalizar la explicación del proyecto en Angular hay que mencionar el uso de un header para facilitar la transición en la página y un footer informativo. Además, cuenta con una página Home donde se resume que se puede hacer en la página y explica también de manera resumida qué es decide y angular, añadiendo un botón que redireccionará al repositorio Decide de Wadobo y a la página oficial de Angular respectivamente. Por otro lado, se ha usado Bootstrap para la mejora de la estética de la página y así mejorar la experiencia del usuario al usar este proyecto para realizar las votaciones en Decide. 

#### Decide-Cabina-Telegram
La funcionalidad de este proyecto consiste en crear un Bot interactivo de telegram que nos guíe paso a paso para realizar una votación en Decide. 

Para ello, se consultaron diversos tutoriales de creación de bots y de cómo realizar su integración con Heroku ([telegram-heroku]( https://medium.com/python4you/creating-telegram-bot-and-deploying-it-on-heroku-471de1d96554 ), [webhook]( https://planetachatbot.com/telegram-bot-webhook-heroku-fa53c5d72081) , [telegram-conversación](https://github.com/python-telegram-bot/python-telegram-bot/tree/master/examples)).

Tras pensar la estructura de votación que debería seguir el bot en la conversación se decidió que se realizaría en un recorrido único indicando el bot paso a paso lo que se debe realizar o añadiendo botones de keyboard para que el usuario continúe o seleccione la opción deseada, estas opciones serán las votaciones que se pueden votar y sus opciones de voto. 
El bot queda dividido en entre el ```main.py``` donde se encuentra el proceso que seguirá la conversación con el usuario:
```
        states={
            LOGIN: [MessageHandler(Filters.regex('^(Login)$'), login.login)],

            STORE: [MessageHandler(Filters.text, login.store)],

            VOTINGS: [MessageHandler(Filters.regex('^(Vote)$'), votings.votings)],

            VOTING: [MessageHandler(Filters.text, voting.voting)],

            SAVE_VOTE: [MessageHandler(Filters.text,save_vote.save_vote)]
        },

```
En la carpeta Bot se encontrarán los archivos . py que contienen las llamadas a la API de Decide (```llamadas.py```):


```
def get_token(credentials):

    r = requests.post(config.API_DECIDE + "authentication/login/", credentials)

    return r

def get_votings(id):

    r = requests.get(config.API_DECIDE + "voting/user/?id="+str(id))
    return r

def get_user(token):
    data = {'token': token}
    r = requests.post(config.API_DECIDE + "authentication/getuser/", data)
    return r

def save_vote_data(data_dict):
    
    headers = {"Authorization": "Token " + data_dict['token'],
                "Content-Type": "application/json"}
    
    r = requests.post(config.API_DECIDE + "store/", json=data_dict, headers = headers)

    print(r.status_code)
    return r
```
El resto de las clases correspondientes a los métodos necesarios para el avance de la conversación. 
Por último, hay un archivo llamado ```config.py``` ubicado en la carpeta configurations cuyo para configurar el bot para su uso local o despliegue en heroku de manera rápida y eficiente:

```
API_DECIDE = 'http://egc-decide-moltres.herokuapp.com/'
#LOCAL
#API_DECIDE = 'http://localhost:8000/'

BOT_TOKEN = '1061457099:AAEGl9QPI9tZtokcj_WOXk1J20sI_EIOgYk'
#DEVELOP TOKEN
#BOT_TOKEN = "983949962:AAEXR0cg1bJ6ixBob-WXanYMKwrSl27HBtY"

#=======HEROKU============
#WEBHOOK = False
WEBHOOK = True
IP = '0.0.0.0'
PORT = '8443'
BOT_URL = 'https://api.telegram.org/bot1061457099:AAEGl9QPI9tZtokcj_WOXk1J20sI_EIOgYk'
HEROKU_APP_NAME = 'decide-cabina-telegram'

```

El proceso que seguirá el Bot para votar será el siguiente:

- Se deberá iniciar mediante el comando ```/start``` en el chat del bot Decide-Cabina-Telegram. El bot se presentará y nos aparecerá en el teclado un botón “Login” que al pulsarlo se escribirá automáticamente “Login” en el chat y el bot nos pedirá que se indique el nombre de usuario y contraseña de la siguiente forma:

    - Username 
    - Contraseña

- Tras introducir estos datos, el bot se encargará de consultar con la API Decide estos datos y si son correctos continuará el proceso de votación.  De no ser correctos nos indicará un error de autentificación y nos pedirá volver a comenzar. 
- En el caso de ser correctos estos datos nos aparecerá un botón “Vote” que al pulsarlo se escribirá “Vote” en el chat y continuará el proceso consultando en Decide las votaciones asignadas al usuario.  Al recuperar estas votaciones nos aparecerán las votaciones al igual que los botones anteriores.  Al pulsar en una votación nos mostrará de igual manera las opciones que existen.  Al seleccionar una de estas opciones, el BOT encriptará los datos y se los enviará a Decide.  Si este envío ha funcionado correctamente se le informará al usuario de que todo fue bien y se acabará la conversación con el bot.  Para realizar otra votación se deberá repetir el proceso. En el caso de que el usuario decida cancelar en cualquier momento el proceso deberá teclear ```/cancel```.  Para un resumen del uso del bot, consultar el “readme” del repositorio. 

#### Cambios en el proyecto. 

- Implementar una interfaz mejorada con tecnología moderna: Angular 
- Interfaz de votación de telegram
- Facilitar otros tipos de login
- Poder realizar votaciones múltiples	
- Mostrar solo votaciones en las que el usuario puede votar
- Mostrar solo votaciones ya empezadas. 
- Visualización de nuevos atributos de las votaciones. 
- Usar componentes .css para la nueva interfaz.  Se ha usado Bootstrap
- Hacer la interfaz responsive, para que funcione en móviles.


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

### Entorno de desarrollo

En nuestro caso, hemos de distinguir entre distintos entornos de desarrollo. En primer lugar, hablemos del entorno de desarrollo en común con toda la organización Moltres.

#### Entorno común en Django

En dicho entorno se ha ido integrando cada subsistema de Moltres, añadiendo nuevas funcionalidades (principalmente ellos los que más, ya que Cabina se ha centrado en otro entorno de desarrollo).
Para el correcto funcionamiento de este proyecto bajo Windows, es recomendable tener instalado un entorno virtual. Por ello, necesitamos Python, que será el lenguaje de programación principal. Podemos crear el entorno virtual de la siguiente manera desde un CMD de Windows:

	python3 -m venv yourvirtualenvironmentname
	
Con esto tendremos un entorno virtual creado. Podemos activar dicho entorno situándonos dentro de este y escribiendo lo siguiente:

	source bin/activate
	
Con el entorno virtual activado, a continuación, podemos instalar los requisitos necesarios para que funcione el proyecto. Nos iremos al directorio donde se encuentra el archivo "requeriments.txt" y ejecutamos lo siguiente:

	pip install -r requirements.txt
	
Todos los requisitos necesarios para que funcione el proyecto son los siguientes:

- Django==2.0
- django-heroku
- gunicorn
- xlwt
- pycryptodome==3.6.6
- djangorestframework==3.7.7
- django-cors-headers==2.1.0
- requests==2.18.4
- django-filter==1.1.0
- psycopg2==2.7.4
- django-rest-swagger==2.2.0
- coverage==4.5.2
- django-nose==1.4.6
- jsonnet==0.12.1
- social-auth-app-django
- django-telegram-login

Tras la instalación de estos requisitos, será necesario tener una base de datos en local, con las credenciales definidas en el fichero local_settings.py. Podemos crear dicha base de datos con sus credenciales de la siguiente manera:

    sudo su - postgres
    psql -c "create user decide with password 'decide'"
    psql -c "create database decide owner decide"
    psql -c "ALTER ROLE decide CREATEDB"
    psql -c "ALTER USER decide CREATEDB"
    exit

Con esto tendremos lista nuestra base de datos. a estaría la base de datos. Ahora será necesario crear un usuario para decide, podemos hacerlo situándonos en donde se encuentra manage.py y ejecutando lo siguiente:

    python3 ./manage.py createsuperuser


Finalmente sólo nos quedaría realizar las migraciones necesarias. Para ello, ejecutamos los siguientes comandos:

	python3 ./manage.py makemigrations
	python3 ./manage.py migrate

Con esto tenemos ya todos los requisitos necesarios para que funcione. Tan sólo queda lanzar la aplicación usando el siguiente comando:

	 python3 ./manage.py runserver
	 
Esta aplicación será necesaria tenerla en marcha para mantener la comunicación en local con el entorno desarrollado en Angular y el bot de telegram.

A continuación se detalla sobre el entorno en Angular.

#### Entorno en Angular

Dicho entorno es específico de Cabina y basicamente nos centramos en una aplicación donde se pueda autenticar, visualizar los votos posibles para el usuario autenticado y poder votar, de manera que se realiza la comunicación correctamente con el despliegue del entorno en Django.

Para el funcionamiento de este módulo es necesario tener instalado [Node.js](https://nodejs.org/es/), descargadolo manualmente, y Angular ejecutando el siguiente comando:

	npm install angular

Además, hace falta el cliente de comandos de Angular, ejecutando el siguiente comando:

	npm i @angular/cli
	
Este entorno se ha creado desde el principio en Angular generando los componentes y servicios de manera que está moduladizado.
Los componentes se han generado usando la siguiente instrucción:

	ng generate component nombre_del_componente
	
Esto genera un módulo del componente que incluye un fichero en TypeScript donde se desarrollará toda la lógica de este, un archivo TypeScript donde se realizarán los tests de dicho módulo, un archivo html que será la vista y un archivo css para incluir estilos.

Si queremos crear un servicio, creando previamente una carpeta "services", ejecutamos el siguiente comando:

	ng generate service services/nombre_del_servicio
	
En los servicios generados, se realizará el manejo de datos y su lógica trabajando con los modelos creados.

Para tener los últimos módulos necesarios en la aplicación, será necesario ejecutar el siguiente comando:

	npm install -g

Todos los módulos quedarán instalados en la carpeta "node_modules".

Si queremos probar los tests unitarios realizados en el proyecto, ejecutaremos el siguiente comando:

	ng test
	
Para dichos tests unitarios, se usa [Karma](https://karma-runner.github.io/latest/index.html).
	
Si queremos probar los tests punto a punto (de vistas) realizados, ejecutaremos el siguiente comando:

	ng e2e
	
Para dichos tests punto a punto, se usa [Protactor](http://www.protractortest.org/#/).

Si queremos lanzar la aplicación, tan solo tenemos que ejecutar el siguiente comando:

	ng serve
	
Con esto tendremos el despliegue realizado en http://localhost:4200/
	
#### Entorno para el bot de Telegram

Dicho entorno es específico de Cabina y basicamente nos centramos en una aplicación donde a través de Telegram podamos autenticarnos, visualizar los votos posibles para el usuario autenticado y poder votar, de manera que se realiza la comunicación correctamente con el despliegue del entorno en Django.

Para el correcto funcionamiento de este proyecto bajo Windows, es recomendable tener instalado otro entorno virtual. Por ello, necesitamos Python, que será el lenguaje de programación principal. Podemos crear el entorno virtual de la siguiente manera desde un CMD de Windows:

	python3 -m venv yourvirtualenvironmentname
	
Con esto tendremos un entorno virtual creado. Podemos activar dicho entorno situándonos dentro de este y escribiendo lo siguiente:

	source bin/activate
	
Con el entorno virtual activado, a continuación, podemos instalar los requisitos necesarios para que funcione el proyecto. Nos iremos al directorio donde se encuentra el archivo "requeriments.txt" y ejecutamos lo siguiente:

	pip install -r requirements.txt
	
Todos los requisitos necesarios para que funcione el proyecto son los siguientes:

- telegram == 0.0.1
- python-telegram-bot
- requests

Necesitaremos dejar configurado el archivo "config.py" de la siguiente manera:

	API_DECIDE = 'http://localhost:8000/'

	BOT_TOKEN = "983949962:AAEXR0cg1bJ6ixBob-WXanYMKwrSl27HBtY"

	WEBHOOK = False
	IP = '0.0.0.0'
	PORT = '8443'
	BOT_URL = 'https://api.telegram.org/bot1061457099:AAEGl9QPI9tZtokcj_WOXk1J20sI_EIOgYk'
	HEROKU_APP_NAME = 'decide-cabina-telegram'

Con esto tenemos ya todos los requisitos necesarios para que funcione. Tan sólo queda lanzar la aplicación usando el siguiente comando:

	 python3 ./main.py runserver
	 
A continuación nos vamos a Telegram y buscamos el usuario *@pruebaEGC_BOT*. Presionamos sobre INICIAR para comenzar. Tras esto, nos autenticamos con el formato indicado. Finalmente podremos votar.


#### Entorno de desarrollo utilizado

Para trabajar de manera cómoda utilizando una consola de comandos, todos los miembros del equipo hemos decidido usar *Visual Studio Code*, ya que proporcionaba grandes facilidades para el desarrollo.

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

### Gestión del código fuente 
La gestión del código fuente en el proyecto podríamos dividirlas en una gestión externa y una interna, debido a que los distintos grupos de cada modulo pudieron acordar de manera interna la gestión su trabajo y los grupos también tuvieron que hacer una gestión común aceptada por todos ellos para lograr integrarse.

#### Gestión externa

En la gestión externa, tras un consenso del grupo de completo, decidimos crear una organización del proyecto en Github (https://github.com/decide-moltres) con todos los participantes divididos en equipos correspondientes a cada uno de los módulos en los que estaban asignados (https://github.com/orgs/decide-moltres/teams) para centralizar y tener un mayor control común por parte de todos los participantes a los avances que se realizaban en los distintos módulos .

Para la gestión del código, para la integración de los proyectos creamos un repositorio común con el proyecto inicial de Decide el cual gestionamos basándonos en git-flow , ya que íbamos a ir integrando los cambios que se realizasen en cada uno de los módulos distintos, para seguir el modelo de git-flow se creo una Branch llamada “develop” , la cual tendría una versión del proyecto desde la que trabajar e ir integrando los cambios que se iban realizando por parte de los distintos módulos e ir probando estos cambios sin que afectase a la rama master . Respecto a la rama master, acordamos que en ella no hubiese versiones con algún tipo de problema/fallo en el código, debido a esto se llego a estipular que no se modificase sin la revisión conjunta de los coordinadores de los distintos grupos.

En la rama develop, se concreto entre los grupos que para integrar las modificaciones por parte de los distintos grupos se necesitaba realizar un “pull request”, el cual necesitaba ser aprobado por mínimo 2 representantes de grupos que no perteneciesen al grupo que solicitaba la modificación para evitar que no se creasen conflictos tras una posible subida inmediata sin consulta. Para los commits que se realizaban no se estipuló ninguna plantilla en sí, se decidió simplemente que estos fueran redactados en Inglés de manera que fueran claros y concisos respecto a las partes que se modificaban y a lo que pudiese afectar respecto a otros módulos.
Para la gestión de tareas de toda la organización, seguimos una plantilla de issues para los distintos tipos disponibles, que eran: Feature request y Bug report.

Luego para cada grupo realizamos repositorios para que realicen el trabajo de manera interna y se consiga gestionar cada módulo de manera independiente.  

#### Gestión interna

En nuestro grupo, para conseguir una gestión de código eficiente en los cambios realizados seguimos unas bases que estipulamos internamente los componentes del grupo.

Para nuestros proyectos aplicamos también lo usado por la organización, creando una Branch “develop” para realizar los commits de manera más seguida y tras consenso hacíamos merge a la rama master respectiva del proyecto.

Las tareas fueron realizadas sin un formato concreto pero para mejorar su entendimiento para los respectivos asignados del grupo intentamos detallar explicaciones en las que fueran más extensas o complicadas, añadiendo en ellas tags creadas por nosotros para diferenciarlas según prioridad, proyecto al que pertenece e issue asociada para referenciarlas en los commits que la involucrasen.

Para los commits, íbamos realizando estos según identificábamos que daban un avance para el proyecto, que no crease conflictos para que los demás compañeros y resolviesen parcialmente/completamente la tarea que tuviese asociada. 

Nuestros commits internos siguieron el formato de esta plantilla creada:

```
<Título del commit> (type)
<Descripción del commit>
[#issue]
```
La plantilla estaba divida en las siguientes partes:
-	Título del commit
-	Tipo de commit(debía ser elegido entre los siguientes: feat/fix/refactor/test/docs/config)
-	Descripción del commit(cambios que se realizaban)
-	Referencia de la issue  a la que afecta ese commit

Se pueden ver multiples ejemplos de este tipo de commits en nuestro repositorio (https://github.com/decide-moltres/decide-cabina-angular/commits/master).

Nuestros proyectos fueron separados en distintos repositorios según los cambios que íbamos a realizar, debido a esto decidimos realizar esta separación para lograr una mejor gestión, ya que tienen una gran diferencia entre ellos (Python y Angular) y podría haber creado confusión a la hora de su implementación. 

### Gestión de la construcción e integración continua 
#### Herramientas usadas:
- Codacy
- Travis
- Heroku
- GitHub
  
Al estar los proyectos desarrollados en Angular y el otro ser un Bot de Telegram en Python (no tiene interfaz en sí) la integración con las herramientas anteriormente mencionadas ha tenido que ser adaptadas, partiendo de los conocimientos previos obtenidos en su integración con el proyecto en Django Decide.

#### Angular

Para el proyecto de Angular hay que crear un servidor de node que de soporte a heroku para poder construir el proyecto. 
Este servidor node está definido en el archivo ```server.js```:
```
//Install express server
const express = require('express');
const path = require('path');

const app = express();

// Serve only the static files form the dist directory
app.use(express.static(__dirname + '/dist/decide-cabina-angular'));

app.get('/*', function (req, res) {

  res.sendFile(path.join(__dirname + '/dist/decide-cabina-angular/index.html'));
});

// Start the app by listening on the default Heroku port
app.listen(process.env.PORT || 8080);
```

En él se indican las rutas y los archivos principales junto con el puerto en el que heroku debe desplegar. 
El despliegue en travis hay que adaptarlo al lenguaje utilizado dado que el aprendido en la asignatura corresponde a Python ahora hay que adaptarlo a los comandos node que necesarios. Por ello el ```travis.xml``` quedaría:
```
dist: trusty
sudo: required
language: node_js
node_js:
- '12'
```
Donde se define el lenguaje y la versión.  Similar al usado en decide pero con otro lenguaje.  
branches:
```
  only:
  - master
  ```
Para seleccionar el Branch donde se ubica el código que queremos que se sincronice con travis
```
addons:
  apt:
    sources:
    - google-chrome
    packages:
    - google-chrome-stable
```
Para que añada dependencias de Chrome
```
before_script:
- npm install -g @angular/cli
script:
- npm install
- npm run test -- --watch=false --no-progress --browsers=ChromeHeadlessNoSandbox --code-coverage
- npm run build
after_success:
   - npm run codacy
deploy:
  provider: heroku
  app: decide-angular
  strategy: git
  api_key:
    secure: jw0gR6wPAwVA4nsQZBB+9UwNDlirP/fUiTGbr3FzBIkqk02+RhFFoyniexdj0+MQ9y4FKG5JmMzVMrsEKnknnzdkSKQLq3pzWZZt5d1ZnLbOr15AMZcfvWoJH496jQCSL5i0eSPlNdHhIf5ZvPWZ6ERLfayA4hCdL5Ti0qsEjpMv+gv5I5EWmAjLJhOyRyCRhMtuF3EV9AWayiUY4wFVAXb/uvfJEho5VyJg9WPfwXBiNyLkuXiEWvtSZwv2oYKV5p2jUx21SNxYIqDf/NEpl3WHYRihadSw+MLJvE2kGe6gUVhhG1UGD5OZEvUAbyn+nmmTt7ep1XDsjgLD4IHIo2pIjyCCRUXe3HX9IICbgxiph8GtrVCmJih+fCFd0dU0YJk1jW8dzsP4cwr+LwdswuI7A8YfnTnW57JxbxVgYc82zHhWCCkVvqyXDGxSICqnOcyB0uJ3oC7XMH8/lKtLqMVxBtM22jwfnfcmKfmaQTs5gv2CAzRW43Kr64JrD0FoKvnKTZo2jo4pXpRgNtbMtonuyR5WuRbsaQYLPkRS4YjYa1IiYdD5YDQSPHXYC2rS71Nb17i+urkFpWKTaPYZDmYsp9mWXMIdvepzDOd1j/l9HHYOPufF9bN6izkqYRwqi9GxqvdRK2X17GbvOpvB7zweRVcbUVOOiOXSZhnRtow=
```

De nuevo es parecido al conocido para Django Decide pero como se puede observar se instala utilizando los comandos de node.

No es necesario un requirements.txt dado que al realizar ```npm install``` se instalará correctamente todas las dependencias necesarias. 

#### Telegram
Para el proyecto de Telegram hubo que habilitar el el webhook y definir:

- Webhook: booleano que indicará si queremos trabajar en local o despliegue
- La url del bot que queda definida con https://api.telegram.org/bot + token del bot (Como conseguir el token del bot está en el apartado de descripción del sistema)
- El nombre de nuestra app de heroku
- IP = 0. 0. 0. 0
- El puerto, este será definido como 8443 dado que no da problemas con heroku. 
- La url de decide.  Para usar el bot de manera local, se conectaba con el decide local de cada desarrollador pero para su despliegue y construcción es necesario definir la URL donde se ubica el Decide-Moltres ( en él están integrados los cambios del resto de subsistemas). 
  
Una vez realizada esta configuración en el ```config.py``` es necesario que si webhook está activo se cargue la configuración en el ```main.py```:
```
 if(config.WEBHOOK):
        PORT = int(os.environ.get("PORT", config.PORT))
        updater.start_webhook(listen="0.0.0.0",
                              port=PORT,
                              url_path=config.BOT_TOKEN)
        updater.bot.set_webhook("https://{}.herokuapp.com/{}".format(config.HEROKU_APP_NAME, config.BOT_TOKEN))
    else:
        updater.start_polling()

```

Por último hay que crear el archivo ```Procfile``` que contenga ```web:Python main.py``` para la ejecución de este archivo como principal. 

La configuración del ```travis.yml``` permanece poca alterada dado que Django y el bot están programados en Python.  Aún así contiene ciertos cambios dado que no hay que instalar ciertas dependencias y los test se encuentran en otra ruta. 
Mencionar que no es necesario un travis local settings y que la integración con codacy permanece invariable. 
 
#### Indicadores de calidad
ESLint 6.8.0:
- No console
- Quotes -> single
- Semi (requite or disallow semicolons instead of ASI) -> always
- Prohibit ```Null``` Comparisions ```==```
- ```@typescript``` eslint: Explicit function return type
- Require/Prohibit Yoda Conditions -> never
- ```@typescript``` eslint: No unused vars
- Enforce ```let``` or ```const```

### Gestión de liberaciones, despliegue y entregas 
#### Procesos para despliegues

Para nuestro despliegue en local, usábamos un entorno virtual para los requerimientos necesarios para la ejecución y para conseguir implementar los cambios que se iban realizando en el proyecto (Esto se puede ver con más detalle en entorno de desarrollo).

Para los despliegues en remoto de nuestro grupo, se realizaron en la plataforma heroku, en la que para conseguir su despliegue correctamente se necesitaron algunas modificaciones en las configuraciones de los distintos proyectos que realizamos.

#### Decide-Cabina-Angular

El despliegue esta explicado en el apartado (Gestión de la construcción e integración continua) y para conseguir despliegue en heroku con las pruebas necesarias se modificaron los siguientes archivos en el proyecto.
```travis.yml```

```
dist: trusty
sudo: required
language: node_js
node_js:
- '12'
branches:
  only:
  - master
addons:
  apt:
    sources:
    - google-chrome
    packages:
    - google-chrome-stable
before_script:
- npm install -g @angular/cli
script:
- npm install
- npm run test -- --watch=false --no-progress --browsers=ChromeHeadlessNoSandbox --code-coverage
- npm run build
after_success:
   - npm run codacy
deploy:
  provider: heroku
  app: decide-angular
  strategy: git
  api_key:
    secure: jw0gR6wPAwVA4nsQZBB+9UwNDlirP/fUiTGbr3FzBIkqk02+RhFFoyniexdj0+MQ9y4FKG5JmMzVMrsEKnknnzdkSKQLq3pzWZZt5d1ZnLbOr15AMZcfvWoJH496jQCSL5i0eSPlNdHhIf5ZvPWZ6ERLfayA4hCdL5Ti0qsEjpMv+gv5I5EWmAjLJhOyRyCRhMtuF3EV9AWayiUY4wFVAXb/uvfJEho5VyJg9WPfwXBiNyLkuXiEWvtSZwv2oYKV5p2jUx21SNxYIqDf/NEpl3WHYRihadSw+MLJvE2kGe6gUVhhG1UGD5OZEvUAbyn+nmmTt7ep1XDsjgLD4IHIo2pIjyCCRUXe3HX9IICbgxiph8GtrVCmJih+fCFd0dU0YJk1jW8dzsP4cwr+LwdswuI7A8YfnTnW57JxbxVgYc82zHhWCCkVvqyXDGxSICqnOcyB0uJ3oC7XMH8/lKtLqMVxBtM22jwfnfcmKfmaQTs5gv2CAzRW43Kr64JrD0FoKvnKTZo2jo4pXpRgNtbMtonuyR5WuRbsaQYLPkRS4YjYa1IiYdD5YDQSPHXYC2rS71Nb17i+urkFpWKTaPYZDmYsp9mWXMIdvepzDOd1j/l9HHYOPufF9bN6izkqYRwqi9GxqvdRK2X17GbvOpvB7zweRVcbUVOOiOXSZhnRtow=
```

En el que se configuró con la key generada por heroku y los comandos que se deben de ejecutar cuando se iniciase el servidor creado con el siguiente archivo.

```server.js```

```
//Install express server
const express = require('express');
const path = require('path');

const app = express();

// Serve only the static files form the dist directory
app.use(express.static(__dirname + '/dist/decide-cabina-angular'));

app.get('/*', function (req, res) {

  res.sendFile(path.join(__dirname + '/dist/decide-cabina-angular/index.html'));
});

// Start the app by listening on the default Heroku port
app.listen(process.env.PORT || 8080);
```
Se modificaron las siguientes versiones de dependencias en el siguiente archivo para poder ser compatibles.

```package.json```

```
  "version": "0.0.0",
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "start": "node server.js",
    "build": "ng build",
    "test": "ng test",
    "lint": "ng lint",
    "e2e": "ng e2e"
    "e2e": "ng e2e",
    "postinstall": "ng build --aot --prod"
  },
  "private": true,
  "dependencies": {
    "@angular/animations": "~8.2.11",
    "@angular/cli": "~8.3.12",
    "@angular/common": "~8.2.11",
    "@angular/compiler": "~8.2.11",
    "@angular/compiler-cli": "~8.2.11",
    "@angular/core": "~8.2.11",
    "@angular/forms": "~8.2.11",
    "@angular/platform-browser": "~8.2.11",
    "@angular/platform-browser-dynamic": "~8.2.11",
    "@angular/router": "~8.2.11",
    "bootstrap": "^4.4.1",
    "express": "^4.17.1",
    "path": "^0.12.7",
    "rxjs": "~6.4.0",
    "serialize-javascript": "^2.1.2",
    "tslib": "^1.10.0",
    "typescript": "~3.5.3",
    "zone.js": "~0.9.1"
  },
  "devDependencies": {
@ -45,5 +51,9 @@
    "ts-node": "~7.0.0",
    "tslint": "~5.15.0",
    "typescript": "~3.5.3"
  },
  "engines": {
    "node": "v12.12.0",
    "npm": "6.11.3"
  }
}

  "version": "0.0.0",
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "start": "node server.js",
    "build": "ng build",
    "test": "ng test",
    "lint": "ng lint",
    "e2e": "ng e2e"
    "e2e": "ng e2e",
    "postinstall": "ng build --aot --prod"
  },
  "private": true,
  "dependencies": {
    "@angular/animations": "~8.2.11",
    "@angular/cli": "~8.3.12",
    "@angular/common": "~8.2.11",
    "@angular/compiler": "~8.2.11",
    "@angular/compiler-cli": "~8.2.11",
    "@angular/core": "~8.2.11",
    "@angular/forms": "~8.2.11",
    "@angular/platform-browser": "~8.2.11",
    "@angular/platform-browser-dynamic": "~8.2.11",
    "@angular/router": "~8.2.11",
    "bootstrap": "^4.4.1",
    "express": "^4.17.1",
    "path": "^0.12.7",
    "rxjs": "~6.4.0",
    "serialize-javascript": "^2.1.2",
    "tslib": "^1.10.0",
    "typescript": "~3.5.3",
    "zone.js": "~0.9.1"
  },
  "devDependencies": {
@ -45,5 +51,9 @@
    "ts-node": "~7.0.0",
    "tslint": "~5.15.0",
    "typescript": "~3.5.3"
  },
  "engines": {
    "node": "v12.12.0",
    "npm": "6.11.3"
  }
}
```

#### Decide-Cabina-Telegram

El despliegue esta explicado en el apartado (Gestión de la construcción e integración continua) y para conseguir despliegue en heroku con las pruebas necesarias se modificaron los siguientes archivos en el proyecto.

```travis.yml```

```
language: python
python:
- '3.7.4'
install:
- pip install -r requirements.txt
script:
- cd tests
- python -m unittest
- cd ..
deploy:
  provider: heroku
  api_key:
    secure: NprcXs8+mdS1bl2u3f1BBKn7ifEgnEpXSBd+crFQB4V4bvuNHPSf9RhzVHbKZMEFxXxTzGst5R332TiYRhnF24OAz23ATMSYZGy35PRPzrhzDFO9LNQ1mN8oAmwDWRijWl+FRgu3cj5lVz7gcPI9gmUI/GWlkv7iJLU+7t8gAX8fZEAotqPawrV1f6MzpUQ7pt9z4EwNynLQJNldGe9pax+Mjge+1+T63knqYxDCuCfLiCVnvr++iGmRTbncFmGylgzV4NFmzjF2ZxXis4pDMVX/Zc/T/LYYQyUT937OSYwDnWcMK+LaDCyGqAe7wGblLjqxG0DzdI511t3w9VNlPVO57dmZ8tM/ZsfQXu9Pk2weAhVkA+L16L2f52dC91eK6ucirVe2Rp65zEpuvZDnCAmLIQGBDjcyPzQl57IWYCWszb1Tnb+wA0ow+OrX7OdiK/H/U+xtKDI4fl/9GpP8R+2R7FEqAF5eKqLBaIbZNKrjMUiVzfx1fZLEsaHufkGtaSjIVUrE3MB0ZndKIv07ZA2SkHZ/MQSYhZDJrdTJZeVbKfcELkupA7ihjdXWopj0fArvLu4OAcjHmUJy+rC4H7pRC+R1WBF2HRlB4rQCnDuMlT2FpPPNGbfKcNm3gCgZf5SLIKGueKq1speagrEVgW1Tph66uIzkVU1g6yHAisg=
  app: decide-cabina-telegram
  ```

```config.py```

```
API_DECIDE = 'http://localhost:8000/'
BOT_TOKEN = '1061457099:AAEGl9QPI9tZtokcj_WOXk1J20sI_EIOgYk'


#=======HEROKU============
WEBHOOK = True

IP = '0.0.0.0'
PORT = '8443'
BOT_URL = 'https://api.telegram.org/bot1061457099:AAEGl9QPI9tZtokcj_WOXk1J20sI_EIOgYk'
HEROKU_APP_NAME = 'decide-cabina-telegram'
```

#### Gestión de liberaciones

La liberación de Decide-Moltres se realizó cuando todos los módulos consiguieron integrar sus modificaciones en el proyecto común y tras sus confirmaciones, se desplegaría en heroku.

#### Gestión de entregas


Las entregas no se realizaron hasta que llegó al final del Milestone 3, definido con una fecha desde el principio de la organización de los grupos en la que se desplegaría una versión con todos los cambios integrados y se entregaron el proyecto en su ultima versión junto a la propia documentación de cada módulo que se integró.


### Conclusiones y trabajo futuro
Tras finalizar el proyecto podemos decir que ha costado mucho llevar el proyecto en conjunto con otros grupos debido a que: 
- Nos ha faltado organizarnos de una manera más eficiente en lo que respecta a asignar plazos de entregas.
- También ha influido al principio el desconocimiento del funcionamiento de decide y el uso tanto de nuevas tecnologías como herramientas.
- Por otro lado, es cierto que como grupo nos relajamos respecto a la entrega final de manera que hubo que realizar una carga mayor de trabajo a posteriori.
- Un punto bueno a destacar ha sido la forma de trabajar en GitHub, siguiendo una buena estrategia.
- Otro punto bueno a destacar ha sido poder comunicarnos de manera fácil con el resto de subsistemas para le integración.

Como conclusión, se ha requerido dedicar gran parte de tiempo para comprender, implementar, probar e integrarse con el resto de subsistemas.
