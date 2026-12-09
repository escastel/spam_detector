# Detección de spam en correos electrónicos [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/escastel/spam_detector/blob/main/EjercicioSpam.ipynb)
Presentación en Canva: https://canva.link/qfiroy42vif25wz

Clasificador binario que distingue entre **spam** y **ham** (correo legítimo) a partir del asunto y el cuerpo de correos electrónicos reales, usando técnicas de procesamiento de texto y modelos de *machine learning* de scikit-learn.

[![Gloria](https://img.shields.io/badge/GitHub-Gloria_Sánchez-181717?logo=github)](https://github.com/GloriaNSR)
[![Ester](https://img.shields.io/badge/GitHub-Ester_Castellano-181717?logo=github)](https://github.com/escastel)

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `EjercicioSpam.ipynb` | Cuaderno de Jupyter con todo el proyecto: obtención y exploración de los datos, preparación del texto, entrenamiento, evaluación y conclusiones |
| `Presentación en Canva` | Presentación con el problema, el dataset, inspección de datos, exploración, preparación de datos, vectorización, resultados, matriz de confusión, equivocaciones, descubrimientos y conclusiones |
| `README.md` | Este documento |

Los datos no están incluidos en el repositorio: el propio cuaderno los descarga desde la web oficial de Apache SpamAssassin.

## Dataset

Usamos el **corpus público de SpamAssassin**, una colección de correos electrónicos reales recogidos entre 2002 y 2005 y clasificados a mano.

- **Enlace:** https://spamassassin.apache.org/old/publiccorpus/
- **Archivos utilizados:**

| Archivo | Contenido | Correos |
|---|---|---|
| `20030228_easy_ham.tar.bz2` | Correo legítimo fácil | 2.500 |
| `20030228_easy_ham_2.tar.bz2` | Correo legítimo fácil | 1.400 |
| `20030228_hard_ham.tar.bz2` | Correo legítimo difícil (parecido al spam) | 250 |
| `20030228_spam.tar.bz2` | Spam | 500 |
| `20050311_spam_2.tar.bz2` | Spam | 1.396 |

En total son **6.046 correos** (68,6 % ham y 31,4 % spam). Tras eliminar los vacíos y los duplicados quedan **5.925**.

Elegimos este corpus porque contiene los **correos originales en bruto** (cabeceras, HTML, adjuntos), lo que nos permite hacer todo el preprocesado nosotras, y porque distingue un tipo de correo legítimo especialmente difícil (*hard_ham*).

## Cómo ejecutarlo

1. Abrir [Google Colab](https://colab.research.google.com) y subir el cuaderno (**Archivo → Subir cuaderno**), o abrirlo directamente desde GitHub (**Archivo → Abrir cuaderno → GitHub**).
2. Ejecutar todas las celdas (**Entorno de ejecución → Ejecutar todas**).

El cuaderno descarga y descomprime los datos automáticamente. Todas las librerías que usa vienen instaladas en Colab: `pandas`, `numpy`, `matplotlib` y `scikit-learn`, además de los módulos estándar de Python `email`, `re` y `html`.

## Metodología

1. **Obtención de los datos:** descarga del corpus, lectura de cada correo con el módulo `email` de Python y carga en un DataFrame (asunto, cuerpo, etiqueta y carpeta de origen).
2. **Descripción de los datos:** tamaño, clases, cuerpos vacíos y duplicados.
3. **Exploración y visualización:** comparación entre spam y ham (HTML, enlaces, mayúsculas, símbolos `$` y `!`, longitud y palabras más frecuentes).
4. **Objetivo:** clasificación binaria, priorizando la *precision* de la clase spam, porque el error más grave es enviar un correo legítimo a la carpeta de spam.
5. **Preparación de los datos:**
   - eliminación de vacíos y duplicados;
   - limpieza del texto: eliminación del HTML, de las etiquetas de las listas de correo y de los restos de la anonimización del corpus; paso a minúsculas; sustitución de enlaces, direcciones, `$` y números por palabras, y eliminación de signos;
   - división estratificada en entrenamiento y prueba (80/20);
   - vectorización con **TF-IDF**, eliminando stopwords en inglés.
6. **Entrenamiento:** `SGDClassifier`, `LinearSVC`, `KNeighborsClassifier` y `MultinomialNB`.
7. **Evaluación:** exactitud, matriz de confusión, *precision*, *recall*, F1 y validación cruzada, más un análisis de los errores por carpeta y una prueba con correos actuales.

## Resultados

| Modelo | Exactitud | Precision | Recall | F1 | Falsos positivos |
|---|---|---|---|---|---|
| **SGDClassifier** | **98,06 %** | **0,975** | **0,961** | **0,968** | **9** |
| LinearSVC | 97,72 % | 0,975 | 0,950 | 0,962 | 9 |
| MultinomialNB | 96,03 % | 0,976 | 0,893 | 0,932 | 8 |
| KNeighborsClassifier | 90,46 % | 0,775 | 0,970 | 0,862 | 102 |

- El mejor modelo es **`SGDClassifier`**: solo marca como spam 9 de unos 820 correos legítimos de prueba (el 1 %).
- **El hard_ham concentra los errores**: 8 de los 9 falsos positivos son boletines comerciales legítimos (13 % de error en esa carpeta, frente a casi 0 % en el resto del ham).
- **TF-IDF** mejora el F1 en más de 7 puntos frente a contar palabras con `CountVectorizer`.
- **KNN** es el peor modelo: con más de 22.000 palabras en el vocabulario, las distancias entre correos dejan de ser informativas.

## Limitaciones

- El corpus es de **2002-2005** y está solo en **inglés**. En la prueba con correos actuales, el modelo no detectó un phishing bancario, cuyo vocabulario no existía en el spam de la época.
- Hay pocos correos de **hard_ham** (250), justo los más difíciles.
- El modelo ha aprendido algunas **particularidades del corpus**, como las marcas de las listas de correo por las que se recogieron los mensajes, que no servirían con correos reales.

## Bibliografía
 
**Dataset**
 
- Apache SpamAssassin, corpus público: https://spamassassin.apache.org/old/publiccorpus/
- Descripción del corpus (readme): https://spamassassin.apache.org/old/publiccorpus/readme.html
 
**Documentación**
 
- Python, módulo `email`: https://docs.python.org/3/library/email.html
- Python, módulo `re`: https://docs.python.org/3/library/re.html
- Python, módulo `html`: https://docs.python.org/3/library/html.html
- pandas: https://pandas.pydata.org/docs/
- Matplotlib: https://matplotlib.org/stable/
- scikit-learn, extracción de características de texto: https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction
- scikit-learn, `train_test_split`: https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html
- scikit-learn, validación cruzada: https://scikit-learn.org/stable/modules/cross_validation.html
- scikit-learn, `Pipeline`: https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.make_pipeline.html
- scikit-learn, Naive Bayes: https://scikit-learn.org/stable/modules/naive_bayes.html
 
**Material de clase**
 
- *Clasificación. Parte I - Clasificación binaria*
- *Clasificación. Parte II - Clasificación multiclase*
 
