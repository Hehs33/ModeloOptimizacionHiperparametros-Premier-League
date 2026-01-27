¿Qué hay en este repo?

Optimizacion_Hiperparametros_TomasHidrobo.ipynb
Notebook donde se carga la data, se crean variables (features), se entrena un RandomForestClassifier y se hace búsqueda de hiperparámetros con GridSearchCV y RandomizedSearchCV (con 5-fold CV).

premier_league_cleaned.csv
Dataset limpio de partidos de Premier League con variables como xG, goles, equipos, fecha, asistencia, etc. (tiene 1049 filas y 15 columnas).

modelo_premierleague.joblib (o modelo_final.joblib, según cómo lo guardes)
El modelo ya entrenado y guardado para cargarlo sin re-entrenar.

Datos utilizados

Se parte de premier_league_cleaned.csv (partidos).
Luego, para el modelo se construye una tabla final (df_modelo) con 279 filas y 23 columnas, creando variables numéricas como:

xG acumulado del local: a favor, en contra y diferencia

xG acumulado del visitante: a favor, en contra y diferencia

diferencias entre local vs visitante (en xG a favor y diferencia de xG)

Matchday (jornada)

La variable objetivo (y) es Result (resultado del partido).

Modelos y resultados

Se entrenó un Random Forest y se compararon dos búsquedas:

Grid Search (CV)

Mejores hiperparámetros: max_depth=10, max_features=0.5, min_samples_leaf=1, min_samples_split=5

Mejor score en CV: 0.5651

Random Search (CV)

Mejores hiperparámetros: n_estimators=100, max_depth=None, max_features='log2', min_samples_leaf=2, min_samples_split=7

Mejor score en CV: 0.5475

Modelo final guardado

Además, se entrenó un modelo final ajustado (subiendo árboles a 500) y en test dio:

Test accuracy: 0.4286

Cómo correrlo rápido

Abre el notebook en Colab/Jupyter, ejecuta las celdas y al final te deja el modelo guardado en .joblib para usarlo después sin repetir todo.
