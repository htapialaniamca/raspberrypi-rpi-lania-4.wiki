# Pasos para configurar una raspberry pi3
1. Descargar la imagen del Sistema Operativo (SO) "Raspbian jessi with pixel" en el siguiente enlace [Download Raspbian](https://www.raspberrypi.org/downloads/raspbian/).
2. Descargar e instalar la herramienta "Etcher" en el siguiente enlace [Etcher](https://etcher.io/) para instalar la imagen del Sistema Operativo en la microSD.
### Pasos para instalar Raspbian en microSD con Etcher
Para instalar el SO en la microSD se debe insertar en el computador.<br>

2.1. Ejecutar Etcher y seleccionar imagen Raspbian a instalar
![Seleccionar SO a instalar](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Etcher1.png)

2.2. Seleccionar microSD donde se instalará la imagen
![Elegir microSD](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Etcher2.png)

2.3. Seleccionar la opción flash para que inicie la instalación del SO 
![Seleccionar imagen](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Etcher3.png)

2.4. Al finalizar la instalación exitosa debe aparecer de la siguiente forma
![Finalización exitosa](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Etcher4.png)

3. Iniciar Raspberry (Raspi) 
Para iniciar la Raspi se debe tener los siguientes perifericos:
* Monitor con puerto HDMI
* Cable HDMI
* Teclado USB
* Mouse USB
* Fuente de poder que suministre 5V con entrada microUSB, se puede utilizar un cargador de SmartPhone

4. Cambiar contraseña de la Raspi
Por defecto trae el usuario:pi y la contraseña: "raspberry".
#### Cambio de contraseña:

4.1. abrir la terminal y escribir: **_passwd_** <br>

4.2. colocar la contraseña del usuario pi: raspberry <br>

4.3. ingresar y confirmar la nueva contraseña <br>
Nota: la nueva contraseña no se debe parecer a la anterior <br>
![Cambio de password en la Raspi](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-4/master/Raspy%20-%20pass.png)

4.4. colocar "exit" en la terminal para cierre de sesión <br>
#### Cambio de nombre de la Raspi:

4.5. escribir **_sudo nano /etc/hosts_** y luego: CTRL+x para confirmar
<br> ![Cambio de usuario](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/CambioUsuario1.png)

4.6. Modificamos el archivo hostname: **_sudo nano /etc/hostname_**, con esto se confirma y se cambia el nombre de usuario
<br> ![Cambiar usuario](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/CambioUsuario2.png) <br>

4.7. Para finalizar se deben hacer efectivos los cambios con las siguientes líneas de código:<br>
* **_sudo /etc/init.d/hostname.sh_**
* **_sudo reboot_**
<br>![Cambio de nombre](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/CambioUsuario.png) <br>

5. Reiniciar raspberry <br>
### Construir MPI 
Para que se pueda ejecutar código en múltiples nodos se debe construir MPI (Message Passing Interface). 
MPI es un estándar que define la sintaxis y semántica de funciones contenidas en librerías para el paso de mensajes, es diseñada para ser usada en programas que exploten la existencia de múltiples procesadores.

6. Actualizar lista de paquetes en memoria caché. <br>Escribir **_sudo apt-get update_**, así:
![Actualización de lista de paquetes ](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Raspy%20-%20update.png)
<br>Actualización finalizada:
![Actualización finalizada](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Raspy%20-%20update1.png)
Nota: el comando "sudo apt-get update" se debe realizar iniciando la raspi para ver los últimos cambios.

### Fortran
7. Instalación de Fortran con el comando **_sudo apt-get install gfortran_** <br>
![Fortran 1](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Fortran1.png)<br>

7.1. Pregunta de decisión: se confirma con "y" <br>
![Fortran 2](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Fortran2.png)

7.2. Instalación finalizada <br>
![Fortran 3](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Fortran3.png)<br>
<br>Los paquetes que se muestran son armel, se necesita armhf, por lo tanto, se construye el MPI.
<br>##### Para leer más: 
* [Cluster e programmazione in parallelo con MPI e Raspberry Pi](http://www.meccanismocomplesso.org/cluster-e-programmazione-in-parallelo-con-mpi-e-raspberry-pi/) <br>
* [Parallel Processing on the Pi (Bramble)](http://westcoastlabs.blogspot.mx/2012/06/parallel-processing-on-pi-bramble.html<br>[MPICH](http://www.mpich.org/) <br>
* [User's guides](http://www.mpich.org/static/downloads/3.2/mpich-3.2-installguide.pdf)<br>

8. Se continua con el paso 2.2 " From A Standing Start to Running an MPI Program" <br>

8.1. Se descarga MPICH <br> Imagen de descarga<br> 
<br> Imagen MPICH <br>

8.2. Se descomprime el archivo descargado **_tar xfz mpich.tar.gz_**<br>
<br>Imagen <br>

8.3. Escoger el directorio de instalación **_mkdir /home/pi/mpich2-install_** y luego **_cd~/mpich2_** <br>
Imagen <br>

8.4. Se crea un directorio de compilación **_mkdir /tmp/pi/mpich2_** <br>
imagen <br>

8.5. Configurar MPICH, especificando el directorio de instalación y ejecutando el script de configuración en el directorio de origen **_cd /tmp/you/mpich2_**, luego **_/home/pi/libraries/mpich2/configure \-prefix=/home/pi/mpich2 |& tee c.txt_**<br>
Imagen <br>
Nota: El archivo de configuración es creado por configure, contiene un registro de las pruebas que se configuran. Es normal que algunas pruebas registradas en config fallen.

8.6. Construcción de MPICH <br>
