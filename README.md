# ¿Qué hace feliz a un desarrollador?

Análisis de la encuesta de desarrolladores de Stack Overflow para estudiar qué factores están asociados con una satisfacción laboral alta.

## Motivación

La encuesta permite explorar cómo se relacionan la modalidad de trabajo, la experiencia, el rol profesional y el uso de herramientas de inteligencia artificial con la satisfacción laboral. El análisis utiliza `JobSat` como variable objetivo y convierte la pregunta predictiva en una clasificación binaria:

- `1`: satisfacción alta (`JobSat >= 8`)
- `0`: satisfacción inferior a 8

El análisis muestra asociaciones, no relaciones causales.

## Contenido del repositorio

- `stackoverflow_satisfaction_analysis.ipynb`: notebook ejecutable con el proceso CRISP-DM completo: comprensión, limpieza, exploración, modelado, evaluación y predicción.
- `blog.md`: borrador de la entrada de blog con los hallazgos para una audiencia no técnica.
- `blog_header.svg`: imagen original de cabecera para la entrada de blog.
- `results.txt`: conjunto de datos utilizado por el notebook, almacenado con Git LFS.
- `requirements.txt`: bibliotecas necesarias.
- `.gitignore`: excluye datos grandes, resultados temporales y archivos generados.

## Datos

El archivo de la encuesta utilizado es `results.txt`, un CSV exportado de la Stack Overflow Developer Survey. Se incluye en el repositorio mediante Git LFS porque su tamaño supera el límite normal de GitHub para archivos individuales.

Para ejecutar el notebook:

1. Instala Git LFS y clona el repositorio. El archivo `results.txt` se descargará automáticamente.
2. Si Git LFS no está instalado, descarga el CSV de la encuesta y guárdalo como `results.txt` en la raíz del proyecto.
3. Instala las dependencias:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Ejecuta todas las celdas del notebook.

## Resultados exploratorios iniciales

En el archivo analizado había 49.191 respuestas y 172 variables. La satisfacción más frecuente fue 8/10. Entre las respuestas con satisfacción disponible:

- La modalidad muy flexible presentó una satisfacción media de 7,43.
- El trabajo remoto presentó una satisfacción media de 7,32.
- El trabajo presencial presentó una satisfacción media de 6,99.
- Los arquitectos de software presentaron una satisfacción media de 7,54.
- El uso diario de IA presentó una satisfacción media de 7,29.

Estos resultados son descriptivos. El modelo del notebook debe utilizarse para evaluar la capacidad predictiva fuera de la muestra, no para tomar decisiones automáticas sobre personas.

Con una división estratificada de entrenamiento y prueba, la regresión logística obtuvo:

- Accuracy: **0,567**
- Precision: **0,579**
- Recall: **0,526**
- F1: **0,551**
- ROC-AUC: **0,588**

La baseline que siempre predice la clase mayoritaria obtuvo un accuracy de **0,506**. El modelo mejora la referencia, aunque su capacidad predictiva sigue siendo moderada.

## Tratamiento de valores faltantes

El notebook cuantifica los valores ausentes antes de limpiarlos. No se eliminan filas globalmente porque la encuesta usa preguntas opcionales y `JobSat` falta en el 45,8 % de las respuestas. Los descriptivos usan respuestas válidas por variable; para el modelo se excluyen únicamente filas sin objetivo. Las variables numéricas se imputan con la mediana aprendida en entrenamiento y las categóricas con la categoría explícita `Missing`, todo dentro de un pipeline para evitar fuga de información. Esta estrategia conserva observaciones sin inventar la satisfacción objetivo, aunque sus posibles efectos se reconocen al interpretar las métricas.

## Agradecimientos

- Stack Overflow, por publicar la Stack Overflow Developer Survey.
- Las personas participantes en la encuesta.
- Las bibliotecas de código abierto `pandas`, `matplotlib`, `seaborn` y `scikit-learn`.
