# Resumen del Punto 4: Modelado y Evaluación

## La idea en una frase

Entrenamos tres modelos para predecir qué clientes van a abandonar, los comparamos de forma justa y usamos el mejor para predecir los 1409 clientes de `validacion.csv`.

## Punto de partida (punto 3)

- **Train:** 4507 clientes, para entrenar y tomar decisiones.
- **Test:** 1127 clientes, guardados para la evaluación final.
- **Preprocesador:** escala las variables numéricas y convierte las categóricas en columnas 0/1.

## Los tres modelos, explicados simple

| Modelo | Cómo decide | Ejemplo |
|---|---|---|
| Regresión Logística | Da un peso a cada variable, los suma y obtiene una probabilidad. | "Contrato de 2 años resta riesgo, fibra óptica suma." |
| k-NN | Mira los *k* clientes más parecidos. | "De sus 75 vecinos, 50 se fueron, así que probablemente se vaya." |
| Naive Bayes | Calcula probabilidades tratando cada variable como independiente. | "¿Qué tan típico es este perfil entre los que se fueron y entre los que se quedaron?" |

## Paso a paso

### Paso 1: Elegir cómo medir (4.1)

La métrica principal es **ROC AUC**, que indica qué tan bien el modelo ordena a los clientes por riesgo (0.5 es azar, 1 es perfecto). La consigna la menciona para comparar modelos.

No alcanza con el porcentaje de aciertos (accuracy): como el 73.5% no abandona, un modelo que siempre diga "No" acierta el 73.5% y no sirve para nada.

### Paso 2: Validación cruzada

Dividimos train en 5 partes. Entrenamos con 4, evaluamos con la quinta, repetimos 5 veces y promediamos. Así el resultado no depende de la suerte de una sola división.

### Paso 3: Probar los modelos sin ajustar (4.2)

| Modelo | ROC AUC | Recall |
|---|---|---|
| Regresión Logística | 0.844 | 0.54 |
| k-NN | 0.781 | 0.54 |
| Naive Bayes | 0.819 | 0.85 |

### Paso 4: Ajustar hiperparámetros (4.3)

Son configuraciones que se eligen antes de entrenar. `GridSearchCV` prueba las combinaciones y se queda con la de mejor ROC AUC.

| Modelo | Mejor configuración | ROC AUC antes → después |
|---|---|---|
| Regresión Logística | `C=10`, `class_weight=None` | 0.844 → 0.844 |
| k-NN | 75 vecinos, todos con el mismo peso | 0.781 → 0.835 |
| Naive Bayes | `var_smoothing=1` | 0.819 → 0.827 |

**Una decisión que conviene saber explicar:** en Naive Bayes limitamos `var_smoothing` a 1. Con valores más grandes el ROC AUC sube muy poco, pero el modelo casi deja de detectar abandonos (con 10 no detecta ninguno).

### Paso 5: Evaluar en test (4.4)

| Modelo | ROC AUC | Recall | Precision | F1 | Accuracy |
|---|---|---|---|---|---|
| **Regresión Logística** | **0.849** | 0.55 | 0.70 | 0.61 | 0.82 |
| k-NN | 0.840 | 0.59 | 0.66 | 0.62 | 0.81 |
| Naive Bayes | 0.834 | 0.80 | 0.50 | 0.61 | 0.73 |

**Cómo leer la Regresión Logística:** en test había 299 clientes que abandonaron.

- Detectó 164 y se le escaparon 135 (recall 55%).
- Marcó 236 como "se va" y acertó en 164 (precision 70%).

### Paso 6: Elegir el modelo (4.5)

Elegimos **Regresión Logística** porque tiene el mayor ROC AUC en validación cruzada. La elección se hace con validación cruzada y no con test, para no elegir "mirando las respuestas". La ventaja sobre los otros dos es pequeña.

### Paso 7: Ver qué variables pesan (4.6)

- La antigüedad y el contrato de 2 años **reducen** el riesgo.
- La fibra óptica lo **aumenta**.
- `MonthlyCharges` sale con signo negativo, al revés de lo que mostraba el EDA. Pasa porque está muy relacionada con los servicios contratados (**multicolinealidad**) y el modelo reparte el efecto entre ellos. No significa que cobrar más retenga clientes.

### Paso 8: Predecir `validacion.csv` (4.7)

Reentrenamos la Regresión Logística con los 5634 clientes y predijimos los 1409 nuevos: **317 "Yes"** y **1092 "No"**. El resultado está en `Dataset/validacion_predicciones.csv`, que es el archivo original más la columna `Churn`.

## Preguntas que puede hacer el profesor

**¿Por qué usaron un Pipeline?**
Para que el escalado y la codificación se aprendan solo con los datos de entrenamiento de cada vuelta. Así no se filtra información de los datos de evaluación (*data leakage*).

**¿Por qué k-NN mejoró tanto?**
Con 5 vecinos, unos pocos casos raros cambian la predicción (sobreajuste). Con 75 es más estable.

**¿Por qué Naive Bayes tiene tantas falsas alarmas?**
Supone que las variables son independientes y acá no lo son, así que cuenta varias veces la misma información.

**¿Hay sobreajuste?**
No se ven señales: los resultados en test son muy parecidos a los de validación cruzada.

**¿Por qué el recall de la Regresión Logística es bajo?**
Marca "abandona" solo si la probabilidad supera 0.5. Bajando ese umbral detectaría más abandonos, con más falsas alarmas. No lo probamos; queda como mejora posible.

**¿Cuál usarían si lo más importante es no perder clientes?**
Con el umbral actual, Naive Bayes, porque detecta el 80%, aunque la mitad de sus alertas son falsas.

## Qué se cambió en los archivos

- `TP.ipynb`: sección 4 completa, y en la primera celda de código se agregaron las importaciones nuevas. Se volvió a ejecutar el notebook entero.
- `Dataset/validacion_predicciones.csv`: archivo nuevo con las predicciones.
- `Resumen_Punto_4.md`: este resumen.

La sección 5 (Conclusiones) también quedó completa.
