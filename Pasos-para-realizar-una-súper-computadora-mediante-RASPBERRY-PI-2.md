# Wiki Computo de Alto desempeño.
### Equipo Lania 1.
### Mayo - Agosto 2017.

## Integrantes
__Jácome Delgao Joan Arturo<br>
Parra del Campo Brenda<br>
Viveros Martínez Yair<br>
Súarez Ramírez Rubén Alberto<br>
Zavaleta Ibarra Luis Abraham<br>__

#### Elementos requeridos para crear la supercomputadora. 
<li> Tarjeta Raspberry PI (para está práctica se utiliza la tipo PI 2)</li>
<li> Tarjeta MicroSD (para está practica se utiliza una de 32 GB)</li>
<li> Monitor con entrada HDMI</li>
<li> Cable HDMI <font color='red'> (Se recomienda no hacer uso de adaptadores HDMI)</font></li>
<li> Teclado y mouse (conexión USB)</li>
<li> Cable UTP</li>
<li> Cargador de 5V</li>

## Etapa 1. Instalación del Sistema Operativo.
* Se requiere descargar la imagen del sistema operativo Raspbien desde la siguiente URL: https://www.raspberrypi.org/downloads/
2. Al momento de realizar esta práctica se hace uso de la versión RASPBIAN JESSIE. Descarga el archivo .zip
3. Una vez descargado el archivo, se debe descomprimir y utilizar un generador de imagen de disco. La opción más conocida para Windows es Win32 DIsk Imager.
4. Ejecutar el programa Win32 DIsk Imager en modo administrador.
5. Seleccionar el archivo .ISO que se obtuvo de descomprimir el archivo .zip
6. Seleccionar la tarjeta MicroSD donde se instalará la imagen.
7. Una vez que el sistema está cargado en la tarjeta, se puede proceder a insertarla cuidadosamente en la RaspPi

## Etapa 2. Conexión.
* Se debe asegurar que el cargador cubre con los requisitos de voltaje, para no causar daño en la tarjeta.
2. Conectar todos los periféricos a la tarjeta RaspPi antes de conectar el cargador.
3. Una vez conectada la tarjeta se comienza a cargar el sistema operativo, es sumamente importante no desconectar de la corriente durante esté paso de carga ya que se pueden provocar daños a la tarjeta.

## Etapa 3. Configuración. 
* Ingresar a una terminal de sistema operativo y ejecutar el comando :

**$ sudo raspi-config**

* Se mostrará una lista de opciones donde se debe seleccionar ampliar la imagen
3. Dentro de la misma ventana de configuración del sistema se puede realizar el cambio de contraseña de acceso. Para este ejercicio se hace uso de la contraseña : **lania1**
4. Cambiar el hostname de la tarjeta para poder identificarla en la red, para este ejercicio se utiliza el nombre : 

**$ rpi-lania1**

* Se reinicia la sesión para que cobren efecto los cambios, dar clic en **finish**
* Al reiniciarle la tarjeta pedirá la contraseña que se modificó anteriormente.
2. Abrir una terminal y realizar los siguientes pasos
3. Actualizar la lista de paquetes del sistema operativo mediante el comando

**$ sudo apt-get update**

* Cuando el comando anterior a terminado de descargar la lista de paquetes, se puede proceder a actualizarlos con el comando <font color='red'>(**NOTA:** no realizar este paso no afecta la configuración, este proceso puede tardar dependiendo de las condiciones de la red y el número de paquetes)</font>

**$ sudo apt-get upgrade **

* Se debe realizar la instalación del lenguaje de programación fortran, el cual está especialmente adaptado al cálculo numérico y a la computación científica. Para ello, se debe hacer uso del siguiente comando

**$ sudo apt-get install gfortran **

* Crear un directorio llamado mpich2

**$ mkdir /home/pi/mpich2**

* Ingresar al directorio con el comando

**$ cd ~/mpich2**

* Se debe obtener el paquete fuente de MPI de Argonne, para ello se ejecuta el comando: 
<font color='red'>(**NOTA:** no se recomienda escribir manualmente la liga ya que puede ocasionar errores)</font>

**$ wget http://www.mpich.org/static/tarballs/1.4.1p1/mpich2-1.4p1.tar.gz**

* Finalizada la descarga, desempaquetar el contenido del archivo con el comando:

**$ tar xfz mpich2-1.4.1p1.tar.gz**

* Crear un nuevo directorio para almacenar el material compilado:

**$ sudo mkdir /home/rpimpi/**

* Se procede a realizar la instalación ejecutando el comando:

**$ sudo mkdir /home/rpimpi/mpich2-install** 

* Se realiza la construcción del directorio con el comando

**$ mkdir /home/pi/mpich_build**

* Ir al directorio

**$ cd /home/pi/mpich_build**

* Se procede a configurar mpi (instalado anteriormente) con el comando : <font color='red'>(**NOTA:** Es normal que este paso demore, durante esta practica tardo entre 10 y 20 min)</font>

**$ sudo /home/pi/mpich2/mpich2-1.4.1p1/configure- prefix=/home/rpimpi/mpich2-install**

* Para crear los archivos se hace uso del comando : <font color='red'>(**NOTA:** Es normal que este paso demora, durante esta practica tardo entre 10 y 20 min)</font>

**$ sudo make**

* La instalación de los archivos se lleva a cabo mediante el comando:

**$ sudo make install**

* Añadir la dirección donde se colocó la instalación mediante el comando:

** export PATH=$PATH:/home/rpimpi/mpich2-install/bin**

* Editar el archivo .profile con el comando :

**$ nano ~/.profile**

* Agregar en la parte inferior del archivo las siguientes lineas y guardar:

**# Add MPI to path<br> PATH="$PATH:/home/rpimpi/mpich2-install/bin"**

* Reiniciar la tarjeta RaspPi para que se apliquen los cambios al archivo .profile

**$ reboot**

* Comprobar la instalación de los archivos mpicc y mpiexec

**$ which mpicc**
**$ which mpiexec**

* Regresar al directorio home

**$ cd ~/** 

* Crear un directorio para realizar pruebas e ingresar en él

**$ mkdir mpi_testing**

**$ cd mpi_testing**

* Obtener y copiar la dirección IP y de la tarjeta con el comando

**$ ifconfig**

* Crear un archivo con el nombre de machinefile y agregar la dirección IP obtenida

** $nano machinefile**

* Ejecutar el siguiente comando para comprobar que mpi está funcionando de manera correcta. Este comando sirve para realizar la prueba con un solo nodo

** $ mpiexec -f machinefile –n 1 hostname**

* la salida debe ser el nombre host de la placa que se configuró en la etapa 3 paso 4.

## Etapa 3. Prueba local. 
* Se ejecuta el siguiente código de ejemplo en C, llamado CPI. En el subdirectorio donde se ha construido MPI.

**$ cd /home/pi/mpi_testing**

**$ mpiexec -f machinefile -n 1 ~/mpich_build/examples/cpi**

Si la prueba es satisfactoria, se tendrá una salida así: **<br>Process 0 of 2 is on raspberrypi<br>Process 1 of 2 is on raspberrypi<br>pi is approximately 3.1415926544231318, Error is 0.0000000008333387**

* Por último, se ejecuta el siguiente comando para apagar la RaspPi de manera segura. 

**$ sudo poweroff**