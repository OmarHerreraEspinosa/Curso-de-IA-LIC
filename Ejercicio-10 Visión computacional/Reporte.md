**Reporte predicción de imágenes con YOLO**

En esta actividad utilicé YOLOv8 para detectar objetos en diferentes imágenes. Primero ejecuté el código original en Google Colab para ver qué resultados obtenía antes de utilizar mi propia imagen.

En la imagen de Zidane se detectaron dos personas y una corbata, mientras que en la imagen del autobús se detectaron cuatro personas y un autobús.

Para realizar el ejercicio elegí una imagen de tres jugadores del Barcelona, el tridente MSN. Al ejecutar la predicción mediante CLI, se detectaron cuatro personas, ya que también se reconoció a una persona que estaba al fondo. En cambio, al ejecutar la predicción mediante Python, solamente se detectaron los tres jugadores.

También pude observar que algunos elementos, como la portería y los escudos de las camisetas, no fueron detectados porque no son clases que reconoce el conjunto de datos COCO. En el caso de las personas del fondo, considero que no fueron detectadas debido a que se ven pequeñas y poco claras.

Al comparar las dos predicciones de mi imagen, observé que no fueron completamente iguales, ya que cambió la cantidad de personas detectadas y algunos valores de confianza. Esto posiblemente se deba al entrenamiento de tres épocas que se realizó antes de la predicción con Python.

En general, esta actividad me permitió conocer cómo funciona YOLO y observar que los resultados pueden variar incluso cuando se utiliza la misma imagen.