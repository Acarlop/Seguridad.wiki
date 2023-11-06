
## Ejercicios Seguridad Pasiva

Actividad 1.
Búsqueda de información con el fin de elaborar un diccionario de herramientas mencionadas en este tema, y de aquellos que resulten de la búsqueda de información, en el que se describan los siguientes elementos: descripción, http de descarga y http de tutorial/manual de uso, http de ejemplo de aplicación/uso, otros aspectos.

* Backup4all
* Cobian Backup
* Dump, Restore, tar, cpio, dd
* Amanda
* Afbackup
* Burt
* BRU
* Arkeia
* Mondo
* rsync
* Duplicity
* AWS backup
* Crond
* Recuva
* TestDisk
* Foremost
* PhotoRec
* Scalper
* Symantec Ghost
* Acronis True Image
* Clonezilla
* Paragon Partition Manager
* Drive Imagen
* Openfile

Actividad 2.
Analiza y describe los sistemas biométricos que actualmente se están utilizando, así como los estudios de implantación de nuevas tecnologías respecto a este campo.

### Sistemas biométricos
* **Huella dactilar:**
    Reconoce las líneas en las yemas de los dedos, únicas en cada individuo. Funcionan acercando la yema del dedo al escáner.

* **Facial:**
    Reconoce los rasgos faciales de cada persona. Se escanea la cara de la persona y hace una comprobación de acceso.

* **Vocal**:
    Encuentra rasgos melódicos en el tono de voz de cada persona. Escanea la voz de la persona y lo compara con los tonos y registros melódicos que 
    posee.

* **Iris y retina:**
    Reconoce el color del iris y la retina, únicos en cada individuo. Funciona acercando el ojo al escáner.

* **Reconocimiento de mano:**
    Es más complejo que el escáner de huella dactilar, reconoce líneas y rasgos únicos de la mano de alguien. Funciona acercando la mano al escáner.

### Implantaciones de seguridad biométrica
* **Seguridad biométrica en aeropuerto:**
    La red de aeropuertos Aena ha estado implementando.

Actividad 3.
Analiza el asistente/herramienta de copias de seguridad con el programador de tareas, restauración de las copias de seguridad, puntos de restauración, disco de reparación y reinicio del sistema en reparación/restauración en un entorno Windows 10 o Windows server. Realiza el ejemplo pertinente que muestre la utilización de herramienta.

Actividad 5.
Analiza, configura y prueba la herramienta de copia de seguridad Backup4all.

Actividad 6.
Configura y automatiza la copia de seguridad en un entorno linux de una estructura de directorios. Utiliza para ello el comando tar y el servicio crond – consideramos que la copia se realiza en el mismo equipo.

Actividad 7.
Configura y automatiza la copia de seguridad en un entorno linux de una estructura de directorios, considerando que la copia se realiza en otro equipo
linux/windows (host remote).

Actividad 9.
Analizar, implementa, configura en un entorno linux la herramienta rsync.

Actividad 10.
Configura y automatiza la copia de seguridad en un entorno linux de una estructura de directorios. Utiliza para ello el comando dd y el servicio crond –
consideramos que la copia se realiza en el mismo equipo-. Considerar distintos programas de copia, cada uno de ellos con sus correspondientes momentos.

* Primero voy a comprobar el funcionamiento del comando dd, especificando con if cuál es el archivo de origen de la copia y con of cuál es el archivo de destino

![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki1.png)

* Para modificar el crontab y generar una tarea que haga esto, hacemos uso de cualquier editor de texto, y en este caso yo he usado `sudo nano 
  /etc/crontab`, y creamos una línea nueva, que en este caso hace que se genere una copia cada minuto.

![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki2.png)

Actividad 11.
Implantación de la aplicación cliente/servidor AMANDA. Se definirá y probará una máquina servidora donde se centralizará todas las copias de seguridad y 2 clientes desde donde se realizará la copia de seguridad. Considerar 2 clientes uno linux y otro Windows.

Actividad 12.
Configura y automatiza la copia de seguridad en un entorno linux de una estructura de directorios. Utiliza para ello el comando duplicity y el servicio crond – consideramos que la copia se realiza en el mismo equipo-.

* Al igual que he hecho en la actividad 10, voy a probar primero el comando duplicity y luego integrarlo en el crontab. Para ello he creado 3 
  directorios, prueba, copia y copiarestaurada. La sintaxis del comando es `duplicity (ruta del directorio a copiar) file:(ruta del directorio donde lo 
  vamos a copiar)`.

![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki3.png)

* Y comprobamos como restaurar el archivo, cuya sintaxis es `duplicity restore file:(ruta de la copia) (ruta de el directorio donde lo vamos a copiar)`.

![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki4.png)

* Ahora para implementarlo en crontab hacemos igual que en ejercicios anteriores, y en este caso he configurado para que se haga todos los lunes a las 2 de la mañana.

![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki5.png)

Actividad 14.
Explica y ejercita las opciones más importantes de la herramienta de clonación Clonezilla. Considera que la clonación se realiza en el mismo equipo. Realiza la restauración con el fin de comprobar el proceso realizado. http://www.youtube.com/watch?v=Cf9nrnP4o_w


* Voy a probar la herramienta en windows. Para ello la descargamos desde la página oficial (https://clonezilla.org/downloads/download.php?branch=stable), y montamos la ISO en la máquina virtual que vayamos a utilizar, en este caso una de windows 10 que ya tenía preparada. Durante el inicio de la máquina, seleccionamos como opción de booteo la que nos permita iniciar el clonezilla, y nos aparecerá una pantalla en la que elegiremos qué versión de clonezilla live usaremos: 

![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki6.png)

* Una vez hayamos seleccionado eso simplemente le damos a la opción de entrar en clonezilla:


![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki7.png)

* y puesto que vamos a clonar la partición de un disco a otro, le damos a la opción `device-device`


![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki8.png)

* Ahora nos aparece un selector en el cual simplemente le vamos a dar a la opción "beginner", nos aparecerá un selector con las siguientes opciones: 


![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki9.png)

* como previamente le he añadido un disco duro virtual extra, elegimos la opción de clonar de un disco a otro y nos aparece una pantalla en la que tenemos que elegir cuál es el disco que queremos clonar, simplemente seleccionamos el de 50 gigas porque sé que ese es el principal.

![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki10.png)

* En las siguientes pantallas lo vamos a dejar todo en predeterminado. 

  Ahora sólo  queda comprobar si la clonación se ha hecho correctamente intentando iniciar el sistema desde el segundo disco, para ver si en efecto, se 
  ha copiado correctamente.


![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki11.png)

![](https://github.com/Acarlop/Seguridad/blob/main/images/imageneswiki/wiki12.png)

* Y en efecto, al iniciar con el segundo disco vemos que se ha clonado correctamente.
  

Actividad 15.
Explica y ejercita las opciones más importantes de la herramienta de clonación Paragon Partition Manager. Considera que la clonación se
realiza en el mismo equipo o en otro equipo. Realiza la restauración con el fin de comprobar el proceso realizado.

Actividad 16.
Explica y ejercita las opciones más importantes de la herramienta de clonación Symantec Ghost. Considera que la clonación se realiza en otro
equipo o en otro equipo. Realiza la restauración con el fin de comprobar el proceso realizado.

Actividad 17.
Explica y herramienta de ejercita las opciones más importantes de la clonación Drive Imagen. Considera que la clonación se realiza en el mismo equipo o en otro equipo. Realiza la restauración con el fin de comprobar el proceso realizado.

Actividad 18.
Explica y ejercita las opciones más importantes de la herramienta de clonación Acronis True Image. Considera que la clonación se realiza en el mismo equipo o en otro equipo. Realiza la restauración con el fin de comprobar el proceso realizado.

Actividad 20.
Realiza la instalación de un Ubuntu con RAID X

Práctica 21.
Instalación y puesta en marcha de un sistema de almacenamiento compartido NAS. Utilizar Openfiler. 0378 - Seguridad y Alta Disponibilidad Departamento de Informática y Comunicaciones. 2º Curso 109

Práctica 22:
Instalación y puesta en marcha de un sistema de almacenamiento compartido SAN. Utilizar Openfiler.

