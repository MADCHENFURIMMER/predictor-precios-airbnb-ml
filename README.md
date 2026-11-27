# Predictor de Precios Airbnb Sudamérica (Machine Learning)

Proyecto académico de **Aprendizaje Supervisado (Regresión)** desarrollado en Python para estimar tarifas dinámicas por noche en alojamientos de Sudamérica, integrando variables del inmueble con indicadores macroeconómicos de costo de vida.

---

## Objetivo del Proyecto
Construir y desplegar un modelo predictivo capaz de calcular el precio justo por noche (en **USD** y moneda local) a partir de características de ubicación, tipo de propiedad, comportamiento de multipropietarios y contexto económico de la ciudad.

## Enfoque de Machine Learning
* **Paradigma:** Aprendizaje Supervisado (Regresión).
* **Algoritmo:** `RandomForestRegressor` (Scikit-Learn) con preprocesamiento automatizado mediante `Pipeline` y `OneHotEncoder`.
* **Normalización:** Estandarización de monedas locales (COP, CLP, ARS, BRL) a Dólares Estadounidenses (USD) y agrupación de alta cardinalidad en los 150 barrios principales.
* **Despliegue:** Interfaz web interactiva generada con **Gradio**.

---

## Estructura del Repositorio

| Archivo | Descripción |
| :--- | :--- |
| `Predictor_Airbnb_Gradio.ipynb` | Notebook de Google Colab con la limpieza, cruce de tablas, entrenamiento y despliegue en Gradio. |
| `dim_numbeo.csv` | Tabla de dimensión con índices macroeconómicos por ciudad (*Cost of Living Index*, *Rental Index*, *Local Purchasing Power*). |
| `LICENSE` | Licencia MIT del proyecto. |

> **Nota sobre el dataset principal (`dim_listing.csv`):** Debido al límite de tamaño de GitHub, el archivo completo de propiedades exportado desde el modelo estrella se encuentra alojado externamente: **https://drive.google.com/file/d/1y0mOa4g9jsB9N6NUaK_Jm5I-3IscM0kI/view?usp=sharing**

---

## Cómo ejecutar este proyecto

1. Abre el archivo `Predictor_Airbnb_Gradio.ipynb` en **Google Colab**.
2. Sube los archivos `dim_listing.csv` y `dim_numbeo.csv` en el panel lateral de archivos de Colab.
3. Ejecuta la celda de instalación (`!pip install -q gradio`).
4. Ejecuta la celda principal para entrenar el modelo y abrir el enlace público interactivo de **Gradio**.

---

## Tecnologías Utilizadas
* **Python 3**
* **Pandas** (Manipulación y cruce de datos)
* **Scikit-Learn** (Preprocesamiento y modelo Random Forest)
* **Gradio** (Interfaz web interactiva)
* **Power BI / DAX Studio** (Extracción desde el modelo de datos)
