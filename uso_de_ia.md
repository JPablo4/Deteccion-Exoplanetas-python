# Declaración del uso de IA
**Herramienta:** Claude.
**¿Cómo se usó?:** apoyo para explicar conceptos y generar o corregir código en Python. La elección del tema, los datos a analizar y la interpretación de resultados son decisión mía.

# 9/12/2026
## Prompt (13:13)
**Lo que pedí:** cómo preparar el colab para empezar a programar? es decir, qué librerías o códigos hacen falta y cómo guardarlo en github, se gurdará solo el avance el código en github?

**Respuesta de la IA:** No, el código no se guarda solo en GitHub. Colab guarda automáticamente en tu Google Drive, pero eso no crea historial en GitHub. Cada avance se sube a mano, y cada subida queda como un commit.

1. Primera celda de preparación
Colab ya trae numpy, matplotlib y astropy, solo falta lightkurve:
```python
!pip install lightkurve

import numpy as np
import matplotlib.pyplot as plt
import lightkurve as lk
from astropy.timeseries import BoxLeastSquares
```

**Lo que hice:** Instalar la librería faltante y declarar las que se usarán

## Prompt (13:28)
**Lo que pedí:** Listo, ahora que sigue?

**Respuesta de la IA:** Ahora viene la parte divertida: descargar los datos.

En una celda nueva (botón + Código) pega esto y ejecútala:
```python
# Buscar observaciones de TESS para WASP-18 (una estrella con un planeta ya confirmado)
resultados = lk.search_lightcurve("WASP-18", mission="TESS", author="SPOC", exptime=120)
print(resultados)

# Descargar la primera curva de luz de la lista
lc = resultados[0].download()

# Graficar el brillo de la estrella a lo largo del tiempo
lc.plot()
plt.show()
```

**Lo qué hice:** Copiar y ejecutar el código generado revisando que funcione correctamente

### Prompt (13:50)
**Lo que pedí:** "ya la ejecuté se ve una gráfica con mucho ruido y ya la guardé en github" (después de ejecutar la descarga de la curva de luz de WASP-18).

**Lo que respondió la IA (resumido):** que el ruido es normal porque los datos aún no están limpios, y me dio un bloque de código con cuatro pasos: quitar valores vacíos y atípicos, normalizar el brillo, quitar la tendencia lenta de la estrella con `flatten` y promediar en bloques de unos 15 minutos con `bin`. También me explicó para qué sirve cada paso.

**Qué hice con eso:** ejecuté el código en Colab y comprobé que la gráfica quedó como se esperaba, con las caídas de brillo más claras. El código completo quedó guardado en el notebook de GitHub.

### Prompt (13:57)
**Lo que pedí:** primero pedí seguir con el análisis después de limpiar la curva de luz. Después, tras ejecutar el código, pregunté: "si, salen los picos más grandes con un periodo de menos de un día, eso es correcto?"

**Lo que respondió la IA:** me dio un bloque de código que aplica BLS (`BoxLeastSquares` de astropy) para encontrar el periodo, la profundidad y la duración del tránsito, y que dibuja el periodograma y la curva doblada sobre el periodo encontrado. Después, para verificar mi resultado, buscó los valores publicados de WASP-18 b: un periodo de unos 0.94 días, una caída de brillo cercana al 1 % y una duración de unas 2.1 horas. También me explicó que en el periodograma pueden aparecer picos más pequeños en la mitad y el doble del periodo real (armónicos).

**Qué hice con eso:** ejecuté el código en Colab y comprobé que los picos más altos del periodograma tienen un periodo menor a un día, como se esperaba.

### Prompt (14:20)
**Lo que pedí:** "Ahora si continuemos, sigue calcular el radio, cómo se haría en el código?" 

**Lo que respondió la IA:** me propuso el paso de interpretación y me dio un bloque de código que calcula la señal/ruido de la profundidad y estima el tamaño del planeta: la raíz cuadrada de la profundidad da la razón entre el radio del planeta y el de la estrella, y al multiplicarla por el radio de la estrella (un valor aproximado de la literatura) se obtiene el radio del planeta en radios de Júpiter. También me indicó que debería compararlo con los valores publicados y que el método es simple porque, por ejemplo, ignora el oscurecimiento del borde de la estrella.

**Qué hice con eso:** ejecuté el código en Colab y obtuve una estimación del radio del planeta

### Prompt (17:20)
**Lo que pedí:** Solo salieron 4 gráficas sin las de la curva original, la normalización y el aplanado, qué hago para que muestre las gráficas del proceso?

**Lo que respondió la IA:** Me explicó que la celda que solo define la función no muestra nada hasta que se llama, y cómo comprobar si la función existe. Después confirmó que la función solo dibujaba el periodograma y la curva doblada, y me dio un bloque de código para agregar tres gráficas del proceso (original, normalizada y aplanada).

**Qué hice con eso:** Ejecuté la función y obtuve las gráficas faltantes.

## **Nota:** A partir de aquí, por la prisa, dejé de anotar las horas y las entradas siguientes las redacté después, a partir del historial de la conversación, agrupando varias consultas parecidas en una sola entrada. El orden de las entradas corresponde al orden real de las consultas sin omitir ninguna etapa del trabajo.

### Prompt
**Lo que pedí:** "A partir de ese punto ayudame a avanzar rápido, después de cada respuesta me preguntas si tengo dudas y si no, generarame la entrada del registro de prompts para añadirla a uso de ia en github".

**Lo que respondió la IA:** aceptó ese flujo y desde entonces redactó las entradas del registro a partir de la conversación, recordándome que debía revisar que la parte de "Qué hice con eso" fuera cierta y completarla con lo que realmente hice.

**Qué hice con eso:** copié las entradas generadas, las revisé, corregí lo que no coincidía con lo que hice y las pegué en el registro. Esto significa que el texto de varias entradas fue redactado por la IA y revisado por mí.

### Prompt
**Lo que pedí:** "oye, pero la gráfica original de cada estrella solo son puntitos y no se ven rayas como las de WASP-18 a qué se debe?"

**Lo que respondió la IA:** que la diferencia venía del código: en WASP-18 se usó `lc.plot()`, que une los puntos con una línea, y en las gráficas del proceso se usó `.scatter()`, que dibuja solo puntos. Me dio una versión con `plot` y `linewidth=0.5`.

**Qué hice con eso:** cambié scatter por plo` en las gráficas del proceso y volví a ejecutar la función.

### Prompt
**Lo que pedí:** "Noté que faltó agregar esto al código las líneas de señal/ruido y radio del planeta que vi en la celda de WASP-18".

**Lo que respondió la IA:** Aclaró que esas líneas sí estaban en la función, pero detectó un error suyo: la señal/ruido salía en 0.1 porque el código que me dio no le pasaba las incertidumbres (`dy`) a BLS. Me indicó cómo corregirlo.

**Qué hice con eso:** Corregí la función y en la celda de WASP-18, y volví a ejecutar. La señal/ruido de WASP-18 pasó a 49.

### Prompt
**Lo que pedí:** pegué los resultados corregidos de las tres estrellas, mostré mi celda de WASP-18 y pregunté dónde cambiar las duraciones. Después noté que faltaba la línea "Radio del planeta / radio de la estrella" en dos estrellas.

**Lo que respondió la IA:** interpretó los resultados (WASP-18 validó el método, TOI-1032 fue una señal fuerte y TOI-1106 una señal débil e inestable). Me indicó cambiar la lista de duraciones en la celda de WASP-18 y en la función, y reconoció que había olvidado imprimir la razón de radios en la función, con el bloque corregido. Me advirtió de no seguir moviendo parámetros hasta obtener un resultado "bonito".

**Qué hice con eso:** cambié la lista de duraciones, corregí el bloque del radio y volví a ejecutar las tres estrellas.

### Prompt
**Lo que pedí:** "cómo comparamos los datos medidos con los reportados en el TESS?"

**Lo que respondió la IA:** me dio la función `comparar` para calcular la diferencia entre mis resultados y los de la tabla, y me explicó qué columnas buscar. Con los datos, concluyó que TOI-1032 coincidía (periodo con 0.05 % de diferencia, profundidad 31 % menor) y que TOI-1106 no se había recuperado. Reconoció que el rango de búsqueda de la función llegaba solo hasta 8 días, mientras que el periodo de la tabla es de 11.11 días, y me indicó volver a correrla con `periodo_max=15`. Como la nueva corrida repitió el mismo resultado, propuso una búsqueda dirigida y revisar los sectores usados.

**Qué hice con eso:** ejecuté comparar con los valores de la tabla y repetí la corrida de TOI-1106 con el rango ampliado, el resultado no coincidió con el periodo de la tabla, así que lo registré como no recuperado.

## Resumen del apoyo de la IA en la redacción del reporte

Por falta de tiempo, en la etapa final usé la IA para redactar buena parte del reporte: me dio borradores que yo revisé y corregí.

- **Estructura y formato:** adaptar la plantilla de mis reportes de laboratorio, revisar el código LaTeX y acomodar figuras, tabla y anexos.
- **Preguntas de investigación:** me propuso varias y yo elegí tres y las ajusté a mi trabajo.
- **Marco teórico:** parafrasear textos extensos de las fuentes que yo seleccioné y acomodar la bibliografía.
- **Redacción de secciones a partir de mis resultados:** borradores de la metodología, los resultados, la discusión y conclusiones, el resumen y los anexos, que revisé y ajusté. La introducción y la subsección del método de tránsito las escribí yo, y la IA solo me señaló correcciones.
- **Revisión de contenido:** señaló imprecisiones en mi introducción y en las citas.

Los resultados del análisis son míos, revisé las conclusiones y verifiqué las referencias; también corregí errores que la IA cometió durante el trabajo.
