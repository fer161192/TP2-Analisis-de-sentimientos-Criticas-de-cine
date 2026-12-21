# Análisis de Sentimientos en Críticas de Cine (Español)

Este trabajo fue realizado en un TP grupal para la materia llamada Ciencia de Datos en la carrera de Ingeniería en Informática de la UBA. 

## Objetivo
Clasificar reseñas como positivas/negativas usando NLP

## Enfoque
Se entrenaron y compararon múltiples modelos, incluyendo ensambles (stacking) 
combinando los mejores clasificadores base.

## Modelos evaluados
- Bayes Naive, Random Forest, XGBoost, Red Neuronal
- 6 variantes de ensamble Stacking (distintos estimadores finales)

## Resultado
🏆 El mejor clasificador fue **Stacking 6** (estimador final: MLPClassifier), 
con [métrica clave, ej: accuracy/F1 de X%]

## Tecnologías
Python, Scikit-learn, XGBoost, [NLTK/spaCy adicionales], Pandas

## Informe completo
Ver [7506R_TP2_GRUPO27_CHP1_REPORTE.pdf](link) para el detalle metodológico completo.


