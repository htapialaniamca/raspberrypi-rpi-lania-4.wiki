# Toma de fotografía y envío a otra raspi

A continuación se muestra un ejemplo de cómo enviar una imagen tomada desde una raspi a otra. Lo que se hace es capturar una imagen, convertirla a escala de grises y enviarla en forma de arreglo.

## Archivo envioDeFoto.py
Enlace de archivo: [envioDeFoto.py](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/envioDeFoto.py)

### Construimos el código que, dependiendo del nodo que lo ejecuta, toma una foto y la envía al otro nodo indicado el cual la recibe como un arreglo y posteriormente lo trasforma en una imagen.
![Codigo](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/img1.PNG)

### Copiamos el archivo en la otra raspi con la instrucción scp
![Envio](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/img2.PNG)

### Ejecutamos el archivo con mpiexec indicado los nodos (host) participantes y el archivo a ejecutar.
![Ejecucion](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/img3.PNG)

### Una vez que terminó la ejecución, revisamos que en el nodo principal se haya creado un archivo llamado gris.png para confirmar que se ha tomado la foto.
![Creacion](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/img4.PNG)

### Posteriormente, en el nodo esclavo, se verifica que se haya creado un archivo que es la misma imagen que se tomó en el nodo principal.
![Envio](https://github.com/htapialaniamca/raspberrypi-rpi-lania-4/blob/master/img5.PNG)