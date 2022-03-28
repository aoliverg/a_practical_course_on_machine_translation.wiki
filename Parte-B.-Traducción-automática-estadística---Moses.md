# B1. Introducción

## B1.1. ¿Qué es Moses?

[Moses](https://www.statmt.org/moses/) es un sistema de traducción automática estadística que proporciona todas las herramientas necesarias para poder entrenar sistemas y traducir textos con los sistemas entrenados. De hecho es un toolkit completo para el entrenamiento de sistemas de traducción automática estadística y su posterior uso para traducir documentos.

Moses es un sistema con una gran tradición y con un proyecto de desarrollo todavía activo. Implementa muchísimas técnicas y variantes de traducción automática estadística y se ha utilizado y se sigue utilizando ampliamente tanto en investigación como en sistemas comerciales. Moses se distribuye bajo una licencia libre muy permisiva, la [LGPL](https://www.gnu.org/licenses/lgpl-3.0.html), que permite utilizar Moses tanto en nuevas aplicaciones libres como propietarias. De esta manera Moses se ha convertido en la base de muchos otros sistemas de traducción automática estadística.

En este capítulo aprenderemos a utilizar Moses utilizando modelos basados en frases (*phrase-based models*), que son los más sencillos pero a la vez los más utilizados. En la [documentación](https://www.statmt.org/moses/manual/manual.pdf) de Moses se puede encontrar información detallada de todos los modelos y técnicas que implementa Moses.

Aunque la Traducción Automática Neuronal está desplazando progresivamente a los sistemas estadísticos, todavía hay muchos sistema estadísticos basados en Moses operativos.


## B1.2. La traducción automática estadística

Para poder seguir este apartado hay que tener algunas nociones de lo que es la traducción automática estadística. Para seguir adelante conviene leer detenidamente el capítulo *5. Phrase-Based Models* del libro *Statistical Machine Translation* de Philipp Koehn*. Está disponible electrónicamente en la biblioteca de la UOC en el siguiente enlace: [acceso al libro](https://discovery.biblioteca.uoc.edu/discovery/fulldisplay?docid=alma991000722723506712&context=L&vid=34CSUC_UOC:VU1&lang=ca&search_scope=MyInst_and_CI&adaptor=Local%20Search%20Engine). Alternativamente podéis leer la introducción a la traducción automática estadística disponible en la documentación de Moses de este [enlace](http://www.statmt.org/moses/?n=Moses.Background)

## B1.3. ¿Qué herramientas básicas proporciona Moses?

Los dos componentes principales de Moses son los conjuntos de herramientas de entrenamiento y el decodificador. También se distribuyen una gran cantidad de herramientas adicionales y utilidades diversas. Las herramientas de entrenamiento están desarrolladas principalmente el lenguaje Perl y algunas también en C++. Estas herramientas se encargan de tomar los datos de entrada (corpus paralelos y monolingües) y crear con ellos el modelo de traducción. El decodificador es una única aplicación desarrollada en C++, que a partir de un modelo de traducción y una oración de entrada, se encarga de traducir esta oración a la lengua de llegada.

### B1.3.a. Las herramientas de entrenamiento:

Se pueden dividir en preprocesamiento de los corpus, alineación a nivel de palabra para extraer la tabla de traducción de frases, creación del modelo de lengua (de la lengua de llegada) y herramientas para el tuning.

El preprocesamiento básico necesario incluye la tokenización y la conversión del texto para que las letras en mayúsculas sean únicamente las correpondientes a nombre propios, eliminando las de inicio de oración o la de las oraciones con estilo título, por ejemplo (a este proceso se le denomina truecasing). Moses proporciona todas las herramientas necesarias para realizar este preprocesamiento, pero en esta asignatura utilizaremos las herramientas equivalentes que proporciona el proyecto MTUOC.

Para crear la tabla de traducción antes hay que realizar una alineación del corpus a nivel de palabra, lo que se consigue con herramientas externas, como puede ser [GIZA++](http://fjoch.com/GIZA++.html) .

El modelo de lengua (de llegada) se utiliza para asegurar que la oración traducida tenga una fluidez adecuada. Moses utiliza herramientas externas para calcular el modelo de lengua.

Moses implementa diversos algoritmos de tuning. Mediante este proceso los diversos modelos estadísticos que utiliza el decodificador (el de lengua, el de traducción y el de reordenamiento, por ejemplo) reciben diferentes pesos para producir la mejor traducción posible. Para ello se reserva una parte del corpus de entrenamiento que no ha sido utilizado para entrenar el sistema. Las oraciones de partida de este fragmento del corpus se traducen diversas veces con diferentes pesos de los modelos hasta conseguir que los resultados sean lo más parecido posibles a las traducciones reales.

### B1.3.b. El decodificador

El decodificador es el elemento que se encarga de encontrar la oración traducida con la mejor puntuación (de acuerdo con los modelos utilizados) correspondiente a una oración de entrada determinada. También puede ofrecer una serie de opciones ordenadas por puntuación y acompañadas con la información detallada para cada una de ellas.

### B1.3.c. Herramientas adicionales

Entre las herramientas adicionales que se distribuyen con Moses se puede destacar:

* El servidor Moses, que proporciona una intefaz xml-rpc con el decodificador.
* Traducción de webs: una serie de scripts que permiten utilizar moses para traducir páginas web.
* Herramientas de análisis: visualización de la salida, herramientas de evaluación, etc.

# B2. Entrenamiento de un sistema de traducción automática estadística Moses

En este apartado se explican los pasos básicos de entrenamiento de un sistema Moses. Primero hablaremos de los recursos necesarios, después presentaremos los bloques básicos del entrenamiento y cada uno de los pasos de los procesos. En este apartado la explicación será teórica, pero esta explicación se verá complementada 

## B2.1. Recursos necesarios

Para calcular el modelo de lengua se necesita un corpus monolingüe. El modelo de lengua se calcula para la lengua de llegada, por lo que el corpus monolingüe necesario tendrá que ser de la lengua de llegada.

Para calcular los modelos de traducción se necesita un corpus paralelo alineado oración a oración.

El modelo de lengua se puede calcular con la parte del corpus paralelo correspondiente a la lengua de llegada, por lo que si disponemos de un corpus paralelo ya podremos entrenar un sistema de traducción automática estadística.

## B2.2. Bloques básicos del proceso de entrenamiento

* Preprocesamiento del corpus: tokenización, truecasing y limpieza. La tokenización consiste en la división de cada segmento en unidades léxicas o tokens. El truecasing consiste en poner las palabras en mayúsculas o minúsculas según le corresponda independientemente de su posición. Por ejemplo en inglés o español dejar en mayúsculas únicamente los nombres propios y no las primeras palabras de cada oración. La limpieza consiste en eliminar los segmentos demasiado largos del corpus de entrenamiento.
* Cálculo del modelo de lengua de la lengua de llegada. Normalmente, una vez calculado el modelo, se binariza para agilizar el acceso al modelo (durante el entrenamiento del modelo de traducción se accede al modelo de lengua).
* Cálculo del modelo de traducción. Adicionalmente se puede binarizar, hacer pruning (es decir, reducir el tamaño) y otros procesos adicionales sobre el modelo de traducción. Durante el cálculo del modelo de traducción también se calcula el modelo de reordenamiento.
* Optimización o pruning: se calculan los parámetros óptimos del sistema.


# B3. Parte práctica

## B3.1. Obtención de Moses

En el anexo 5 se explican todos los pasos para la descarga y compilación de Moses. Si es la primera vez que utilizas moses NO es necesario que realices todo este proceso. Puedes descargar Moses y las herramientas auxiliares necesarias ya compiladas de [https://github.com/aoliverg/Moses](https://github.com/aoliverg/Moses). Desde un terminal Linux puedes escribir:

```git clone https://github.com/aoliverg/Moses```

Se descargará todo en un directorio que se llama Moses. En los scripts de entrenamiento tendremos que indicar dónde está este directorio. Por defecto los scripts lo buscan en la raíz del sistema, por lo que es aconsejable copiar este directorio entero y todos sus subdirectorios a la raíz del sistea, 

```sudo cp -r /Moses/* /```

Estos componentes son todos los necesarios para entrenar sistemas estadísticos con Moses utilizando los scripts y programas del proyecto MTUOC

## B3.2. Scripts y programas del proyecto MTUOC

El proyecto MTUOC proporciona toda una serie de programas y scripts auxiliares que son necesarios para ejecutar diversos de sus componentes. Todos estos scripts y programas se pueden obtener de Github: [https://github.com/aoliverg/MTUOC](https://github.com/aoliverg/MTUOC). También puedes obtenerlos en un terminal de Linux haciendo:

```git clone https://github.com/aoliverg/MTUOC```

Una vez hecho esto tendrás un directorio llamado MTUOC que contiene todos los componentes auxiliares. Es conveniente tener estos programas accesibles de manera fácil en tu ordendador. Por defecto los programas del proyecto MTUOC esperan encontrar estos scripts auxiliares en el un subdirectorio del directorio raíz que se llame MTUOC (si prefieres otra ubicación puedes escoger otra pero tendrás que editar los archivos de configuración de algunos programas). Para mover la carpeta MTUOC que has descargado al directorio raíz tienes que hacer:

```sudo mv MTUOC /```

Y te pedirá la contraseña de administrador (será la tuya si es que tienes permisos de administración).


## B3.3. Preprocesamiento del corpus paralelo

Para entrenar Moses necesitaremos un corpus paralelo. En el anexo 3 aprendimos a descargar y preparar un corpus paralelo. Puedes utilizar directamente el corpus que preparaste al realizar la actividad del Anexo 3. también puedes descargar el corpus paralelo preparado y limpio del siguiente enlace: [http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-LIMPIO-eng-spa.txt.gz](http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-LIMPIO-eng-spa.txt.gz). Puedes obtenerlo desde el terminal haciendo:

```wget http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-LIMPIO-eng-spa.txt.gz```

Recuerda descomprimir el archivo haciendo:

```gunzip GlobalVoices-LIMPIO-eng-spa.txt.gz```

Para preprocesar el corpus no utilizaremos las funcionalidades que proporciona Moses, si no los programas del proyecto MTUOC. Utilizaremos el programa **MTUOC-corpus-preprocessing.py** que se configura mediante el archivo yaml **config-corpus-preprocessing.yaml**. Puedes obtener estos achivos directamente desde el terminal haciendo:

```git clone https://github.com/aoliverg/MTUOC-corpus-preprocessing.git```

El preprocesamiento consta de los siguientes pasos:

* División del corpus de entrenamiento en tres subconjuntos: **train**: es el que se utiliza para entrenar los modelos; **val**: se utiliza para la optimización del sistema; **eval**: los segmentos de este fragmento se reservan para la evaluación del sistema.

* Entrenamiento del *truecaser*. Un *truecaser* es un programa que convierte todas las palabras (*tokens*) de un  segmento en su forma en mayúsculas y minúsculas independientement de la posición de la palabra en la oración. Por ejemplo convierte el segmento *La Primavera llegará pronto a Barcelona.* en *la primavera llegará pronto a Barcelona.* Es importante tener en cuenta que no todas las lenguas tienen caracteres en mayúsculas y minúsculas. En las lenguas sin distinción de mayúsculas y minúsculas (el chino, por ejemplo), ni tiene ningún sentido entrenar y utilizar un *truecaser*. El *truecaser* se entrena utilizando el corpus y, opcionalmente, un diccionario de palabras con todas sus formas flexionadas. Se entrena un *truecaser" para la lengua de partida y otro independiente para la lengua de llegada.
* Una vez entrenado el *truecaser* se aplica al corpus de entrenamiento y de validación.
* *Tokenización* del corpus de entrenamiento y de validación. El proceso de *tokenización* consiste en dividir todas las unidades léxicas, signos de puntuación y cifras con espacios. Por ejemplo, la oración *Once a society is ready, it's people won't just sit back during a crisis.*, una vez realizado el *truecasing* y el *tokenizado* quedaría: *once a society is ready, it 's people won 't just sit back during a crisis .*
* Reemplazo de las expresiones numéricas por un código (por defecto @NUM@). Hay que tener en cuenta que el número de expresiones numéricas es infinito y el sistema no podría aprender a traducir cada una de ellas. Por esto se reemplaza por un código y en el momento de la traducción se recupera la expresión numérica original.
* Reemplazo de los emails por un código (por defecto @EMAIL@).
* Reemplazo de las URLs por un código (por defecto @URL@).

Para realizar el preprocesamiento simplemente tendremos que editar el archivo **config-corpus-preprocessing.yaml**. Los archivos yaml son archivos de texto que se pueden editar en cualquier editor de textos. (si estás en un servidor sin interfaz gráfica, puedes utilizar *[nano](https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/)*). A continuación observamos las líneas que tenemos que cambiar del archivo de configuración:

```MTUOC: /MTUOC```

Esta línia la tienes que cambiar solo si no has puesto los scripts del proyecto MTUOC en la raíz del sistema. Si los tienes en otra ubicación, indícala en esta línea.

```
preprocess_type: smt
#one of smt sentencepiece subwordnmt
```

Se tiene que indicar **smt** para que haga el preprocesamiento adecuado para entrenar sistemas estadísticos.

```corpus: GlobalVoices-LIMPIO-eng-spa.txt```

En esta línea es muy importante indicar el nombre (y la ruta si no se encuentra en el mismo directorio) del corpus que utilizaremos para entrenar.

```from_train_val: False```
Es importante poner a False esta opción. Si se pone en True espera encontrar ya creados los subcorpus de entrenamiento (train) y validación/optimización.

```
valsize: 1000
evalsize: 1000
```

Estas líneas las tenemos que cambiar si queremos indicar un número diferente de segmentos reservados para el corpus de validació y de evaluación.

```
SLcode3: eng
SLcode2: en
TLcode3: spa
TLcode2: es
```

Estas líneas las tenemos que cambiar si trabajamos con lenguas diferentes de las indicadas.

```
SL_DICT: /MTUOC/eng.dict
TL_DICT: /MTUOC/spa.dict
#state None or null.dict if not word form dictionary available for that languages
```

En estas líneas podemos indicar el diccionario de formas que podemos utilizar para entrenar el *truecaser*. Si no se quiere ninguno, se puede poner None o null.dict.

```
SL_TOKENIZER: MTUOC_tokenizer_eng
TOKENIZE_SL: True
TL_TOKENIZER: MTUOC_tokenizer_spa
TOKENIZE_TL: True
```
En estas líneas indicamos los *tokenizadores* para la lengua de partida y la lengua de llegada. Si el proyecto MTUOC no dispone d eun tokenizador específico para alguna lengua, se puede indicar el tokenizador genérico MTUOC_tokenizer_gen. Además tenemos que poner las opciones *TOKENIZE_SL* y *TOKENIZE_TL* en True.

Dado que para entrenar sistemas estadísticos no es necesario proporcionar el corpus alineado a nivel de palabra, si puede desactivar esta opción editando las siguientes líneas:

```
GUIDED_ALIGNMENT: False
...
GUIDED_ALIGNMENT_VALID: False
```

Si lo prefieres, puedes descargar el archivo de configuración desde el [directorio PartB-files](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partB-files) de este repositorio

Una vez modificado y guardado el archivo de configuración, se puede iniciar el preprocesamiento del corpus escribiendo:

```python3 MTUOC-corpus-preprocessing.py```


Este proceso puede ser algo lento si el corpus de entrenamiento es muy grande. Una vez finalizado el entrenamiento, se habrán generador los siguientes archivos (los códigos de lengua pueden ser diferentes de los indicados si has trabajado con otros pares de lenguas).

* tc.en: el modelo de *truecasing* para la lengua de partida.
* tc.es: el modelo de *truecasing* para la lengua de llegada.
* train.smt.en: el corpus de entrenamiento preprocesado correspondiente a la lengua de partida.
* train.smt.es: el corpus de entrenamiento preprocesado correspondiente a la lengua de llegada.
* val.smt.en: el corpus de validación/optimización preprocesado correspondiente a la lengua de partida.
* val.smt.es: el corpus de validación/optimización preprocesado correspondiente a la lengua de llegada.
* eval.en: el corpus de evaluación correspondiente a la lengua de partida. Este corpus no está preprocesado.
* eval.es: el corpus de evaluación correspondiente a la lengua de llegada. Este corpus no está preprocesado.

## B.3.4. Entrenamiento

El proyecto MTUOC proporciona un script que facilita el entrenamiento con Moses: **Moses-full-training.sh**. Se puede obtener directamente desde el terminal escribiendo:

```wget https://raw.githubusercontent.com/aoliverg/MTUOC-training-scripts/main/Moses/Moses-full-training.sh```

Antes de ejecutarlo conviene editarlo para modificar la información que sea necesaria. Sólo tendremos que editar en algunos casos. Los archivos .sh son archivos de texto que se pueden editar en cualquier editor de textos.

```
#MOSES BINARY AND TOOLS DIRECTORY
MosesDIR="/Moses"
```

Se tiene que indicar el directorio donde están los binarios de Moses y las herramientas auxiliares. Si se ha puesto en la raíz del sistema, no será necesario modificarlo.

```
#CORPORA
trainPrefix="train.smt"
valPrefix="val.smt"
```

El prefijo del nombre (lo que viene antes del código de lengua) de los corpus de entrenamiento y validación. Si se han mantenido los nombres por defecto de los scripts de procesamiento, no será necesario editar esta información.

```
#LANGUAGES
SL="en"
TL="es"
```

Los códigos de lengua de dos letras de la lengua de partida y de llegada.

```
#LANGUAGE MODEL ORDER
LMORDER=5
```


Una vez editado este script, tenemos que darle permisos de ejecución:

```chmod +x Moses-full-training.sh```

y ya podemos ejecutarlo.

```./Moses-full-training.sh```

Los procesos de entrenamiento de motores estadísticos son lentos y pueden durar entre diversas horas hasta diversos días. Asegúrate de ejecutarlo en un ordenador que pueda mantenerse encendido sin interrupción durante mucho tiempo.

Una vez finalizado el entrenamiento, tendremos el resultado final en el directorio **binarised-model*. 

Si vamos a este directorio

```cd binarised-model```

Y copiamos el binario de moses a este directorio:

```cp /Moses/bin/moses .```

Podemos hacer una primera prueba del motor escribiendo:

```./moses -f moses.ini```

Se cargarán los modelos y al final podremos introducir una oración (que tendrá que estar *truecased* y *tokenizada*; y el sistema nos devolverá una traducción, que también estará *truecased* y *tokenizada*.

```
Defined parameters (per moses.ini or switch):
        config: moses.ini
        distortion-limit: 6
        feature: UnknownWordPenalty WordPenalty PhrasePenalty PhraseDictionaryCompact name=TranslationModel0 num-features=4 path=phrase-table-bin.minphr input-factor=0 output-factor=0 LexicalReordering name=LexicalReordering0 num-features=6 type=wbe-msd-bidirectional-fe-allff input-factor=0 output-factor=0 path=reordering-table-bin Distortion KENLM name=LM0 factor=0 path=lm.blm.es order=5
        input-factors: 0
        mapping: 0 T 0
        weight: LexicalReordering0= 0.0468484 0.054038 0.072787 0.290838 -0.00976793 0.0507182 Distortion0= 0.0482635 LM0= 0.0832925 WordPenalty0= -0.133909 PhrasePenalty0= 0.0653304 TranslationModel0= 0.0547651 0.0268725 0.0412223 0.0213476 UnknownWordPenalty0= 1
line=UnknownWordPenalty
FeatureFunction: UnknownWordPenalty0 start: 0 end: 0
line=WordPenalty
FeatureFunction: WordPenalty0 start: 1 end: 1
line=PhrasePenalty
FeatureFunction: PhrasePenalty0 start: 2 end: 2
line=PhraseDictionaryCompact name=TranslationModel0 num-features=4 path=phrase-table-bin.minphr input-factor=0 output-factor=0
FeatureFunction: TranslationModel0 start: 3 end: 6
line=LexicalReordering name=LexicalReordering0 num-features=6 type=wbe-msd-bidirectional-fe-allff input-factor=0 output-factor=0 path=reordering-table-bin
Initializing Lexical Reordering Feature..
FeatureFunction: LexicalReordering0 start: 7 end: 12
line=Distortion
FeatureFunction: Distortion0 start: 13 end: 13
line=KENLM name=LM0 factor=0 path=lm.blm.es order=5
FeatureFunction: LM0 start: 14 end: 14
Loading UnknownWordPenalty0
Loading WordPenalty0
Loading PhrasePenalty0
Loading LexicalReordering0
Loading Distortion0
Loading LM0
Loading TranslationModel0
Created input-output object : [0.535] seconds
```

Si por ejemplo ponemos la oración *this is a simple translation example ."

```
this is a simple translation example .
Translating: this is a simple translation example .
Line 0: Initialize search took 0.004 seconds total
Line 0: Collecting options took 0.054 seconds at moses/Manager.cpp Line 141
Line 0: Search took 1.021 seconds
este es un simple ejemplo de traducción .
BEST TRANSLATION: este es un simple ejemplo de traducción . [1111111]  [total=-2.755] core=(0.000,-8.000,5.000,-1.657,-3.420,-6.120,-5.844,-0.262,-0.192,-3.006,-0.070,-2.108,-1.776,-4.000,-36.838)
Line 0: Decision rule took 0.000 seconds total
Line 0: Additional reporting took 0.000 seconds total
Line 0: Translation took 1.080 seconds total
```

Evidentemente, no querremos ir traduciendo oración a oración escribiéndolas a mano en el terminal, si no que querremos integrar nuestro traductor en alguna aplicación que pueda enviarle oraciones (tal como son, sin *truecase* ni *tokenización*) y que el sistema retorne la traducción tal y como tiene que ser. Veremos cómo sonseguir esto con el servidor MTUOC en el siguiente apartado.

Si no has podido entrenar el motor estadístico, pero quieres probarlo y seguir con las explicaciones, puedes descargar los modelos binarizados con el binario de moses de este enlace: [http://lpg.uoc.edu/MT-course/binarised-model-CCMatrix-5M-eng-spa.zip](http://lpg.uoc.edu/MT-course/binarised-model-CCMatrix-5M-eng-spa.zip)

# B4. El servidor MTUOC

Si te has fijado, en el apartado anterior, que si ponemos en marcha un motor Moses directamente, tenemos que introducir cada una de las oraciones una a una y además tienen que estar preprocesadas, es decir, *tokenizadas* y *truecased*. Afortunadamente, Moses puede funcionar también en modo servidor, es decir, ponerse en marcha y esperar que otro programa le vaya pasando peticiones en un protocolo determinado. En este caso, también tendremos que hacer que la aplicación que llame al servidor le pase las oraciones preprocesadas.

El proyecto MTUOC proporciona un servidor, el MTUOC-server, que es capaz de conectarse con diversos servidores de traducción (Moses, en este caso) y comunicarse con otras aplicaciones en muchos protocolos, además de realizar las operaciones de preprocesamiento. En el capítulo *Parte F. Integración de traducción automática en entornos de traducción profesional* se ofrece una explicación muy detallada de cómo crear, configurar y utilizar el servidor MTUOC. En este momento, descarga alguno de estos tres servidores MTUOC que utilizan Moses:

* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-5M-eng-spa.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-5M-eng-spa.zip)
* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-MultiUN-5M-eng-spa.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-MultiUN-5M-eng-spa.zip)
* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-1M-eng-cat.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-1M-eng-cat.zip)
* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-00-generic-eng-cat.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-00-generic-eng-cat.zip)

Una vez descargado, ponlo en marcha como se explica en el apartado [F2. Instalación y puesta en marcha del servidor MTUOC](https://github.com/aoliverg/a_practical_course_on_machine_translation/wiki/F2.-Instalaci%C3%B3n-y-puesta-en-marcha-de-MTUOC) y prueba el motor de traducción siguiendo las instrucciones del apartado [F3. Traducción con MTUOC-Translator](https://github.com/aoliverg/a_practical_course_on_machine_translation/wiki/F3.-Traducci%C3%B3n-con-MTUOC-Translator).





