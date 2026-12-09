# Declaración del uso de IA
**Herramienta:** Claude.
**¿Cómo se usó?:** apoyo para explicar conceptos y generar o corregir código en Python. La elección del tema, los datos a analizar y la interpretación de resultados son decisión mía.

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

**Qué hice con eso:** ejecuté el código en Colab y comprobé que los picos más altos del periodograma tienen un periodo menor a un día, como se esperaba. Comparé mis valores con los publicados y guardé el avance en GitHub.
