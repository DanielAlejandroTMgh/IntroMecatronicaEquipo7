# PRÁCTICA ESCÁNER 3D Y PROYECTO GUERRA DE CATAPULTAS

Este documento reúne dos actividades relacionadas que hicimos en equipo: la **práctica** de escanear en 3D la cabeza de cada integrante y el **proyecto** de construir catapultas impresas en 3D. Las cabezas escaneadas se imprimirían como **peones** para la guerra de catapultas.

## 1. Escaneo 3D de las cabezas

### Organización y escaneo

Primero nos organizamos como equipo y después escaneamos la cabeza de cada uno de los integrantes. Usamos el programa **CrealityScan** en la computadora de uno de los integrantes. El profesor nos explicó cómo funcionaba el escáner y nos comentó que, al escanear cabello, conviene poner puntos de referencia para que el sensor no pierda el seguimiento de la superficie.

Mientras se escanea, el programa indica con colores si la distancia es correcta:

- **Azul:** el sensor está muy lejos de la persona.
- **Verde:** la distancia es adecuada y se recopila la información sin dejar huecos.
- **Amarillo o rojo:** la distancia no es adecuada y baja la precisión.

Si el escáner pierde el seguimiento, hay que regresar a una zona que ya haya reconocido para continuar sin que se dupliquen o desalineen capas.

![Escaneo crudo](../recursos/imgs/EscaneoCrudoCreality.jpeg)

Escaneo crudo en CrealityScan: 9,246 marcos y 148,833 puntos

### Procesamiento de la malla

Al terminar el escaneo, se fusionaron los datos para reducir el ruido y obtener una superficie uniforme. Usamos una **resolución de 0.5 mm** y una **eliminación de ruido del 50 %**.

![Escaneo fusionado](../recursos/imgs/EscaneoFusionadoCreality.jpeg)

Nube fusionada: casi 4 millones de triángulos

Después, la nube fusionada se convirtió en malla con estos parámetros:

| Parámetro | Valor |
|---|---|
| Cantidad de triángulos | 0.2 M |
| Suavizado de malla | Medio |
| Suavizado de límites | Medio |
| Eliminar piezas aisladas | 5 % |
| Rellenar agujeros pequeños | Activado |
| Totalmente cerrado | Desactivado |

Reducir la malla a 0.2 M de triángulos hizo que el modelo fuera mucho más ligero de manejar sin perder los rasgos de la cara.

![Malla final](../recursos/imgs/EscaneoMallaCreality.jpeg)

Malla final con 205,138 triángulos, lista para exportar

Con la malla lista, la cabeza se unió a una base y se preparó para imprimirse como peón.

## 2. Catapultas

### Modelo

Para las catapultas nos basamos en un **modelo en línea**, que ya venía dividido en piezas: el brazo lanzador o cuchara (*Throwing Arm*), el tope (*Stopper*), los brazos de conexión (*Connection Arm*), la estructura y los ejes.

### Preparación en Bambu Studio

Las piezas se acomodaron en **Bambu Studio** para laminarlas. Algunas piezas se reflejaron con **simetría directamente en Bambu Studio**, porque eran piezas iguales pero hacia el lado contrario. Así no tuvimos que modelar dos veces la misma pieza.

![Mecanismo en Bambu Studio](../recursos/imgs/BambuStudioMecanismo.jpeg)

Placa del mecanismo en Bambu Studio: brazos lanzadores, topes y brazos de conexión

### Escala

Los modelos se imprimieron a una escala distinta a la original para que las catapultas pudieran **lanzar más lejos**:

| Catapulta | Escala |
|---|---|
| Catapulta 1 | 135 % |
| Catapulta 2 | 135 % |
| Catapulta 3 | 110 % |

### Impresión por tandas

Las piezas se imprimieron en **distintas tandas**, agrupándolas según si formaban parte de la **estructura** o del **mecanismo**.

![Impresión de piezas](../recursos/imgs/ImpresionPiezasCatapulta2.jpeg)

Ejes, brazos de conexión y topes en la cama de impresión

![Piezas del mecanismo](../recursos/imgs/PiezasMecanismoImpresas.jpeg)

Brazos lanzadores, brazos de conexión y topes ya impresos

![Piezas por tandas](../recursos/imgs/PiezasCatapultaPorTandas2.jpeg)

Piezas de la estructura y del mecanismo de distintas tandas, organizadas antes del ensamble

### Errores y correcciones

Durante la fabricación y las pruebas tuvimos dos problemas principales:

1. **Se rompieron piezas.** Al disparar, el tope se rompió. Sin el tope, la cuchara se estrellaba por delante contra la estructura y el golpe terminaba rompiendo más piezas.
2. **La impresora falló.** En algunas impresiones dejó de reconocer el filamento y se detuvo a la mitad, por lo que hubo que repetir esas piezas.

![Piezas rotas](../recursos/imgs/PiezasRotas.jpeg)

Piezas que se rompieron: cuchara, tope y brazos

**Corrección:** volvimos a imprimir las piezas que se rompieron con **más paredes**, para que fueran más resistentes a los golpes.

### Resultado

![Catapultas terminadas](../recursos/imgs/CatapultasTerminadas.jpeg)

Las tres catapultas terminadas, en sus dos tamaños

### Archivos del diseño

El archivo comprimido incluye las piezas de la catapulta en dos formatos:

- **Solid:** piezas de SolidWorks (`.SLDPRT`).
- **STL:** modelos para impresión 3D (`.STL`).

[Descargar archivos de la catapulta (ZIP)](../recursos/archivos/Catapulta.zip)

## Conclusiones

En la práctica del escáner 3D aprendimos a pasar un objeto real, en este caso nuestras cabezas, a un modelo digital que se puede editar e imprimir. También vimos que hay que procesar la malla para que el archivo sea manejable.

En el proyecto de las catapultas comprobamos que un modelo que funciona en la computadora puede fallar al usarse. El tope y la cuchara no aguantaron los golpes, y la solución fue reforzar esas piezas con más paredes. Además, imprimir por tandas, usar simetría en el laminador y escalar los modelos nos ayudó a organizar mejor la fabricación y a conseguir más alcance.
