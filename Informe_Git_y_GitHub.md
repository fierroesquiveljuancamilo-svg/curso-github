# INFORME DEL CURSO DE 5 HORAS DE GIT Y GITHUB

## Concepto de Git:

### Qué es GIT

Git es un software de control de versiones diseñado por Linus Torvalds,
pensando en la eficiencia, la confiabilidad y compatibilidad del
mantenimiento de versiones de aplicaciones cuando estas tienen un gran
número de archivos de código fuente. Su propósito es llevar registro de
los cambios en archivos de computadora incluyendo coordinar el trabajo
que varias personas realizan sobre archivos compartidos en un
repositorio de código.\
\
Al principio, Git se pensó como un motor de bajo nivel sobre el cual
otros pudieran escribir la interfaz de usuario o front end como Cogito o
StGIT. Sin embargo, Git se ha convertido desde entonces en un sistema de
control de versiones con funcionalidad plena. Hay algunos proyectos de
mucha relevancia que ya usan Git, en particular, el grupo de
programación del núcleo Linux.\
\
El mantenimiento del software Git está actualmente (2009) supervisado
por Junio Hamano, quien recibe contribuciones al código de alrededor de
280 programadores. En cuanto a derechos de autor Git es un software
libre distribuible bajo los términos de la versión 2 de la Licencia
Pública General de GNU.

### Puntos claves:

-   Git es un software de código abierto, lo que significa que su código
    fuente es público y puede ser utilizado, modificado o mejorado por
    cualquier persona.

-   El código de Git se encuentra disponible en GitHub, que es una
    plataforma donde se alojan proyectos utilizando Git.

-   GitHub es un sistema de control de versiones distribuidos, lo cual
    es una de las características más importantes y una palabra clave
    dentro de este tema.

## Cosas a destacar

Antes de la creación de Git, existían otros sistemas de versiones, pero
no eran distribuidos.

-   No distribuidos: estos significan que todo dependía de un único
    servidor o ubicación. Si ese servidor se dañaba o se perdía la
    información, el código del proyecto podía perderse completamente o
    no se podía seguir trabajando.

-   Distribuidos: En cambio, Git permite que cada persona que trabaja en
    un proyecto tenga una copia completa del código en su propio equipo.
    Por ejemplo, si hay 10 personas colaborando, cada una tiene su
    propia versión completa del repositorio. Esto mejora la seguridad y
    la colaboración, ya que los cambios se pueden sincronizar
    fácilmente.

## ¿Qué es un sistema de control de versiones?

Un sistema de control de versiones es una herramienta que permite
registrar y administrar los cambios realizados en un proyecto a lo largo
del tiempo. Gracias a esto, es posible documentar, rastrear y restaurar
versiones anteriores del código cuando sea necesario. En otras palabras,
Git guarda un historial de todos los cambios realizados, como si fuera
una línea del tiempo del proyecto. Podemos imaginarlo como el historial
de mensajes de WhatsApp: podemos revisar qué se dijo hace unos días o
qué cambios se hicieron en cierto momento. Git funciona de una manera
similar, permitiéndonos volver atrás o comparar versiones anteriores del
código.

## Recursos oficiales

[enlace de pagina web de GIT](https://git-scm.com/)

![](/imagenes/pagina_GIT%20.png)

[enlace de libro de GIT en español](https://git-scm.com/book/es/v2)

![](/imagenes/pagina_libro_GIT%20.png)

Verificar si tienes GIT: vas al terminar y escribes ``git`` y te aparecerá
algo como esto:\
\
![](/imagenes/imagen_1.png) 

probar comando para ver que versión tienes: ``git \--version``

![](/imagenes/imagen_2.png) 

**Ahora manejar unos comandos principales que puede manejar de una forma
general:**

``Ls``: hace que nos veamos un listado de todos los directorios que tenemos

![](/imagenes/imagen_3.png) 

**¿Con que comando puedo movernos a algunos directorios ?:**

primero escribes ``"cd"`` dejas un espacio y escribe el nombre de la carpeta
``"Desktop"`` y hay si presionas la tecla ``TAP`` y te deberá aparecer algo así:

![](/imagenes/imagen_4.png) 

Si escribes ``ls`` entraras al directorio de Desktop:
Para volver, escribes ``cd ..``

**Ahora si quieres saber cuál es la ruta en la que se encuentra escribe**
``pwd``:

![](/imagenes/imagen_5.png) 

Y él te dirá cuál es el lugar donde se encuentra que es: ``cd/user/usuario``

#### VAMOS A CREAR UNA CARPETA DONDE SE CREARÁ DIFERENTES FICHEROS COMO SIESTUVIERAMOS FINGIENDO QUE ESTAMOS TRABAJANDO EN UN PROYECTO DE SOFTWARE ####

Ahora vamos aprender cual es el comando para crear una carpeta:

``mkdir "hello Git"``

![](/imagenes/imagen_6.png) 

Ahora para ingresar la carpeta ejecuta el siguiente comando:\
\
``cd`` hello o "si quieres solo "h" la inicial del nombre de la carpeta "y
le presionas Tap y te deberá aparecer algo asi:\
\
![](/imagenes/imagen_7.png) 

**con el comando ``code .`` puedes haceder de una a visual studio code con la
carpeta creada:**

![](/imagenes/imagen_8.png) 

Lo escribes y le das a enter y te aparece el visual studio code

![](/imagenes/imagen_9.png) 

**La primera configuración es para colocar el usuario en el Git**

![](/imagenes/imagen_10.png) 

Esto creara un fichero que se llama ``.gitconfig`` :

![](/imagenes/imagen_10,5.png) 

Entonces aquí dentro se ha creado lo que es la configuración del nombre
del usuario

``name = juan camilo fierro Esquivel``

![](/imagenes/imagen_11.png) 

La Segunda configuración es para colocar el email en el Git

![](/imagenes/imagen_12.png) 

Entonces aquí dentro se ha creado lo que es la configuración del email
del usuario

``email = fierroesquiveljuancamilo@gmail.com``

![](/imagenes/imagen_13.png) 

Y ya con esta configuración inicial podemos utilizar git

Ahora si queremos crear un fichero desde consola nada mas tendríamos que
escribir:

``New-Item`` y después el nombre al que vayamos poner al fichero y su
lenguaje como hellogit.py

``New-Item hellogit.py``

**Utilizamos New-item porque estamos en PowerShell**

![](/imagenes/imagen_14.png) 

Creamos una carpeta oculta donde se guardara toda la información del
repositorio como: historial de commits,ramas,configuración referencias
con el commando :

``git init``

![](/imagenes/imagen_15.png) 

Ahora para cambiar el nombre de la Rama utilizarel comando:\
\
``git branch -m "nuevo_nombre"``

![](/imagenes/imagen_16.png) 

Ver el estado de nuestro proyecto :

![](/imagenes/imagen_17.png) 

vamos a crear nuestra primera fotografia del proyecto entonces vamos a git y añadimos

``git add hellogit.py``

y revisamos de nuevo el estado de nuestro proyecto con : ``status``

![](/imagenes/imagen_18.png)

entonces aqui nos diceque que ya hay un nuevo fichero

## pequeño repasito de los comandos ##

``git`` verificamos si tenemos git

``ls``  sirve para listar los archivos y carpetas que están dentro de la carpeta actual.

``cd '.\hello Git\'`` nos ayuda a Entrar a la carpeta del proyecto 

 ``git init`` que crea la carpeta ``.git`` y convierte tu proyecto en un repositorio.

donde podemos Crear/editar archivos
como ``hellogit.py``

 ``git status`` (opcional) nos ayuda para ver que esta pasasando con los ficheros o mejor dicho Ver qué archivos cambiaron

 ``git add .`` Añadir los archivos que quieres guardar en el commit, Este comando le dice a Git: **“Quiero guardar estos archivos en el próximo commit”.**

pero nosotros solo elejimos agregar uno por eso pusimos: ``git add hellogit.py ``

---------------------------------------------

ahora  vamos a crear el comando :

``git commit -m "este es mi primer commit"``

 sirve para crear un commit (una versión guardada) y ponerle un mensaje que explique qué cambios hiciste.

 ![](/imagenes/imagen_19.png)
 caba aclarar que cada ves que nosotro sacamos una fotografia ella lleva un identifcador que en este caso es **a63d718** para que no se repita 

 ahora como podemos ver si esta fotografia se a realzado de alguna manera, utilizamos el comando ``git log``

  ![](/imagenes/imagen_20.png)
  listo ahora ya tenemos nuestra primera fotografia 


  **vamos a seguir haciendo mas cosa** 

  vamos a crear otro fichero que lo vamos a llamar ``hellogit2`` 
 ![](/imagenes/imagen_21.png)
  
  y si ahora volvemos a verficar desde el terminal con **git status** aparesera hay

  ![](/imagenes/imagen_22.png)

  bueno ahora quiero añadir **hellogit2** a una fotrografia que hariamos?

  pues añadiriamos el fichero con ``git add hellogit2`` y hariamos un ``git commit -m "este es mi segundo commit"``
  
  ![](/imagenes/imagen_23.5.png)

vamos a revisar con ``git log``
![](/imagenes/imagen_24.png)


