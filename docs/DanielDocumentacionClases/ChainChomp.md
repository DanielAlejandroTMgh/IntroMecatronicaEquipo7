# PRÁCTICA CHAIN CHOMP IMPRESO EN 3D

En esta práctica diseñamos en **SolidWorks** un Chain Chomp articulado para imprimirlo en 3D. El modelo tiene una cabeza esférica que se abre como mandíbula, con dientes alrededor del borde, y una cadena de eslabones unida a la cabeza. Todas las partes están unidas y se diseñaron para imprimirse **ya ensambladas**, en una sola impresión.

![Chain Chomp completo](../recursos/imgs/ChainChompCompleto.png)

Modelo completo en SolidWorks: la cabeza con la boca abierta y la cadena de eslabones

## Diseño de la cabeza

La cabeza es una esfera partida en dos mitades que funcionan como **mandíbula superior e inferior**. Alrededor del borde de cada mitad se colocaron **dientes triangulares**.

![Mandíbula y dientes](../recursos/imgs/ChainChompMandibula.png)

Cabeza con la boca abierta, los dientes y el agujero del pivote

Para que la boca se pueda abrir y cerrar, las dos mitades se unen con un **pivote**. El pivote se hizo con dos pernos cilíndricos, creados con una operación de **revolución**, que entran en un agujero de la otra mitad y funcionan como eje de bisagra.

![Pivote de la mandíbula](../recursos/imgs/ChainChompPivote.png)

Pernos del pivote (operación Revolución5) que unen las dos mitades de la cabeza

## Diseño de la cadena

La cadena está formada por eslabones con aberturas de esquinas redondeadas. Cada eslabón pasa por dentro del siguiente, de manera que la cadena sale de la impresora ya unida y se puede mover.

![Eslabones de la cadena](../recursos/imgs/ChainChompEslabones.png)

Acercamiento a los eslabones de la cadena y sus bocetos

## Diseño pensado para imprimir con pocos soportes

Una impresora 3D puede imprimir sin soportes las paredes inclinadas hasta unos **45°**. Si la inclinación es mayor, el plástico queda en el aire y se cae. Por eso el modelo se diseñó para respetar ese ángulo y evitar lo más posible el uso de soportes:

- **Eslabones a 45°:** todos los eslabones de la cadena están girados **45°** respecto a la cama, alternando la dirección entre un eslabón y el siguiente. Vistos de frente forman una **X**. Con esa inclinación, cada capa se apoya en la anterior y los eslabones no necesitan soporte.
- **Apoyo de la cabeza:** la cabeza se colocó de manera que se apoya sobre la cama con las paredes de la esfera creciendo hacia arriba en un ángulo que la impresora puede manejar. Así se reduce la parte de la esfera que queda en el aire.

![Eslabones a 45° vistos de frente](../recursos/imgs/ChainChompVistaFrontal.png)

Vista de frente del Chain Chomp: los eslabones forman una X porque todos están a 45°

## Impresión

Hicimos varias versiones del modelo, pero al final solo se imprimió una: la que tenía la **escala adecuada** para imprimirse. Se imprimió en PLA rojo, con todas las partes unidas en una sola pieza.

## Demostración

<video src="../../recursos/videos/ChainChompDemostracion.mp4" controls width="320"></video>

[Video](../recursos/videos/ChainChompDemostracion.mp4): Chain Chomp impreso, con la cadena articulada moviéndose

## Archivos del diseño

El archivo comprimido incluye la pieza de SolidWorks (`.SLDPRT`) de la versión que se imprimió.

[Descargar archivos del Chain Chomp (ZIP)](../recursos/archivos/ChainChomp.zip)

## Conclusiones

Con esta práctica aprendimos a diseñar piezas que se imprimen ya ensambladas, como la cadena y la bisagra de la mandíbula, dejando el espacio necesario para que se puedan mover. También aprendimos a diseñar pensando en cómo se va a imprimir: girar los eslabones a 45° y cuidar la forma en que se apoya la cabeza nos permitió reducir el uso de soportes, lo que ahorra material y tiempo, y deja un mejor acabado.
