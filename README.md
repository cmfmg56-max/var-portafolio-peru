# VaR de un portafolio de acciones peruanas

Medición del riesgo de mercado de una cartera de USD 100 000 en acciones ligadas al Perú, con tres métodos de **Value at Risk (VaR)** y **Expected Shortfall (ES)**, primero en Excel y luego en Python, validados con un **backtesting de 1 247 días**. La pregunta: **¿cuánto puede perder esta cartera en un mal día, y qué método lo mide mejor?**

**Stack:** Excel (MMULT, PERCENTIL) · Python (pandas, NumPy, SciPy, Matplotlib) · API del BCRP

**Periodo:** 4 ene 2021 a 18 dic 2026 (1 497 rendimientos diarios)

![Distribución de rendimientos y VaR](img/histograma_var.png)

## Hallazgos principales

1. **La normal subestima las pérdidas extremas.** Al 95 % los métodos casi coinciden, pero al 99 % el VaR histórico (USD 4 100) es 11 % mayor que el paramétrico (USD 3 695), y el ES histórico (USD 5 640) es 33 % mayor. Los rendimientos tienen colas más pesadas que una normal.
2. **El backtesting rechaza el VaR paramétrico al 99 %.** Falló 23 veces en 1 247 días cuando se esperaban 12.5: el test de Kupiec lo rechaza (p = 0.007) y en el último año cae en la **zona roja** de Basilea (12 excepciones). El VaR histórico pasa ambas pruebas (p = 0.336, zona verde).
3. **Diversificar reduce el riesgo en 25 %.** La suma de los VaR individuales es USD 5 022; el de la cartera, USD 3 755.
4. **El dólar es una cobertura natural para un inversionista peruano.** La cartera y el tipo de cambio tienen correlación de −0.36: medido en soles, el VaR 99 % es entre 5 % y 6 % menor.

**Conclusión:** para esta cartera, el VaR histórico es el método recomendable al 99 %. El paramétrico solo es confiable al 95 %. Detalle en [conclusiones.md](conclusiones.md).

## Cartera

| Ticker | Empresa | Sector | Peso |
| --- | --- | --- | --- |
| BAP | Credicorp | Banca | 30 % |
| SCCO | Southern Copper | Minería (cobre) | 25 % |
| BVN | Buenaventura | Minería (oro y plata) | 15 % |
| IFS | Intercorp Financial Services | Banca | 15 % |
| SPY | ETF del S&P 500 | Mercado de EE. UU. | 15 % |

Los pesos son un supuesto con criterio, no una optimización: banca 45 %, minería 40 % y EE. UU. 15 %, y dentro de cada sector pesa más la empresa más grande. Con pesos iguales (20 % cada uno) el VaR 99 % cambia menos de 4 %, así que las conclusiones no dependen de esta elección.

## Resultados

VaR y ES en USD, cartera de USD 100 000:

| Medida | Paramétrico | Histórico | Monte Carlo |
| --- | --- | --- | --- |
| VaR 95 % 1 día | 2 595 | 2 480 | 2 618 |
| VaR 99 % 1 día | 3 695 | 4 100 | 3 709 |
| VaR 99 % 10 días | 11 686 | 12 964 | 11 727 |
| ES 95 % 1 día | 3 270 | 3 655 | 3 276 |
| ES 99 % 1 día | 4 242 | 5 640 | 4 169 |

Backtesting con ventana móvil de 250 días (1 247 días evaluados):

| Modelo | Excepciones | Esperadas | Kupiec (p-valor) | Basilea, último año |
| --- | --- | --- | --- | --- |
| Paramétrico 95 % | 65 | 62.4 | 0.732, no se rechaza | — |
| Histórico 95 % | 75 | 62.4 | 0.111, no se rechaza | — |
| Paramétrico 99 % | 23 | 12.5 | **0.007, se rechaza** | **Roja (12)** |
| Histórico 99 % | 16 | 12.5 | 0.336, no se rechaza | Verde (4) |

![Backtesting del VaR 99 %](img/backtesting_var.png)

## Estructura del repositorio

| Archivo | Contenido |
| --- | --- |
| `notebooks/01_descargar_precios.ipynb` | Descarga de precios ajustados con `yfinance` |
| `excel/var_portafolio.xlsx` | VaR paramétrico e histórico, ES, matrices de covarianzas y correlaciones |
| `notebooks/02_var_python.ipynb` | Réplica del Excel (coincide al centavo), Monte Carlo, diversificación y sensibilidad |
| `notebooks/03_backtesting.ipynb` | Ventana móvil, test de Kupiec, semáforo de Basilea y riesgo cambiario |
| `data/precios.csv` | Precios ajustados diarios de los 5 activos |
| `data/tipo_cambio_diario.csv` | Tipo de cambio interbancario venta del BCRP (serie PD04640PD) |
| `img/` | Gráficos del README |

## Metodología

- **Rendimientos logarítmicos** diarios, ln(Pₜ / Pₜ₋₁). El de la cartera es el promedio ponderado por los pesos.
- **Paramétrico:** VaR = (z·σ − μ) × V, con σ² = wᵀΣw a partir de la matriz de covarianzas.
- **Histórico:** percentil 5 % o 1 % de los rendimientos reales de la cartera.
- **Monte Carlo:** 10 000 escenarios normales correlacionados con la descomposición de Cholesky (semilla 42).
- **ES:** pérdida promedio en los días que superan el VaR.
- **10 días:** regla de la raíz del tiempo (× √10).
- **Backtesting:** VaR calculado cada día solo con los 250 días anteriores; test de Kupiec (POF) y semáforo de Basilea (verde 0-4, amarilla 5-9, roja 10 o más excepciones).
- **Riesgo cambiario:** rendimiento en soles = rendimiento en dólares + variación del tipo de cambio, solo en días con dato en Nueva York y en Lima.

## Limitaciones y mejoras posibles

- Las excepciones llegan en racimos (abril de 2025, fines de 2025 a 2026). El test de **Christoffersen** mediría esa dependencia, que Kupiec no ve.
- El VaR histórico se mueve en escalones por el efecto fantasma de la ventana. Un VaR con **volatilidad EWMA o GARCH** reaccionaría más rápido.
- El Monte Carlo usa normales, así que no corrige las colas pesadas. Simular con una **t de Student** sería el siguiente paso.

## Cómo reproducirlo

1. Abrir los notebooks en Google Colab. Leen `data/precios.csv` directamente desde este repositorio; el tipo de cambio se descarga de la API del BCRP.
2. Ejecutarlos en orden: `01` (opcional, los datos ya están incluidos), `02` y `03`.
3. El Excel no necesita nada extra: todas las hojas se recalculan desde la hoja *Precios*.

## Autor

Carlos Manuel · [LinkedIn](https://www.linkedin.com/in/carlosmanuelq)
Fuentes de datos: Yahoo Finance (precios) y [BCRPData](https://estadisticas.bcrp.gob.pe/estadisticas/series/) (tipo de cambio)
