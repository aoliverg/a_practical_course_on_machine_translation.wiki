# Introducción

Para entrenar sistemas estadísticos y neuronales es imprescindible disponer de corpus paralelos de una calidad y tamaños suficientes (NOTA: es posible entrenar sistemas de traducción automática con corpus monolingües con técnicas de traducción automática no supervisada). En este anexo se explica de dónde obtener y cómo hacer el preprocesamiento básico. Estos pasos de obtención y preprocesamiento serán comunes tanto a para entrenar sistemas estadísticos como para entrenar sistemas neuronales.

En un anexo posterior se explican algunas técnicas para la creación de corpus paralelos a partir de documentos y de páginas web.

# Obtención de corpus paralelos

Existen diversas páginas web que nos permiten descargar corpus paralelos listos para ser utilizados. De entre todas estas páginas web destaca indiscutiblemente una: [OPus Corpus](https://opus.nlpl.eu/) ([Tiedemann, 2012](http://www.lrec-conf.org/proceedings/lrec2012/pdf/463_Paper.pdf)). Esta página recopila centenares de corpus paralelos para una gran variedad de lenguas. Para encontrar corpus paralelos es recomendable el buscador que te permite indicar una lengua de partida y una de llegada y te muestra una tabla con los corpus paralelos disponibles:

![](https://github.com/aoliverg/imageswiki/blob/main/OpusCorpus.PNG)

Desde esta tabla podemos observar el tamaño del corpus y descargar los archivos en diversos formatos. Para el entrenamiento de sistemas de traducción automática nos va a interesar el formato Moses: un archivo de texto para cada lengua, con un segmento en cada línia y alineados entre ellos. Existe ubna correspondencia línea a línea entre el archivo correspondiente a la lengua de partida y el correspondiente a la lengua de llegada.

Para probar los algoritmos de preprocesamiento y el posterior entrenamiento de sistemas es aconsejable empezar con un corpus no demasiado grande. Os propongo que utilicéis el corpus GlobalVoices para el par de lenguas que más os interese. En este ejemplo utilizaré el inglés - español. Recordad que lo tenéis que descargar en formato Moses. El inglés-español lo puedes desargar directamente de este [enlace](https://object.pouta.csc.fi/OPUS-GlobalVoices/v2018q4/moses/en-es.txt.zip).

# Preprocesamiento

En este apartado vamos a explicar cómo realizar los pasos de preprocesamiento que son comunes tanto para sistemas estadístico como para sistemas neuronales.

## Preprocesamiento básico

Una vez descargado el corpus lo tenemos que descomprimir, ya que se bajará en un archivo zip. Para ello, en Terminal, vamos al directorio donde tenemos el archivo y escribimos:

```unzip en-es.txt.zip```

Atención: si tu sistema Linux no tiene instalado unzip y esta instrucción de da un error, puedes instalarlo mediante la siguiente instrucción:

```sudo apt-get install unzip```

Una vez descomprimidos los archivos te aparecen varios, entre ellos (los nombres pueden variar según el par de lenguas o corpus que hayas escogido=:

* GlobalVoices.en-es.en: la parte inglesa del corpus
* GlobalVoices.en-es.es: la parte española del corpus

Podemos contar el número de segmentos del corpus haciendo:

```
wc -l GlobalVoices.en-es.??
  380619 GlobalVoices.en-es.en
  380619 GlobalVoices.en-es.es
  761238 total
```

Como era de esperar, los dos archivos tienen el mismo número de líneas, ya que son paralelos.

Ahora nos interesa convertir este corpus en formato Moses en un corpus en formato de texto tabulado (con paste unimos cada una de las líneas de cada archivo con un tabulador). A la vez que lo hacemos, eliminaremos los repetidos (con sort | uniq) y ordenaremos aleatoriamente el corpus (con shuf):


```paste GlobalVoices.en-es.en GlobalVoices.en-es.es | sort | uniq | shuf > GlobalVoices-eng-spa.txt```

Si tu sistema no tiene shuf instalado, escribe:

```apt-get install coreutils```

Ahora podemos contar el número de líneas del archivo resultante:

```
wc -l GlobalVoices-eng-spa.txt
355143 GlobalVoices-eng-spa.txt
```

Como podemos ver, el número de segmentos es menor ya que habían segmentos repetidos.

Con este archivo ya podríamos empezar los pasos de entrenamiento del sistema de traducción automática. No obstante, es aconsejable hacer una limpieza del corpus, tal y como se explica en el siguiente apartado:

## Limpieza del corpus

Una vez tenemos el corpus paralelo en formato texto separado por tabluladores, es interesante realizar un proceso de limpieza antes de empezar los pasos de entrenamiento. Los corpus paralelos pueden presentar diversos problemas: 

* Presencia de caracteres representados por su entidad html/xml. Por ejemplo, nos podemos encontrar con algunos &quot; o &aacute; junto con algunos casos del caracter correspondiente en el corpus.
* Segmentos vacíos en alguna de las lenguas.
* Segmentos en lenguas diferentes de las requeridas.
* Segmentos con un percentage alto de expresiones numéricas.
* Segmentos con etiquetas XML. Normalmente se entrenan los sistemas con corpus donde se han eliminado estas etiquetas.

El proyecto MTUOC proporciona el programa [MTUOC-clean-parallel-corpus.py](https://raw.githubusercontent.com/aoliverg/MTUOC/master/MTUOC-clean-parallel-corpus/MTUOC-clean-parallel-corpus.py). 

Puedes obtener el programa desde tu Terminal de Linux haciendo:

```wget https://raw.githubusercontent.com/aoliverg/MTUOC/master/MTUOC-clean-parallel-corpus/MTUOC-clean-parallel-corpus.py```

Es posible que en tu sistemas tengas que instalar alguno de los prerequisitos:

```
sudo pip3 install beautifulsoup4
sudo pip3 install langid
```

Podemos ejecutar el programa con -h o --help para obtener las opciones:
```
python3 MTUOC-clean-parallel-corpus.py -h
usage: MTUOC-clean-parallel-corpus.py [-h] -i INPUTFILE -o OUTPUTFILE [-a] [--norm_apos] [--remove_tags]
                                      [--unescape_html] [--remove_empty] [--remove_short REMOVE_SHORT]
                                      [--remove_equal] [--remove_NUMPC REMOVE_NUMPC] [--escapeforMoses]
                                      [--stringFromFile STRINGFROMFILE] [--regexFromFile REGEXFROMFILE]
                                      [--vSL VSL] [--vTL VTL] [--vSetLanguages VSETLANGUAGES]
                                      [--vTNOTL VTNOTL] [--noUPPER] [--verbose]

MTUOC program for cleaning tab separated parallel corpora.

optional arguments:
  -h, --help            show this help message and exit
  -i INPUTFILE, --in INPUTFILE
                        The input file.
  -o OUTPUTFILE, --out OUTPUTFILE
                        The output file.
  -a, --all             Performs default cleaning actions.
  --norm_apos           Normalize apostrophes.
  --remove_tags         Removes html/XML tags.
  --unescape_html       Unescapes html entities.
  --remove_empty        Removes segments with empty SL or TL segments.
  --remove_short REMOVE_SHORT
                        Removes segments with less than the given number of characters.
  --remove_equal        Removes segments with equal SL or TL segments.
  --remove_NUMPC REMOVE_NUMPC
                        Removes segments with a percent of numbers higher than the given.
  --escapeforMoses      Replaces [ ] and | with entities.
  --stringFromFile STRINGFROMFILE
                        Removes segments containing strings from the given file (one string per line).
  --regexFromFile REGEXFROMFILE
                        Removes segments matching regular expressions from the given file (one regular
                        expression per line).
  --vSL VSL             Verify language of source language segments.
  --vTL VTL             Verify language of target language segments.
  --vSetLanguages VSETLANGUAGES
                        Set the possible languages (separated by ",". For example: en,es,fr,ru,ar,zh.)
  --vTNOTL VTNOTL       Verify target language not being a given one (to avoid having SL in TL, for
                        example).
  --noUPPER             Deletes the segment if it is uppercased (either source or target segment).
  --verbose             If set, shows the actions on standard output.
```

La opción -a o --all activa las opciones más comunes: normalización de apóstrofes, eliminación de etiquetas XML, substitución de las entidades html por su carácter correspondiente, eliminación de los segmentos vacíos, eliminación de los segmentos con más del 60% de cifras, eliminación de los segmentos con menos de 10 caracteres, eliminación de los segmentos que tengan el texto de la lengua de partida y de la lengua de llegada iguales, preparar los segmentos para entrenar con Moses (substitución de | [ ] < > por sus entidades html correspondientes, eliminación de los segmentos que estén en mayúsculas.

Las opciones habituales para limpiar un corpus paralelo inglés-español podrían ser:

`python3 MTUOC-clean-parallel-corpus.py -a --vSL en --vTL es --vSetLanguages en,es -i GlobalVoices-eng-spa.txt -o GlobalVoices-LIMPIO-eng-spa.txt`

## Archivos de esta sección

Puedes descargar los archivos preprocesados de esta sección de los siguientes enlaces:

* [GlobalVoices-eng-spa.txt.gz](http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-eng-spa.txt.gz)
* [GlobalVoices-LIMPIO-eng-spa.txt.gz](http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-LIMPIO-eng-spa.txt.gz)

Nota: Los archivos están comprimidos con gzip. Para descomprimirlos, escribe:

```
gunzip GlobalVoices-eng-spa.txt.gz
gunzip GlobalVoices-LIMPIO-eng-spa.txt.gz
```