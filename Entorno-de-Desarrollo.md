
# Entorno de Desarrollo
El entorno de desarrollo utilizado para el progreso exitoso del proceso software puede variar según la opción que haya utilizado cada miembro del grupo. Principalmente se recomienda el uso de Linux como sistema operativo debido a que tiene soporte de docker, pero teniendo en cuenta que la mayoría del equipo no dispone del sistema operativo se abren dos opciones igual de válidas, por una parte la instalación de una máquina virtual desplegada en **VirtualBox** y la otra, **Windows Subsystem for Linux** (WSL), es una capa de compatibilidad desarrollada por Microsoft para correr ejecutables de **Linux**.
A continuación, se expondrán los pasos para la correcta instalación, teniendo en cuenta los subsistemas necesarios para tener el entorno de desarrollo totalmente operativo.

## VirtualBox
Para empezar expondremos un manual de configuración del entorno en virtualBox con el objetivo de tener una máquina virtual de **Ubuntu 20.4 Server** desplegada. También expondremos la instalación del subsistema de **PuTTY** en el sistema anfitrión para interactuar con la máquina virtual de manera más ágil. <br>
Los prerrequisitos para poder empezar son:
* Tener **[VirtualBox](https://www.virtualbox.org/wiki/Downloads)** instalado en el equipo. Se precisa la versión 6.0 o superior.
* Tener una imagen del sistema operativo **[Ubuntu 20.04 Server](https://ubuntu.com/download/server)**. Se requiere un archivo .iso que está disponible en la tercera opción del link.
* Instalar **[PuTTY 0.74](https://www.putty.org/)**.<br>

Tras la correcta instalación de VirtualBox procederemos a la creación de la máquina virtual. El nombre  es trivial, se aconseja añadir la palabra “Ubuntu” para que el tipo y versión se rellenen automaticamente. Si no se rellena solo, recordar que el tipo debe de ser “Linux” y automáticamente la versión será “Ubuntu (64-bits)”.<br>
Con poner una configuración de 1 GB de RAM y 35 GB de disco será más que suficiente para soportar el proceso software sin que haya problemas de espacio.<br>
Antes de iniciar la máquina, se requiere ajustar la configuración. Añadiremos una unidad óptica cuyo contenido será el archivo .iso que se descargó en los prerrequisitos. Configuración > Almacenamiento, aparecerá el “Controlador:IDE” con una unidad vacía, si la seleccionamos se nos desplegará a la izquierda de la interfaz los atributos e información. En unidad óptica aparece el símbolo de un cd-rom con una flecha apuntando hacia abajo en la esquina inferior derecha del dibujo. Selecciónelo y elija el archivo de la imagen de ubuntu.<br>
Una vez seleccionado, active la opción de “CD/DVD vivo” y acepte los cambios hechos.<br>
Ya está listo para arrancar la máquina virtual, empezará un proceso de instalación donde lo único que debe cambiar es la asignación de idioma del teclado e interfaz e introducir un nombre y usuario.<br>
Si quiere proceder a la instalación de un cliente SSH (PuTTY) descrita antes, al final de la instalación debe marcar la opción “instalar el servicio openSSH”.<br>
**IMPORTANTE:** Una vez finalizada la instalación, antes de arrancar la máquina nuevamente, recuerde que debe eliminar la unidad óptica. 
<br>
La máquina virtual está instalada y lista para arrancar, solo deberá introducir el usuario y la contraseña que puso en la instalación y ya podrá empezar a utilizarla. <br>
Se fijará en que la máquina no tiene interfaz, eso es debido a que la versión de Ubuntu carece de ella, lo cual no es necesario y ahorra un gran consumo de recursos. Aun así, más adelante se explicará el proceso para instalar una interfaz gráfica.<br>
### PuTTY y conectarse a la máquina virtual.
Antes de poder arrancar PuTTY deberá modificar unos parámetros de la máquina virtual debido a que el servidor SSH se despliega por defecto en el puerto SSH de su máquina virtual. Para ello: Configuración > Red > Reenvío de Puertos.
Una vez hecho esto se abrirá una pestaña donde tendremos que ingresar dos puertos:<br>

| Nombre | Protocolo | IP Anfitrión | Puerto Anfitrión | IP Invitado | Puerto Invitado |
| :---         | :---           | :---          | :---          | :---          | :---          |
| SSH   | TCP     |     | 2223 | | 22 |
| DECIDE     | TCP |      | 8000 | | 8000 |

<h6>Tabla de las reglas de puertos de una máquina virtual</h6></br>

Una vez aplicado los cambios es momento de iniciar PuTTY, en la interfaz deberemos modificar el “Host Name” por “localhost”, el “Port” por “2223” y, por último, antes de abrir la conexión en “Saved” Sessions” introducir “UbuntuLocal”. <br>
Una vez hecha todas estos cambios y teniendo el tipo de conexión en SSH, es hora de iniciar PuTTY. Debes tener en cuenta que tienes que tener iniciada la máquina virtual para poder establecer la conexión.<br>
Una vez conectado, se nos pedirá usuario y contraseña que son los mismos que se indicaron en la instalación. Y con esto ya estaría todo operativo.<br>
## WSL
WSL son las siglas para Windows Subsystem for Linux, que no es más que una capa de compatibilidad para entornos nativos Linux dentro de Windows.<br>
Antes de instalar distribuciones de Linux en Windows, tenemos que habilitar la característica opcional “Subsistema de Windows para Linux”, abrimos PowerShell como administrador y ejecutamos el siguiente código:
<br><br>
```  dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart ``` 
<br><br>
Teniendo en cuenta que dos miembros de nuestro grupo tiene la versión WSL 2, vamos a explicar cómo instalarlo.  <br>

Para actualizar a WSL 2, esperamos a reiniciar la máquina, ejecutamos Windows 10, y procederemos a la comprobación de los requisitos para ejecutar WSL 2, donde para sistemas x64, la versión 1903 o posterior, con la compilación 18362 o posterior, para sistemas ARM64, la versión 2004 o posterior, con la compilación 19041 o posterior. Para comprobar la versión y el numero de compilacion, seleccionamos la tecla del logotipo de Windows +R, escribimos winver y seleccionamos Aceptar. <br>
Ahora tendremos que habilitar la característica opcional plataforma de máquina virtual, para ello antes de instalar WSL 2, abrimos PowerShell como administrador y ejecutamos el siguiente código:  <br><br>
``` dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart ``` <br><br>
Acto seguido, reiniciamos la máquina para completar la instalación de WSL y la actualización a WSL 2. Ahora descargamos el paquete de actualización del kernel de **[Linux](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)**. Usaremos la versión mas reciente. <br>
Ejecutamos el paquete de actualización el cual hemos especificado, para ello hacemos doble clic para ejecutarlo. 
Una vez completada la instalación, abrimos PowerShell y ejecutamos este comando para establecer WSL 2 como versión predeterminada al instalar una nueva distribución de Linux:<br><br>
``` wsl --set-default-version 2 ```
<br><br>
Ahora abrimos Microsoft Store y seleccionamos la distribución de Linux favorita, para ello seleccionamos Ubuntu en la página de la distribución, y seleccionamos obtener. La primera vez que inicies una distribución de Linux recién instalada, se abrirá una ventana de la consola, y tendremos que esperar un minuto o dos para que los archivos se descompriman y se almacenen en tu equipo. Todos los inicios posteriores deberían tardar menos de un segundo en completarse.
<br>
Tendremos que crear una cuenta de usuario y una contraseña para la nueva distribución de Linux. Una vez realizado este paso habremos instalado y configurado correctamente una distribución de Linux completamente integrada con el sistema operativo Windows.
<br>

## Ubuntu
Para la instalación de Ubuntu, lo primero que debemos hacer es descargar el programa, para ello lo aconsejable es que entremos en Canonical, y desde allí descargamos el enlace que hay disponible.<br>

Una vez descargado, veremos que en nuestro ordenador se ha descargado una carpeta .ISO, acto seguido podremos grabar la ISO en una memoria USB, para este proceso tendremos que usar un programa externos, como por ejemplo Rufus, donde nos permitirá crear una memoria USB de arranque a partir de cualquier imagen ISO. Después de tener preparada la imagen, lo único que nos quedará hacer es apagar el ordenador, configurar la BIOS para que el ordenador arranque desde dicha memoria USB, y comenzará el proceso de instalación de Ubuntu.
<br>
En la primera pantalla indicaremos el idioma. Después hacemos doble clic sobre instalar ubuntu, para lanzar el asistente de instalación. Lo primero que encontraremos será con la posibilidad de elegir el idioma del instalador. <br>
Continuamos, y en el siguiente paso el asistente nos permitirá configurar el idioma y distribución del teclado. Podemos elegirlo nosotros mismos de la lista, o dejar que el programa lo detecte automáticamente. Seguimos con la instalación, donde en el siguiente punto nos va a permitir elegir el tipo de instalación que queremos hacer. <br>
Elegimos como opción recomendada la instalación normal. Además, también podremos elegir si queremos bajar actualizaciones a la vez que instalamos el sistema operativo.<br>
En el siguiente paso podremos elegir cómo instalar Ubuntu en el disco duro. Si tenemos otro sistema operativo ya instalado, el asistente nos dará la opción de instalarlo junto a él. El asistente de instalación nos permite elegir si queremos usar un sistema de cifrado de datos. Si elegimos más opciones, en vez de utilizar todo el disco, podremos abrir el gestor de particiones de Ubuntu. Y desde aquí podremos crear las particiones que queramos usar, también podemos ponerlo en modo automático. 
<br>
Si elegimos el modo automatico os recomendamos crear, al menos, las siguientes particiones:<br>
/home - dónde guardaremos todos nuestros datos personales. Tiene que ser la partición de más tamaño.<br>
/boot - lugar donde instalaremos el gestor de arranque.<br>
Cuando esté todo listo, haremos clic sobre instalar ahora para comenzar el proceso de instalación. Y podremos ver un resumen con las particiones y puntos de montaje que vamos a usar. Si todo está correcto, continuamos y comenzará la copia de los datos del sistema operativo. Pero, aunque ya se están copiando los archivos, aún no hemos acabado de configurar Ubuntu.<br>

Mientras se copian los datos de nuestro Ubuntu y se aplican las configuraciones seleccionadas, tendremos que terminar algunas configuraciones esenciales. La primera de ellas será elegir nuestra región, donde vivimos. Tendremos que crear nuestro usuario principal, el cual estará formado por un nombre de usuario, una contraseña y el nombre que queremos darle al PC.
<br> Ya hemos configurado Ubuntu, ahora solo nos queda esperar a que se complete el proceso de instalación del sistema operativo. Esto puede tardar más o menos según el hardware del PC y si hemos elegido bajar, o no, las actualizaciones durante este proceso.<br>
<br>
Lo primero que deberíamos hacer una vez finalizada la instalación es asegurarnos de que la distro está al día, con todos los parches instalados. Esto podemos hacerlo fácilmente abriendo un terminal y ejecutando el siguiente comando: 
<br><br>
``` sudo apt update && sudo apt upgrade ```
<br><br>


Cuando acabemos de bajar las actualizaciones ya tendremos nuestro sistema al día.