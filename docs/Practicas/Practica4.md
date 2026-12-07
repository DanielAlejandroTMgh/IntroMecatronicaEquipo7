<html>
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Sensores 101</title>
	    <link rel="preconnect" href="https://fonts.googleapis.com"> <!-- Estas lineas de google fonts son para implementar fuentes de texto en la pagina web -->
	    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
	    <link href="https://fonts.googleapis.com/css2?family=Caacupe+One&family=DM+Sans:ital,opsz,wght@0,9..40,100..1000;1,9..40,100..1000&family=Passion+One:wght@400;700;900&display=swap" rel="stylesheet">
        <style type="text/css"> <!-- Estilos para la pagina-->
        h1{
            font-family: 'Passion One', sans-serif;
            font-size: 60px;
            text-align: left;
        }
        h2{
            font-family: 'Caacupe One', sans-serif;
            font-size: 30px;
            text-align: left;
        }
        p.texto{
            font-family: 'DM Sans', sans-serif;
            font-size: 12px;
            text-align: left;
        }
        </style>
    </head>
    <body markdown="1">
        <h1>Sensores 101</h1>
        <h2> Sensor de distancia</h2>
        <a href="../../recursos/videos/VideoSensorDistancia.mp4">
        <img src="../../recursos/imgs/EsquematicoSensorDistancia.png" width="500" height="300">
        </a>
        <p>(hacer click en la imagen ^ para el video)</p>
        <img src="../../recursos/imgs/SensorDistanciaIDE.png">
        <h2>Potenciometro</h2>
        <img src="../../recursos/imgs/PotenciometroIDE.png">
        <h2>Explicación</h2>
        <p class="texto">
        En el código del Sensor de Distancia es un programa que activa un LED dependiendo de la distancia a la que se encuentre la superficie enfrente del sensor. Si la distancia es menor a 50cm, el LED se mantiene prendido, y si al alejar el sensor la distancia es mayor a 50 cm, el LED se apaga. Esto es posible debido a que el sensor emite una onda hacia enfrente, la cual eventualmente rebota de regreso al sensor, y este mide el tiempo que tomo en recibir la onda de regreso. Gracias a eso, podemos calcular la distancia entre el sensor y la superficie en base al tiempo que tardó en regresar la onda.
        <br>En el código del Potenciometro, lo que hace es leer el valor del potenciómetro conectado al pin 34 del ESP32, que es una entrada analógica (ADC1). El ESP32 convierte el voltaje en un valor "crudo" de 0 a 4095, ya que su convertidor analógico-digital es de 12 bits. Ese valor se convierte a voltaje multiplicándolo por 3.3/4095, y además se escala de dos formas: a porcentaje (de 0 a 100) usando la función map, y a ángulo (de 0 a 270°, que es el giro típico de un potenciómetro). Cada 100 ms se imprimen los cuatro valores en el monitor serial, por lo que al girar el potenciómetro se puede ver cómo cambian en tiempo real.</p>
        <h2>Reporte de Fallas</h2>
        <p class="texto">El principal problema fue que la alimentación del sensor no era compatible con la que el ESP32 usaba, pues usaban voltajes diferentes, por lo que tuvimos que usar multiples resistencias de las que teníamos disponibles, y calcular la cadena de resistencias que se aproximara mas a la que se necesitaba para poder adaptar la alimentación</p>
        <h2>Conclusiones</h2>
        <p class="texto">En conclusión, en esta práctica aprendimos a leer sensores con el ESP32. Con el sensor ultrasónico medimos distancias a partir del tiempo que tarda una onda en regresar, y usamos esa medición para tomar una decisión (prender o apagar un LED). Con el potenciómetro leímos una señal analógica y la convertimos a valores útiles como voltaje, porcentaje y ángulo. También vimos que no todos los componentes trabajan con el mismo voltaje que el ESP32, por lo que es necesario adaptar las señales antes de conectarlas.</p>
    </body>
</html>