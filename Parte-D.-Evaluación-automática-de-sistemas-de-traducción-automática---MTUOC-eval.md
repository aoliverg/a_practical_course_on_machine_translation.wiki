# Prerequisitos

MTUOC-eval está desarrollado en Python 3 y se distribuye tanto como código Python como en versión ejecutable para Windows. El programa se puede obtener de Github en el siguiente enlace: [https://github.com/aoliverg/MTUOC-eval](https://github.com/aoliverg/MTUOC-eval). Para ejecutar la versión Pyhton es necesario tener el intérprete de Python 3 en el ordenador. Si utilizas Linux o Mac, probablemente ya tengas el intérprete instalado. El intéprete se puede obtener gratuitamente de [https://www.python.org/downloads/](https://www.python.org/downloads/). Instala una versión 3 adecuada para tu sistema operativo. Si utilizas Windows puedes utilizar directamente la versión ejecutable para Windows del programa de evaluación. La versión para Windows se puede descargar de: [http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip](http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip).

La versión Python necesita los siguientes prerequisitos:

```
XlsxWriter
nltk
jieba
numpy
PyYAML
```

Puedes instalar los prerequisitos utilizando la siguiente instrucción:

```
pip install XlsxWriter nltk jieba numpy PyYAML
```

o

```
sudo pip3 XlsxWriter nltk jieba numpy PyYAML
```

También puedes utilizar el archivo requirements.txt que se distribuye con el código:

```
sudo pip3 install -r requirements.txt
```

Para calcular la métrica TER, MTUOC-eval utiliza [tercom](https://github.com/jhclark/tercom) por lo que es necesario tener instalado el JRE (Java runtime environment) instalado en tu sistema. Si no deseas utilizar esta métrica o bien no puedes instalar el JRE en el sistema, puedes desactivar el cálculo de esta métrica editando el archivo de configuracion, como se explica un poco más adelante.

# Ejecutar MTUOC-eval

MTUOC-eval se distribuye en dos versiones:

* Versión el línea de comandos (MTUOC-eval-lite.py)
* Versión con interfaz gráfica de ususario (MTUOC-eval.py). Esta versión se distribuye también como ejecutable para Windows.

## Configuración de MTUOC-eval

Se pueden configurar diversos parámetros de la herramienta editando el archivo config.yaml. Este archivo se puede editar en cualquier editor de textos. Los parámetros por defecto pueden ser adecuados en la mayoría de las situaciones, de manera que no suele ser necesario configurar la herramienta. El archivo config.yaml contiene la siguiente información:

```
#For terminal and GUI versions:
Measure:
  bleu: True
  nist: True
  wer: True
  ed: True
  ter: True
#one of True, False
Round:
  rbleu: 4
  rnist: 3
  rwer: 4
  red: 2
  rter: 4
#reference selection measure
#one of bleu, nist, wer, ed, ter
#For GUI version:
Filepath:
  path_in: .
Tokenizers:
  list: ["MTUOC_tokenizer_arg", "MTUOC_tokenizer_ast", "MTUOC_tokenizer_cat", "MTUOC_tokenizer_deu", "MTUOC_tokenizer_eng", "MTUOC_tokenizer_fra", "MTUOC_tokenizer_gal", "MTUOC_tokenizer_gen", "MTUOC_tokenizer_ita", "MTUOC_tokenizer_por", "MTUOC_tokenizer_rus", "MTUOC_tokenizer_spa", "MTUOC_tokenizer_zho_jieba", "MTUOC_tokenizer_zho_pseudo"]
  default: MTUOC_tokenizer_gen
```

## Ejecución de la versión con interfaz gráfica de usuario

Para poner en marcha la versión con interfaz gráfica se puede hacer doble clic en MTUOC-eval.py (o MTUOC-eval.exe si utilizas la versión ejecutable para Windows) en el explorador de archivos. Los programas también se pueden poner en marcha desde el terminal. Una vez puesta en marcha, se aparece la siguiente interfaz de usuario: 

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval.PNG)

Se tienen que realizar las siguientes acciones:

* Seleccionar las traducciones de referencia utilizando el botón **Select References**.
* Seleccionar los segmentos traducidos automáticamente utilizando el botón **Select Hypothesis**.
* Seleccionar el tokenizador para la lengua de llegada seleccionándolo de la lista deslegable **T.L. Tokenizer**. Si no aparece en la lista un tokenizador para la lengua de llegada, se puede utilizar el tokenizador genérico (MTUOC_tokenizer_gen).
* Marcar la casilla **Detailed results" si se quieren realizar los cálculos detallados para cada segmento. Si se marca esta casilla se creará un archivo MS Excel y un archivo de texto tabulado con los resultados detallados. Ten en cuenta que el cálculo de todas las métricas para cada segmento es un proceso lento. 
* Utiliza el botón **Select Detailed** para seleccionar el nombre del archivo que contendrá los resultados detallados. El archivo Excel y de texto tabulado tendrán el mismo nombre pero con extensiones diferentes.
* Utiliza el botón **Select Source** para seleccionar el archivo que contiene los segmentos en la lengua de partida si quieres incluir estos segmentos en el archivo detallado.
* Pulsa el botón **Calculate** para iniciar el cálculo de las métricas.

Una vez finaliza el cálculo (cuando se libera el botón Calculate), ves a la pestaña **Results**:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-results.PNG)

Los resultados se pueden copiar al portapapeles utilizando el botón **Copy to clipboard**.

Si la casilla de selección **Detailed Results** está marcada, se creará un archivo Excel con dos pestañas. En la pestaña **All** se muestran los valores globales:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-excel.all.PNG)

En la pestaña **Detailed** se muestra el segmento en la lengua de partida (si se ha seleccionado el archivo correspondiente a la lengua de partida, si no se ha seleccionado, la columna aparecerá vacía), la referencia, el segmento traducido automáticamente, las diferencias entre la referencia y el segmento traducido automáticamente y los valores de las diferentes métricas:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-excel.detailed.PNG)

También se genera un archivo de texto. El archivo de texto contiene toda la información de la pestaña Detailed separada por tabuladores:

```
IDENT.	Source.	Reference	Hyphotesis	DIFF.	BLEU	NIST	WER	TER	EditDistance
1	The Observatory is the only institution of its kind in the Latin American region, and Colombia has even been invited to turn it into a regional observatory.	El OAG es el único de estas características en la región e incluso se ha invitado a Colombia a convertirlo en un Observatorio regional.	The Observatory is the only institution of its kind in the Latin American region, and Colombia has even been invited to turn it into a regional observatory.	El OA̶G̶b̲s̲e̲r̲v̲a̲t̲o̲r̲i̲o̲ es e̶la̲ único̶a̲ ̲i̲n̲s̲t̲i̲t̲u̲c̲i̲ó̲n̲ de e̶su̲t̶a̶s̶ c̶a̶r̶a̶c̶t̶e̶r̶í̶s̶tip̲o̲c̶a̶s̶ en la región d̲e A̲m̲é̲r̲i̲c̲a̲ ̲L̲a̲t̲ina̲,̲ ̲y̲c̶l̶u̶s̶o̶ se ha invitado a Colombia a convertirlo en un O̶o̲bservatorio regional.	0.3593	2.887	0.48	41.38	0.44
```

## Ejecución de la versión en línea de comandos

Para ejecutar y obtener la ayuda de la versión para línea de comandos se tiene que escribir la siguiente instrucción en el terminal:

```
python3 MTUOC-eval-lite.py -h
```

Se muestra la ayuda del programa:

```
usage: MTUOC-eval-lite.py [-h] --tokenizer TOKENIZER --refs REFS --hyp HYP [--BLEU] [--NIST] [--WER] [--ED]
                          [--TER] [--outfile OUTFILE] [--source SOURCE]

MTUOC script for automatic machine translation evaluation. Available measures: BLEU, NIST, WER

optional arguments:
  -h, --help            show this help message and exit
  --tokenizer TOKENIZER
                        The tokenizer to be used.
  --refs REFS           The file with the reference segments. Multiple references per segment can be used.
                        They should be separated by a tabulator
  --hyp HYP             The target language.
  --BLEU                Calculate BLEU.
  --NIST                Calculate NIST.
  --WER                 Calculate WER.
  --ED                  Calculate Edit Distant percent.
  --TER                 Calculate TER (using termcom).
  --outfile OUTFILE     The Excel and tabbed text file with the segment values.
  --source SOURCE       The file with the source segments (only needed to create the output file).
```

Si no se especifica ninguna métrica concreta, se mostrarán los resultados de todas ellas:

```
python3 MTUOC-eval.py --refs eval.es --hyp eval.en-Marian.es --tokenizer MTUOC_tokenizer_spa.py
BLEU:      0.4181
NIST:      8.381
WER:       0.4393
%EdDist:   36.98
TER:       0.4134
```

Si queremos obtener únicamente los valores de BLEU y TER podemos escribir:

```
python3 MTUOC-eval.py --refs eval.es --hyp eval.en-Marian.es --tokenizer MTUOC_tokenizer_spa.py --BLEU --WER
BLEU:      0.4181
WER:       0.4393
```

Si indicamos una archivo de salida con la opción --outfile, se crean un archivo Excel y uno de texto con la misma información que en la versión con la interfaz grafica. Si queremos incluir los segmentos en la lengua de partida lo podemos indicar con la opción --source.

# Parte práctica

Descarga MTUOC-eval o bien de su repositorio ([https://github.com/aoliverg/MTUOC-eval](https://github.com/aoliverg/MTUOC-eval)) o bien la versión ejecutable para Windows de [http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip](http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip).

En los archivos de este repositorio, en el directorio PartD-files, tienes disponibles conjuntos de evaluación para evaluar Apertium para los siguientes pares de lenguas: [eng-cat](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/eng-cat), [eng-spa](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/eng-spa), [fra-cat](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/fra-cat), [fra-spa](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/fra-spa) y [spa-cat](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/spa-cat). Cada directorio contiene tres archivos (si tomamos como ejemplo el directorio eng-cat):

* eval.en: Los segmentos en la lengua de partida, inglés en este caso.
* eval.ca: Los segmentos en la lengua de llegada, catalán en este caso. Este archivo es el que se tiene que utilizar como referencia.
* eval.en-Apertium.ca: Los segmentos en la lengua de partida traducidos automáticamente con Apertium a la lengua de llegada. Este archivo es el que se tiene que utilizar como hipótesis.

Evalúa al menos dos pares de lenguas utilizando MTUOC-eval y los conjuntos de evaluación proporcionados.
