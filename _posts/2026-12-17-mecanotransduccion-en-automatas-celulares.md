---
layout: post
title: Mecanotransducción en Autómatas Celulares
subtitle: Células artificiales que reparan imágenes y una regla inspirada en la cicatrización
date: 2026-12-17
thumbnail-img: /assets/img/nca-cicatrizacion.png
cover-img: /assets/img/nca-ejemplos.png
share-img: /assets/img/nca-cicatrizacion.png
categories: [technology, ai]
tags: [IA, Mecanotransduccion, AutomatasCelulares, NCA, DeepInverse, Inpainting, Biologia]
description: "Primer experimento de una serie: ¿sirve la mecanotransducción como regla de aprendizaje en autómatas celulares neuronales?"
image: /assets/img/nca-cicatrizacion.png
image_alt: "Una herida cerrándose en un autómata celular neuronal"
keywords: mecanotransduccion, automatas celulares neuronales, NCA, inpainting, deepinverse, biologia computacional
toc: true
comments: true
share: true
excerpt: "Las células sienten cuánto se estiran. ¿Y si una red neuronal hiciera lo mismo? Primer experimento: autómatas celulares que cicatrizan imágenes."
lang: es
robots: index, follow
canonical_url: https://pulga8.github.io/technology/ai/mecanotransduccion-en-automatas-celulares/
reading_time: 10 min read
author: Pulga
---

> Estando en una clase de gimnasia. El profe muestra un movimiento y al repetirlo de alguna forma, tu cuerpo fija ese movimiento. Parte de esa información la obtiene de su propia mecánica: cuánto se estira, cuánto se comprime. Y ahí me picó el bichito: **¿y si una red neuronal también pudiera sentir cuánto se estira?**

{: .box-warning}
Como siempre estos posteos son experimentales y no son técnicamente fuertes dado que no soy especialista en el campo, lean con pinzas y juzguen lo necesario.

## TL;DR

Agarré unos bichos que se llaman **autómatas celulares neuronales** (NCA), unas redes donde cada píxel es una "célula" que solo habla con sus células vecinas, y los puse a "reparar" huecos en imágenes. A uno le agregué una regla inspirada en cómo cicatriza una herida: las células estiradas proliferan y las relajadas mueren.

**No funcionó :(** El autómata "mecánico" fue el peor en la comparación, y el entrenamiento terminó apagando la regla cicatrizadora. En un segundo intento, cambiando cómo se entrena, los autómatas dejaron de descontrolarse... pero también el que **no** tenía ninguna regla mecánica. La red terminó aprendiendo sola lo que le quise forzar a aprender.

## Qué es eso de la mecanotransducción

Acá aparece el profe de gimnasia (Gracias Gaby sos un crack), el cual es un friki y me compartió el concepto de "mecanotransducción"...

La **mecanotransducción** es el proceso por el cual una célula convierte una fuerza mecánica en una señal bioquímica.
- En un epitelio (la piel, el revestimiento de un órgano), cuando el tejido se **estira** se activan canales en la membrana de las células y las células se dividen.
- Cuando el tejido se **comprime** porque hay demasiadas células, el tejido expulsa algunas para recuperar su densidad.

Otra cosa que nombró Gaby es que: "Todo es información", esto me linkió automáticamente con el deep learning.

Volviendo a la mecanostransducción, hay un caso donde las dos cosas anteriores se combinan: **la cicatrización**. Las células del borde de una herida quedan estiradas, proliferan, avanzan sobre la herida y, cuando la cierran, el tejido se reacomoda.

Entonces me generó la duda de: y si a una red le doy algo parecido, ¿aprende mejor o que pasa?

## Células artificiales que reparan imágenes

Para probarlo necesitaba algo con "células" y con "heridas". Y resulta que existe justo eso.

### Autómatas celulares neuronales

Los **autómatas celulares neuronales** (NCA, por sus siglas en inglés) se hicieron conocidos con un artículo de Mordvintsev y compañía en *Distill*, en 2020: "una lagartija dibujada en píxeles que crece desde una sola célula y, si le cortás la cola, la regenera" Boom! 

La bocha es así:

Cada píxel es una **célula** con un estado interno (en el experimento, 16 números: 3 de color y el resto "ocultos") y en cada paso, la célula mira a sus **8 vecinas** con unos filtros específicos (por ej. cómo cambia el color hacia los costados, cuánto difiere del promedio de alrededor). Una red más chica y la misma para todas las células, decide cuánto cambiar. Esto se repite un montón de pasos, y de los problemas locales se establece un comportamiento global.

### El problema: tapar huecos

Lo apliqué en un problema que se llama **inpainting**: se tapa/borra un pedazo rectangular a una imagen (en la analogía sería la "herida") y el autómata tiene que rellenarlo, en la analogía "cicatrizarlo". Para esto usé [DeepInverse](https://deepinv.org/), una librería de PyTorch para problemas inversos de imagen, y en cada paso se respetan los píxeles conocidos, esta lib la conocí por [Julián Tachella](https://tachella.github.io/).

Como "baseline"/medida base para tener referencia se usó un método clásico que no aprende nada, el **inpainting armónico**: rellena el hueco como si la imagen fuera una membrana elástica en equilibrio, pura física... ni idea...

{: .box-note}
**#Dato:** todo esto corrió en una máquina con 2 núcleos y sin GPU. Recortes de 32 × 32 píxeles, imágenes de ejemplo de scikit-image. Chico, pero alcanza para ver si la idea tiene patas.

## La regla mecánica

Comparé tres autómatas iguales en todo, menos en **qué células se actualizan**:

| Autómata | Qué hace |
| --- | --- |
| **Base** | Todas las células se actualizan siempre |
| **Mecánico** | Cada célula tiene una "vitalidad". Las **estiradas** (que son distintas a sus vecinas) junto a una viva **nacen**, las **relajadas** dentro de la herida **mueren** y dejan de cambiar |
| **Solo crecimiento** | La "vitalidad" avanza desde el borde de la herida a ritmo fijo, sin tensión. Es para chequear si importa la tensión o sólo alcanza con crecer desde el borde? |

En un comienzo las células conocidas están vivas y las de la herida, muertas. La idea es que se vea una **cicatrización** avanzando desde el borde hacia el centro...

![El autómata mecánico cicatrizando la herida](/assets/img/nca-cicatrizacion.png)

Estos autómatas tienen un problema conocido: si los entrenás con 40 pasos y los dejás correr 200, se **destartalan**. Pensé que la "muerte" de las células relajadas iba a ser de "freno": herida cerrada, células tranquilas, todo quieto.

{: .box-warning}
Aposté todo al rojo y escribí las hipótesis **antes** de ejecutar resultados, esperaba: que el mecánico empatara en heridas normales, que generalizara mejor a heridas grandes, que fuera más estable y que la tensión importara más que el simple crecimiento.

## You see what happend Larry? / Ves lo que pasa Larry?

![Ves lo que pasa Larry?](/assets/img/larry.jpg)

Acá van los números (más alto es mejor):

| Método | Herida normal | Herida grande | Herida normal, 200 pasos |
| --- | --- | --- | --- |
| Armónico (sin aprender) | **23,9** | **20,9** | — |
| Autómata base | 22,8 | 18,5 | 11,1 |
| Autómata mecánico | 22,5 | 16,8 | 9,3 |
| Solo crecimiento | 22,8 | 17,7 | 6,2 |

- En heridas normales, el mecánico **empató**. Bien.
- En heridas grandes, fue **el peor**. Mal.
- A los 200 pasos, **todos se descontrolaron**. El freno frenó como Chano... nada...
- Y el armónico, que no aprende nada, **les ganó a todos** lrpmqlrp!!

![Entrenamiento y estabilidad: todos los autómatas se destartalan post 40 pasos](/assets/img/nca-curvas.png)

### El optimizador apagó el freno

La regla mecánica tiene un umbral que decide cuándo una célula está "estirada", y ese umbral se aprende. Empezó en 0,049 y el entrenamiento lo bajó a 0,03. Con un umbral tan bajo, casi todas las células cuentan como estiradas y casi ninguna **muere**.

Osea: el optimizador desactivó el mecanismo de freno, porque el entrenamiento solo miraba el paso 40 y para el paso 40 frenar no servía de nada.

Y en heridas grandes el problema era otro: como las células nuevas nacen "a media vida", trabajan a media velocidad, y la cicatrización no llega al centro a tiempo. Esto se ve bien en los ejemplos: el mecánico deja un centro oscuro.

![Heridas grandes: el autómata mecánico no rellena el centro](/assets/img/nca-ejemplos.png)

## Segundo intento: entrenar con pasos al azar

Si nada premiaba frenar entonces obviamente había que premiarlo. Ahora entonces en cada iteración de entrenamiento, el autómata corre un número de pasos **al azar entre 40 y 100**. Así no le sirve "acertar en el paso 40 y que después se destartale".

Funcionó... :glasses: para todos:

| Autómata | Herida normal, 200 pasos (antes) | Herida normal, 200 pasos (ahora) |
| --- | --- | --- |
| Base | 11,1 | **22,8** |
| Mecánico | 9,3 | 22,0 |
| Solo crecimiento | 6,2 | 22,1 |

![Con pasos variables, las curvas ya no se desploman](/assets/img/nca-pasos-variables-curvas.png)

Los tres dejaron de descontrolarse. Pero el que mejor quedó fue el **base, que no tiene ningún freno** xD. La red aprendió sola a quedarse quieta. Y el umbral mecánico? Bajó otra vez, a 0,03. Aun premiando la estabilidad, el optimizador apagó la muerte celular: ya no la necesitaba.

El mecánico siguió quedando último. Con más pasos achicó la distancia en heridas grandes (la cicatrización llega lenta y tarde), y el armónico siguió ganando aunque ahora por menos.

## ¿Por qué no funcionó?

La "tensión" que medía era **cuánto difiere una célula del promedio de sus vecinas**. Y uno de los filtros con los que el autómata percibe el mundo es el *laplaciano*, que mide... exactamente eso xD el que aprendió fuí yo no la red.

**Le estaba dando a la red un sentido que ya tenía.** Lo único que agregaba era una regla estricta sobre qué hacer con esa información, y la red que puede aprender su propia regla la descartó.

{: .box-note}
**#Dato:** el laplaciano es un filtro clásico de procesamiento de imágenes: compara cada píxel con el promedio de su alrededor. Es lo mismo que usa la física para describir cómo se difunde el calor o cómo se curva una membrana. Por eso el inpainting armónico, que es "laplaciano igual a cero" en el hueco, es tan buen rival.

## Conclusiones

Como **regla para guiar el aprendizaje**, la mecanotransducción no aportó nada en este experimento. Y el problema de estabilidad que esperaba resolver con ella se resolvía solo, entrenando mejor.

Pero este experimento me generó otras preguntas:

1. **¿Y si estoy pifiando en el target? Y si cambio la aplicación de este problema?** Una imagen no tiene una "forma de reposo". Un píxel no está "estirado" respecto de nada, solo es distinto de sus vecinos. En el cuerpo, la tensión tiene sentido porque los tejidos tienen una forma normal de la que se pueden correr.
2. **¿Y si la mecánica no tiene que enseñar, sino informar?** Acá le pedí que decidiera quién vive y quién muere. Quizás sirve más como una señal de entrada que brinda eso... información.

Para probar esas preguntas se necesitaba algo que sí tenga forma propia, con un "estado normal" y donde deformarse signifique algo.

## Fuentes

- [Growing Neural Cellular Automata - Mordvintsev et al., Distill (2020)](https://distill.pub/2020/growing-ca/).
- [DeepInverse: librería de PyTorch para problemas inversos de imagen](https://deepinv.org/).
- [Eisenhoffer, G. T. et al. (2012). Crowding induces live cell extrusion to maintain homeostatic cell numbers in epithelia. *Nature*, 484, 546–549.](https://www.nature.com/articles/nature10999).
- [Gudipaty, S. A. et al. (2017). Mechanical stretch triggers rapid epithelial cell division through Piezo1. *Nature*, 543, 118–121.](https://www.nature.com/articles/nature21407).
