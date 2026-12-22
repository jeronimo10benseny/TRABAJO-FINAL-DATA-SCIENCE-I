# Siniestralidad vial en Argentina

### Análisis temporal y territorial nacional, CABA y clasificación de gravedad mediante Machine Learning

**Autor:** Jerónimo Diez Benseny  
**Curso:** Data Science I | Coderhouse  
**Lenguaje:** Python 3.13.8  
**Tipo de proyecto:** Análisis exploratorio de datos y clasificación supervisada

---

## 1. Descripción del proyecto

Este proyecto analiza la siniestralidad vial en Argentina y en la Ciudad Autónoma de Buenos Aires (CABA), integrando técnicas de limpieza de datos, análisis exploratorio (EDA), visualización estadística y Machine Learning.

La investigación se desarrolla en tres dimensiones:

1. Evolución temporal de las víctimas fatales por siniestros viales en Argentina.
2. Análisis temporal, territorial y de gravedad de los siniestros registrados en CABA entre 2019 y 2025.
3. Clasificación de siniestros leves frente a graves o mortales mediante aprendizaje supervisado.

El proyecto combina análisis descriptivo con una evaluación crítica de las posibilidades y limitaciones del modelado predictivo.

## 2. Pregunta de investigación

**¿Los horarios con mayor cantidad de siniestros son también aquellos donde se registra una mayor proporción de hechos graves o mortales?**

El análisis permitió identificar que los momentos con mayor frecuencia de siniestros no necesariamente presentan las mayores proporciones de gravedad.

## 3. Objetivos

- Analizar la evolución nacional de víctimas fatales.
- Comparar indicadores de mortalidad vial entre jurisdicciones.
- Identificar patrones temporales y territoriales en CABA.
- Examinar las diferencias entre frecuencia y gravedad.
- Analizar características de las víctimas y tipos de vía.
- Entrenar y comparar modelos de clasificación supervisada.
- Evaluar el rendimiento sobre registros posteriores al entrenamiento.

## 4. Fuentes de información

Se utilizaron las siguientes fuentes:

- **Gobierno de CABA:** registros de siniestros viales y víctimas (2019-2025).
- **Agencia Nacional de Seguridad Vial (ANSV):** informes y tasas de mortalidad vial.
- **INDEC:** Censo Nacional de Población, Hogares y Viviendas 2022.
- **DatoPuro:** serie histórica nacional de víctimas fatales.
- **Cartografía de CABA:** delimitaciones geográficas de las 15 comunas.

Las fuentes presentan diferentes unidades de análisis, períodos y coberturas.

### Alcance temporal

El análisis detallado de CABA comprende 2019-2025.

El análisis de evolución nacional se delimitó a 2017-2024. Aunque el archivo original de DatoPuro contiene registros posteriores, estos no se incorporaron a las tablas y visualizaciones nacionales del proyecto.

Por lo tanto, las conclusiones nacionales corresponden exclusivamente al período analizado.

## 5. Tecnologías utilizadas

- Python 3.13.8
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Shapely
- Pdfplumber
- Jupyter Notebook
- Visual Studio Code

Las dependencias se encuentran documentadas en `requirements.txt`.

## 6. Estructura del proyecto

```text
Trabajo Final/
│
├── 01. Datos Principales/
│   └── Datasets originales
│
├── 02. Documentacion/
│   └── Informes y fuentes documentales
│
├── 03. Archivados/
│   └── Archivos secundarios
│
├── 04. Notebooks/
│   └── Siniestralidad_Vial_Argentina_CABA.ipynb
│
├── 05. Resultados/
│   ├── Graficos/
│   ├── Datasets_Limpios/
│   └── Tablas_Analisis/
│
├── 06. Informe Final/
│   ├── Informe en PDF
│   └── Informe editable en Word
│
├── README.md
└── requirements.txt
```

## 7. Análisis exploratorio

Se analizaron 65.818 siniestros registrados en CABA entre 2019 y 2025.

### Principales hallazgos

- Las 17:00 concentraron la mayor cantidad de siniestros, con 4.748 registros.
- Las 03:00 presentaron la mayor proporción de hechos graves o mortales, con 15,75%.
- Los viernes registraron la mayor cantidad de siniestros.
- Los domingos presentaron la mayor proporción de hechos graves o mortales.
- La Comuna 1 concentró la mayor cantidad de siniestros.
- La Comuna 4 presentó la mayor proporción de hechos graves o mortales, con 6,10%.

Estos resultados evidencian la importancia de analizar cantidades absolutas y proporciones de gravedad de manera complementaria.

## 8. Machine Learning

### Problema de clasificación

Se desarrolló un problema de clasificación binaria:

- **Clase 0:** siniestro leve.
- **Clase 1:** siniestro grave o mortal.

La distribución de la variable objetivo fue:

| Clase | Registros | Proporción |
|---|---:|---:|
| Leve | 62.174 | 94,46% |
| Grave o mortal | 3.644 | 5,54% |
| **Total** | **65.818** | **100%** |

### Algoritmos evaluados

Se compararon:

1. Regresión logística.
2. Random Forest.

Se seleccionó un Random Forest ampliado con 200 árboles y siete variables predictoras.

### Variables predictoras

1. `anio_siniestro`
2. `mes_numero`
3. `dia_semana_numero`
4. `hora_numero`
5. `comuna_siniestro`
6. `tipo_de_via_siniestro`
7. `participantes_siniestro`

Las primeras seis variables describen características temporales y territoriales.

La variable `participantes_siniestro` incorpora información sobre los participantes involucrados en el hecho.

Esta última característica limita la utilización del modelo para predicciones anteriores a la ocurrencia de un siniestro.

### Separación temporal

Para evaluar el modelo sobre registros posteriores a los utilizados durante el entrenamiento, se implementó una separación temporal:

| Conjunto | Período | Registros |
|---|---|---:|
| Entrenamiento | 2019-2024 | 54.066 |
| Prueba final | 2025 | 11.752 |

Se reservaron los registros de 2025 para la evaluación final.

### Modelo seleccionado

- **Algoritmo:** Random Forest.
- **Cantidad de árboles:** 200.
- **Variables predictoras:** 7.
- **Umbral de clasificación:** 0,50.
- **Variable objetivo:** gravedad binaria.

El preprocesamiento y las transformaciones se implementaron mediante herramientas de Scikit-learn.

### Resultados finales

Evaluación sobre los 11.752 siniestros de 2025:

| Métrica | Resultado |
|---|---:|
| Accuracy | 80,40% |
| Balanced Accuracy | 61,76% |
| Precision (grave o mortal) | 14,54% |
| Recall (grave o mortal) | 40,28% |
| F1-score (grave o mortal) | 21,37% |
| Average Precision | 14,76% |

### Matriz de confusión

| Gravedad real / Predicción | Leve | Grave o mortal |
|---|---:|---:|
| Leve | 9.136 | 1.839 |
| Grave o mortal | 464 | 313 |

El modelo identificó correctamente 313 de los 777 siniestros graves o mortales registrados durante 2025.

Sin embargo, presentó una cantidad considerable de falsas alarmas y casos no detectados.

### Interpretación

El modelo mostró cierta capacidad para distinguir la clase minoritaria, aunque su rendimiento final resultó limitado.

Por lo tanto, no se recomienda su utilización como sistema operativo de clasificación automática de gravedad.

El ejercicio constituye una aplicación académica de clasificación supervisada, preprocesamiento y evaluación temporal.

## 9. Reproducibilidad

### Requisitos

- Python 3.13.8.
- Dependencias especificadas en `requirements.txt`.
- Datasets originales incluidos en el proyecto.

### Instalación

**1. Descargar el proyecto.**

**2. Abrir una terminal en la carpeta principal.**

**3. Crear un entorno virtual:**

```bash
python -m venv .venv
```

**4. Activar el entorno virtual.**

En Windows:

```powershell
.venv\Scripts\activate
```

**5. Instalar las dependencias:**

```bash
python -m pip install -r requirements.txt
```

**6. Abrir el notebook:**

```text
04. Notebooks/Siniestralidad_Vial_Argentina_CABA.ipynb
```

**7. Seleccionar el entorno virtual como kernel de Python.**

**8. Ejecutar todas las celdas en orden.**

### Consideraciones

El notebook utiliza rutas relativas a la estructura del proyecto.

Por lo tanto, deben conservarse los nombres y ubicaciones de los archivos originales.

La ejecución completa fue comprobada en el entorno de desarrollo utilizado para el proyecto.

La instalación y ejecución en un entorno independiente no han sido verificadas.

## 10. Limitaciones

- Existencia de valores faltantes y categorías desconocidas.
- Diferencias en la calidad de los registros entre períodos.
- Ausencia de información completa sobre exposición al tránsito.
- Diferencias metodológicas entre las fuentes nacionales y de CABA.
- Desbalance importante entre las clases de gravedad.
- Disponibilidad de algunas variables únicamente después de ocurrido el siniestro.

Los resultados descriptivos no permiten establecer relaciones causales.

El modelo de Machine Learning no constituye un sistema para anticipar accidentes futuros.

## 11. Informe final

La carpeta `06. Informe Final` contiene un informe académico-profesional que sintetiza:

- Objetivos y metodología.
- Principales hallazgos nacionales.
- Análisis exploratorio de CABA.
- Resultados de Machine Learning.
- Recomendaciones.
- Limitaciones y conclusiones.

El PDF está destinado a facilitar la lectura y comunicación de los resultados.

El notebook constituye el documento técnico principal.

## 12. Finalidad

Proyecto desarrollado como trabajo final de Data Science I en Coderhouse y como parte de un portafolio profesional de análisis de datos.

**Autor:** Jerónimo Diez Benseny.