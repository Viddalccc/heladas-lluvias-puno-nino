# Heladas y lluvias en el altiplano de Puno bajo El Niño extraordinario 2026–2027
### Un pronóstico probabilístico con aprendizaje automático

**Curso:** Aprendizaje de Máquina — Universidad Nacional de Juliaca (2026)
**Autor:** Vidal Condori Ccosi

## Pregunta
¿Qué pasará con las lluvias y las heladas en Puno, Juliaca y Mazocruz durante El Niño 2026–2027?

## Datos
| Fuente | Variables | Periodo |
|---|---|---|
| NOAA PSL (ERSST) | Temperatura del mar Niño 1+2 y Niño 3.4 | 1948 – nov 2026 |
| NASA POWER | Lluvia, T mínima, T máxima, humedad, viento, nubosidad (diario) | 1981 – dic 2026 |

## Metodología
- **Modelo A:** pronóstico de la anomalía Niño 1+2 a 12 meses con SARIMA, XGBoost, LSTM y su ensamble. Validación de origen móvil 2010–2025.
- **Modelo B:** probabilidad de temporada seca/normal/lluviosa (dic–mar) y de pocas/normales/muchas heladas (may–set) con Regresión Logística, Random Forest y XGBoost. Evaluación año a año 2001–2026 con RPSS.

## Resultados principales
- Durante El Niño, el ensamble reduce el error de pronóstico en 49 % frente a la persistencia.
- La relación El Niño–lluvias se debilitó desde 2001; las heladas responden a la tendencia de calentamiento, no a El Niño.
- **Pronóstico 2027:** temporada seca más probable (~60 %, confianza baja) y ~80 % de probabilidad de menos heladas (confianza moderada).

## Estructura
- `data/` — datos descargados (CSV)
- `notebooks/heladas_lluvias_puno.ipynb` — notebook completo (Kaggle)

## Cómo ejecutar
Abrir el notebook en Kaggle o Colab con internet activado y ejecutar todo (*Run all*).
