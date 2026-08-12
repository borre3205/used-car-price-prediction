# used-car-price-prediction
Market value prediction for used cars comparing five regression models (Linear Regression, Random Forest, LightGBM, CatBoost, XGBoost), optimizing for both prediction quality and training/inference speed.

## English

### Problem
Rusty Bargain, a used car sales service, is building an app that quickly determines a car's market value from its history, technical specifications, and equipment version. Beyond prediction quality, the company cares about prediction speed and the time required to train the model — since it will need to be retrained regularly as inventory updates.

### Approach
- Cleaned a dataset of 354,369 listings, handling duplicates, impossible values (zero-price listings, implausible registration years and engine power), and missing categorical data — every cleaning decision backed by evidence (percentile analysis, cross-checks against other columns) rather than arbitrary thresholds.
- Engineered a `vehicle_age` feature from registration date and crawl date, correcting for a subset of listings with logically impossible (negative) ages.
- Trained and compared five regression models: Linear Regression (sanity check), Random Forest, LightGBM, CatBoost, and XGBoost, each with an iterative hyperparameter search.
- Evaluated every model on RMSE, training time, and prediction time — reflecting the business's three stated priorities — and validated the final model against a separate, untouched validation set to rule out overfitting.

### Results
- **LightGBM selected as the best model:** RMSE = 1532.41, matching or beating every other model while training up to **92x faster** than XGBoost and far faster than Random Forest or CatBoost.
- Train/test/validation RMSE stayed close across all three sets (within ~11%), confirming the model generalizes well and wasn't overfit to the hyperparameter search.

### Stack
Python | pandas | scikit-learn | LightGBM | CatBoost | XGBoost | matplotlib | Jupyter Notebook

---

## Español

### Problema
Rusty Bargain, un servicio de venta de coches usados, está desarrollando una app que determina rápidamente el valor de mercado de un auto a partir de su historial, especificaciones técnicas y versión de equipamiento. Más allá de la calidad de la predicción, a la empresa le importa la velocidad de predicción y el tiempo requerido para entrenar el modelo — ya que necesitará reentrenarse regularmente conforme se actualice el inventario.

### Enfoque
- Se limpió un dataset de 354,369 anuncios, manejando duplicados, valores imposibles (precios en cero, años de registro y potencia de motor poco plausibles) y datos categóricos ausentes — cada decisión de limpieza respaldada con evidencia (análisis de percentiles, verificación cruzada contra otras columnas) en vez de umbrales arbitrarios.
- Se construyó una variable `vehicle_age` a partir de la fecha de registro y la fecha de descarga, corrigiendo un subconjunto de anuncios con antigüedades lógicamente imposibles (negativas).
- Se entrenaron y compararon cinco modelos de regresión: regresión lineal (prueba de cordura), bosque aleatorio, LightGBM, CatBoost y XGBoost, cada uno con una búsqueda iterativa de hiperparámetros.
- Se evaluó cada modelo en RECM, tiempo de entrenamiento y tiempo de predicción — reflejando las tres prioridades declaradas del negocio — y se validó el modelo final contra un conjunto de validación separado e intacto para descartar sobreajuste.

### Resultados
- **LightGBM seleccionado como el mejor modelo:** RECM = 1532.41, igualando o superando a los demás modelos mientras entrena hasta **92 veces más rápido** que XGBoost y considerablemente más rápido que bosque aleatorio o CatBoost.
- El RECM se mantuvo cercano entre train/test/validación (dentro de ~11%), confirmando que el modelo generaliza bien y no se sobreajustó a la búsqueda de hiperparámetros.

### Stack
Python | pandas | scikit-learn | LightGBM | CatBoost | XGBoost | matplotlib | Jupyter Notebook

---

### Dataset
This project uses `car_data.csv`, provided as part of the TripleTen Data Science 
bootcamp (Sprint 15). The dataset is not included in this repository; only the 
analysis notebook is shared.

**Santiago Quintanilla** — Mechatronics Engineer | Data Science Student @ TripleTen
LinkedIn: https://www.linkedin.com/in/santiago-quintanilla-zurita
GitHub: https://github.com/borre3205
