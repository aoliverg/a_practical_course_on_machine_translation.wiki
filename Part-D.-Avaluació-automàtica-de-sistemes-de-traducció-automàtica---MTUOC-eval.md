[traduït per Gemma Ruiz Panosa]

# Prerequisits

MTUOC-eval està desenvolupat en Python 3 i es distribueix tant com a codi Python com en versió executable per a Windows. El programa es pot obtenir de Github en el següent enllaç: [https://github.com/aoliverg/MTUOC-eval](https://github.com/aoliverg/MTUOC-eval). Per executar la versió Pyhton cal tenir l'intèrpret de Python 3 a l'ordinador. Si utilitzes Linux o Mac, probablement ja tinguis l'intèrpret instal·lat. L'intèrpret es pot obtenir gratuïtament de [https://www.python.org/downloads/](https://www.python.org/downloads/). Instal·la una versió 3 adequada pel teu sistema operatiu. Si utilitzes Windows pots utilitzar directament la versió executable per a Windows del programa d'avaluació. La versió per a Windows es pot descarregar de: [http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip](http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip).

La versió Python necessita els següents prerequisits:

``` XlsxWriter nltk jieba numpy PyYAML ```

Pots instal·lar els prerequisits utilitzant la següent instrucció:

``` pip install XlsxWriter nltk jieba numpy PyYAML ```

o

``` sudo pip3 XlsxWriter nltk jieba numpy PyYAML ```

També pots utilitzar l'arxiu requirements.txt que es distribueix amb el codi:

``` sudo pip3 install -r requirements.txt ```

Per calcular la mètrica TER, MTUOC-eval utilitza [tercom](https://github.com/jhclark/tercom) pel que cal tenir instal·lat el JRE (Java runtime environment) instal·lat en el teu sistema. Si no vols utilitzar aquesta mètrica o bé no pots instal·lar el JRE al sistema, pots desactivar el càlcul d'aquesta mètrica editant l'arxiu de configuració, com s'explica una mica més endavant.

# Executar MTUOC-eval

MTUOC-eval es distribueix en dues versions:

* Versió en línia de comandes (MTUOC-eval-lite.py)
* Versió amb interfície gràfica d'usuari (MTUOC-eval.py). Aquesta versió es distribueix també com a executable per a Windows.

## Configuració de MTUOC-eval

Es poden configurar diversos paràmetres de l'eina editant l'arxiu config.yaml. Aquest arxiu es pot editar en qualsevol editor de textos. Els paràmetres per defecte poden ser adequats en la majoria de les situacions, de manera que no sol ser necessari configurar l'eina. L'arxiu config.yaml conté la informació següent:

``` #For terminal and GUI versions: Measure: bleu: True nist: True wer: True ed: True ter: True #one of True, False Round: rbleu: 4 rnist: 3 rwer: 4 red: 2 rter: 4 #reference selection measure #one of bleu, nist, wer, ed, ter #For GUI version: Filepath: path\_in: . Tokenizers: list: \["MTUOC\_tokenizer\_arg", "MTUOC\_tokenizer\_ast", "MTUOC\_tokenizer\_cat", "MTUOC\_tokenizer\_deu", "MTUOC\_tokenizer\_eng", "MTUOC\_tokenizer\_fra", "MTUOC\_tokenizer\_gal", "MTUOC\_tokenizer\_gen", "MTUOC\_tokenizer\_ita", "MTUOC\_tokenizer\_por", "MTUOC\_tokenizer\_rus",  "MTUOC\_tokenizer\_spa", "MTUOC\_tokenizer\_zho\_jieba", "MTUOC\_tokenizer\_zho\_pseudo"] default: MTUOC\_tokenizer\_gen ```

## Execució de la versió amb interfície gràfica d'usuari

Per posar en marxa la versió amb interfície gràfica es pot fer doble clic a MTUOC-eval.py (o MTUOC-eval.exe si utilitzes la versió executable per a Windows) a l'explorador d'arxius. Els programes també es poden posar en marxa des del terminal. Un cop posada en marxa, apareix la següent interfície d'usuari: 

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval.PNG)

S'han de realitzar les accions següents:

* Seleccionar les traduccions de referència utilitzant el botó **Select References**.
* Seleccionar els segments traduïts automàticament utilitzant el botó **Select Hypothesis**.
* Seleccionar el tokenitzador per a la llengua d'arribada seleccionant-lo de la llista desplegable **T.L. Tokenizer**. Si no apareix a la llista un tokenitzador per a la llengua d'arribada, es pot utilitzar el tokenitzador genèric (MTUOC\_tokenizer\_gen).
* Marcar la casella \*\*Detailed results" si es volen realitzar els càlculs detallats per a cada segment. Si es marca aquesta casella es crearà un arxiu MS Excel i un arxiu de text tabulat amb els resultats detallats. Tingues en compte que el càlcul de totes les mètriques per a cada segment és un procés lent. 
* Utilitza el botó **Select Detailed** per seleccionar el nom de l'arxiu que contindrà els resultats detallats. L'arxiu Excel i de text tabulat tindran el mateix nom però amb extensions diferents.
* Utilitza el botó **Select Source** per seleccionar l'arxiu que conté els segments en la llengua de partida si vols incloure aquests segments a l'arxiu detallat.
* Polsa el botó **Calculate** per iniciar el càlcul de les mètriques.

Un cop finalitza el càlcul (quan s'allibera el botó Calculate), ves a la pestanya **Results**:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-results.PNG)

Els resultats es poden copiar al porta-retalls utilitzant el botó **Copy to clipboard**.

Si la casella de selecció **Detailed Results** està marcada, es crearà un arxiu Excel amb dues pestanyes. A la pestanya **All** es mostren els valors globals:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-excel.all.PNG)

A la pestanya **Detailed** es mostra el segment en la llengua de partida (si s'ha seleccionat l'arxiu corresponent a la llengua de partida, si no s'ha seleccionat, la columna apareixerà buida), la referència, el segment traduït automàticament, les diferències entre la referència i el segment traduït automàticament i els valors de les diferents mètriques:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-excel.detailed.PNG)

També es genera un arxiu de text. L'arxiu de text conté tota la informació de la pestanya Detailed separada per tabuladors:

``` IDENT. Source. Reference Hyphotesis DIFF. BLEU NIST WER TER EditDistance 1 The Observatory is the only institution of its kind in the Latin American region, and Colombia has even been invited to turn it into a regional observatory. El OAG es el único de estas características en la región e incluso se ha invitado a Colombia a convertirlo en un Observatorio regional. The Observatory is the only institution of its kind in the Latin American region, and Colombia has even been invited to turn it into a regional observatory. El OA̶G̶b̲s̲e̲r̲v̲a̲t̲o̲r̲i̲o̲ es e̶la̲ único̶a̲ ̲i̲n̲s̲t̲i̲t̲u̲c̲i̲ó̲n̲ de e̶su̲t̶a̶s̶ c̶a̶r̶a̶c̶t̶e̶r̶í̶s̶tip̲o̲c̶a̶s̶ en la región d̲e A̲m̲é̲r̲i̲c̲a̲ ̲L̲a̲t̲ina̲,̲ ̲y̲c̶l̶u̶s̶o̶ se ha invitado a Colombia a convertirlo en un O̶o̲bservatorio regional. 0.3593 2.887 0.48 41.38 0.44 ```

## Execució de la versió en línia de comandaments

Per executar i obtenir l'ajut de la versió per a línia de comandaments s'ha d'escriure la següent instrucció al terminal:

``` python3 MTUOC-eval-lite.py -h ```

Es mostra l'ajut del programa:

''' usage: MTUOC-eval-lite.py \[-h] --tokenizer TOKENIZER --refs REFS --hyp HYP \[--BLEU] \[--NIST] \[--WER] \[--ED] \[--TER] \[--outfile OUTFILE] \[--source SOURCE]

MTUOC script for automatic machine translation evaluation. Available measures: BLEU, NIST, WER

optional arguments: -h, --help show this help message and exit --tokenizer TOKENIZER The tokenizer to be used. --refs REFS The file with the reference segments. Multiple references per segment can be used. They should be separated by a tabulator --hyp HYP The target language. --BLEU Calculate BLEU. --NIST Calculate NIST. --WER Calculate WER. --ED Calculate Edit Distant percent. --TER Calculate TER (using termcom). --outfile OUTFILE The Excel and tabbed text file with the segment values. --source SOURCE The file with the source segments (only needed to create the output file). \`\`\`

Si no s'especifica cap mètrica concreta, es mostraran els resultats de totes elles:

``` python3 MTUOC-eval.py --refs eval.es --hyp eval.en-Marian.es --tokenizer MTUOC_tokenizer_spa.py BLEU: 0.4181 NIST: 8.381 WER: 0.4393 %EdDist: 36.98 TER: 0.4134 ```

Si volem obtenir únicament els valors de BLEU i TER podem escriure:

``` python3 MTUOC-eval.py --refs eval.es --hyp eval.en-Marian.es --tokenizer MTUOC_tokenizer_spa.py BLEU: 0.4181 WER: 0.4393 ```

Si indiquem un arxiu de sortida amb l'opció --outfile, es creen un arxiu Excel i un de text amb la mateixa informació que en la versió amb la interfície gràfica. Si volem incloure els segments en la llengua de partida ho podem indicar amb l'opció --source.

# Part pràctica

Descarrega MTUOC-eval o bé del seu repositori ([https://github.com/aoliverg/MTUOC-eval](https://github.com/aoliverg/MTUOC-eval)) o bé la versió executable per a Windows de [http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip](http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip).

Als arxius d'aquest repositori, al directori PartD-files, tens disponibles conjunts d'avaluació per avaluar Apertium per als següents parells de llengües: [eng-cat](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/eng-cat), [eng-spa](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/eng-spa), [fra-cat](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/fra-cat), [fra-spa](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/fra-spa) i [spa-cat](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partD-files/spa-cat). Cada directori conté tres arxius (si prenem com a exemple el directori eng-cat):

* eval.en: Els segments en la llengua de partida, anglès en aquest cas.
* eval.ca: Els segments en la llengua d'arribada, català en aquest cas. Aquest arxiu és el que s'ha d'utilitzar com a referència.
* eval.en-Apertium.ca: Els segments en la llengua de partida traduïts automàticament amb Apertium a la llengua d'arribada. Aquest arxiu és el que s'ha d'utilitzar com a referència.

Avalua almenys dos parells de llengües utilitzant MTUOC-eval i els conjunts d'avaluació proporcionats.
