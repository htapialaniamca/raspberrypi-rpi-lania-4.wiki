# Configuración para la ejecución de código python de forma paralela

A continuación se muestra cómo configurar los diferentes nodos para establecer la comunicación utilizando llaves de acceso,
con esto se simplifica el acceso a los nodos evitando el logeo por conexión.
Lo que se hace es que cada nodo genere su llave de acceso y se copie en los demás nodos.

Para conectarse de manera remota se utiliza el programa VNC, se puede descargar desde: [VNC Viewer](https://www.realvnc.com/download/viewer/) o con Putty, se puede descargar desde: [Putty](http://www.putty.org/).
### VNC Viewer para conexión remota
![VNC Viewer](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/VNC.jpg)

### Putty para conexión remota
![Putty](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/Putty.jpg)

### Se genera la llave para el nodo con la siguiente instrucción
[[https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/rpi1.png]]

### Para acceder al archivo que contiene la llave usamos
[[https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/rpi2.png]]

### Enseguida copiamos la llave en los demás nodos con la siguiente instrucción
[[https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/rpi3.png]]

### La misma instrucción se repite para cada nodo cambiando el nombre del host
[[https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/rpi5.png]]

### Si se tiene problemas con la llave, se ejecuta el siguiente comando para borrar las llaves anteriores en ese nodo,
y se procede a ejecutar una vez más el comando para copiar
[[https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/rpi6.png]]

### Se comprueba el acceso a cada uno de los nodos con la siguiente instrucción
[[https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/rpi7.png]]

### Modificamos el archivo primero.py para que puede ejecutarse al mismo tiempo con todos los nodos
[[https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/rpi10.png]]

### Modificamos el archivo machinfile añadiendo el nombre de los nodos
[[https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/rpi11.png]]

### Se crea el archivo segundo.py quedando de la siguiente manera
[[https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/rpi12.png]]

### Al final deben de quedar los archivos primero.py, segundo.py, machinefile, machinefile4 y led.py en el mismo directorio
[[https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/rpi13.png]]