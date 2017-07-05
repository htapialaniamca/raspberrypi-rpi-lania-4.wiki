### El siguiente código toma una fotografía cuando el sensor ultrasónico detecta un objeto a menos de 2 cm

`````
import picamera
from mpi4py import MPI
import RPi.GPIO as GPIO
import time as time
import picamera
GPIO.cleanup()
GPIO.setmode(GPIO.BCM)
TRIG=23
ECHO=24
PRUEBA=18
inicia_pulso=0
termina_pulso=0

GPIO.setup(PRUEBA, GPIO.OUT) 
GPIO.setup(TRIG, GPIO.OUT) 
GPIO.setup(ECHO, GPIO.IN) 
GPIO.output(TRIG, False) #Setear transmisor en false


comm = MPI.COMM_WORLD
rank = comm.Get_rank()
size = comm.Get_size()
name = MPI.Get_processor_name()
print "Esperando lectura  del sensor" 
time.sleep(1) 


print "rank=",rank

if rank == 0:
    request = 0
    process = 1
    while True: 

	#Trigger inicia el pulso
	GPIO.output(TRIG, True)
	#Duracion del pulso 10 micro segundos
	time.sleep(0.00001)
	#Desactiva el pulso
	GPIO.output(TRIG, False)
	#Se guarda el tiempo en segundos
    	inicia_pulso = time.time()
    
        #Muentras la recepcion (echo) este en 0,toma el tiempo del inicio del pulso
        while GPIO.input(ECHO)==0:

            inicia_pulso = time.time()
        #Cuando se reciba el rebote del pulso en echo, se toma el tiempo de final del pulso
        while GPIO.input(ECHO)==1:

           termina_pulso = time.time() 
           #Calcular el tiempo que transcurrio 
           duracion  = termina_pulso - inicia_pulso 
        #Calculo de distancia (tiempo * velocidad del sonido cm/s)/2  **porque es ida y vuelta
        distancia = duracion*34300  
        distancia= distancia/2
        #Condicion para envio de mensaje
        if distancia<=200:
            
            print "Distancia menor es:",distancia,"cm"
            #print "menor de 2 metros"
            GPIO.output(PRUEBA,True)
            time.sleep(.5)
            GPIO.output(PRUEBA,False)
            comm.send(request, dest=1, tag=1)
            print ("se recibe respuesta"+str (comm.recv(source=1,tag=1)))

        time.sleep(0.5) 
        print "Distancia:",distancia,"cm" 
        request+=1
    GPIO.cleanup()


# These are the slave nodes, where rank > 0. They receive the request from the master node and simply send a response back 
else:
    while True:
    
        request = comm.recv(source=0, tag=1)
        comm.send(rank, dest=0, tag=1)
        camara = picamera.PiCamera()
        camara.capture("test"+str(request)+".jpg")
        print ("se recibe peticion"+str (request))
        camara.close()

GPIO.cleanup()
`````