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
- `requirements.txt`: bibliotecas necesarias.
- `.gitignore`: excluye datos grandes, resultados temporales y archivos generados.

## Datos

El archivo de la encuesta utilizado es `results.txt`, un CSV exportado de la Stack Overflow Developer Survey. No se incluye en el repositorio porque supera el límite recomendado de GitHub para archivos individuales.

Para ejecutar el notebook:

1. Descarga el archivo CSV de la encuesta de Stack Overflow.
2. Guárdalo como `results.txt` en la raíz del proyecto, o cambia `DATA_PATH` en la primera celda.
3. Instala las dependencias:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Ejecuta todas las celdas del notebook.

El notebook también busca automáticamente `C:\Users\UF533570\Downloads\results.txt` cuando se ejecuta en el entorno original de este proyecto.

## Resultados exploratorios iniciales

En el archivo analizado había 49.191 respuestas y 172 variables. La satisfacción más frecuente fue 8/10. Entre las respuestas con satisfacción disponible:

- La modalidad muy flexible presentó una satisfacción media de 7,43.
- El trabajo remoto presentó una satisfacción media de 7,32.
- El trabajo presencial presentó una satisfacción media de 6,99.
- Los arquitectos de software presentaron una satisfacción media de 7,54.
- El uso diario de IA presentó una satisfacción media de 7,29.

Estos resultados son descriptivos. El modelo del notebook debe utilizarse para evaluar la capacidad predictiva fuera de la muestra, no para tomar decisiones automáticas sobre personas.

Con una división estratificada de entrenamiento y prueba, la regresión logística obtuvo:

- Accuracy: **0,565**
- Precision: **0,578**
- Recall: **0,517**
- F1: **0,546**
- ROC-AUC: **0,586**

La baseline que siempre predice la clase mayoritaria obtuvo un accuracy de **0,506**. El modelo mejora la referencia, aunque su capacidad predictiva sigue siendo moderada.

## Agradecimientos

- Stack Overflow, por publicar la Stack Overflow Developer Survey.
- Las personas participantes en la encuesta.
- Las bibliotecas de código abierto `pandas`, `matplotlib`, `seaborn` y `scikit-learn`.
