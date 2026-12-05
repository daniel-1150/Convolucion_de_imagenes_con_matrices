Convolución de imágenes con matrices

Proyecto de investigación: aplicación de las operaciones matriciales en Inteligencia Artificial (filtros de imágenes y redes neuronales convolucionales).

Qué hace:

Una imagen en escala de grises es una matriz de números. Un filtro (kernel) es una matriz pequeña de 3x3 que se desliza por la imagen: en cada posición se multiplican los números que coinciden y se suman. Ese resultado es un píxel de la imagen nueva.

El programa:

Carga una imagen y la convierte a escala de grises (matriz de números de 0 a 255).
Le aplica cuatro filtros: desenfoque, nitidez y detección de bordes verticales y horizontales (Sobel).
Calcula la magnitud de los bordes combinando los dos filtros de Sobel.
Guarda una gráfica con la imagen original y el resultado de cada filtro.
Cómo se calcula

Requisitos:
Python 3
numpy
matplotlib

pip install numpy matplotlib

Cómo ejecutarlo:
Copia tu imagen (JPG o PNG) en la misma carpeta que convolucion.py y llámala imagen.png. Si tiene otro nombre, cámbialo en la función cargar_imagen(ruta="imagen.png").

Ejecuta:
python convolucion.py
Resultado

En la consola se imprime el tamaño de la matriz de la imagen y el tamaño después de aplicar un kernel 3x3 (pierde 2 píxeles de alto y 2 de ancho).

Se crea el archivo resultados.png con seis paneles: original, desenfoque, nitidez, bordes verticales, bordes horizontales y magnitud de los bordes.

Archivos
convolucion.py: el código.
imagen.png: la imagen que se procesa.
resultados.png: la gráfica que genera el programa.
