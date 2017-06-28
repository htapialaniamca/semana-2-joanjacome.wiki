### Evaluación: Multiprocesos con Raspberry

La evaluación realizada el día 21 de junio de 2017 consistió en la ejecución de comandos para lograr el multiprocesamiento con tarjetas Raspberry. Cada una de estas conectada a un circuito de LED's que indicaban la ejecución de determinados procesos. 

Para mi evaluación, el ejercicio consistió en conectarme a la Raspberry con el nombre: "_rpi-lania2_" y encender los LED's del circuito conectado a la Raspberry "_rpi-lania1_".

Los pasos realizados para realizar el ejercicio fueron los siguientes:

* Se inició sesión con el software Putty en la Raspberry _rpi-lania2_ haciendo uso de ese nombre ya que la computadora se encontraba conectada a la red mediante cable ethernet. Una vez que se abrió la terminal, fue solicitado el usuario y la contraseña. Los cuales fueron:
    - Usuario: **pi**
    - Contraseña: **lania2**

* Una vez que se accedió a la Raspberry indicada, se accedió a la dirección en la que se localizaban los archivos necesarios para el encedido del LED con el siguiente comando:
    * **cd comades/python**


* Una vez accedido al directorio anterior, se procedió a modificar el archivo _machinefile_ para ejecutar el programa _ledCustom.py_. Dicho archivo se modificó haciendo uso del comando "**nano machinefile**" de la siguiente manera:
    1. **rpi-lania1.local**
    2. **rpi-lania2.local**
        - Se modificó así ya que _rpi-lania1_ funcionaría como host y _rpi-lania2_ como esclavo.
        
        
* Modificado el archivo, se realizó la ejecución del programa contenido en el archivo _ledCustom.py_. Dado que el archivo ya se encontraba localizado en la Raspberry objetivo, no fue necesario hacer la copia de este último. Para esto, se ejecutó el siguiente comando:
    * **mpirun.openmpi -np 2 -machinefile machinefile python ledCustom.py**
    
    
* Acto seguido, se encendieron en la Raspberry _rpi-lania1_ los LED's correspondientes al maestro y al esclavo correspondiente (Maestro: _rpi-lania1_, esclavo: _rpi-lania2_). 