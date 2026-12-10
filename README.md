# Detección de exoplanetas con Python

La idea de este proyecto es utilizar Python para analizar datos reales de estrellas y buscar posibles señales que indiquen la presencia de exoplanetas.

Partiendo de ¿por qué a veces disminuye el brillo de una estrella? Una posible explicación es que un planeta pase frente a ella y bloquee una pequeña parte de su luz.

Se utilizan datos recopilados por el telescopio espacial TESS de la NASA para analizar las variaciones de brillo de algunas estrellas.

## Plan

- Investigar cómo funcionan las estrellas y por qué puede variar su brillo
- Recopilar datos de al menos tres estrellas
- Analizar sus curvas de luz con Python buscando disminuciones periódicas de luminosidad, para identificar posibles señales de tránsito
- Comparar e interpretar resultados

Una de las estrellas seleccionadas tiene exoplanetas confirmados y se usa como referencia para comprobar el procedimiento.

La idea es construir un pequeño programa que ayude a identificar posibles candidatos a exoplanetas. No se pretende confirmar nuevos planetas, sino encontrar señales interesantes que puedan estudiarse posteriormente.

## Estrellas analizadas

- **WASP-18:** estrella con un planeta confirmado, usada como referencia.
- **TOI-1032 y TOI-1106:** candidatos a planeta de TESS (aún sin confirmar).

Los datos son curvas de luz de TESS con cadencia de 2 minutos, procesadas por el SPOC. Los resultados y su interpretación están en el reporte.

## Archivos

- `proyecto_exoplanetas.ipynb`: notebook con todo el análisis.
- `progreso.md`: registro de avances del trabajo.
- `uso_de_ia.md`: declaración y registro del uso de inteligencia artificial.

## Cómo ejecutarlo

1. Abre el notebook en Google Colab: [Abrir en Colab]
https://colab.research.google.com/github/JPablo4/Deteccion-Exoplanetas-python/blob/main/proyecto_exoplanetas.ipynb
2. Ejecuta las celdas en orden. La primera instala `lightkurve`.
3. Se necesita conexión a internet, porque los datos se descargan de MAST (el archivo de la NASA).

## Reporte

[Reporte en Overleaf (solo lectura)]([ENLACE])

## Nota

Los resultados son señales compatibles con tránsitos de posibles planetas, no descubrimientos confirmados.
