# ¿Qué hace feliz a un desarrollador? Flexibilidad, experiencia y herramientas de IA

![Ilustración del análisis de satisfacción laboral](blog_header.svg)

## La pregunta

¿Qué factores están asociados con una mayor satisfacción laboral entre las personas desarrolladoras? Para responderla, analicé la encuesta de desarrolladores de Stack Overflow. El conjunto de datos contiene respuestas sobre experiencia, rol profesional, modalidad de trabajo, compensación y uso de inteligencia artificial.

La encuesta no permite afirmar que un factor cause satisfacción. Sí permite comparar grupos y descubrir patrones interesantes.

## Cómo se trataron los valores faltantes

La ausencia es frecuente en la encuesta porque muchas preguntas son opcionales o dependen de respuestas anteriores. En las variables utilizadas, `JobSat` falta en el 45,8 % de las filas; también faltan `AISelect` en el 31,5 %, `RemoteWork` en el 31,3 %, `WorkExp` en el 12,8 % y `YearsCode` en el 12,5 %. Esta distribución hace que eliminar cualquier fila con al menos un nulo descarte demasiadas respuestas y pueda cambiar la composición de la muestra.

Para las comparaciones descriptivas se usan respuestas válidas para cada variable y se informa el tamaño mínimo de los grupos. No se imputa `JobSat`: una puntuación inventada alteraría directamente las medias y proporciones. En el modelo se excluyen solo las respuestas sin `JobSat`, porque no tienen una etiqueta que predecir. Las variables numéricas (`WorkExp` y `YearsCode`) se imputan con la mediana aprendida exclusivamente en entrenamiento, una opción robusta ante valores extremos. Las variables categóricas ausentes se convierten en la categoría `Missing`, en vez de asignarlas a la moda, para no ocultar el patrón de no respuesta. Todo el tratamiento está dentro de un pipeline para evitar fuga de información.

Esta decisión conserva más observaciones y evita imputar la variable objetivo, pero la categoría `Missing` y la mediana pueden introducir una señal artificial. Por ello, las métricas se interpretan como capacidad predictiva moderada, no como evidencia causal, y se comparan con una baseline.

## Una fotografía de la comunidad

El archivo analizado contiene 49.191 respuestas y 172 variables. La puntuación de satisfacción laboral más habitual es **8 sobre 10**. Las respuestas más frecuentes corresponden a desarrolladores de 25 a 34 años y a perfiles full-stack.

## Pregunta 1: ¿importa la flexibilidad?

**Hipótesis:** las modalidades con mayor flexibilidad están asociadas con una satisfacción media más alta que el trabajo presencial.

![Distribución de la satisfacción laboral y experiencia](figures/satisfaction-distribution.png)

| Modalidad de trabajo | Satisfacción media |
|---|---:|
| Muy flexible | 7,43 |
| Remoto | 7,32 |
| Híbrido, más flexible | 7,21 |
| Híbrido, más presencial | 7,08 |
| Presencial | 6,99 |

La diferencia más llamativa aparece entre los trabajos muy flexibles y los presenciales. La flexibilidad puede estar relacionada con una mejor experiencia laboral, aunque también pueden influir el país, el salario, el cargo o el tipo de empresa.

La tabla respalda descriptivamente la hipótesis: la satisfacción media es 7,43 en la modalidad muy flexible frente a 6,99 en la presencial, una diferencia de 0,44 puntos. No demuestra causalidad.

## Pregunta 2: ¿qué roles declaran mayor satisfacción?

**Hipótesis:** la satisfacción media varía entre roles profesionales y algunos perfiles, como arquitectura de software, presentan valores superiores.

![Satisfacción media por modalidad, rol profesional y uso de IA](figures/satisfaction-by-groups.png)

Entre los grupos con suficientes respuestas, los arquitectos de software registran una satisfacción media de **7,54**. Los perfiles full-stack alcanzan **7,20**, mientras que los perfiles back-end llegan a **7,04** y los front-end a **6,98**.

Esto podría reflejar diferencias de autonomía, responsabilidades o experiencia. No significa que un rol sea mejor para todas las personas.

Los valores de la tabla respaldan una diferencia descriptiva entre roles: arquitectura de software supera a back-end en 0,50 puntos. La comparación se limita a grupos con al menos 100 respuestas válidas para evitar conclusiones basadas en muestras pequeñas.

## Pregunta 3: ¿la inteligencia artificial está relacionada con la satisfacción?

**Hipótesis:** quienes utilizan herramientas de IA diariamente tienen una satisfacción media mayor que quienes no planean utilizarlas.

Las personas que utilizan herramientas de IA diariamente registran una satisfacción media de **7,29**. Quienes indican que no las utilizarán alcanzan **7,14**. La diferencia es pequeña: usar IA no parece explicar por sí solo la satisfacción laboral.

Una interpretación más prudente es que la IA puede formar parte de un entorno de trabajo favorable, pero no sustituye factores como la autonomía, la flexibilidad y la calidad de la organización.

La comparación respalda débilmente la hipótesis: la diferencia es de solo 0,15 puntos. Por tanto, la evidencia contradice una asociación fuerte entre frecuencia de uso de IA y satisfacción.

## Pregunta 4: ¿podemos predecir una satisfacción alta?

**Hipótesis:** un modelo entrenado con variables de experiencia, modalidad, rol y uso de IA superará a una baseline que siempre predice la clase mayoritaria en datos no vistos.

El notebook entrena un modelo de clasificación para distinguir entre satisfacción alta —8 o más— y satisfacción inferior a 8. Se evalúa con datos que el modelo no ha visto usando:

- accuracy;
- precision;
- recall;
- F1-score;
- matriz de confusión;
- ROC-AUC.

En la ejecución realizada, el modelo obtuvo **56,7 % de accuracy**, **57,9 % de precision**, **52,6 % de recall**, **55,1 % de F1** y **0,588 de ROC-AUC**. La baseline que siempre elige la clase más frecuente obtuvo un accuracy del **50,6 %**. El modelo mejora esa referencia, pero su capacidad predictiva es moderada: la satisfacción laboral depende de muchos factores que no están completamente representados en la encuesta.

![Matriz de confusión del modelo de satisfacción](figures/model-confusion-matrix.png)

La tabla de métricas y la matriz de confusión del notebook respaldan la hipótesis de forma moderada: el modelo mejora la accuracy de la baseline en 6,1 puntos porcentuales y su ROC-AUC es superior a 0,5. El recall del 52,6 % muestra que todavía deja sin detectar una parte importante de los casos de satisfacción alta.

## Un escenario creativo

Imaginemos una empresa que está diseñando su política de trabajo. Introduce en el modelo el perfil de una persona con experiencia media, modalidad remota, un rol técnico y uso frecuente de herramientas de IA. El modelo devuelve una probabilidad de satisfacción alta.

Esta probabilidad no debe utilizarse para contratar, despedir o evaluar a una persona. Puede servir para iniciar una conversación sobre qué condiciones laborales conviene mejorar: flexibilidad, autonomía, aprendizaje y herramientas adecuadas.

## Conclusión

La encuesta sugiere que la flexibilidad del trabajo está asociada con una mayor satisfacción, mientras que el efecto aparente del uso de IA es más modesto. El resultado más útil no es una regla universal, sino una idea para las organizaciones: preguntar a las personas qué condiciones les permiten trabajar mejor y validar las decisiones con datos adicionales.
