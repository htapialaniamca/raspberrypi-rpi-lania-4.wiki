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

3. Iniciar Raspberry (Raspy) 
Para iniciar la Raspy se debe tener los siguientes perifericos:
* Monitor con puerto HDMI
* Cable HDMI
* Teclado USB
* Mouse USB
* Fuente de poder que suministre 5V con entrada microUSB, se puede utilizar un cargador de SmartPhone

4. Cambiar contraseña de la Raspy
Por defecto trae el usuario:pi y la contraseña: "raspberry".
Para cambiar la contraseña se debe abrir la terminal y escribir:

4.1. **_passwd_**

4.2. colocar la contraseña del usuario pi: raspberry

4.3. ingresar y confirmar la nueva contraseña

** la nueva contraseña no se debe parecer a la anterior
![Cambio de password en la Raspy](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-4/master/Raspy%20-%20pass.png)
4.4. colocar "exit" en la terminal para cierre de sesión
5. Reiniciar raspberry
### Construir MPI 
Para que se pueda ejecutar código en múltiples nodos se debe construir MPI (Message Passing Interface). 
MPI es un estándar que define la sintaxis y semántica de funciones contenidas en librerías para el paso de mensajes, es diseñada para ser usada en programas que exploten la existencia de múltiples procesadores.

6. Actualizar lista de paquetes en memoria caché. Escribir **_sudo apt-get update_**, así:
![Actualización de lista de paquetes ](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Raspy%20-%20update.png)
Actualización finalizada:
![Actualización finalizada](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Raspy%20-%20update1.png)


