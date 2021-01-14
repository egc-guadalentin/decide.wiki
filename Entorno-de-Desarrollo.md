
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
Las siglas de WSL se definen como Windows Subsystem for Linux, que resumidamente es una capa de compatibilidad para entornos nativos Linux dentro de Windows. Hay que nombrar que dos miembros de nuestro grupo tiene la version WSL 2, por ello vamos a explicar como instalarlo.
<br><br>
Antes de instalar distribuciones de Linux en Windows, tendremos que habilitar la característica “Subsistema de Windows para Linux”, donde tendremos que abrir PowerShell como administrador y ejecutamos el siguiente código:
<br><br>
```  dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart ``` 
<br>
<br>
Para instalar y actualizar a WSL 2, esperamos a reiniciar la máquina, ejecutamos Windows 10, y tendremos que proceder a la comprobación de los requisitos, donde tendremos que verificar la versión y el numero de compilación, pulsando la tecla del logotipo de Windows + R, escribimos winver y aceptamos. Si tenemos una versión no actualizada, podríamos hacer uso del asistente de actualización de Windows Update para actualizar nuestra versión.<br>
<br>
Ahora tendremos que habilitar la característica "Plataforma de máquina virtual", para ello antes de instalar WSL 2, tendremos que abrir de nuevo PowerShell como administrador y ejecutamos el siguiente código:  <br><br>
``` dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart ``` <br><br>
Acto seguido, reiniciamos para completar la instalación de WSL y la actualización. Ahora descargamos el paquete del kernel de **[Linux](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)**. Usaremos la versión mas reciente para evitar problemas. <br>
Ejecutamos el paquete de actualización el cual hemos especificado, para ello hacemos doble clic para ejecutarlo. 
Una vez completada la instalación, abrimos de nuevo el PowerShell y ejecutamos este comando para establecer WSL 2 como versión predeterminada:<br><br>
``` wsl --set-default-version 2 ```
<br><br>
Ahora tendremos que abrir Microsoft Store y seleccionar la distribución de Linux que queramos, para ello en nuestro caso seleccionamos Ubuntu en la sección de dicha distribución de Linux y lo obtenemos. Si es la primera vez que iniciamos una distribución de Linux recién instalada, se abrirá una ventana de la consola y tendremos que esperar que los archivos se descompriman y se almacenen en nuestro equipo. 
<br>
<br>
Llegados a este punto, tendremos que crear una cuenta de usuario principal con su respectiva contraseña, y ya habremos instalado y configurado correctamente una distribución de Linux integrada con Windows.


## Ubuntu
Para la instalación de Ubuntu, lo primero que debemos hacer es descargar la imagen de dicho Sistema Operativo, para ello lo aconsejable es entrar en **[Canonical](https://canonical.com/)**, y desde allí dentro de "Products" descargar la ultima versión de **[Ubuntu](https://ubuntu.com/#download)** disponible. 
<br><br>
Una vez descargado, veremos que en nuestro ordenador tendremos una imagen .ISO de dicho Sistema Operativo, acto seguido podremos grabar la ISO en una memoria USB, para este proceso tendremos que usar un programa externos, como por ejemplo **[Rufus](https://rufus.ie/)**, donde nos permitirá crear una memoria USB de arranque a partir de cualquier imagen ISO fácilmente. 
<br><br>
Después de tener preparada la imagen, lo que tenemos que hacer es apagar el ordenador, configurar la BIOS para que el ordenador arranque desde dicha memoria USB, que deberemos seleccionar "Boot" que viene a ser el menú de arranque, donde se mostraran los disco duros o pendrives USB conectados, seleccionaos el USB correspondiente donde tenemos la imagen ISO de Ubuntu, guardamos la configuración, reiniciamos y comenzará el proceso de instalación de Ubuntu.
<br><br>
En la primera pantalla indicaremos el idioma. Después hacemos doble clic sobre el icono de instalar Ubuntu, para lanzar el asistente de instalación. Lo primero que encontraremos será con la posibilidad de elegir el idioma del instalador. 
<br><br>
Continuamos, y en el siguiente paso el asistente nos permitirá configurar el idioma y distribución del teclado. Podemos elegirlo nosotros mismos de la lista, o dejar que el programa lo detecte automáticamente. 
<br><br>
Seguimos con la instalación, donde en el siguiente punto nos permitirá elegir el tipo de instalación que queremos hacer. Elegimos como opción recomendada la instalación normal, donde también podremos elegir si queremos bajar actualizaciones a la vez que instalamos el sistema operativo.
<br><br>
En el siguiente paso podremos elegir cómo instalar Ubuntu en el disco duro.<br>
Si tenemos otro sistema operativo ya instalado, el asistente nos dará la opción de instalarlo junto a él, pudiendo iniciar cualquiera de los Sistemas Operativos instalados en la computadora al iniciar el ordenador. <br>
El asistente de instalación nos permite elegir una serie de opciones, donde podremos utilizar todo el disco duro o abrir el gestor de particiones de Ubuntu. Y desde aquí podremos crear las particiones que queramos usar, aunque tenemos la opcion de ponerlo en modo automático, que es lo mas aconsejable, y crear al menos las siguientes particiones:
<br><br>
**/home** - aquí guardaremos todos nuestros datos personales, y será la partición de más tamaño.<br>
**/boot** - aquí instalaremos el gestor de arranque.
<br><br>
Cuando esté todo listo, haremos clic sobre instalar para comenzar el proceso de instalación. Tendremos la posibilidad de ver un resumen con las particiones y puntos de montaje que vamos a usar. Si todo lo hemos realizado correctamente, continuamos y comenzará la copia de los datos del Sistema Operativo. Mientras se copian los datos de nuestro Ubuntu y se aplican las configuraciones seleccionadas, tendremos que terminar algunas configuraciones. 
<br><br>
Primero elegimos nuestra región, luego tendremos que crear una cuenta de usuario principal con su respectiva contraseña.
Despues de todo lo realizado habremos configurado Ubuntu, ahora solo nos queda esperar a que se complete el proceso de instalación del sistema operativo.
<br><br>
Lo primero que deberíamos hacer una vez finalizada la instalación es asegurarnos de que todo esta en la versión mas reciente. Esto podemos hacerlo fácilmente abriendo la terminal y ejecutando el siguiente comando: 
<br><br>
``` sudo apt update && sudo apt upgrade ```
<br><br>
Cuando acabemos de bajar las actualizaciones ya tendremos nuestro sistema al día.