## G1. Introducción

ModernMT ([https://github.com/modernmt/modernmt](https://github.com/modernmt/modernmt)) es un toolkit para el entrenamiento de motores de traducción automática. Hasta la versión 2.5 era posible entrenar tanto motores estadísticos como motores neuronales. Las versiones posteriores a la 2.5 permiten únicamente entrenar motores neuronales, por lo que es imprescindible disponer de unidadades GPU.

ModernMT presenta una serie de ventajas que hacen que sea un toolkit muy atractivo, al menos a primera vista:

* No es necesario preprocesar los corpus, ya que ModernMT se encargará de realizar el preprocesamiento y después el entrenamiento. Esto que es en principio una ventaja, se puede volver en un inconveniente ya que tendremos menos control sobre el proceso de entrenamiento.
* Se pueden proporcionar una serie de corpus de entrenamiento y el sistema se entrenará con todos los corpus. Además, se podrá tener en cuenta el contexto de la oración a traducir para dar diferentes pesos a los parámetros aprendidos con los diferentes corpus
* ModernMT proporciona un servidor de traducción automática que es compatible con las herramientas de Okapi. Este servidor puede poner en marcha diversos motores de traducción.

El principal inconveniente probablemente sea la gran cantidad de versiones diferentes del programa y que muy a menudo, un cambio de versión implique la incompatibilidad con los modelos entrenados posteriormente. Las diferentes versiones tienen dependencias diferentes que hacen que sea difícil mantener el sistema en funcionamiento en un mismo ordenador.

Otro inconveniente va a ser que por ahora ModernMT no funciona bien en WLS, por lo que tendremos que probar el sistema en algún otro entorno que disponga de una distribución de Linux Ubuntu nativa.

En la siguiente sección vamos a poner en marcha y a utlizar una versión antigua de ModernMT, concretamente la 2.5. Después veremos las particularidades de las últimas versiones de ModernMT.

## G2. ModernMT 2.5

Esta es la última versión que permitía tanto un entrenamiento de motor estadístico como neuronal.

Es importante tener en cuenta que esta versión funciona con Python versión 2 y con java versión 8.

Si estás en una distribución moderna de Ubuntu es posible que ya no tengas instalada la versión 2 de Pyhton. Necesitaremos instalarla siguiendo los siguientes pasos:

```
sudo apt install python2

curl https://bootstrap.pypa.io/pip/2.7/get-pip.py --output get-pip.py

sudo python2 get-pip.py
```

Además necesitaremos instalara la librería *requests* haciendo:

```sudo pip2 install requests```

Y tendrás que instalar la versión de java adecuada:

```sudo apt install openjdk-8-jdk```

Ahora podremos obtener a la versión 2.5 de ModernMT haciendo:

```wget https://github.com/modernmt/modernmt/releases/download/v2.5/mmt-2.5-ubuntu.tar.gz```

Descomprimimos el archivo:

```tar xvf mmt-2.5-ubuntu.tar.gz```

Y ya podemos entrar en el directorio que se crea

```cd mmt```

Y podemos crear una primer motor de prueba con los corpus que proporcionan haciendo:

```./mmt create en it examples/data/train/```

Y se inicia el proceso de creación de un motor de traducción automática estadístico:

```
=========== TRAINING STARTED ===========
ENGINE:  default
BILINGUAL CORPORA: 3 documents
MONOLINGUAL CORPORA: 0 documents
LANGS:   en > it
INFO: (1 of 6) Corpora cleaning...                                     DONE (in 1s)
INFO: (2 of 6) Corpora pre-processing...                               DONE (in 1s)
INFO: (3 of 6) Context Analyzer training...                            DONE (in 0s)
INFO: (4 of 6) Aligner training...                                     DONE (in 1s)
INFO: (5 of 6) Translation Model training...                           DONE (in 1s)
INFO: (6 of 6) Language Model training...                              DONE (in 1s)

=========== TRAINING SUCCESS ===========
You can now start, stop or check the status of the server with command:
        ./mmt start|stop|status
```

Como podemos ver, se realizan todos los paso de procesamiento de corpus y de entrenaminento del sistema. Como que los corpus utilizados son realmente muy pequeños, la calidad de la traducción será muy mala, pero suficiente para aprender a entrenar y a poner en marcha el motor.

Ahora podemos poner en marcha el servidor de traducción haciendo:

```./mmt start```

Y se cargaran los modelos del motor y se pondrá en marcha un  servidor de traducción automática.

```
Starting MMT engine 'default'... OK
Loading models... OK
The MMT engine 'default' is ready.
You can try the API with:
        curl " http://localhost:8045/translate?q=world&source=en&target=it&context=computer " | python -mjson.tool
```

Es muy importante tener en cuenta que el script mmt es un programa en Python que espera que se ejectue con Python versión 2. Si en nuestro sistema python llama por defecto a Python 2, el script funcionará correctamente. Si en nuestro sistema, para llamar a Pyhton versión 2 tenemos que escribir python2, para ejecutar ModernMT tendremos que escribir

```python2 mmt ........```


Podemos probar este motor de traducción automática con las herramientas de Okapi o con MTUOC-Translator ([https://github.com/aoliverg/MTUOC-translator](https://github.com/aoliverg/MTUOC-translator)). Descargad la aplicación y en la primera pestaña poned los datos de acceso:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-Translator-MMT1.PNG)

Y en la pestaña Test poned una oración de prueba y haced clic en el botón Translate.

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-Translator-MMT2.PNG)


### G2.1. Entrenamiento de un sistema estadístico


Podemos entrenar un motor con alguno de los corpus de OpusMT. Para ello creamos un directorio donde poner nuestro corpus, por ejemplo "globalvoices". De OpusCorpus ([https://opus.nlpl.eu/](https://opus.nlpl.eu/)) descargamos por ejemplo el corpus Global Voices inglés-español. Podemos hacer directamente en terminal:

```wget https://object.pouta.csc.fi/OPUS-GlobalVoices/v2018q4/moses/en-es.txt.zip```

Ahora podremos descomprimirlo y dejar únicamente los archivos de corpus (los acabados en .es y .es). Una vez tenemos los corpus podremos iniciar el entrenamiento. Es importante destacar que no es necesario llevar a cabo ningún procesamiento del corpus, ya que ModernMT realizará automáticamente todos los pasos de preprocesamiento. Recordemos también que podemos poner más de un corpus y ModernMT los utilizará todos para entrenar y además calculará unos pesos que podrá ajustar si cuando traducimos un segmento proporcionamos también un contexto. Además, como  que ahora estamos estrenando un sistema estadístico, podemos poner también corpus monolingües adicionales de la lengua de llegada, que se utilizaran para el cálculo del modelo de lengua de llegada. Si no se pone ningún corpus monolingüe, utiliza las partes de la lengua de llegada de los corpus paralelos para calcular el modelo de lengua. 

Ahora podemos entrenar el sistema escribiendo (fijaos que ahora damos un nombre al motor entrenado mediante la opción -e):

```./mmt create en es globalvoices/ -e globalvoices-en-es```

Y aparecerán una serie de mensajes por pantalla mientras se lleva a cabo el entrenamiento:

```
=========== TRAINING STARTED ===========
ENGINE:  globalvoices-en-es
BILINGUAL CORPORA: 1 documents
MONOLINGUAL CORPORA: 0 documents
LANGS:   en > es
 
INFO: (1 of 6) Corpora cleaning...                                     DONE (in 46s)
INFO: (2 of 6) Corpora pre-processing...                               DONE (in 14s)
INFO: (3 of 6) Context Analyzer training...                            DONE (in 4s)
INFO: (4 of 6) Aligner training...                                     DONE (in 1m 30s)
INFO: (5 of 6) Translation Model training...                           DONE (in 2m 29s)
INFO: (6 of 6) Language Model training...                              DONE (in 2m 57s)

=========== TRAINING SUCCESS ===========

You can now start, stop or check the status of the server with command:
        ./mmt start|stop|status -e globalvoices-en-es
```

Ahora podemos poner en marcha el motor escribiendo:

```./mmt start -e globalvoices-en-es```

Y aparecerán los siguientes mensajes por pantalla:

```
Starting MMT engine 'globalvoices-en-es'... OK
Loading models... OK
The MMT engine 'globalvoices-en-es' is ready.
You can try the API with:
        curl " http://localhost:8045/translate?q=world&source=en&target=it&context=computer " | python -mjson.tool
```

ModernMT permite calcular automáticamente algunas métricas de evaluación (concretamente BLEU y Matecat Post-Editing Score) y compararlos con Google Translate. Desafortunadamente, la API que proporciona para traducir con GoogleTranslate el conjunto de evaluación ya no funciona). Para evaluar el motor se puede escribir:

```./mmt evaluate -e globalvoices-en-es```

Y aparecerán una serie de mensajes por pantalla:

```
============== EVALUATION ==============
Testing on 1773 lines:   
Preparing corpora...                                                   DONE (in 0s)
Translating with Google Translate...                                   DONE (in 0s)
Translating with MMT...                                                DONE (in 116s)
Calculating Matecat Post-Editing Score...                              DONE (in 4s)
Calculating BLEU Score...                                              DONE (in 0s)

=============== RESULTS ================
Matecat Post-Editing Score: 
MMT                 : 59.54 (Winner)
Google Translate    : Google Translate error (400): API key not valid. Please pass a valid API key.
BLEU Score: 
MMT                 : 36.15 (Winner)
Google Translate    : Google Translate error (400): API key not valid. Please pass a valid API key.
Translation Speed:
MMT                 : 0.33s per sentence (parallelism 5.0x)
Google Translate    : Google Translate error (400): API key not valid. Please pass a valid API key.
```

Como que por ahora estamos entrenando un sistema estadístico, podemos llevar a cabo el proceso de optimización haciendo:

``./mmt tune -e globalvoices-en-es```  

Y se iniciará el proceso:

```
============ TUNING STARTED ============
ENGINE:  globalvoices-en-es
CORPORA: /home/aoliverg/modernMT25/mmt/engines/globalvoices-en-es/data/dev (1 documents)
LANGS:   en > es
INFO: (1 of 4) Corpora tokenization...                                 DONE (in 0s)
INFO: (2 of 4) Merging corpus...                                       DONE (in 0s)
INFO: (3 of 4) Tuning...                                               DONE (in 21m 41s)
INFO: (4 of 4) Applying changes...                                     DONE (in 0s)

============ TUNING SUCCESS ============
  Final BLEU: 37.26
  You can try the API with: 
  curl " [http://localhost:8045/translate?q=hello+world&context=computer](http://localhost:8045/translate?q=hello%2Bworld&context=computer) " | python -mjson.tool 
```

Como podemos observar, el proceso de optimización (tuning) ha mejorado el BLEU del **36.15** al **37.26**.


### G2.2. Entrenamiento de un sistema neuronal

Con la versión 2.5 también es posible entrenar sistemas neuronales. Por defecto los sistemas que se entrenana son estadísiticos, pero si añadimos **-neural** a la instrucción se entrenará un sistema neuronal:

```./mmt create en es globalvoices/ -e globalvoices-en-es -neural```

Para entrenar sistemas neuronales es necesario disponer de un unidades GPU y una serie de librerías instaladas en el sistema.

## G3. ModernMT (últimas versiones)

Desde [https://github.com/modernmt/modernmt/releases](https://github.com/modernmt/modernmt/releases) podemos acceder a todas las versiones publicadas de ModernMT. En el momento de escribir estos materiales la última versión era la ModernMT v4.9.5. Si descargamos la última versión y tenemos todos los prerequisitos instalados, podremos entrenar un sistema haciendo:

```./mmt create en it examples/data/train --train-steps 10000```

En las versiones actuales solo es posible entrenar sistemas neuronales, por lo que tendremos que disponer de unidades GPU y tener todos los requisitos instalados para que el sistema detecte la GPU. Si el sistema no detecta una GPU aparecerá el mensaje:

```WARNING: No GPU for Neural engine trining, the process will take very long time to complete.```

En este caso, lo mejor es detener el entrenamiento y solucionar el problema de configuración.

4. ModernMT en Docker

Como hemos podido ver, la instalación de los prerequisitos de ModernMT (y lo mismo aplica a otros toolkits de traducción automática neuronal), pueden llegar a ser complicados y requerir un tiempo importante de instalación y ajuste de todas las dependencias. En este apartado vamos a introducir Docker, un sistema de gestión de contenedores que funcionan de manera similar a máquinas virtuales (no son exactamente máquinas virtuales pero el concepto es similar).

### G4.1. Instalación de Docker en Ubuntu

Pongo unos apuntes sobre la instalación de Docker a modo de documentación, ya que probablemente ya esté instalado en el servidor que estés utilizando.

La información se detalla en: [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)

Y los pasos son los siguientes:

```
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

Ahora ya tenemos Docker instalado en el sistema, pero vamos a tener que realizar unas configuraciones adicionales para que la GPU también esté disponible dentro de los contenedores de Docker. ([https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html))

```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) 
&& curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg 
&& curl -s -L [https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list](https://nvidia.github.io/libnvidia-container/%24distribution/libnvidia-container.list) | 
sed 's#deb [https://#deb](https:/#deb) [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] [https://#g](https:/#g) ' | 
sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update
sudo apt-get install -y nvidia-docker2
sudo systemctl restart docker
```
Ahora podemos ejecutar la siguiente instrucción para comprobar que tenemos la GPU disponible en Docker:

```sudo docker run --rm --gpus all nvidia/cuda:11.0.3-base-ubuntu20.04 nvidia-smi```

Que mostrará en patalla:

```
Tue May 24 09:35:55 2022
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 470.129.06   Driver Version: 470.129.06   CUDA Version: 11.4     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  NVIDIA GeForce ...  Off  | 00000000:01:00.0 Off |                  N/A |
| 27%   42C    P8    15W / 250W |     16MiB / 11016MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
+-----------------------------------------------------------------------------+
```

### G4.2. Obtención de la imagen de ModernMT

Para obtener una imagen de la última versión de ModernMT se tiene que hacer:

```sudo docker pull modernmt/master```

El sistema comprobará si ya tiene la última imagen. Si no la tiene, la descarga y si la tiene aparece un mensaje como el siguiente:

```
Using default tag: latest
latest: Pulling from modernmt/master
Digest: sha256:975abdee7ae87025ff2e7262b1182f704d86807f1e8300d28b3906772b229406
Status: Image is up to date for modernmt/master:latest
docker.io/modernmt/master:latest
```

### G4.3. Puesta en marcha de un contenedor con ModernMT

Ahora ya podemos poner en marcha un contenedor que pueda ejecutar ModernMT y que tenga acceso a la GPU escribiendo:

```sudo docker run -it --gpus all modernmt/master bash```

Que pone en marcha un terminal con este contenedor:

```root@dd7421e2726c:/opt/mmt#``` 

Aquí podremos ejectuar ModernMT. Pero  antes vamos a salir escribiendo 

```exit```

Y vamos a volver a entrar pero esta vez mapeando los puertos del ordenador con los del contenedor, de manera que podamos acceder a un servidor que ejecutemos en el contenedor:

```sudo docker run -it --gpus all -p 8045:8045 modernmt/master bash```

Ahora podemos poner en marcha un entrenamiento escribiendo:

```./mmt create en it examples/data/train/ --train-steps 10000```

Y se inicia el proceso de entrenamiento:

```
=========== TRAINING STARTED ===========
ENGINE:   default
LANGUAGE: en > it

(1/4) Cleaning corpora
    (1/6) Cleaning corpora...                                    DONE in 1s
    (2/6) De-duplicate corpora...                                DONE in 0s
    (3/6) Preprocess corpora...                                  DONE in 1s
    (4/6) Creating aligner filter...                             DONE in 1s
    (5/6) Scoring corpora...                                     DONE in 0s
    (6/6) Apply aligner-based filter...                          DONE in 0s
(1/4) Cleaning corpora DONE in 4s
(2/4) Creating engine
(2/4) Creating engine DONE in 0s
(3/4) Generating binary archives
    (1/4) Tokenize corpora...                                    DONE in 1s
    (2/4) Training BPE model...
```