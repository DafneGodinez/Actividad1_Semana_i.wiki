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


```C
# PUBLICAR

import paho.mqtt.client as paho
import time
import psutil

# Método para ordenar los procesos que están ocupando más memoria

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

# Métodos para parsear los datos obtenidos con la librería psutil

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


