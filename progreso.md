# Progreso
### 1.- Descarga de datos y gráfica de la primer estrella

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
### 2.- Limpieza, normalización y aplanamiento de la cura de luz de WASP-18

```python
# 1. Limpiar: quitar valores vacíos y puntos exageradamente altos (ruido)
lc_limpia = lc.remove_nans().remove_outliers(sigma_upper=4, sigma_lower=20)

# 2. Normalizar: dejar el brillo promedio de la estrella en 1
lc_norm = lc_limpia.normalize()

# 3. Quitar la tendencia lenta de la estrella (ventana de ~1.4 días)
lc_plana = lc_norm.flatten(window_length=1001)

# 4. Promediar en bloques para reducir el ruido (bloques de ~15 minutos)
lc_bin = lc_plana.bin(time_bin_size=0.01)

# Comparar antes y después
fig, ejes = plt.subplots(2, 1, figsize=(12, 7), sharex=True)
lc_norm.scatter(ax=ejes[0], s=1, label="Normalizada")
lc_bin.scatter(ax=ejes[1], s=4, label="Aplanada y promediada")
plt.show()
```
### 3.- Aplico BLS para detectar el periodo del tránsito en WASP-18

```python
# Preparar los datos para BLS (sin valores vacíos)
lc_bls = lc_bin.remove_nans()
t = lc_bls.time.value
y = lc_bls.flux.value
dy = np.full_like(y, np.std(y))

# Probar muchos periodos posibles (en días) y varias duraciones de tránsito
periodos = np.linspace(0.5, 5, 20000)
duraciones = np.array([0.02, 0.04, 0.06, 0.08, 0.10, 0.12, 0.16, 0.20, 0.30])

bls = BoxLeastSquares(t, y, dy)
resultado = bls.power(periodos, duraciones)

# Quedarnos con la mejor señal
i = np.argmax(resultado.power)
periodo = resultado.period[i]
t0 = resultado.transit_time[i]
profundidad = resultado.depth[i]
duracion = resultado.duration[i]

print(f"Periodo: {periodo:.4f} días")
print(f"Profundidad: {profundidad*100:.2f} % del brillo")
print(f"Duración del tránsito: {duracion*24:.1f} horas")

# Gráfica 1: periodograma (qué periodo encaja mejor)
plt.figure(figsize=(10, 4))
plt.plot(resultado.period, resultado.power)
plt.axvline(periodo, color="r", alpha=0.4)
plt.xlabel("Periodo (días)")
plt.ylabel("Potencia BLS")
plt.show()

# Gráfica 2: curva doblada sobre el periodo encontrado
lc_doblada = lc_plana.fold(period=periodo, epoch_time=t0)
ax = lc_doblada.scatter(s=1, alpha=0.3)
lc_doblada.bin(time_bin_size=0.005).scatter(ax=ax, s=8, color="r")
plt.show()
```
### 4.- Estimo el radio del planeta a partir de la profundidad del tránsito

```python
# Radio de la estrella en radios solares (valor aproximado de la literatura)
radio_estrella_sol = 1.23

# Fuerza de la señal: qué tan por encima del ruido está la profundidad
print(f"Señal/ruido de la profundidad: {resultado.depth_snr[i]:.1f}")

# Estimar el tamaño del planeta
razon = np.sqrt(profundidad)                    # radio planeta / radio estrella
radio_planeta_sol = razon * radio_estrella_sol  # en radios solares
radio_planeta_jup = radio_planeta_sol * 9.73    # 1 radio solar ≈ 9.73 radios de Júpiter

print(f"Radio del planeta / radio de la estrella: {razon:.3f}")
print(f"Radio estimado del planeta: {radio_planeta_jup:.2f} radios de Júpiter")
```

### 5.- Creo un código basado en lo anterior para analizar otras estrellas
### 6.- Detecté que la señal/ruido salía en 0.1, faltaba pasar las incertidumbres a BLS y lo corregí dejando lista una versión final

```python
def analizar_estrella(nombre, radio_estrella_sol=None, periodo_min=0.5, periodo_max=8, mostrar_proceso=True):
    print(f"=== Analizando {nombre} ===")

    # 1. Buscar y descargar datos de TESS
    resultados = lk.search_lightcurve(nombre, mission="TESS", author="SPOC", exptime=120)
    if len(resultados) == 0:
        print("No se encontraron datos de TESS (2 min) para esta estrella.")
        return None
    print(resultados)
    lc = resultados[0].download()

    # 2. Limpiar, normalizar, aplanar y promediar
    lc_norm = lc.remove_nans().remove_outliers(sigma_upper=4, sigma_lower=20).normalize()
    lc_plana = lc_norm.flatten(window_length=1001)
    lc_bin = lc_plana.bin(time_bin_size=0.01).remove_nans()
    if mostrar_proceso:
        fig, ejes = plt.subplots(3, 1, figsize=(12, 9), sharex=True)
        lc.plot(ax=ejes[0], linewidth=0.5)
        ejes[0].set_title(f"{nombre}: curva original")
        lc_norm.plot(ax=ejes[1], linewidth=0.5)
        ejes[1].set_title("Limpia y normalizada")
        lc_bin.plot(ax=ejes[2], linewidth=0.5)
        ejes[2].set_title("Aplanada y promediada")
        plt.show()

    # 3. Buscar el tránsito con BLS
    t = lc_bin.time.value
    y = lc_bin.flux.value
    dy = np.full_like(y,np.std(y)) #incertidumbre aproximada de cada punto
    periodos = np.linspace(periodo_min, periodo_max, 30000)
    duraciones = np.array([0.02, 0.04, 0.06, 0.08, 0.10, 0.12, 0.16, 0.20, 0.30])
    res = BoxLeastSquares(t, y, dy).power(periodos, duraciones)

    i = np.argmax(res.power)
    periodo = res.period[i]
    t0 = res.transit_time[i]
    profundidad = res.depth[i]
    duracion = res.duration[i]

    print(f"Periodo: {periodo:.4f} días")
    print(f"Profundidad: {profundidad*100:.3f} % del brillo")
    print(f"Duración del tránsito: {duracion*24:.1f} horas")
    print(f"Señal/ruido de la profundidad: {res.depth_snr[i]:.1f}")

    # 4. Estimar el tamaño del planeta (solo si das el radio de la estrella)
    if radio_estrella_sol is not None:
        razon = np.sqrt(profundidad)
        radio_jup = razon * radio_estrella_sol * 9.73
        print(f"Radio del planeta / radio de la estrella: {razon:.3f}")
        print(f"Radio estimado del planeta: {radio_jup:.2f} radios de Júpiter")

    # 5. Gráficas: periodograma y curva doblada
    plt.figure(figsize=(10, 4))
    plt.plot(res.period, res.power)
    plt.axvline(periodo, color="r", alpha=0.4)
    plt.title(f"{nombre}: periodograma BLS")
    plt.xlabel("Periodo (días)")
    plt.ylabel("Potencia BLS")
    plt.show()

    doblada = lc_plana.fold(period=periodo, epoch_time=t0)
    ax = doblada.scatter(s=1, alpha=0.3)
    doblada.bin(time_bin_size=0.005).scatter(ax=ax, s=8, color="r")
    plt.title(f"{nombre}: curva doblada")
    plt.show()

    return {"estrella": nombre, "periodo": periodo,
            "profundidad": profundidad, "duracion_horas": duracion * 24}
```

para iniciar el análisis: 

```python
r2 = analizar_estrella("TOI-1032", radio_estrella_sol=2.33837008476257)
r3 = analizar_estrella("TOI-1106", radio_estrella_sol=4.94)
```

### 7.- Paso a analizar e interpretar resultados y generar el reporte
