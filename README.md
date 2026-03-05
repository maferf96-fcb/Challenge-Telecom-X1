📊 **Telecom X – Análisis de Evasión de Clientes (Churn)**
📌 Descripción del Proyecto

Este proyecto analiza la evasión de clientes (Churn) en la empresa de telecomunicaciones Telecom X.
El objetivo es identificar los factores que influyen en la cancelación del servicio mediante técnicas de ETL (Extracción, Transformación y Carga) y Análisis Exploratorio de Datos (EDA).

A partir de este análisis se generan insights estratégicos que pueden ayudar a la empresa a mejorar sus estrategias de retención de clientes.

El proyecto forma parte del Challenge Telecom X del programa de formación de Alura Latam.

🎯 Objetivos del Proyecto

Analizar la distribución de la evasión de clientes.

Identificar variables categóricas asociadas al churn.

Comparar variables numéricas entre clientes que cancelan y los que permanecen.

Explorar correlaciones entre variables relevantes.

Generar insights que apoyen la toma de decisiones.

Sentar bases para futuros modelos predictivos de churn.

⚙️ Entorno de Desarrollo

El proyecto fue desarrollado en:

Google Colab

Jupyter Notebook

🧠 Tecnologías Utilizadas

Python

📚 Librerías Utilizadas

Pandas – Manipulación y análisis de datos

NumPy – Operaciones numéricas

Matplotlib – Visualización de datos

Seaborn – Visualización estadística avanzada

Plotly – Visualizaciones interactivas

📂 Metodología del Proyecto

El proyecto se desarrolló siguiendo un flujo típico de análisis de datos:

1️⃣ Extracción y Transformación (ETL)

Se realizaron las siguientes tareas:

Carga de datos desde una API en formato JSON

Normalización del archivo JSON con información anidada

Conversión de los datos a un DataFrame

Revisión de:

valores nulos

valores duplicados

inconsistencias

Conversión de variables al tipo correcto

Limpieza de datos irrelevantes

Estandarización de variables binarias (Yes / No)

Traducción de columnas a español

Creación de nuevas variables como:

Cuentas_diarias

Dataset final aproximado:

7,000+ registros

21 variables

📊 Análisis Exploratorio de Datos (EDA)

El análisis exploró tanto variables categóricas como numéricas para identificar patrones relacionados con la evasión.

🔹 Distribución de evasión

Se analizó la proporción de clientes que cancelaron el servicio frente a los que permanecen activos.

Resultado aproximado:

26.6% de los clientes cancelaron el servicio

🔹 Análisis por variables categóricas

Se evaluó el churn según:

Género

Tipo de contrato

Método de pago

Tipo de internet

Hallazgos principales:

Los contratos mensuales presentan mayor tasa de cancelación.

Los clientes que pagan con Electronic Check tienen mayor churn.

Los usuarios de Fibra Óptica muestran mayor tasa de abandono.

🔹 Análisis por variables numéricas

Se analizaron variables como:

Antigüedad del cliente (tenure)

Cargos mensuales

Total gastado

Cuentas diarias

Principales observaciones:

Los clientes que abandonan tienen menor antigüedad.

Los clientes con cargos mensuales más altos presentan mayor probabilidad de churn.

El total gastado está fuertemente relacionado con la antigüedad del cliente.

🔗 Análisis de correlación

Se generó una matriz de correlación entre variables numéricas para identificar relaciones importantes.

Resultados:

Antigüedad (tenure) tiene correlación negativa con el churn.

Cargos mensuales y diarios presentan relación positiva con la evasión.

Total gastado se correlaciona fuertemente con la antigüedad.

🔍 Principales Insights

El análisis permitió identificar varios factores clave asociados a la evasión:

📉 Vulnerabilidad en contratos

Los clientes con contratos mes a mes presentan mayor probabilidad de cancelar el servicio.

💳 Problemas con método de pago

El método Electronic Check está fuertemente asociado con mayor tasa de churn.

🌐 Segmento de fibra óptica

Los clientes que utilizan fibra óptica muestran mayor tasa de cancelación, lo que podría indicar problemas de precio o calidad percibida del servicio.

⏳ Antigüedad del cliente

El riesgo de cancelación es más alto durante los primeros 12 meses de servicio.

💡 Recomendaciones

Basado en el análisis de datos, se sugieren las siguientes estrategias:

Implementar estrategias de retención temprana para clientes nuevos.

Incentivar contratos de mayor duración mediante beneficios.

Promover métodos de pago automáticos como débito automático.

Revisar la calidad y competitividad del servicio de fibra óptica.

Diseñar programas de fidelización durante el primer año.

🚀 Próximos Pasos

Desarrollo de modelos predictivos de churn:

Regresión Logística

Árboles de decisión

Evaluación de modelos con métricas como:

Accuracy

Precision

Recall

ROC-AUC

Segmentación de clientes para campañas de retención.

📘 Nota Final

Este proyecto fue desarrollado con fines educativos y analíticos como parte del Challenge Telecom X de Alura, aplicando técnicas de análisis de datos a un problema real de negocio.
