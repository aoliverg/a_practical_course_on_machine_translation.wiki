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
