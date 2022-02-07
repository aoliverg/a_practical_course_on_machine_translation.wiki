# Introducción

Muchas de las operaciones que llevaremos a cabo para procesar corpus y entrenar sistemas de traducción automática se tienen que hacer en un ordenador con sistema operativo Linux. Afortunadamente disponemos de muchas opciones para utilizar este sistema operativo. La primera, y más evidente, es disponer de un ordenador con este sistema operativo. La segunda opción, si utilizamos Windows 10 o posterior, es instalar el *Windows Subsystem for Linux*, que nos permite disponer de un entorno Linux instalando una aplicación en nuestro ordenador. Por último, podemos también utilizar un máquina virtual con un Linux instalado. En este anexo vamos a explicar cómo utilizar las dos últimas opciones.

# Windows Subsystem for Linux

En Windows 10 (actualización reciente) o superior tenemos disponible el *Windows Subsystem for Linux*, que nos permite ejecutar un entorno Linux completo en nuestro ordenador. La instalación de este entorno es sencilla y se detalla en el siguiente enlace: [https://docs.microsoft.com/es-es/windows/wsl/install](https://docs.microsoft.com/es-es/windows/wsl/install)

Una vez instalado el sistema, tendremos un sistema Linux con un sistema de directorios propio de Linux. Ahora bien, será también posible acceder a las unidades del sistema Windows, ya que se montan automáticamente cada vez que pongamos en marcha el subsistema Linux. Si queremos acceder a la unidad C de Windows, podemos hacer:

```cd /mnt/c``` 

Si utilizamos una unidad de Windows mientras trabajamos con el subsistema Linux, podremos hacer las operaciones habituales de archivos tanto desde Linux, como desde Windows. Por ejemplo, queremos crear un directorio y no nos acordamos del comando Linux, podemos abrir el Explorador de archivos de Windows y crear el subdirectorio con esta aplicación. También podremos editar los archivos con nuestro editor favorito de Windows.

