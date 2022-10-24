# **ACTIVIDAD 1**

Publicación y subscripción a tópicos empleando Python y la librería paho.mqtt.client
Esta actividad deberá ser desarrollada por equipos de máximo 2 personas. Cada equipo deberá generar
un tópico que los defina como miembros y un descriptor. 

dafne/

Cada equipo debe enviar los siguientes tópicos:

dafne/frec

dafne/nuc

dafne/uso

dafne/mem

dafne/proc

## PUBLICAR

Librerías utilizadas

```P
import paho.mqtt.client as paho
import time
import psutil
```

Método para ordenar los procesos que están ocupando más memoria

```Python
def getListOfProcessSortedByMemory():
    '''
    Get list of running process sorted by Memory Usage
    '''
    listOfProcObjects = []
    # Iterate over the list
    for proc in psutil.process_iter():
       try:
           # Fetch process details as dict
           pinfo = proc.as_dict(attrs=['pid', 'name', 'username'])
           pinfo['vms'] = proc.memory_info().vms / (1024 * 1024)
           # Append dict to list
           listOfProcObjects.append(pinfo);
       except (psutil.NoSuchProcess, psutil.AccessDenied, psutil.ZombieProcess):
           pass
    # Sort list of dict by key vms i.e. memory usage
    listOfProcObjects = sorted(listOfProcObjects, key=lambda procObj: procObj['vms'], reverse=True)
    return listOfProcObjects

```

Métodos para parsear los datos obtenidos con la librería psutil

```Python
def parseFrec():
    tmp_frec = str(psutil.cpu_freq())
    i = tmp_frec.find("current=") + 8
    f = tmp_frec.index(",")
    tmp_frec = tmp_frec[i:f].strip()
    return tmp_frec

def parseMem():
    tmp_mem = str(psutil.virtual_memory())
    i = tmp_mem.find("percent=") + 8
    f = tmp_mem.index(",", i)
    tmp_mem = tmp_mem[i:f].strip()
    return tmp_mem

def parseProc():
    tmp_proc = str(proc[0])
    i = tmp_proc.find("'name':") + 9
    f = tmp_proc.index("'", i)
    tmp_proc = tmp_proc[i:f].strip()
    return tmp_proc 
```
Generamos los tópicos, seleccionamos solo unos datos y los parseamos para enviarlos 

```Python

while True:
    frec = psutil.cpu_freq()
    (rc, mid) = client.publish("dafne/frec", str(parseFrec()), qos=1)

    cpu = psutil.cpu_count()
    (rc, mid) = client.publish("dafne/nuc", str(cpu), qos=1)

    use = psutil.cpu_percent(4)
    (rc, mid) = client.publish("dafne/uso", str(use), qos=1)

    mem = psutil.virtual_memory()
    (rc, mid) = client.publish("dafne/mem", str(parseMem()), qos=1)
    
    proc = getListOfProcessSortedByMemory()
    (rc, mid) = client.publish("dafne/proc", str(parseProc()), qos=1)

    time.sleep(30)
```

## SUBSCRIBIR

Librería a utilizar

```P
import paho.mqtt.client as paho
```

Inicializamos los arreglos a utilizar para cada tópico

```Python
frec_cont = [0,0,0,0,0,0,0]
nuc_cont = [0,0,0,0,0,0,0]
uso_cont = [0,0,0,0,0,0,0]
mem_cont = [0,0,0,0,0,0,0]
proc_cont = ['','','','','','','']
```
Método para parsear 

```Python
def parse(value):
    tmp_frec = value
    data = tmp_frec.split("'")
    return data[1]
```
Métodos para obtener mínimo y máximo de los arreglos

```Python
def max(frec_cont):
    max = frec_cont[0]
    for x in frec_cont:
        if x>max:
            max = x
    return max

def min(frec_cont):
    min = frec_cont[0]
    for x in frec_cont:
        if x<min:
            min = x
    return min
```
Para el tópico de Frecuencia, se obtienen los datos, se saca el promedio y se obtiene el máximo y mínimo del arreglo

```Python
if (msg.topic == "dafne/frec"):
        frec_cont [0] = float(parse(str(msg.payload)))
    if (msg.topic == "miles/frec"):
        frec_cont [1] = float(parse(str(msg.payload)))
    #if (msg.topic == "dafne_badillo/frec"):
        #frec_cont [2] = float(parse(str(msg.payload)))
    if (msg.topic == "victor/frec"):
        frec_cont [3] = float(parse(str(msg.payload)))
    if (msg.topic == "joseduardo/frec"):
        frec_cont [4] = float(parse(str(msg.payload)))
    if (msg.topic == "alonso/frec"):
        frec_cont [5] = float(parse(str(msg.payload)))
    if (msg.topic == "anthony/frec"):
        frec_cont [6] = float(parse(str(msg.payload)))
    for i in frec_cont:
        avg_f += i 
    total_f = "{:.2f}".format(avg_f/7)
    print ("Frecuencia Promedio: ", total_f)
    print ("Frecuencia Minima: ", min(frec_cont))
    print ("Frecuencia Maxima: ", max(frec_cont))
```
Para el tópico de Núcleos, se obtienen los datos, se saca el promedio y se obtiene el máximo y mínimo del arreglo

```Python
if (msg.topic == "dafne/nuc"):
        nuc_cont [0] = float(parse(str(msg.payload)))
    if (msg.topic == "miles/nuc"):
        nuc_cont [1] = float(parse(str(msg.payload)))
    #if (msg.topic == "dafne_badillo/nuc"):
        #nuc_cont [2] = float(parse(str(msg.payload)))
    if (msg.topic == "victor/nuc"):
        nuc_cont [3] = float(parse(str(msg.payload)))
    if (msg.topic == "joseduardo/nuc"):
        nuc_cont [4] = float(parse(str(msg.payload)))
    if (msg.topic == "alonso/nuc"):
        nuc_cont [5] = float(parse(str(msg.payload)))
    if (msg.topic == "anthony/nuc"):
        nuc_cont [6] = float(parse(str(msg.payload)))
    for i in nuc_cont:
        avg_n += i 
    total_n = "{:.2f}".format(avg_n/7)
    print ("No. de nucleos Promedio: ", total_n)
    print ("No. de nucleos Minimo: ", min(nuc_cont))
    print ("No. de nucleos Maximo: ", max(nuc_cont))
```
Para el tópico de Uso, se obtienen los datos, se saca el promedio y se obtiene el máximo y mínimo del arreglo

```Python
if (msg.topic == "dafne/uso"):
        uso_cont [0] = float(parse(str(msg.payload)))
    if (msg.topic == "miles/uso"):
        uso_cont [1] = float(parse(str(msg.payload)))
    #if (msg.topic == "dafne_badillo/uso"):
        #nuc_cont [2] = float(parse(str(msg.payload)))
    if (msg.topic == "victor/uso"):
        uso_cont [3] = float(parse(str(msg.payload)))
    if (msg.topic == "joseduardo/uso"):
        uso_cont [4] = float(parse(str(msg.payload)))
    if (msg.topic == "alonso/uso"):
        uso_cont [5] = float(parse(str(msg.payload)))
    if (msg.topic == "anthony/uso"):
        uso_cont [6] = float(parse(str(msg.payload)))
    for i in uso_cont:
        avg_u += i 
    total_u = "{:.2f}".format(avg_u/7)
    print ("Uso Promedio: ", total_u)
    print ("Uso Minimo: ", min(uso_cont))
    print ("Uso Maximo: ", max(uso_cont))
```

Para el tópico de Memoria, se obtienen los datos, se saca el promedio y se obtiene el máximo y mínimo del arreglo

```Python
 if (msg.topic == "dafne/mem"):
        mem_cont [0] = float(parse(str(msg.payload)))
    if (msg.topic == "miles/mem"):
        mem_cont [1] = float(parse(str(msg.payload)))
    #if (msg.topic == "dafne_badillo/mem"):
        #mem_cont [2] = float(parse(str(msg.payload)))
    if (msg.topic == "victor/mem"):
        mem_cont [3] = float(parse(str(msg.payload)))
    if (msg.topic == "joseduardo/mem"):
        mem_cont [4] = float(parse(str(msg.payload)))
    if (msg.topic == "alonso/mem"):
        mem_cont [5] = float(parse(str(msg.payload)))
    if (msg.topic == "anthony/mem"):
        mem_cont [6] = float(parse(str(msg.payload)))
    for i in mem_cont:
        avg_m += i 
    total_m = "{:.2f}".format(avg_m/7)
    print ("Memoria Promedio: ", total_m)
    print ("Memoria Minima: ", min(mem_cont))
    print ("Memoria Maxima: ", max(mem_cont))
```

Para el tópico de Proceso, se obtienen los datos, se hace el parseo y imprime el arreglo

```Python
if (msg.topic == "dafne/proc"):
        proc_cont [0] = parse(str(msg.payload))
    if (msg.topic == "miles/proc"):
        proc_cont [1] = parse(str(msg.payload))
    #if (msg.topic == "dafne_badillo/proc"):
        #proc_cont [2] = float(parse(str(msg.payload)))
    if (msg.topic == "victor/proc"):
        proc_cont [3] = parse(str(msg.payload))
    if (msg.topic == "joseduardo/proc"):
        proc_cont [4] = parse(str(msg.payload))
    if (msg.topic == "alonso/proc"):
        proc_cont [5] = parse(str(msg.payload))
    if (msg.topic == "anthony/proc"):
        proc_cont [6] = parse(str(msg.payload))
    print("Procesos:", proc_cont)

```
## EVIDENCIA EN TERMINAL
![imagen](https://user-images.githubusercontent.com/100607631/197649392-ad931d58-6dc2-4be0-b975-dad2e267b58f.png)

## VIDEO

https://youtu.be/JjrDwAAS5to


