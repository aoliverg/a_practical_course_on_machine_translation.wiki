[Traduït del castellà per Gemma Ruiz Panosa]

# B1. Introducció

## B1.1. Què és Moses?

[Moses](https://www.statmt.org/moses/) és un sistema de traducció automàtica estadística que proporciona totes les eines necessàries per poder entrenar sistemes i traduir textos amb els sistemes entrenats. De fet és un toolkit complet per a l'entrenament de sistemes de traducció automàtica estadística i el seu posterior ús per traduir documents.

Moses és un sistema amb una gran tradició i amb un projecte de desenvolupament encara actiu. Implementa moltíssimes tècniques i variants de traducció automàtica estadística i s'ha utilitzat i se segueix utilitzant àmpliament tant en investigació com en sistemes comercials. Moses es distribueix sota una llicència lliure molt permissiva, la [LGPL](https://www.gnu.org/licenses/lgpl-3.0.html), que permet utilitzar Moses tant en noves aplicacions lliures com propietàries. D'aquesta manera Moses s'ha convertit en la base de molts altres sistemes de traducció automàtica estadística.

En aquest capítol aprendrem a utilitzar Moses utilitzant models basats en frases (*phrase-based models*), que són els més senzills però alhora els més utilitzats. En la [documentació](https://www.statmt.org/moses/manual/manual.pdf) de Moses es pot trobar informació detallada de tots els models i tècniques que implementa Moses.

Tot i que la Traducció Automàtica Neuronal està desplaçant progressivament els sistemes estadístics, encara hi ha molts sistema estadístics basats en Moses operatius.


## B1.2. La traducció automàtica estadística

Per poder seguir aquest apartat cal tenir algunes nocions del que és la traducció automàtica estadística. Per seguir endavant convé llegir detingudament el capítol *5\. Phrase-Based Models* del llibre *Statistical Machine Translation* de Philipp Koehn\*. Està disponible electrònicament a la biblioteca de la UOC en el següent enllaç: [accés al llibre](https://discovery.biblioteca.uoc.edu/discovery/fulldisplay?docid=alma991000722723506712&context=L&vid=34CSUC_UOC:VU1&lang=ca&search_scope=MyInst_and_CI&adaptor=Local%20Search%20Engine). Alternativament podeu llegir la introducció a la traducció automàtica estadística disponible a la documentació de Moses d'aquest [enllaç](http://www.statmt.org/moses/?n=Moses.Background)

## B1.3. Quines eines bàsiques proporciona Moses?

Els dos components principals de Moses són els conjunts d'eines d'entrenament i el descodificador. També es distribueixen una gran quantitat d'eines addicionals i utilitats diverses. Les eines d'entrenament estan desenvolupades principalment el llenguatge Perl i algunes també en C++. Aquestes eines s'encarreguen de prendre les dades d'entrada (corpus paral·lels i monolingües) i crear amb ells el model de traducció. El descodificador és una única aplicació desenvolupada en C ++, que a partir d' un model de traducció i una oració d' entrada, s' encarrega de traduir aquesta oració a la llengua d' arribada.

### B1.3.a. Les eines d'entrenament:

Es poden dividir en preprocessament dels corpus, alineació a nivell de paraula per extreure la taula de traducció de frases, creació del model de llengua (de la llengua d'arribada) i eines per al tuning.

El preprocessament bàsic necessari inclou la testimonització i la conversió del text perquè les lletres en majúscules siguin únicament les corresponents a nom propis, eliminant les d'inici d'oració o la de les oracions amb estil títol, per exemple (a aquest procés se l'anomena truecasing). Moses proporciona totes les eines necessàries per realitzar aquest preprocessament, però en aquesta assignatura utilitzarem les eines equivalents que proporciona el projecte MTUOC.

Per crear la taula de traducció abans cal realitzar una alineació del corpus a nivell de paraula, la qual cosa s'aconsegueix amb eines externes, com pot ser [GIZA++](http://fjoch.com/GIZA++.html) .

El model de llengua (d'arribada) s'utilitza per assegurar que l'oració traduïda tingui una fluïdesa adequada. Moses utilitza eines externes per calcular el model de llengua.

Moses implementa diversos algoritmes de tuning. Mitjançant aquest procés els diversos models estadístics que utilitza el descodificador (el de llengua, el de traducció i el de reordenament, per exemple) reben diferents pesos per produir la millor traducció possible. Per a això es reserva una part del corpus d'entrenament que no ha estat utilitzat per entrenar el sistema. Les oracions de partida d'aquest fragment del corpus es tradueixen diverses vegades amb diferents pesos dels models fins a aconseguir que els resultats siguin el més semblant possibles a les traduccions reals.

### B1.3.b. El descodificador

El descodificador és l'element que s'encarrega de trobar l'oració traduïda amb la millor puntuació (d'acord amb els models utilitzats) corresponent a una oració d'entrada determinada. També pot oferir una sèrie d'opcions ordenades per puntuació i acompanyades amb la informació detallada per a cadascuna d'elles.

### B1.3.c. Eines addicionals

Entre les eines addicionals que es distribueixen amb Moses es pot destacar:

* El servidor Moses, que proporciona una interfície xml-rpc amb el descodificador.
* Traducció de webs: una sèrie de scripts que permeten utilitzar Moses per traduir pàgines web.
* Eines d'anàlisi: visualització de la sortida, eines d'avaluació, etc.

# B2\. Entrenament d'un sistema de traducció automàtica estadística Moses

En aquest apartat s'expliquen els passos bàsics d'entrenament d'un sistema Moses. Primer parlarem dels recursos necessaris, després presentarem els blocs bàsics de l'entrenament i cadascun dels passos dels processos. En aquest apartat l'explicació serà teòrica, però aquesta explicació es veurà complementada 

## B2.1. Recursos necessaris

Per calcular el model de llengua es necessita un corpus monolingüe. El model de llengua es calcula per a la llengua d'arribada, per la qual cosa el corpus monolingüe necessari haurà de ser de la llengua d'arribada.

Per calcular els models de traducció es necessita un corpus paral·lel alineat oració a oració.

El model de llengua es pot calcular amb la part del corpus paral·lel corresponent a la llengua d'arribada, per la qual cosa si disposem d'un corpus paral·lel ja podrem entrenar un sistema de traducció automàtica estadística.

## B2.2. Blocs bàsics del procés d'entrenament

* Preprocessament del corpus: testimonització, truecasing i neteja. La testimonització consisteix en la divisió de cada segment en unitats lèxiques o testimonis. El truecasing consisteix a posar les paraules en majúscules o minúscules segons li correspongui independentment de la seva posició. Per exemple en anglès o espanyol deixar en majúscules únicament els noms propis i no les primeres paraules de cada oració. La neteja consisteix a eliminar els segments massa llargs del corpus d'entrenament.
* Càlcul del model de llengua de la llengua d'arribada. Normalment, un cop calculat el model, es binaritza per agilitzar l'accés al model (durant l'entrenament del model de traducció s'accedeix al model de llengua).
* Càlcul del model de traducció. Addicionalment es pot binaritzar, fer pruning (és a dir, reduir la mida) i altres processos addicionals sobre el model de traducció. Durant el càlcul del model de traducció també es calcula el model de reordenament.
* Optimització o pruning: es calculen els paràmetres òptims del sistema.


# B3\. Part pràctica

## B3.1. Obtenció de Moses

A l'annex 5 s'expliquen tots els passos per a la descàrrega i compilació de Moses. Si és la primera vegada que utilitzes mossos NO cal que realitzis tot aquest procés. Pots descarregar Moses i les eines auxiliars necessàries ja compilades de [https://github.com/aoliverg/Moses](https://github.com/aoliverg/Moses). Des d'un terminal Linux pots escriure:

```git clone https://github.com/aoliverg/Moses```

Es descarregarà tot en un directori que s'anomena Moses. En els scripts d'entrenament haurem d'indicar on està aquest directori. Per defecte els scripts el busquen en l'arrel del sistema, per la qual cosa és aconsellable copiar aquest directori sencer i tots els seus subdirectoris a l'arrel del sistema, 

```sudo cp -r /Moses/* /```

Aquests components són tots els necessaris per entrenar sistemes estadístics amb Moses utilitzant els scripts i programes del projecte MTUOC

## B3.2. Scripts i programes del projecte MTUOC

El projecte MTUOC proporciona tot un seguit de programes i scripts auxiliars que són necessaris per executar diversos dels seus components. Tots aquests scripts i programes es poden obtenir de Github: [https://github.com/aoliverg/MTUOC](https://github.com/aoliverg/MTUOC). També pots obtenir-los en un terminal de Linux fent:

```git clone https://github.com/aoliverg/Moses```

Un cop fet això tindràs un directori anomenat MTUOC que conté tots els components auxiliars. És convenient tenir aquests programes accessibles de manera fàcil en el teu ordenador. Per defecte els programes del projecte MTUOC esperen trobar aquests scripts auxiliars en el subdirectori del directori arrel que s’anomena MTUOC (si prefereixes una altra ubicació pots triar-ne una altra però hauràs d'editar els arxius de configuració d'alguns programes). Per moure la carpeta MTUOC que has descarregat al directori arrel has de fer:

```sudo mv MTUOC /```

I et demanarà la contrasenya d'administrador (serà la teva si és que tens permisos d'administració).


## B3.3. Preprocessament del corpus paral·lel

Per entrenar Moses necessitarem un corpus paral·lel. A l'annex 3 aprenem a descarregar i preparar un corpus paral·lel. Pots utilitzar directament el corpus que has prepara't en realitzar l'activitat de l'Annex 3\. també pots descarregar el corpus paral·lel preparat i net del següent enllaç: [http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-LIMPIO-eng-spa.txt.gz](http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-LIMPIO-eng-spa.txt.gz). Pots obtenir-lo des del terminal fent:

```wget http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-LIMPIO-eng-spa.txt.gz```

Recorda descomprimir l'arxiu fent:

```gunzip GlobalVoices-NET-eng-spa.txt.gz```

Per preprocessar el corpus no utilitzarem les funcionalitats que proporciona Moses, si no els programes del projecte MTUOC. Utilitzarem el programa **MTUOC-corpus-preprocessing.py** que es configura mitjançant l'arxiu yaml **config-corpus-preprocessing.yaml**. Pots obtenir aquests arxius directament des del terminal fent:

```git clone https://github.com/aoliverg/Moses```

El preprocessament consta dels passos següents:

* Divisió del corpus d'entrenament en tres subconjunts: **train**: és el que s'utilitza per entrenar els models; **val**: s' utilitza per a l'optimització del sistema; **eval**: els segments d'aquest fragment es reserven per a l'avaluació del sistema.

* Entrenament del *truecaser*. Un *truecaser* és un programa que converteix totes les paraules (*testimonis*) d'un segment en la seva forma en majúscules i minúscules independentment de la posició de la paraula en l'oració. Per exemple, converteix el segment *La Primavera llegará pronto a Barcelona.* a * la primavera arribarà aviat a Barcelona.* És important tenir en compte que no totes les llengües tenen caràcters en majúscules i minúscules. En les llengües sense distinció de majúscules i minúscules (el xinès, per exemple), no té cap sentit entrenar i utilitzar un *truecaser*. El *truecaser* s'entrena utilitzant el corpus i, opcionalment, un diccionari de paraules amb totes les seves formes flexionades. S'entrena un \*truecaser" per a la llengua de partida i un altre independent per a la llengua d'arribada.
* Un cop entrenat el *truecaser* s' aplica al corpus d'entrenament i de validació.
* *Testiominització* del corpus d'entrenament i de validació. El procés de *testimonització* consisteix a dividir totes les unitats lèxiques, signes de puntuació i xifres amb espais. Per exemple, l'oració *Once a society is ready, it's people won't just sit back during a crisis.*, una vegada realitzat el *truecasing* i el *testimonitzat* quedaria: *once a society is ready, it 's people won 't just sit back during a crisis .*
* Reemplaçament de les expressions numèriques per un codi (per defecte @NUM@). Cal tenir en compte que el nombre d'expressions numèriques és infinit i el sistema no podria aprendre a traduir cadascuna d'elles. Per això es reemplaça per un codi i en el moment de la traducció es recupera l'expressió numèrica original.
* Reemplaçament dels correus electrònics per un codi (per defecte @EMAIL@).
* Reemplaçament de les URLs per un codi (per defecte @URL@).

Per a realitzar el preprocessament simplement haurem d'editar l'arxiu **config-corpus-preprocessing.yaml**. Els arxius yaml són arxius de text que es poden editar en qualsevol editor de textos. (si estàs en un servidor sense interfície gràfica, pots utilitzar *[nano](https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/)*). A continuació observem les línies que hem de canviar de l'arxiu de configuració:

```MTUOC: /MTUOC```

Aquesta línia l'has de canviar només si no has posat els scripts del projecte MTUOC en l'arrel del sistema. Si els tens en una altra ubicació, aneu en aquesta línia.

``` preprocess_type: smt #one of smt sentencepiece subwordnmt ```

S'ha d'indicar **smt** perquè faci el preprocessament adequat per entrenar sistemes estadístics.

```corpus: GlobalVoices-LIMPIO-eng-spa.txt```

En aquesta línia és molt important indicar el nom (i la ruta si no es troba en el mateix directori) del corpus que utilitzarem per entrenar.

```from_train_val: False``` És important posar a False aquesta opció. Si es posa a True espera trobar ja creats els subcorpus d'entrenament (train) i validació/optimització.

``` valsize: 1000 evalsize: 1000 ```

Aquestes línies les hem de canviar si volem indicar un nombre diferent de segments reservats per al corpus de validació i d'avaluació.

``` SLcode3: eng SLcode2: en TLcode3: spa TLcode2: es ```

Aquestes línies les hem de canviar si treballem amb llengües diferents de les indicades.

``` SL_DICT: /MTUOC/eng.dict TL_DICT: /MTUOC/spa.dict #state None or null.dict if not word form dictionary available for that languages ```

En aquestes línies podem indicar el diccionari de formes que podem utilitzar per entrenar el *truecaser*. Si no se'n vol cap, s'hi pot posar None o null.dict.

``` SL_TOKENIZER: MTUOC\_tokenizer\_eng TOKENIZE\_SL: True TL\_TOKENIZER: MTUOC\_tokenizer\_spa TOKENIZE\_TL: True ``` En aquestes línies indiquem els *testimonitzadors* per a la llengua de partida i la llengua d'arribada. Si el projecte MTUOC no disposa d'un testimonitzador específic per a alguna llengua, es pot indicar el testimonitzador genèric MTUOC\_tokenizer\_gen. A més hem de posar les opcions *TOKENIZE\_SL* i *TOKENIZE\_TL* a True.

Atès que per entrenar sistemes estadístics no és necessari proporcionar el corpus alineat a nivell de paraula, si pot desactivar aquesta opció editant les línies següents:

``` GUIDED_ALIGNMENT: False ... GUIDED\_ALIGNMENT\_VALID: False ```

Si ho prefereixes, pots descarregar l'arxiu de configuració des del [directori PartB-files](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partB-files) d'aquest repositori

Un cop modificat i guardat l' arxiu de configuració, es pot iniciar el preprocessament del corpus escrivint:

```python3 MTUOC-corpus-preprocessing.py```


Aquest procés pot ser quelcom lent si el corpus d'entrenament és molt gran. Un cop finalitzat l'entrenament, s'hauran generat els següents arxius (els codis de llengua poden ser diferents dels indicats si has treballat amb altres parells de llengües).

* tc.en: el model de *truecasing* per a la llengua de partida.
* tc.es: el model de *truecasing* per a la llengua d'arribada.
* train.smt.en: el corpus d'entrenament preprocessat corresponent a la llengua de partida.
* train.smt.es: el corpus d' entrenament preprocessat corresponent a la llengua d'arribada.
* val.smt.en: el corpus de validació/optimització preprocessat corresponent a la llengua de partida.
* val.smt.es: el corpus de validació/optimització preprocessat corresponent a la llengua d'arribada.
* eval.en: el corpus d'avaluació corresponent a la llengua de partida. Aquest corpus no està preprocessat.
* eval.en: el corpus d'avaluació corresponent a la llengua de partida. Aquest corpus no està preprocessat.

## B.3.4. Entrenament

El projecte MTUOC proporciona un script que facilita l'entrenament amb Moses: **Moses-full-training.sh**. Es pot obtenir directament des del terminal escrivint:

```wget https://raw.githubusercontent.com/aoliverg/MTUOC-training-scripts/main/Moses/Moses-full-training.sh```

Abans d'executar-lo convé editar-lo per modificar la informació que sigui necessària. Només haurem d'editar en alguns casos. Els arxius .sh són arxius de text que es poden editar en qualsevol editor de textos.

``` #MOSES BINARY AND TOOLS DIRECTORY MosesDIR="/Moses" ```

S' ha d'indicar el directori on hi ha els binaris de Moses i les eines auxiliars. Si s'ha posat en l'arrel del sistema, no caldrà modificar-lo.

``` #CORPORA trainPrefix="train.smt" valPrefix="val.smt" ```

El prefix del nom (el que ve abans del codi de llengua) dels corpus d'entrenament i validació. Si s'han mantingut els noms per defecte dels scripts de processament, no caldrà editar aquesta informació.

``` #LANGUAGES SL="en" TL="es" ```

Els codis de llengua de dues lletres de la llengua de partida i d'arribada.

``` #LANGUAGE MODEL ORDER LMORDER=5 ```


Un cop editat aquest script, hem de donar-li permisos d'execució:

```chmod +x Moses-full-training.sh```

i ja podem executar-lo.

```./Moses-full-training.sh```

Els processos d'entrenament de motors estadístics són lents i poden durar entre diverses hores fins a diversos dies. Assegurat d'executar-lo en un ordinador que pugui mantenir-se encès sense interrupció durant molt de temps.

Una vegada finalitzat l'entrenament, tindrem el resultat final en el directori \**binarised-model*. 

Anem a aquest directori:

```cd binarised-model```

I copiem el binari de Moses a aquest directori:

```cp /Moses/bin/moses .```

 Podem fer una primera prova del motor escrivint:

```./moses -f moses.ini```

Es carregaran els models i al final podrem introduir una oració (que haurà d'estar *truecased* i *testimonitzada*; i el sistema ens retornarà una traducció, que també estarà *truecased* i *testimonitzada*.

``` Defined parameters (per moses.ini or switch): config: moses.ini distortion-limit: 6 feature: UnknownWordPenalty WordPenalty PhrasePenalty PhraseDictionaryCompact name=TranslationModel0 num-features=4 path=phrase-table-bin.minphr input-factor=0 output-factor=0 LexicalReordering name=LexicalReordering0 num-features=6 type=wbe-msd-bidirectional-fe-allff input-factor=0 output-factor=0 path=reordering-table-bin Distortion KENLM name=LM0 factor=0 path=lm.blm.es order=5 input-factors: 0 mapping: 0 T 0 weight: LexicalReordering0= 0.0468484 0.054038 0.072787 0.290838 -0.00976793 0.0507182 Distortion0= 0.0482635 LM0= 0.0832925 WordPenalty0= -0.133909 PhrasePenalty0= 0.0653304 TranslationModel0= 0.0547651 0.0268725 0.0412223 0.0213476 UnknownWordPenalty0= 1 line=UnknownWordPenalty FeatureFunction: UnknownWordPenalty0 start: 0 end: 0 line=WordPenalty FeatureFunction: WordPenalty0 start: 1 end: 1 line=PhrasePenalty FeatureFunction: PhrasePenalty0 start: 2 end: 2 line=PhraseDictionaryCompact name=TranslationModel0 num-features=4 path=phrase-table-bin.minphr input-factor=0 output-factor=0 FeatureFunction: TranslationModel0 start: 3 end: 6 line=LexicalReordering name=LexicalReordering0 num-features=6 type=wbe-msd-bidirectional-fe-allff input-factor=0 output-factor=0 path=reordering-table-bin Initializing Lexical Reordering Feature.. FeatureFunction: LexicalReordering0 start: 7 end: 12 line=Distortion FeatureFunction: Distortion0 start: 13 end: 13 line=KENLM name=LM0 factor=0 path=lm.blm.es order=5 FeatureFunction: LM0 start: 14 end: 14 Loading UnknownWordPenalty0 Loading WordPenalty0 Loading PhrasePenalty0 Loading LexicalReordering0 Loading Distortion0 Loading LM0 Loading TranslationModel0 Created input-output object : \[0.535] seconds ```

Si per exemple posem l'oració \*this is a simple translation example ."

``` this is a simple translation example . Translating: this is a simple translation example . Line 0: Initialize search took 0.004 seconds total Line 0: Collecting options took 0.054 seconds at moses/Manager.cpp Line 141 Line 0: Search took 1.021 seconds este es un simple ejemplo de traducción . BEST TRANSLATION: este es un simple ejemplo de traducción . \[1111111] \[total=-2.755] core=(0.000,-8.000,5.000,-1.657,-3.420,-6.120,-5.844,-0.262,-0.192,-3.006,-0.070,-2.108,-1.776,-4.000,-36.838) Line 0: Decision rule took 0.000 seconds total Line 0: Additional reporting took 0.000 seconds total Line 0: Translation took 1.080 seconds total ```

Evidentment, no volem anar traduint oració a oració escrivint-les a mà al terminal, si no volem integrar el nostre traductor en alguna aplicació que pugui enviar-li oracions (tal com són, sense *truecase* ni *testimonització*) i que el sistema retorni la traducció tal com ha de ser. Veurem com aconseguir això amb el servidor MTUOC en el següent apartat.

Si no has pogut entrenar el motor estadístic, però vols provar-ho i seguir amb les explicacions, pots descarregar els models binaritzats amb el binari de Moses d'aquest enllaç: [http://lpg.uoc.edu/MT-course/binarised-model-CCMatrix-5M-eng-spa.zip](http://lpg.uoc.edu/MT-course/binarised-model-CCMatrix-5M-eng-spa.zip)

# B4\. El servidor MTUOC

Si t'has fixat, en l'apartat anterior, que si posem en marxa un motor Moses directament, hem d'introduir cadascuna de les oracions una a una i a més han d'estar preprocessades, és a dir, *testimonitzades* i *truecased*. Afortunadament, Moses pot funcionar també en mode servidor, és a dir, posar-se en marxa i esperar que un altre programa li vagi passant peticions en un protocol determinat. En aquest cas, també haurem de fer que l'aplicació que avisi al servidor li passi les oracions preprocessades.

El projecte MTUOC proporciona un servidor, el MTUOC-server, que és capaç de connectar-se amb diversos servidors de traducció (Moses, en aquest cas) i comunicar-se amb altres aplicacions en molts protocols, a més de realitzar les operacions de preprocessament. En el capítol *Part F. Integració de traducció automàtica en entorns de traducció professional* s'ofereix una explicació molt detallada de com crear, configurar i utilitzar el servidor MTUOC. En aquest moment, descarrega algun d'aquests tres servidors MTUOC que utilitzen Moses:

* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-5M-eng-spa.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-5M-eng-spa.zip)
* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-MultiUN-5M-eng-spa.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-MultiUN-5M-eng-spa.zip)
* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-1M-eng-cat.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-1M-eng-cat.zip)
* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-00-generic-eng-cat.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-00-generic-eng-cat.zip)

Un cop descarregat, posa'l en marxa com s'explica a l'apartat [F2\. Instal·lació i posada en marxa del servidor MTUOC](https://github.com/aoliverg/a_practical_course_on_machine_translation/wiki/F2.-Instalaci%C3%B3n-y-puesta-en-marcha-de-MTUOC) i prova el motor de traducció seguint les instruccions de l'apartat [F3\. Traducció amb MTUOC-Translator](https://github.com/aoliverg/a_practical_course_on_machine_translation/wiki/F3.-Traducci%C3%B3n-con-MTUOC-Translator).
