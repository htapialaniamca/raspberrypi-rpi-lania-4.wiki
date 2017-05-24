# Pasos para configurar una raspberry pi3
1. Descargar la imagen del Sistema Operativo (SO) "Raspbian jessi with pixel" en el siguiente enlace [Download Raspbian](https://www.raspberrypi.org/downloads/raspbian/).
2. Descargar e instalar la herramienta "Etcher" en el siguiente enlace [Etcher](https://etcher.io/) para instalar la imagen del Sistema Operativo en la microSD.
### Pasos para instalar Raspbian en microSD con Etcher
Para instalar el SO en la microSD se debe insertar en el computador.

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
Para cambiar la contraseña se debe abrir la terminal y escribir:

4.1. **_passwd_**

4.2. colocar la contraseña del usuario pi: raspberry

4.3. ingresar y confirmar la nueva contraseña

** la nueva contraseña no se debe parecer a la anterior
![Cambio de password en la Raspi](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-4/master/Raspy%20-%20pass.png)
4.4. colocar "exit" en la terminal para cierre de sesión
5. Reiniciar raspberry
### Construir MPI 
Para que se pueda ejecutar código en múltiples nodos se debe construir MPI (Message Passing Interface). 
MPI es un estándar que define la sintaxis y semántica de funciones contenidas en librerías para el paso de mensajes, es diseñada para ser usada en programas que exploten la existencia de múltiples procesadores.

6. Actualizar lista de paquetes en memoria caché. Escribir **_sudo apt-get update_**, así:
![Actualización de lista de paquetes ](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Raspy%20-%20update.png)
Actualización finalizada:
![Actualización finalizada](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Raspy%20-%20update1.png)
Nota: el comando "sudo apt-get update" se debe realizar iniciando la raspi para ver los últimos cambios.

7. Instalamos Fortran **_sudo apt-get install gfortran_**<br>
7.1. Instalación de Fortran
imagen
7.2. Pregunta de decisión
imagen
7.3. Instalación finalizada
imagen
<br>Nota: Los paquetes que se muestran son armel y necesitamos armhf. Se construye, entonces el MPI.
<br>Para leer más: [Cluster e programmazione in parallelo con MPI e Raspberry Pi](http://www.meccanismocomplesso.org/cluster-e-programmazione-in-parallelo-con-mpi-e-raspberry-pi/) <br>
[Parallel Processing on the Pi (Bramble)](http://westcoastlabs.blogspot.mx/2012/06/parallel-processing-on-pi-bramble.html<br>[MPICH](http://www.mpich.org/) <br>[User's guides](http://www.mpich.org/static/downloads/3.2/mpich-3.2-installguide.pdf)<br>
8. Se continua con el paso 2.2 " From A Standing Start to Running an MPI Program" <br>
8.1. Se descarga MPICH <br> Imagen de descarga<br> 
Imagen <br>
8.2. Se descomprime el archivo descargado **_tar xfz mpich.tar.gz_**<br>
Imagen <br>
8.3. Escoger el directorio de instalación **_mkdir /home/pi/mpich2_** y luego **_cd~/mpich2_** <br>
Imagen <br>
8.4. Se crea un directorio de compilación **_mkdir /tmp/pi/mpich2_** <br>
imagen <br>
8.5. Configurar MPICH, especificando el directorio de instalación y ejecutando el script de configuración en el directorio de origen **_cd /tmp/you/mpich2_**, luego **_/home/pi/libraries/mpich2/configure \-prefix=/home/pi/mpich2 |& tee c.txt_**<br>
Imagen <br>