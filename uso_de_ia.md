# Declaración del uso de IA
**Herramienta:** Claude.
**¿Cómo se usó?:** apoyo para explicar conceptos y generar o corregir código en Python. La elección del tema, los datos a analizar y la interpretación de resultados son decisión mía.

## Prompt 1: (13:13)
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

## Prompt 2 (13:28)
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
