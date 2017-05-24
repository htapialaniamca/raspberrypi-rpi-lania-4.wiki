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

4.1. Abrir la terminal y escribir: **_passwd_** <br>

4.2. Colocar la contraseña del usuario pi: raspberry <br>

4.3. Ingresar y confirmar la nueva contraseña. La nueva contraseña no se debe parecer a la anterior <br>
![Cambio de password en la Raspi](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-4/master/Raspy%20-%20pass.png)

4.4. Colocar "exit" en la terminal para cierre de sesión <br>

#### Cambio de nombre de la Raspi:
4.5. Escribir **_sudo nano /etc/hosts_** y luego: CTRL+x para confirmar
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

#### Para leer más: 
* [Cluster e programmazione in parallelo con MPI e Raspberry Pi](http://www.meccanismocomplesso.org/cluster-e-programmazione-in-parallelo-con-mpi-e-raspberry-pi/) <br>
* [Parallel Processing on the Pi (Bramble)](http://westcoastlabs.blogspot.mx/2012/06/parallel-processing-on-pi-bramble.html) <br>
* [User's guides](http://www.mpich.org/static/downloads/3.2/mpich-3.2-installguide.pdf)<br>

8. Se descarga el archivo MPICH "1.4.1p1/" de la página: [Descarga de MPICH](http://www.mpich.org/static/downloads/)<br> 

8.1. Descomprimir el archivo descargado: **_tar xfz mpich2-1.4.1p1.tar.gz_**
<br>![Descomprimiendo](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi.png)

8.2. Se crean los directorios necesarios para la instalación del archivo descargado:
* **__sudo mkdir /home/rpimpi/__** 
* **_sudo mkdir /home/rpimpi/mpich2_** 
<br>![Crear archivos de instalación](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi1.png)

8.3. Crear un directorio de construcción: **_mkdir /home/pi/mpich_build_**
<br>![Archivo de construcción](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi2.png)

8.4. Se configura mpich: **_sudo /home/pi/mpich2/mpich2-1.4.1p1/configure -prefix = /home/rpimpi/mpich2_**
<br>![Configurando mpich](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi3.png)
Nota: La configuración puede tardar alrededor de 15 minutos.

<br>--Instalación finalizada con éxito
<br>![Instalación finalizada con éxito](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi4.png)

8.5. Se ejecuta la siguiente instrucción para crear los archivos: **_sudo make_** 
<br>Nota: La configuración puede tardar alrededor de 15 minutos.
<br>![Sudo make](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi5.png)

<br>--Instalación finalizada con éxito
<br>![Sudo make con éxito](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi6.png)

8.6 Se instalan los archivos: **_sudo make install_**
<br>![Sudo make install](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi7.png)

<br>--Instalación finalizada con éxito
<br>![Sudo make install con éxito](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi8.png)

8.7. Añadir el lugar en donde se alojará la instalación a nuestra ruta: **_export PATH=$PATH:/home/rpimpi/mpich2-install/bin_**
<br>![Path = path](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi9.png)

8.8. Se comprueba si los archivos se instalaron correctamente: **_which mpicc_** y **_which mpiexec_**
<br>![Comprobación de instalación](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi10.png)

8.9. Se cambia al directorio de regreso "home" y se crea un lugar para hacer sus pruebas: 
* cd ~
* mkdir mpi_testing
* cd mpi_testing
<br>![Testing](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi11.png)

#### Probar el funcionamiento de MPI
9. Crear el archivo machinefile en la carpeta de testing, se puede hacer manualmente.

9.1. Se ejecuta: **_mpiexec -f -n 1 machinefile hostname_** dando como resultado el nombre de la Raspi
<br>![Machinefile](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi_2.png)
Nota: Para ejecutar la instrucción anterior se debe realizar primero el Testing del punto 8.9

9.2. Se obtiene la dirección IP de la Raspi: **_ifconfig_**
<br>![Ip de la Raspi](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/ipconfig.png)

9.3. Se edita el archivo manualmente colocando la ip de la Raspi

9.4. Se prueba MPI en su Pi para calcular el resultado del número Pi:
* cd/home/pi/mpi_testing
* mpiexec -f -n machinefile 2 ~/mpich_build/ejemplos/cpi
<br>El resultado debe ser: 
<br>Proceso 0 de 2 está en raspberrypi(nombre de Raspi)
<br>Proceso 1 de 2 está en raspberrypi(nombre de Raspi) 
<br>pi es aproximadamente 3.1415926544231318, es un error ,0000000008333387

<br>![Calculando pi](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/mpi_3.png)