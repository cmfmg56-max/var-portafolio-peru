# Conclusiones del proyecto

Datos: precios ajustados diarios de BAP, SCCO, BVN, IFS y SPY (Yahoo Finance) y tipo de cambio interbancario del BCRP. Periodo: 4 ene 2021 a 18 dic 2026. Cartera de USD 100 000.

## 1. Riesgo de la cartera: un mal día cuesta entre USD 3 700 y 4 100
- Volatilidad diaria de 1.61 % (unos 25.6 % anual), más alta que la del S&P 500 por el peso de las mineras y de los bancos peruanos.
- VaR 99 % a 1 día: USD 3 695 (paramétrico) y USD 4 100 (histórico). En 2 o 3 días al año se espera perder más que eso.
- Si ocurre un día así, la pérdida promedio (ES 99 % histórico) es de USD 5 640.
- Por acción, BVN es la más volátil (2.87 % diario) y SPY la más estable (1.07 %). SCCO aporta el mayor VaR individual (USD 1 503), más que BAP, aunque pesa menos en la cartera.

## 2. Colas pesadas: la normal subestima las pérdidas extremas
- La brecha entre el histórico y el paramétrico crece hacia la cola: −4.5 % en el VaR 95 %, +10.9 % en el VaR 99 % y +33.0 % en el ES 99 %.
- El histograma muestra leptocurtosis: un pico más alto que la normal y días con pérdidas cercanas a 7 % y 8 %, que la normal considera casi imposibles.
- El Monte Carlo con normales queda pegado al paramétrico (VaR 99 % de USD 3 709): simular no corrige el problema si se simula con la misma distribución.

## 3. Backtesting: el VaR paramétrico al 99 % no pasa la prueba
- En 1 247 días, el paramétrico al 99 % tuvo 23 excepciones cuando se esperaban 12.5. Kupiec lo rechaza (LR = 7.19, p = 0.007).
- En los últimos 250 días acumula 12 excepciones: zona roja de Basilea. Un banco tendría que cambiar el modelo.
- El histórico al 99 % tuvo 16 excepciones (p = 0.336) y 4 en el último año (zona verde).
- Al 95 % ningún modelo se rechaza. El histórico falla más ahí (75 frente a 62.4 esperadas) porque, con 250 días, su percentil 5 % se apoya en solo 12 observaciones y reacciona lento.
- Las excepciones se agrupan en abril de 2025 y de fines de 2025 a 2026: cuando sube la volatilidad, un VaR con un año de ventana tarda en ajustarse.

## 4. Diversificación y pesos
- La suma de los VaR 99 % individuales es USD 5 022; el de la cartera, USD 3 755. Diversificar reduce el riesgo en 25.2 %.
- Las acciones del mismo sector se mueven juntas: BAP-IFS 0.59 y SCCO-BVN 0.55. SCCO-SPY también es alta (0.50), porque el cobre depende del ciclo global.
- Con pesos iguales, el VaR 99 % baja 3.4 % (paramétrico) y 1.9 % (histórico). Las conclusiones no dependen de los pesos elegidos.

## 5. Riesgo cambiario: el dólar como cobertura natural
- La correlación entre la cartera y el tipo de cambio es −0.36: cuando caen las acciones, el dólar tiende a subir en Lima.
- Medido en soles, la volatilidad baja 6.1 % y el VaR 99 % entre 5.4 % (histórico) y 6.1 % (paramétrico).
- La otra cara: si el sol se apreciara al mismo tiempo que caen las bolsas, la cobertura funcionaría al revés.

## Conclusión general
Para esta cartera, el VaR histórico es el método recomendable al 99 %: captura las colas pesadas y es el único que aprueba Kupiec y el semáforo de Basilea. El paramétrico es aceptable al 95 %, pero subestima el riesgo extremo, justo el que importa para el capital. Como mejora, un VaR con volatilidad EWMA o GARCH y el test de Christoffersen permitirían capturar los racimos de pérdidas que deja ver el backtesting.
