### COMADES (NOTAS WIKI: MIÉRCOLES 14 DE JUNIO 2017)

***

• CREACIÓN DE LLAVE PARA AGILIZAR ACCESO A RASPBERRY REMOTA (EN ESQUEMA ESCLAVO-MAESTRO)
> * Iniciar sessión de SSH en dispositivo esclavo (o local). **[ssh pi@rpi.lania1.local]**
> * Ejecutar comando **[ssh-keygen -t rsa]** para generar archivo llave (par publico/privado) de SSH. Este genera la llave y la copia en el folder ssh para que al conectarse shh busque y compara, es decir si tiene la copia deja pasar. RSA es el encriptamiento más utilizado.

![](https://www.dropbox.com/s/76obsajptg7qybz/Img1.png?dl=0)


> * Aceptar opción por default para almacenamiento de archivo, regularmente en directorio home de usuario.
> * Ingresar contraseña de llave. Para el ejemplo se utilizará cadena vacía (Tecla Enter).

• COPIAR LLAVE GENERADA A HOST MAESTRO (O DESTINO)
> * Ejecutar comando [ssh-copy-id hostMaestro], por ejemplo [ssh-copy-id rpi-lania1.local] e ingresar contraseña de host destino para autorizar la operación.
> * Copiar la llave a las otras rpi, mismo comando [ssh-copy-id rpi-lania3.local] para la 0,2,3,4,5.
> * NOTA: Para forzar la copia en un host no reconocido utilizar el siguiente comando **[ssh-keygen -f "/home/pi/.ssh/known_hosts" -R [hostMaestro | ipHostMaestro]]**, por ejemplo **[ssh-keygen -f "/home/pi/.ssh/known_hosts" -R rpi-lania2.local]**

• PROBAR CONEXIÓN SIN PETICIÓN DE CONTRASEÑA EN HOST MAESTRO
> Se debe copiar la llave id_rsa.pub, se puede ver de la siguiente manera.
> * Desde una sesión activa SSH en host esclavo, iniciar nueva sesión SSH en host maestro. Esta debe iniciarse sin una solicitud explícita de contraseña. **[cat .ssh/id_rsa.pub]**
> * NOTA: Si el host no se encuentra En algunos casos SSH requiere que el usuario autorice la operación de conexión, aunque la petición de contraseña sigue sin ser necesaria.

•ENVIAR ARCHIVO A TODOS LOS RPI
> * **[mpiexec  -n 6 –host rpi-lania1.local, rpi-lania0.local, rpi-lania4.local, , rpi-lania5.local, rpi-lania2.local, rpi-lania3.local /usr/bin/python primero.py]**

•EJECUTAR PROGRAMA DE LEDS EN PROTOBOARD
> * **[mpirun.openmpi –np 5 –machinefile machinefile python led.py]**
