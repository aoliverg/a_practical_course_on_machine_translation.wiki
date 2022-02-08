# Prerequisites

MTUOC-eval is developed in Python 3 and it's distributed as Python code and as Windows executable. The program can be downloaded from Github using the following link: [https://github.com/aoliverg/MTUOC-eval](https://github.com/aoliverg/MTUOC-eval].To run the Python version you need to have a Python 3 interpreter in your system. If you use Linux or Mac, you probably have the interpreted installed. The interpreter can be freely downloaded from [https://www.python.org/downloads/](https://www.python.org/downloads/). Install a version 3 suitable for your operating system. If you use Windows you can directly use the Windows executable versions of the programs. The windows version can be downloaded from: [http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip](http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip).

The Python version need the following prerequisites:

```
XlsxWriter
nltk
jieba
numpy
PyYAML
```

You can install the prerequisites with the following command:

```
pip install XlsxWriter nltk jieba numpy PyYAML
```

or

```
sudo pip3 XlsxWriter nltk jieba numpy PyYAML
```

You can also use de provided requirements.txt file:

```
sudo pip3 install -r requirements.txt
```

To calculate the TER metric, MTUOC-eval uses [tercom](https://github.com/jhclark/tercom) so you need to have the JRE (Java runtime environment) installed on your system. If you don't want to calculate this metric or you experience problems installing the JRE, you can deactivate the calculation of TER editing the configuration file, as explained below.

# Running MTUOC-eval

MTUOC-eval is distributed in two versions:

* Command line version (MTUOC-eval-lite.py)
* Graphical user interface version (MTUOC-eval.py). This is the one provided in the Windows executable version.

## Configuration of MTUOC-eval

Several parameters of the tool can be configured editing the config.yaml file. This file can be edited in any text editor. The default parameters can be useful in most situations, so it's not compulsory to configure the tool. The config.yaml file contains the following information:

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

## Running the graphical user interface version

To start the GUI version double-click on the MTUOC-eval.py (MTUOC-eval.exe if you're using the Windows executable version) from the file browser. The programs can also be started from the terminal. Once started, the following user interface is shown:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval.PNG)

We need to perform the following actions:

* Select the reference translations using the **Select References** button.
* Select the machine translated segments using the button **Select Hypothesis** button.
* Select the tokenizer for the target language using the **T.L. Tokenizer** list.
* Tick the check box **Detailed results" if you want to perform detailed calculation on each segment. This will create a MS Excel and a tabbed text file with the detailed results. Please, keep in mind that calculating the metrics separately for each segment is a slow process.
* Use the **Select Detailed** button to select the name of the file containing the detailed results. Both Excel and text file will hold the same name with different extensions.
* Use the **Select Source** button to select the file containing the source language segments if you want to include them in the detailed file.
* Press the button **Calculate** to start the calculation of the metrics.

After the calculation (when the Calculate button is released), go to the tab **Results**:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-results.PNG)

The results can be copied to the clipboard using the button **Copy to clipboard**.

If the detailed check box is selected, an Excel file with two tabs is created. In the **All tab** the global values are shown:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-excel.all.PNG)

And in the **Detailed tab** the source segment (if a source file is selected, otherwise this column is empty), the reference, the machine translated segment, the differences between the reference and the machine translated segment and the figures for the metrics are presented:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-excel.detailed.PNG)

A text file is also created. The text file contains all the information of the detailed tab of the Excel file separated by tabulators:

```
IDENT.	Source.	Reference	Hyphotesis	DIFF.	BLEU	NIST	WER	TER	EditDistance
1	The Observatory is the only institution of its kind in the Latin American region, and Colombia has even been invited to turn it into a regional observatory.	El OAG es el único de estas características en la región e incluso se ha invitado a Colombia a convertirlo en un Observatorio regional.	The Observatory is the only institution of its kind in the Latin American region, and Colombia has even been invited to turn it into a regional observatory.	El OA̶G̶b̲s̲e̲r̲v̲a̲t̲o̲r̲i̲o̲ es e̶la̲ único̶a̲ ̲i̲n̲s̲t̲i̲t̲u̲c̲i̲ó̲n̲ de e̶su̲t̶a̶s̶ c̶a̶r̶a̶c̶t̶e̶r̶í̶s̶tip̲o̲c̶a̶s̶ en la región d̲e A̲m̲é̲r̲i̲c̲a̲ ̲L̲a̲t̲ina̲,̲ ̲y̲c̶l̶u̶s̶o̶ se ha invitado a Colombia a convertirlo en un O̶o̲bservatorio regional.	0.3593	2.887	0.48	41.38	0.44
```

## Running the command line version

To run and get the help of the command line version you should write in the terminal:

```
python3 MTUOC-eval-lite.py -h
```

The help of the program is shown:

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

If we don't indicate any measure, all of them will be calculated:

```
python3 MTUOC-eval.py --refs eval.es --hyp eval.en-Marian.es --tokenizer MTUOC_tokenizer_spa.py
BLEU:      0.4181
NIST:      8.381
WER:       0.4393
%EdDist:   36.98
TER:       0.4134
```

If we want to get only BLEU and TER we can write:

```
python3 MTUOC-eval.py --refs eval.es --hyp eval.en-Marian.es --tokenizer MTUOC_tokenizer_spa.py --BLEU --WER
BLEU:      0.4181
WER:       0.4393
```

If we indicate an output file with --outfile option, an Excel and text file will be created as in the version with GUI. If we want to include the source segments we should indicate the source file with the --source option.
 
# Practical part

Downlpad MTUOC-eval, either from its repository ([https://github.com/aoliverg/MTUOC-eval](https://github.com/aoliverg/MTUOC-eval)) or the executable version for Windows from [http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip](http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip).

In the files from this repository, in the folder PartD-files, you can find several evaluation sets to evaluate Apertium fore the following language pairs: [eng-cat](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/eng-cat), [eng-spa](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/eng-spa), [fra-cat](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/fra-cat), [fra-spa](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/fra-spa) y [spa-cat](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/spa-cat). Each directory contains three files (if we take as example the directory eng-cat):

* eval.en: The segments in the source language, English in this example.
* eval.ca: The segments in the target language, Catalan in this example. This file should be used as reference.
* eval.en-Apertium.ca: The segments in the source language automatically translated using Apertium to the target language. This file should be used as hyphotesis. 

Evaluate at least two language pairs using MTUOC-eval and the provided evaluation sets.