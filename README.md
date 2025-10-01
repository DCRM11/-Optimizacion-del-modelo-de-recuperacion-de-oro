⚒️ Optimización del modelo de recuperación de oro

📌 Propósito del proyecto

Simular el proceso de recuperación de oro en una planta de flotación y purificación, desarrollando un modelo predictivo que estime con precisión la recuperación en las etapas rougher y final, utilizando métricas específicas como sMAPE.

📝 Descripción

Este proyecto aborda el proceso tecnológico de extracción de oro, desde la flotación inicial (rougher) hasta la purificación final. Se busca construir un modelo que prediga la recuperación del oro en ambas etapas, utilizando datos sintéticos que incluyen parámetros físico-químicos, reactivos y condiciones operativas. La métrica principal de evaluación es el sMAPE, que permite medir el error relativo de forma simétrica.

💻 Funcionalidades

📊 Análisis exploratorio

• 	Exploración de la estructura del dataset.

• 	Identificación de distribuciones clave y relaciones entre variables.

• 	Detección de valores faltantes y anomalías.

🧹 Limpieza de datos

• 	Comparación de distribuciones entre conjuntos de entrenamiento y prueba.

• 	Eliminación de valores atípicos mediante el método IQR.

• 	Mejora de la estabilidad del dataset y reducción de sesgos.

🤖 Construcción de modelos

• 	Entrenamiento de modelos: Linear Regression, Decision Tree, Random Forest.

• 	Validación cruzada para evaluar rendimiento.

• 	Selección del mejor modelo según MAE y sMAPE.

📈 Evaluación final

• 	Cálculo de sMAPE para recuperación rougher y final.

• 	Comparación de desempeño entre modelos.

• 	Análisis de precisión y generalización.

🔧 Herramientas utilizadas

• 	Python

• 	Pandas

• 	NumPy

• 	Scikit-learn

• 	Matplotlib

📊 Resultados

• 	Modelo seleccionado: Linear Regression

• 	MAE: 0.6405

• 	sMAPE Rougher: 0.3828

• 	sMAPE Final: 1.3713

• 	sMAPE Total: 1.1242

✅ Conclusiones

El modelo de Linear Regression demostró ser el más eficiente, con excelente precisión en la etapa rougher y desempeño aceptable en la etapa final. La eliminación de valores atípicos y la validación cruzada fueron claves para la estabilidad del modelo. Aunque el error en la etapa final es mayor, el modelo generaliza bien y puede usarse como referencia sólida. Se recomienda explorar técnicas avanzadas como selección de características o Gradient Boosting para mejorar la precisión en la etapa final.
