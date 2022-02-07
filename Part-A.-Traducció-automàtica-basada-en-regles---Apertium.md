# A.1. Introducción

## A.1.a. ¿Qué es Apertium?

Apertium es un sistema de traducción automática basado en conocimiento lingüístico, es decir, diccionarios y reglas que normalmente son recopiladas y validadas por expertos en ambas lenguas. Apertium está basado en la filosofía Unix. Por ello, el traductor está basado en diferentes programas encadenados uno detrás de otro que realizan tareas individuales y que, juntos,  completan la tarea de traducir. 

Hay 6 módulos básicos en Apertium, todos ellos alimentados por datos lingüísticos: 

* **módulo de análisis morfológico**: se encarga de establecer, para cada palabra, la correspondencia entre la forma superficial (cuentas) y su(s) forma(s) léxica(s): *1. cuenta, nombre, femenino, plural; 2. contar, verbo, presente, segunda persona, singular*. Para ello usa un diccionario morfológico de la lengua origen.
* **módulo de desambiguación lexico-categorial**: se encarga de elegir, cuando hay más de una posible forma léxica, aquella que mejor encaja en el contexto. Para "*mis cuentas*", elegirá la forma léxica 1 porque va precedida de un posesivo. Para "*me cuentas*", elegirá la forma léxica 2 porque va precedida de un pronombre proclítico.
* **módulo de transferencia léxica**: se encarga de proporcionar un equivalente en lengua meta para cada forma léxica. Para la forma léxica 1 dará la forma léxica en lengua meta *compte, nombre, femenino, plural*. Para la 2, dará la forma léxica en lengua meta *comptar, verbo, presente, segunda persona, singular*.
* **módulo de transferencia estructural**: se encarga de aplicar cambios en la estructura de una palabra o conjunto de palabras de la lengua origen a la lengua meta. Algunos ejemplos podrían ser la propagación de cambios de género y número de sustantivos a determinantes (*las cuentas claras --> els comptes clars*), cambios de orden de palabras, de tiempos verbales, de preposiciones, etc. 
* **módulo de generación morfológica**: al revés que el módulo de análisis morfológica, se encarga de establecer, para cada palabra, la correspondencia entre forma léxica *compte.nombre.femenino.plural* y la forma superficial *comptes*. 
* **módulo de postgeneración**: se encarga, por último, de aplicar cambios tipográficos al texto en lengua meta derivados del contacto entre dos palabras (apostrofaciones, contracciones, etc.) como en "*de + el = del*". 

## Una lectura recomendada

Para ampliar la información de la sección anterior, recomendamos la lectura de la sección 3 del artículo [Apertium, una plataforma de código abierto para el desarrollo de sistemas de traducción automática](http://rua.ua.es/dspace/bitstream/10045/27531/1/armentano07.pdf).

# Instalación de Apertium

Apertium suele estar disponible en el gestor de paquetes de la mayoría de distribuciones de Linux. Si utilizas Ubuntu (y otras distribuciones basadas en Debian= podrás instalar Apertium fácilmente desde el gestor de paquetes. Utiliza esta opción preferentemente si quieres utilizar Apertium como usuario, Si deseas instalar Apertium y tener acceso fácil a todos los archivos, poder modificar reglas o entradas de diccionario, etc., utiliza la instalación a partir de las fuentes.

## Instalación mediante el gestor de paquetes

Los respositorios estándar de esta versión de Ubuntu contienen versiones adecuadas de Apertium y de los pares de lenguas más habituales. Explicaremos aquí cómo instalar Apertium desde los repositorios. En terminal escribe los siguientes comandos. Recuerdaa que como que empiezan por **sudo** es posible que te pida la contraseña de administrador, que en las máquinas virtuales que distribuimos es **mtuoc**. Si utilizas tu propia distribución o WSL, la contraseña de administrador será la que hayas utilizado al instalar el sistema.

```
sudo apt-get -f install apertium

sudo apt-get -f install apertium-all-dev

sudo apt-get -f install apertium-spa

sudo apt-get -f install apertium-cat

sudo apt-get -f install apertium-spa-cat

sudo apt-get -f install apertium-en-es
```

Ahora ya puedes probar si funciona escribiendo en el terminal:

```apertium```

Y te aparecerá un mensaje con los diferentes parámetros

```
USAGE: apertium [-d datadir] [-f format] [-u] <direction> [in [out]]

 -d datadir       directory of linguistic data

 -f format        one of: txt (default), html, rtf, odt, docx, wxml, xlsx, pptx,

                  xpresstag, html-noent, latex, latex-raw

 -a               display ambiguity

 -u               don't display marks '*' for unknown words

 -n               don't insert period before possible sentence-ends

 -m memory.tmx    use a translation memory to recycle translations

 -o direction     translation direction using the translation memory,

                  by default 'direction' is used instead

 -l               lists the available translation directions and exits

 direction        typically, LANG1-LANG2, but see modes.xml in language data

 in               input file (stdin by default)

 out              output file (stdout by default)
```

Ahora ya tenemos el programa Apertium instalado, y los datos lingüísticos para los pares inglés-español y español-catalán. Si quieres, puedes instalar otros pares de lengua. Para ver los pares de lenguas disponibles en el repositorio, puedes escribir:



Podemos probar Apertium haciendo:

echo "Hoy hace un día muy bonito" | apertium spa-cat

Que nos ofrecerá la traducción:

Avui fa un dia molt bonic

Con los mismos datos lingüísticos podemos traducir en la dirección catalán - español

echo "M'agrada jugar a futbol" | apertium cat-spa

Que da la traducción:

Me gusta jugar a fútbol.

No todos los pares de lenguas ofrecen la misma calidad. Si probamos el español-inglés obtenemos:

echo "Hoy hace un día muy bonito" | apertium es-en

Today it does a very beatiful day.

Hay más datos lingüísticos disponibles, puede verlos todos:

apt-cache search apertium

Y nos aparecerán todos los paquetes relacionados con Apertium, y entre ellos muchos pares de lengua:

hunspell-an - Aragonese dictionary for hunspell

apertium - Shallow-transfer machine translation engine

apertium-af-nl - Apertium translation data for the Afrikaans-Dutch pair

apertium-apy - Apertium APY service

apertium-br-fr - Apertium linguistic data to translate between Breton and French

apertium-cy-en - Apertium translation data for the Welsh-English pair

apertium-dan - Apertium single language data for Danish

apertium-dan-nor - Apertium translation data for the Danish-Norwegian pair

apertium-dev - Development tools and library for Apertium

apertium-en-es - Apertium translation data for the English-Spanish pair

apertium-eo-ca - Apertium translation data for the Esperanto-Catalan pair

apertium-eo-es - Apertium translation data for the Esperanto-Spanish pair

....

Podemos comprobar los pares de lenguas instalados escribiendo:

apertium -l

  cat-disam

  cat-gener

  cat-morph

  cat-spa

  cat-tagger

  en-es

  es-en

  es-en_US

  spa-cat

  spa-cat_valencia

  spa-cat_valencia_uni

  spa-disam

  spa-disam-tagger

  spa-gener

  spa-morph

  spa-tagger

Además de los pares de lenguas normales, veremos que hay unos pares especiales que nos permiten realizar el proceso hasta un cierto punto (cosa que utilizaremos en una de las actividades). Por ejemplo:

echo "El nen menja un entrepà" | apertium cat-tagger 

^El<det><def><m><sg>$ ^nen<n><m><sg>$ ^menjar<vblex><pri><p3><sg>$ ^un<det><ind><m><sg>$ ^entrepà<n><m><sg>$^.<sent>
1.2.c. Instalación a partir de las fuentes

Creamos un directorio:

mkdir apertium

cd apertium

Instalamos los prerequisitos:

sudo apt-get install dh-autoreconf

sudo apt-get install libxml2-utils

sudo apt-get install libxml2-dev

sudo apt-get install xsltproc

sudo apt-get install flex

sudo apt-get install subversion

sudo apt-get install cg3

wget https://apertium.projectjj.com/apt/install-nightly.sh -O - | sudo bash

sudo apt-get install apertium-separable

sudo apt-get install apertium-anaphora

Obtenemos e instalamos lttoolbox

git clone https://github.com/apertium/lttoolbox.git

cd lttoolbox

./autogen.sh

make

sudo make install

cd ..

Si en algún paso tenemos algún error de librerías, versiones, etc. podemos instalar el siguiente paquete y probablemente se solucionará el problema:

sudo apt-get install apertium-all-dev

Obtenemos e instalamos Apertium:

git clone https://github.com/apertium/apertium.git

cd apertium

./autogen.sh

make

sudo make install

cd ..

Ahora podemos instalar los pares de lenguas de nuestro interés. 

Antes de instalar los pares de lenguas, tenemos que obtener e instalar 'apertium-lex-tools

git clone https://github.com/apertium/apertium-lex-tools.git

cd apertium-lex-tools

./autogen.sh

make

sudo make install

cd ..

Para instalar el par de lenguas spa-cat (en las dos direcciones), tenemos que instalar:

Los datos del español:

git clone https://github.com/apertium/apertium-spa.git

cd apertium-spa

./autogen.sh

make 

sudo make install

cd ..

Los datos del catalán:

git clone https://github.com/apertium/apertium-cat.git

cd apertium-cat

./autogen.sh

make 

sudo make install

cd ..

Y los datos del par de lenguas spa-cat

git clone https://github.com/apertium/apertium-spa-cat.git

cd apertium-spa-cat

./autogen.sh

make

sudo make install

cd ..

Ahora ya tenemos el par spa-cat (en las dos direcciones). Podemos comprobarlo haciendo:

apertium -l

cat-disam
  cat-gener
  cat-morph
  cat-spa
  cat-tagger
  spa-cat
  spa-cat_iec2017
  spa-cat_valencia
  spa-cat_valencia_iec2017
  spa-cat_valencia_uni
  spa-cat_valencia_uni_iec2017
  spa-disam-tagger
  spa-disam
  spa-gener
  spa-morph
  spa-tagger
 

Y probar el sistema

echo "Esto es una prueba." | apertium spa-cat
Això és una prova.

Ahora podéis instalar los pares deseados de la misma manera.

En la máquina virtual con Apertium ya instalado proporciono los siguientes pares:

spa-cat

cat-spa

eng-spa

spa-eng

eng-cat

cat-eng
1.2.d. Ejecución del traductor a través del terminal

Traducción de texto

Para llamar a Apertium y conocer los parámetros de entrada podemos escribir en el terminal:

apertium -h

Y nos aparecerá una ayuda con los parámetros que podemos utilizar.

USAGE: apertium [-d datadir] [-f format] [-u] <direction> [in [out]]
 -d datadir       directory of linguistic data
 -f format        one of: txt (default), html, rtf, odt, docx, wxml, xlsx, pptx,
                  xpresstag, html-noent, html-alt, latex, latex-raw, line
 -a               display ambiguity
 -u               don't display marks '*' for unknown words
 -n               don't insert period before possible sentence-ends
 -m memory.tmx    use a translation memory to recycle translations
 -o direction     translation direction using the translation memory,
                  by default 'direction' is used instead
 -l               lists the available translation directions and exits
 direction        typically, LANG1-LANG2, but see modes.xml in language data
 in               input file (stdin by default)
 out              output file (stdout by default)

De manera general podremos utilizar Apertum para traducir una oración haciendo_

echo "Avui fa un dia molt bonic." | apertium cat-spa

Fijaos que por defecto marca las palabras desconocidas con un asterisco:

echo "Two British tourists test positive for coronavirus." | apertium eng-spa
Dos turistas británicos prueban positivos para *coronavirus.

Si queremos evitar que ponga el asterisco en las palabras desconocidas, podemos utilizar -u

echo "Two British tourists test positive for coronavirus." | apertium eng-spa -u
Dos turistas británicos prueban positivos para coronavirus.

Traducción de archivos

Con Apertium también podemos traducir archivos en diversos formatos (txt, hetml. docx y odt). Para poder traducir archivos tendremos que tenerlos disponibles. Si trabajáis con la máquina virtual os conviene consultar el Anexo 3.

Una vez que dispongamos de los archivos los podremos traducir haciendo:

(si es un txt no hace falta indicar el formato del archivo)

apertium eng-spa texto-eng.txt traduccion-spa.txt

(para otros formatos se tiene que indicar el formato)

apertium eng-spa -f docx texto-eng.docx traduccion-spa.docx
