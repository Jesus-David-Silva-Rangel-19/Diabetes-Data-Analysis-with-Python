### Análisis de Factores de Riesgo para la Prevención y Detección Temprana de la Diabetes

**Descripción del Proyecto:**

Este proyecto realiza un análisis exploratorio y preparación de datos sobre un conjunto de 100 000 registros clínicos orientados a la predicción de diabetes. El objetivo principal es comprender los factores que más influyen en la presencia de la enfermedad y sentar las bases para el modelado predictivo. Se emplearon librerías como Pandas, NumPy, Matplotlib, Seaborn y Scikit-learn para la exploración, visualización y preparación de los datos.

El análisis reveló que la prevalencia de diabetes en el conjunto de datos es baja (aproximadamente 8,5 %), lo que evidencia un desbalance de clases. Las variables con mayor relación con la diabetes fueron los niveles de hemoglobina glicosilada (HbA1c) y glucosa en sangre, seguidas por el índice de masa corporal (BMI) y la edad. Se observó que las personas con valores altos de HbA1c o glucosa presentan una probabilidad considerablemente mayor de padecer diabetes.

Otras variables, como hipertensión y enfermedad cardíaca, mostraron asociaciones más débiles, pero aportan información complementaria. La variable *smoking_history* presentó categorías informativas, aunque con un grupo “No Info” que refleja registros incompletos. El conjunto de datos no contiene valores nulos, pero sí valores extremos en BMI y glucosa, lo que sugiere la necesidad de aplicar técnicas de detección y tratamiento de outliers antes del modelado.

La exploración gráfica mediante histogramas, boxplots y gráficos de densidad permitió visualizar la distribución de las variables clínicas y su relación con el diagnóstico de diabetes. El proyecto concluye que una preparación cuidadosa de los datos —normalización, codificación y manejo del desbalance— es esencial para desarrollar modelos predictivos confiables que ayuden a detectar la enfermedad de manera temprana y efectiva.

---

### Risk Factor Analysis for Early Detection and Prevention of Diabetes

**Project Description:**

This project performs exploratory data analysis and preparation on a dataset of 100,000 clinical records aimed at predicting diabetes. The main objective is to identify the key factors influencing the presence of the disease and build a foundation for predictive modeling. The workflow employs Python libraries such as Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn for data inspection, visualization, and preprocessing.

The analysis showed that diabetes prevalence is low (about 8.5 %), highlighting a class imbalance. The most relevant variables associated with diabetes were HbA1c level and blood glucose, followed by BMI and age. Individuals with high HbA1c or glucose levels displayed a markedly higher probability of having diabetes.

Additional variables, including hypertension and heart disease, exhibited weaker but still informative associations. The *smoking_history* variable provided useful categorical information, though the “No Info” group indicated incomplete records. The dataset contained no missing values but included extreme outliers in BMI and glucose, emphasizing the need for outlier handling before training models.

Graphical exploration through histograms, boxplots, and density plots helped visualize variable distributions and their relationships with diabetes outcomes. The project concludes that proper data preparation —including normalization, encoding, and class rebalancing— is crucial for building reliable predictive models to support early and effective diabetes detection.
