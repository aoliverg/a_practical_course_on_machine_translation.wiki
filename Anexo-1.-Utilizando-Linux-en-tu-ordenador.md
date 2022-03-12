# Introducción

Muchas de las operaciones que llevaremos a cabo para procesar corpus y entrenar sistemas de traducción automática se tienen que hacer en un ordenador con sistema operativo Linux. Afortunadamente disponemos de muchas opciones para utilizar este sistema operativo. La primera, y más evidente, es disponer de un ordenador con este sistema operativo. La segunda opción, si utilizamos Windows 10 o posterior, es instalar el *Windows Subsystem for Linux*, que nos permite disponer de un entorno Linux instalando una aplicación en nuestro ordenador. Por último, podemos también utilizar un máquina virtual con un Linux instalado. En este anexo vamos a explicar cómo utilizar las dos últimas opciones.

# Windows Subsystem for Linux

En Windows 10 (actualización reciente) o superior tenemos disponible el *Windows Subsystem for Linux* (WSL), que nos permite ejecutar un entorno Linux completo en nuestro ordenador. La instalación de este entorno es sencilla y se detalla en el siguiente enlace: [https://docs.microsoft.com/es-es/windows/wsl/install](https://docs.microsoft.com/es-es/windows/wsl/install)

En WSL se pueden instalar diferentes distribuciones de Linux. Para realizar este curso te recomendamos Ubuntu 20.04, aunque en principio con cualquier otra distribución podrías hacer todas las actividades.

Una vez instalado el sistema, tendremos un sistema Linux con un sistema de directorios propio de Linux. Ahora bien, será también posible acceder a las unidades del sistema Windows, ya que se montan automáticamente cada vez que pongamos en marcha el subsistema Linux. Si queremos acceder a la unidad C de Windows, podemos hacer:

```cd /mnt/c``` 

Si utilizamos una unidad de Windows mientras trabajamos con el subsistema Linux, podremos hacer las operaciones habituales de archivos tanto desde Linux, como desde Windows. Por ejemplo, queremos crear un directorio y no nos acordamos del comando Linux, podemos abrir el Explorador de archivos de Windows y crear el subdirectorio con esta aplicación. También podremos editar los archivos con nuestro editor favorito de Windows.

# Linux en máquina virtual

Para poder utilizar máquias virtuales es necesario instalar un programa específico. Existen diversas opciones y en este curso proponemos el uso de VirtualBox (que está disponible tanto para Windows como para Linux y Mac). El proceso de obtención e instalación se explica en detalle en el siguiente enlace: [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

Un aspecto muy importante a tener en cuenta es si tu ordenador es de 32 o 64 bits y si el Sistema Operativo, independientemente de que sea Windows, Linux o Mac, es de 32 o 64 bits. Si es de 32 bits solo podréis utilizar máquinas virtuales de 32 bits y si es de 64 bits podréis utilizar tanto máquinas virtuales de 32 bits como de 64 bits. Comprueba si tu ordenador funciona con un sistema operativo de 32 o 64 bits. La mayororía de los sistemas actuales serán de 64 bits.

Si VirtualBox no te funciona es posible que la posibilidad de virtualizar esté desactivada por Bios. Para solucionar esto se tienen que seguir los siguientes pasos:

1. Entrar en la Bios del sistema. Para ello se tiene que reinicializar el ordenador y mientras se reinicializa pulasr una tecla determinada. Esta tecla puede variar según el fabricante del ordenador. Habitualmente son las siguientes (lista obtenida de [https://www.tomshardware.com/reviews/bios-keys-to-access-your-firmware,5732.html](https://www.tomshardware.com/reviews/bios-keys-to-access-your-firmware,5732.html))

* ASRock: F2 or DEL
* ASUS: F2 for all PCs, F2 or DEL for Motherboards
* Acer: F2 or DEL
* Dell: F2 or F12
* ECS: DEL
* Gigabyte / Aorus: F2 or DEL
* HP: F10
* Lenovo (Consumer Laptops): F2 or Fn + F2
* Lenovo (Desktops): F1
* Lenovo (ThinkPads): Enter then F1.
* MSI: DEL for motherboards and PCs
* Microsoft Surface Tablets: Press and hold volume up button.
* Origin PC: F2
* Samsung: F2
* Toshiba: F2
* Zotac: DEL

2. Una vez en la Bios se tiene que activar la virtualización. Para ello se tiene que ir al menú adecuado y activar la opción adecuada. Podrás encontrar estas opciones haciendo una búsqueda en google que inclya "activate virtualization bios" y tu marca y modelo de ordenador. Por ejemplo, si buscas: "enable virtualization hp pavilion" encontrarás la página [https://support.hp.com/us-en/document/c04760917] que te ofrece todos los detalles.

Si siguiendo estos pasos todavía no has podido solucionar los problema con la virtualización, puedes consultar el siguiente [hilo del fórum](https://forums.virtualbox.org/viewtopic.php?f=6&t=63029) o bien consultar a tu profesor.

## Importar una máquina virtual

Puedes descargar e instalar la siguente máquina virtual:

* [http://lpg.uoc.edu/MT-course/UbuntuServer-20.04.ova](http://lpg.uoc.edu/MT-course/UbuntuServer-20.04.ova)
  
que está en formato .ova.

Para importar una máquina virtual seguid los siguientes pasos:

* Descarga la máquina virtual
* Abre Virtual Box y ves a **File > Import Appliance**
* En unos minutos la máquina virtual estará disponible

## Acceso de la máquina virtual a la red

Es importante que nuestra red de trabajo asigne una IP válida a la máquina que permita que podamos enviar y recuperar achivos de la máquina virtual y de acceso a Internet a la máquina cuando sea necesario.

Para conseguir esto, antes de poner en marcha la máquina virtual tenemos que seleccionar la máquina e ir a **Settings > Network** y seleccionar la opción **Attached to - Bridged adapter**. En name seleccionar alguna **ethX** o **wlanX** dependiendo si estás conectados a la red por cable o por wifi. La pantalla de configuración tendría que quedar de manera parecida a la que aparece en la siguiente figura:

![](https://github.com/aoliverg/imageswiki/blob/main/MVnetwork.png)

## Carga y descarga de archivos a la máquina virtual (o cualquier servidor)

Cuando trabajemos con una máquina virtual o con un servidor externo necesitaremos transferir archivos, tanto desde nuestro ordenador a la máquina virtual o servidor como de la máquina virtual o servidor a nuestro ordenador. Esto lo podemos hacer de dos maneras:

### Desde terminal con scp

Desde el propio terminal de Linux o Mac, y desde el Símbolo de sistema de Windows (en algunas updates de Windows 10), mediante la instrucción **scp**. Para transferir el archivo *texto.txt* de nuestro ordenador (si está en el directorio de trabajo del Terminal, si no, hay que indicar la ruta completa), al servidor (con IP 123.456.789 y con el usuario llamado "usuario") al directorio /home/usuario/directoriodellegada, podemos escribir:

```scp texto.txt usuario@123.456.789:/home/usuario/directoriodellegada``` 

Si queremos transferir del servidor al ordenador podemos hacer:

```scp usuario@123.456.789:/home/usuario/directoriodellegada/texto.txt .```

Recuerda que si trabajas con las máquinas virtuales que ofrecemos el usuario es mtuoc y la contraseña mtuoc.

Para saber la IP que tiene asignada la máquina virtual tienes que escribir:

```ifconfig```

Y la IP será la cifra junto a inet (213.73.33.35) en siguiente ejemplo:

![](https://github.com/aoliverg/imageswiki/blob/main/IPMV.png)

Si el servidor utiliza para ssh un puerto diferente del estándar (el 22) tendremos que añadir -P y el puerto (en el ejemplo el 5555):

```scp -P 5555 texto.txt :/home/usuario/directoriodellegada```

```scp -P 5555 :/home/usuario/directoriodellegada/texto.txt .```

Atención, la **P** va en mayúsculas, a diferencia de cuando especificamos el puerto con ssh que va en minúscula.

### Utilizando Filezilla

Tanto en Linux como en Windows y Mac podemos utilizar la aplicación Filezila. 

![](https://github.com/aoliverg/imageswiki/blob/main/Filezilla.png)

Una vez proporcionados los datos de acceso veremos dos listas de archivo, la izquierda correspondiente al ordenador local y la derecha al servidor. El uso es muy intuitivo y toda la información se puede encontrar en la documentación del programa. Recordad que los cambios que se puedan producir fuera de Filezilla no se actualizan automáticamente en la pantalla del programa y es necesario hacer clic en el botón **Refresh the file and folder list**.


Cuando trabajemos con el servidor necesitaremos transferir archivos, tanto desde nuestro ordenador al servidor como del servidor a nuestro ordenador. Esto lo podemos hacer de dos maneras:

Desde el propio terminal de Linux o Mac, y desde el Símbolo de sistema de Windows (en algunas updates de Windows 10), mediante la instrucción scp. Para transferir el archivo texto.txt de nuestro ordenador (si está en el directorio de trabajo del Terminal, si no, hay que indicar la ruta completa), al servidor (con IP 123.456.789 y con el usuario llamado "usuario") al directorio /home/usuario/directoriodellegada, podemos escribir:

```
scp texto.txt usuario@123.456.789:/home/usuario/directoriodellegada
```

Si queremos transferir del servidor al ordenador podemos hacer:

```
scp usuario@123.456.789:/home/usuario/directoriodellegada/texto.txt .
```

Recuerda que si trabajas con las máquinas virtuales que ofrecemos el usuario es mtuoc y la contraseña mtuoc.

Para saber la IP que tiene asignada la máquina virtual tienes que escribir:

```
ifconfig
```

Y la IP será la cifra junto a inet (213.73.33.35) en siguiente ejemplo:

![](https://github.com/aoliverg/imageswiki/blob/main/IPMV.png)

Si el servidor utiliza para ssh un puerto diferente del estándar (el 22) tendremos que añadir -P y el puerto (en el ejemplo el 5555):

```
scp -P 5555 texto.txt :/home/usuario/directoriodellegada

scp -P 5555 :/home/usuario/directoriodellegada/texto.txt .
```

Atención, la P va en mayúsculas, a diferencia de cuando especificamos el puerto con ssh que va en minúscula.

Tanto en Linux como en Windows y Mac podemos utilizar la aplicación Filezila. 

![](https://github.com/aoliverg/imageswiki/blob/main/Filezilla.png)

Una vez proporcionados los datos de acceso veremos dos listas de archivo, la izquierda correspondiente al ordenador local y la derecha al servidor. El uso es muy intuitivo y toda la información se puede encontrar en la documentación del programa. Recordad que los cambios que se puedan producir fuera de Filezilla no se actualizan automáticamente en la pantalla del programa y es necesario hacer clic en el botón Refresh the file and folder list.
