[translated from Spanish by Gemma Ruiz Panosa]

# B1. Introduction

## B1.1. What is Moses?

[Moses](https://www.statmt.org/moses/) is a statistical machine translation system that provides all the necessary tools for training systems and translating texts with trained systems. In fact, it is a complete toolkit for training statistical machine translation systems and their subsequent use to translate documents.

Moses is a system with a great tradition and with a development project that is still active. It implements many techniques and variants of statistical machine translation and has been and continues to be widely used both in research and in commercial systems. Moses is distributed under a very permissive free license, the [LGPL](https://www.gnu.org/licenses/lgpl-3.0.html), which allows you to use Moses in both new free and proprietary applications. In this way Moses has become the basis for many other statistical machine translation systems.

In this chapter we will learn how to use Moses using *phrase-based* models, which are the simplest but at the same time the most used. Detailed information on all the models and techniques that Moses implements can be found in the Moses [documentation](https://www.statmt.org/moses/manual/manual.pdf).

Although Neural Machine Translation is progressively displacing statistical systems, there are still many Moses-based statistical systems in operation.


## B1.2. Statistical machine translation

In order to follow this section, you need to have some notions of what statistical machine translation is. In order to move forward, you should read chapter* 5 carefully. Phrase-Based Models from* the book *Statistical Machine Translation* by Philipp Koehn\*. It is available electronically in the UOC library at the following link: [access to the book](https://discovery.biblioteca.uoc.edu/discovery/fulldisplay?docid=alma991000722723506712&context=L&vid=34CSUC_UOC:VU1&lang=ca&search_scope=MyInst_and_CI&adaptor=Local%20Search%20Engine). Alternatively you can read the introduction to statistical machine translation available in the Moses documentation at this [link](http://www.statmt.org/moses/?n=Moses.Background)

## B1.3. What basic tools does Moses provide?

The two main components of Moses are the training toolsets and the decoder. A large number of additional tools and various utilities are also distributed. The training tools are mainly developed in the Perl language and some also in C++. These tools are responsible for taking the input data (parallel and monolingual corpus) and creating the translation model with them. The decoder is a single application developed in C++, which, based on a translation model and an input sentence, is responsible for translating this sentence into the target language.

### B1.3.a. The training tools:

They can be divided into corpus preprocessing, word-level alignment to extract the phrase translation table, creation of the language model (of the target language) and tools for tuning.

The basic preprocessing required includes tokenization and text conversion so that uppercase letters are only those corresponding to proper names, eliminating the beginning of sentence or that of sentences with title style, for example (this process is called truecasing). Moses provides all the tools necessary to perform this preprocessing, but in this course we will use the equivalent tools provided by the MTUOC project.

To create the translation table, you must first perform a word-level alignment of the corpus, which is achieved with external tools, such as [GIZA++](http://fjoch.com/GIZA++.html).

The language model (of arrival) is used to ensure that the translated sentence has adequate fluency. Moses uses external tools to calculate the language model.

Moses implements several tuning algorithms. Through this process, the various statistical models used by the decoder (language, translation and reordering, for example) are given different weights to produce the best possible translation. For this, a part of the training corpus that has not been used to train the system is reserved. The starting sentences of this fragment of the corpus are translated several times with different weights of the models until the results are as close as possible to the actual translations.

### B1.3.b. The decoder

The decoder is the element that is responsible for finding the translated sentence with the best score (according to the models used) corresponding to a given input sentence. You can also offer a series of options sorted by score and accompanied by detailed information for each of them.

### B1.3.c. Additional tools

Additional tools distributed with Moses include:

* The Moses server, which provides an xml-rpc interface with the decoder.
* Website translation: a series of scripts that allow you to use Moses to translate web pages.
* Analysis tools: output visualization, evaluation tools, etc.

# B2\. Training a Moses statistical machine translation system

This section explains the basic training steps of a Moses system. Firstly, we will talk about the necessary resources, then we will introduce the basic blocks of the training and each of the steps of the processes. In this section the explanation will be theoretical, but this explanation will be complemented 

## B2.1. Required Resources

A monolingual corpus is required to calculate the language model. The language model is calculated for the target language, so the required monolingual corpus will have to be of the target language.

To calculate the translation models, a parallel corpus aligned sentence by sentence is needed.

The language model can be calculated with the part of the parallel corpus corresponding to the target language, so if we have a parallel corpus we can already train a statistical machine translation system.

## B2.2. Basic blocks of the training process

* Pre-processing of the corpus: tokenization, truecasing and cleaning. Tokenization consists of dividing each segment into lexical units or tokens. Truecasing consists of putting words in uppercase or lowercase as appropriate regardless of their position. For example, in English or Spanish, only capitalize the proper names and not the first words of each sentence. Cleaning consists of removing too long segments of the training corpus.
* Calculation of the language model of the target language. Normally, once the model is calculated, it is binarized to speed up access to the model (during the training of the translation model, the language model is accessed).
* Calculation of the translation model. Additionally, you can binarize, pruning (i.e. reduce the size) and other additional processes on the translation model. During the calculation of the translation model, the reordering model is also calculated.
* Optimization or pruning: Optimal system parameters are calculated.


# B3\. Practical part

## B3.1. Obtaining Moses

Annex 5 explains all the steps for downloading and compiling Moses. If this is your first time using Moses, you DON'T need to do this whole process. You can download Moses and the necessary auxiliary tools already compiled from [https://github.com/aoliverg/Moses](https://github.com/aoliverg/Moses). From a Linux terminal you can write:

```git clone https://github.com/aoliverg/Moses```

Everything will be downloaded to a directory called Moses. In the training scripts we will have to indicate where this directory is. By default, scripts look for it in the root of the system, so it is advisable to copy this entire directory and all its subdirectories to the root of the system, 

```sudo cp -r /Moses/* /```

These components are all necessary to train statistical systems with Moses using the scripts and programs of the MTUOC project

## B3.2. MTUOC Project Scripts and Programs

The MTUOC project provides a whole series of auxiliary programs and scripts that are necessary to execute various of its components. All of these scripts and programs can be obtained from Github: [https://github.com/aoliverg/MTUOC](https://github.com/aoliverg/MTUOC). You can also get them in a Linux terminal by doing:

```git clone https://github.com/aoliverg/MTUOC```

Once this is done you will have a directory called MTUOC that contains all the auxiliary components. It's convenient to have these programs easily accessible on your computer. By default, the programs of the MTUOC project expect to find these auxiliary scripts in a subdirectory of the root directory called MTUOC (if you prefer another location you can choose another location but you will have to edit the configuration files of some programs). To move the MTUOC folder you downloaded to the root directory you have to do:

```sudo mv MTUOC /```

And it will ask you for the administrator password (it will be yours if you have administration permissions).


## B3.3. Parallel corpus preprocessing

To train Moses we'll need a parallel corpus. In Annex 3 we learned how to download and prepare a parallel corpus. You can directly use the corpus you prepared when carrying out the Annex 3 activity. You can also download the prepared and cleaned parallel corpus from the following link: [http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-LIMPIO-eng-spa.txt.gz](http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-LIMPIO-eng-spa.txt.gz). You can get it from the terminal by doing:

```wget http://lpg.uoc.edu/MT-course/Annex3/GlobalVoices-LIMPIO-eng-spa.txt.gz```

Remember to unzip the file by doing:

```gunzip GlobalVoices-LIMPIO-eng-spa.txt.gz```

To preprocess the corpus, we will not use the functionalities provided by Moses, but rather the programs of the MTUOC project. We will use the **MTUOC-corpus-preprocessing.py** program that is configured through the yaml **config-corpus-preprocessing.yaml** file. You can get these files directly from the terminal by doing:

```git clone https://github.com/aoliverg/MTUOC-corpus-preprocessing.git```

Preprocessing consists of the following steps:

* Division of the training corpus into three subsets: **train**: is the one used to train the models; **val**: is used for system optimization; **eval**: the segments of this fragment are reserved for system evaluation.

* *Truecaser* training. A *truecaser* is a program that converts all the words (*tokens*) of a segment into their uppercase and lowercase form regardless of the position of the word in the sentence. For example, convert the segment *La Primavera llegará pronto a Barcelona.*into*la primavera llegará pronto a Barcelona.* It is important to note that not all languages have upper and lower case characters. In case-insensitive languages (Chinese, for example), there is no point in training and using a *truecaser*. The *truecaser* is trained using the corpus and, optionally, a dictionary of words with all its flexed forms. A “truecaser” is trained for the starting language and an independent one for the target language.
* Once trained, the *truecaser* is applied to the training and validation corpus.
* *Tokenization* of the training and validation corpus. The *tokenization* process consists of dividing all lexical units, punctuation marks and numbers with spaces. For example, the sentence *Once a society is ready, it's people won't just sit back during a crisis. *, once the *truecasing* is done and the *tokenized* it would be: *once a society is ready, it's people won't just sit back during a crisis. *
* Replacement of numerical expressions with a code (by default @NUM @). Keep in mind that the number of numerical expressions is infinite and the system could not learn to translate each one of them. This is why it is replaced by a code and at the time of translation the original numerical expression is retrieved.
* Replacing emails with a code (by default @EMAIL @).
* Replacing URLs with a code (by default @URL @).

To perform the preprocessing we simply need to edit the **config-corpus-preprocessing.yaml** file. YAML files are text files that can be edited in any text editor. (if you're on a server without a graphical interface, you can use *[nano](https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/)*). Here are the lines that we need to change from the configuration file:

```MTUOC: /MTUOC```

You have to change this line only if you haven't put the MTUOC project scripts in the root of the system. If you have them in another location, indicate it on this line.

``` preprocess_type: smt #one of smt sentencepiece subwordnmt ```

You have to specify **smt** to do the proper preprocessing to train statistical systems.

```corpus: GlobalVoices-LIMPIO-eng-spa.txt```

In this line, it is very important to indicate the name (and the path if it is not in the same directory) of the corpus that we will use to train.

```from_train_val: False``` It is important to set this option to False. If set to True, it expects to find the training (train) and validation/optimization subcorpus already created.

``` valsize: 1000 evalsize: 1000 ```

We have to change these lines if we want to indicate a different number of segments reserved for the validation and evaluation corpus.

``` SLcode3: eng SLcode2: en TLcode3: spa TLcode2: es ```

We have to change these lines if we work with languages other than those indicated.

``` SL_DICT: /MTUOC/eng.dict TL_DICT: /MTUOC/spa.dict #state None or null.dict if not word form dictionary available for that languages ```

In these lines we can indicate the dictionary of forms that we can use to train the *truecaser*. If you don't want any, you can put None or null.dict.

``` SL_TOKENIZER: MTUOC\_tokenizer\_eng TOKENIZE\_SL: True TL\_TOKENIZER: MTUOC\_tokenizer\_spa TOKENIZE\_TL: True``` In these lines we indicate the *tokenizers* for the starting language and the target language. If the MTUOC project does not have a language-specific tokenizer, you can specify the generic tokenizer MTUOC\_tokenizer\_gen. We also need to set the *TOKENIZE\_SL* and *TOKENIZE\_TL* options to True.

Since to train statistical systems it is not necessary to provide the aligned corpus at the word level, you can deactivate this option by editing the following lines:

``` GUIDED_ALIGNMENT: False ... GUIDED\_ALIGNMENT\_VALID: False ```

If you prefer, you can download the configuration file from the [PartB-files directory](https://github.com/aoliverg/a_practical_course_on_machine_translation/tree/main/partB-files) of this repository

Once you have modified and saved the configuration file, you can start preprocessing the corpus by typing:

```python3 MTUOC-corpus-preprocessing.py```


This process can be somewhat slow if the training corpus is very large. Once the training is finished, the following files will have been generated (the language codes may be different from those indicated if you have worked with other language pairs).

* tc.en: the *truecasing* model for the starting language.
* tc.es: the *truecasing* model for the target language.
* train.smt.en: the preprocessed training corpus corresponding to the starting language.
* train.smt.es: the preprocessed training corpus corresponding to the target language.
* val.smt.en: the preprocessed validation/optimization corpus corresponding to the starting language.
* val.smt.en: the preprocessed validation/optimization corpus corresponding to the target language.
* eval.en: the evaluation corpus corresponding to the starting language. This corpus is not preprocessed.
* eval.es: the evaluation corpus corresponding to the target language. This corpus is not preprocessed.

## B.3.4. Training

The MTUOC project provides a script that facilitates training with Moses: **Moses-full-training.sh**. It can be obtained directly from the terminal by typing:

```wget https://raw.githubusercontent.com/aoliverg/MTUOC-training-scripts/main/Moses/Moses-full-training.sh```

Before executing it, you should edit it to modify the necessary information. We'll only have to edit in some cases. .sh files are text files that can be edited in any text editor.

``` #MOSES BINARY AND TOOLS DIRECTORY MosesDIR="/Moses" ```

You have to indicate the directory where the Moses binaries and the auxiliary tools are located. If it has been placed in the root of the system, it will not be necessary to modify it.

``` #CORPORA trainPrefix="train.smt" valPrefix="val.smt" ```

The prefix of the name (which comes before the language code) of the training and validation corpus. If the default names of the processing scripts have been maintained, it is not necessary to edit this information.

``` #LANGUAGES SL="en" TL="es" ```

The two-letter language codes of the language of departure and destination.

``` #LANGUAGE MODEL ORDER LMORDER=5 ```


Once we have edited this script, we have to give it execution permissions:

```chmod +x Moses-full-training.sh```

and we can run it now.

```./Moses-full-training.sh```

Statistical engine training processes are slow and can last from several hours to several days. Make sure you run it on a computer that can stay on without interruption for a long time.

Once the training is finished, we will have the final result in the * *binarised-model* directory. 

If we go to the following directory:

```cd binarised-model```

And we copy the Moses binary to this directory:

```cp /Moses/bin/moses .```

We can do a first test of the engine by typing:

```./moses -f moses.ini```

The models will load and then we will finally be able to enter a sentence (which will have to be *truecased* and *tokenized*); and the system will return a translation, which will also be *truecased* and *tokenized*.

``` Defined parameters (per moses.ini or switch): config: moses.ini distortion-limit: 6 feature: UnknownWordPenalty WordPenalty PhrasePenalty PhraseDictionaryCompact name=TranslationModel0 num-features=4 path=phrase-table-bin.minphr input-factor=0 output-factor=0 LexicalReordering name=LexicalReordering0 num-features=6 type=wbe-msd-bidirectional-fe-allff input-factor=0 output-factor=0 path=reordering-table-bin Distortion KENLM name=LM0 factor=0 path=lm.blm.es order=5 input-factors: 0 mapping: 0 T 0 weight: LexicalReordering0= 0.0468484 0.054038 0.072787 0.290838 -0.00976793 0.0507182 Distortion0= 0.0482635 LM0= 0.0832925 WordPenalty0= -0.133909 PhrasePenalty0= 0.0653304 TranslationModel0= 0.0547651 0.0268725 0.0412223 0.0213476 UnknownWordPenalty0= 1 line=UnknownWordPenalty FeatureFunction: UnknownWordPenalty0 start: 0 end: 0 line=WordPenalty FeatureFunction: WordPenalty0 start: 1 end: 1 line=PhrasePenalty FeatureFunction: PhrasePenalty0 start: 2 end: 2 line=PhraseDictionaryCompact name=TranslationModel0 num-features=4 path=phrase-table-bin.minphr input-factor=0 output-factor=0 FeatureFunction: TranslationModel0 start: 3 end: 6 line=LexicalReordering name=LexicalReordering0 num-features=6 type=wbe-msd-bidirectional-fe-allff input-factor=0 output-factor=0 path=reordering-table-bin Initializing Lexical Reordering Feature.. FeatureFunction: LexicalReordering0 start: 7 end: 12 line=Distortion FeatureFunction: Distortion0 start: 13 end: 13 line=KENLM name=LM0 factor=0 path=lm.blm.es order=5 FeatureFunction: LM0 start: 14 end: 14 Loading UnknownWordPenalty0 Loading WordPenalty0 Loading PhrasePenalty0 Loading LexicalReordering0 Loading Distortion0 Loading LM0 Loading TranslationModel0 Created input-output object : \[0.535] seconds ```

If, for example, we put the sentence \*this is a simple translation example. “

``` this is a simple translation example . Translating: this is a simple translation example . Line 0: Initialize search took 0.004 seconds total Line 0: Collecting options took 0.054 seconds at moses/Manager.cpp Line 141 Line 0: Search took 1.021 seconds este es un simple ejemplo de traducción . BEST TRANSLATION: este es un simple ejemplo de traducción . \[1111111] \[total=-2.755] core=(0.000,-8.000,5.000,-1.657,-3.420,-6.120,-5.844,-0.262,-0.192,-3.006,-0.070,-2.108,-1.776,-4.000,-36.838) Line 0: Decision rule took 0.000 seconds total Line 0: Additional reporting took 0.000 seconds total Line 0: Translation took 1.080 seconds total ```

Obviously, we don't want to translate sentence by sentence by writing them by hand in the terminal, but rather we want to integrate our translator into an application that can send it sentences (such as they are, without *bartering* or *tokenization*) and that the system returns the translation as it needs to be. We will see how to manage this with the MTUOC server in the next section.

If you haven't been able to train the statistical engine, but you want to try it and continue with the explanations, you can download the binarized models with the Moses binary from this link: [http://lpg.uoc.edu/MT-course/binarised-model-CCMatrix-5M-eng-spa.zip](http://lpg.uoc.edu/MT-course/binarised-model-CCMatrix-5M-eng-spa.zip)

# B4\. The MTUOC Server

If you have noticed, in the previous section, if we start a Moses engine directly, we have to enter each of the sentences one by one and they also have to be pre-processed, that is, *tokenized* and *truecased*. Fortunately, Moses can also work in server mode, that is, start up and wait for another program to send it requests in a certain protocol. In this case, we'll also have to have the application calling the server pass the preprocessed sentences to it.

The MTUOC project provides a server, the MTUOC-Server, which is capable of connecting to various translation servers (Moses, in this case) and communicating with other applications on many protocols, in addition to performing preprocessing operations. In the chapter* Part F. Integrating Machine Translation into Professional* Translation Environments provides a very detailed explanation of how to create, configure and use the MTUOC server. Right now, you download one of these three MTUOC servers that use Moses:

* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-5M-eng-spa.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-5M-eng-spa.zip)
* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-MultiUN-5M-eng-spa.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-MultiUN-5M-eng-spa.zip)
* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-1M-eng-cat.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-CCMatrix-1M-eng-cat.zip)
* [http://lpg.uoc.edu/MT-course/MTUOC-Moses-00-generic-eng-cat.zip](http://lpg.uoc.edu/MT-course/MTUOC-Moses-00-generic-eng-cat.zip)

Once downloaded, start it as explained in section[ F2. Install and start up the MTUOC server](https://github.com/aoliverg/a_practical_course_on_machine_translation/wiki/F2.-Instalaci%C3%B3n-y-puesta-en-marcha-de-MTUOC) and test the translation engine following the instructions in section[ F3. Translation with MTUOC-Translator](https://github.com/aoliverg/a_practical_course_on_machine_translation/wiki/F3.-Traducci%C3%B3n-con-MTUOC-Translator).





