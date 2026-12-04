# PRÁCTICA: ESCÁNER 3D Y CATAPULTA

## Introducción

En esta práctica trabajamos en equipo con dos actividades: el escaneo de una figura mediante un escáner 3D y el diseño, fabricación y armado de una catapulta. Ambas actividades nos permitieron aplicar conocimientos de modelado tridimensional, preparación de modelos e impresión 3D.

## 1. Escaneo 3D

### Inicio del escaneo

La actividad comenzó con la organización de los equipos y la preparación del programa **RealityScan / Creality Scan** en la computadora de uno de los integrantes. El profesor explicó el funcionamiento del escáner y comentó que, al escanear cabello, era necesario colocar puntos de referencia para ayudar al sensor a reconocer la superficie y evitar que perdiera el seguimiento.

Durante el escaneo, el programa mostraba advertencias mediante colores:

- **Azul:** el sensor se encontraba lejos de la persona escaneada.
- **Verde:** indicaba una distancia adecuada para recopilar información y reducir la posibilidad de dejar huecos.
- **Amarillo o rojo:** señalaba que la distancia no era adecuada y que podía disminuir la precisión del escaneo.

Si el escáner perdía el seguimiento, era necesario regresar a una posición que pudiera reconocer para continuar el proceso sin generar capas duplicadas o desalineadas.

![Proceso de escaneo en el programa](imagenes_escaner_catapulta/escena_01.jpeg)

Proceso de escaneo 

### Procesamiento y reparación de la malla

Al terminar el escaneo, procesamos los archivos en el programa para reducir el ruido y obtener una superficie más uniforme, procurando cerrar los espacios vacíos. Para este ajuste se utilizaron los siguientes parámetros:

- **Resolución:** 0.5 mm.
- **Eliminación de ruido:** 50 %.

Después, la nube fusionada se convirtió en una malla poligonal con estos valores:

- **Cantidad de triángulos:** 0.2 M, buscando un equilibrio entre el detalle y la fluidez del procesamiento.
- **Suavizado de malla:** medio.
- **Suavizado de límites:** medio.
- **Eliminar piezas aisladas:** 5 %.
- **Rellenar agujeros pequeños:** activado.
- **Totalmente cerrado:** desactivado.

![Reparación de la pieza en el programa de escaneo](imagenes_escaner_catapulta/escena_02.jpeg)

Proceso de reparacion de cara en el programa 

![Pieza reparada](imagenes_escaner_catapulta/escena_03.jpeg)

Proceso de reparado ya terminado.

### Preparación del modelo para impresión

Después de reparar la malla, intentamos importar el archivo a SolidWorks. Sin embargo, el tamaño del modelo hacía que la computadora trabajara con dificultad, por lo que también utilizamos **Bambu Lab Studio** para preparar la impresión.

En SolidWorks se organizaron los componentes y se buscó una base para colocar la figura. Se utilizó la herramienta **Combinar** para agrupar los componentes y manipularlos en conjunto. También se ajustó la cabeza a un valor de 50 para centrarla y mantener una proporción adecuada respecto a la base.

Mediante la herramienta de ensamblaje se seleccionaron las caras correspondientes para acoplar las piezas. Además, se colocaron soportes estructurales para sostener las zonas con voladizos, como el rostro, el mentón, la nariz y las orejas.

![Colocación de la figura en la base](imagenes_escaner_catapulta/escena_04.png)

Fusion de la base con la cara de la persona.

Para revisar el comportamiento de los soportes y las proporciones del ensamble, se realizó primero una impresión con boquilla de **0.4 mm**. Aunque tomó menos tiempo, las líneas de capa se notaban en las facciones del rostro. Para la impresión final se utilizó una boquilla de **0.2 mm**; el tiempo aumentó, pero se obtuvo una mejor calidad de detalle.

![Comparación de los resultados](imagenes_escaner_catapulta/escena_05.png)

Comparacion de dos impresiones diferentes.

![Impresión realizada con boquilla de 0.4 mm](imagenes_escaner_catapulta/escena_06.jpeg)

Figura final ya impresa y con el tamaño requerido.

## 2. Diseño y fabricación de la catapulta

### Requerimientos y diseño

Como parte del mismo proyecto, el profesor solicitó diseñar y construir una catapulta para realizar una prueba de funcionamiento. Los requerimientos indicados fueron:

- **Precisión.**
- **Distancia:** alcanzar 12 metros.

En equipo compartimos propuestas y revisamos cómo funcionaban las catapultas para identificar qué aspectos podían ayudar a mejorar el alcance. Después de definir una idea, diseñamos el modelo y sus componentes en **SolidWorks**. Se decidió fabricar las piezas mediante impresión 3D por practicidad.

![Impresión de las piezas de la catapulta](imagenes_escaner_catapulta/escena_07.jpeg)

Proceso de impresion 3D.

### Pruebas y ajustes

Durante la fabricación tuvimos algunos intentos fallidos. En ciertas ocasiones, la impresora dejó de detectar el filamento y detuvo la impresión antes de terminar. También surgieron dificultades al ensamblar la catapulta, principalmente por aplicar demasiada tensión.

![Piezas que presentaron fallas](imagenes_escaner_catapulta/escena_08.jpeg)

Piezas fallidas en 3D.

Al probar la catapulta armada, la fuerza generada por la pala al golpear otra parte de la estructura provocaba que esta se rompiera. Para corregirlo, aumentamos el número de paredes de la pala con el objetivo de hacerla más resistente al impacto.

![Piezas utilizadas en la catapulta](imagenes_escaner_catapulta/escena_09.jpeg)

Piezas finales para la catapulta.

### Preparación e integración de las piezas

Las piezas se organizaron en **Bambu Lab Studio** para preparar su impresión. En el ensamble final se corrigieron los problemas detectados durante las pruebas y se realizaron impresiones de diferentes tamaños para ajustar el conjunto a los requerimientos del proyecto.

![Piezas acomodadas en Bambu Lab Studio](imagenes_escaner_catapulta/escena_10.jpeg)

Piezas acomodadas en Bambu Lab Studio.

![Piezas del ensamble](imagenes_escaner_catapulta/escena_11.jpeg)

Ensamble de la catapulta final.

![Catapultas terminadas en diferentes tamaños](imagenes_escaner_catapulta/escena_12.jpeg)

Catapultas terminadas de diferentes tamaños.

### Archivos del diseño

Se adjunta un archivo comprimido con los componentes de la catapulta en dos formatos:

- **Solid:** archivos de piezas de SolidWorks (`.SLDPRT`).
- **STL:** modelos exportados para impresión 3D (`.STL`).

[Descargar archivos de la catapulta (ZIP)](archivos/Catapulta.zip)

## Conclusiones

En esta práctica aplicamos conocimientos desarrollados durante el semestre y aprendimos a convertir un objeto físico en un modelo digital mediante el escaneo 3D. Este procedimiento permite trasladar objetos reales a un entorno virtual con un nivel de detalle útil para su edición y fabricación.

En la construcción de la catapulta enfrentamos dificultades relacionadas con la impresión, el ensamble y la tensión del mecanismo. A partir de las pruebas identificamos los puntos débiles y realizamos ajustes, como reforzar la pala para evitar que se rompiera durante el impacto. La actividad nos permitió comprender la importancia de probar, evaluar y mejorar un diseño antes de considerarlo terminado.
