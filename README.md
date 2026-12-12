# 📊 ConnectaTel – Análisis estadístico y segmentación de clientes

## 📌 Descripción del proyecto

Proyecto de análisis de datos desarrollado como parte del Sprint 7 del programa Data Analyst de TripleTen.

ConnectaTel es una empresa de telecomunicaciones con operaciones en México y Colombia. El proyecto analiza el comportamiento de consumo de sus clientes durante 2024, identificando patrones de uso, valores atípicos y oportunidades de mejora comercial.

## 🎯 Objetivos

- Explorar y limpiar datos de diferentes fuentes.
- Identificar problemas de calidad de datos.
- Analizar estadísticamente el comportamiento de los clientes.
- Detectar valores atípicos mediante el método IQR.
- Segmentar clientes por edad y nivel de consumo.
- Generar recomendaciones comerciales basadas en datos.
- Identificar oportunidades de retención, fidelización y venta adicional.

## 🛠️ Herramientas y tecnologías

| Herramienta | Aplicación |
|---|---|
| Python | Procesamiento y análisis de datos |
| Pandas | Limpieza, transformación y agrupación |
| NumPy | Operaciones y segmentación lógica |
| Seaborn | Visualización estadística |
| Matplotlib | Creación y personalización de gráficos |
| Jupyter Notebook | Desarrollo y documentación |
| GitHub | Publicación y control de versiones |

## 📂 Fuentes de datos

| Dataset | Descripción | Registros originales |
|---|---|---:|
| plans.csv | Catálogo de planes comerciales | 2 |
| users_latam.csv | Información de clientes | 4,000 |
| usage.csv | Registros de llamadas y mensajes | 40,000 |

## 🔄 Metodología

1. Carga y exploración de los datasets.
2. Identificación de valores nulos e inconsistencias.
3. Corrección de valores sentinels y fechas inválidas.
4. Análisis del mecanismo de ausencia de datos (MAR).
5. Agrupación e integración de información por usuario.
6. Estadística descriptiva.
7. Visualización mediante histogramas y boxplots.
8. Detección de outliers mediante el rango intercuartílico (IQR).
9. Segmentación de clientes mediante condiciones lógicas.
10. Análisis cruzado de segmentos.
11. Elaboración de conclusiones y recomendaciones ejecutivas.

## 📈 Principales resultados

### Segmentación por nivel de uso

| Segmento | Clientes | Porcentaje |
|---|---:|---:|
| Uso medio | 2,941 | 73.52% |
| Bajo uso | 781 | 19.53% |
| Alto uso | 278 | 6.95% |
| Total | 4,000 | 100% |

### Segmentación por edad

| Segmento | Clientes | Porcentaje |
|---|---:|---:|
| Jóvenes (18-29 años) | 760 | 19.00% |
| Adultos (30-59 años) | 2,018 | 50.45% |
| Adultos mayores (60 años o más) | 1,222 | 30.55% |

### Distribución por plan contratado

| Plan | Clientes | Porcentaje |
|---|---:|---:|
| Básico | 2,595 | 64.875% |
| Premium | 1,405 | 35.125% |

### Identificación de valores atípicos

| Variable | Outliers | Porcentaje |
|---|---:|---:|
| Cantidad de mensajes | 45 | 1.125% |
| Cantidad de llamadas | 30 | 0.75% |
| Minutos de llamadas | 94 | 2.35% |

Los valores atípicos se conservaron debido a que podrían representar comportamientos reales de consumo. Su presencia no constituye por sí sola evidencia de fraude o errores.

## 💡 Hallazgos del negocio

- El segmento de uso medio representa la mayor parte de la cartera de clientes.
- Los adultos constituyen el grupo demográfico más numeroso.
- Los patrones de consumo son visualmente similares entre los planes Básico y Premium.
- Se identificaron 185 clientes del plan Básico clasificados como usuarios de alto uso.
- Se identificaron 266 clientes Premium clasificados como usuarios de bajo uso.
- La segmentación por comportamiento permite complementar la segmentación demográfica.

## 🚀 Recomendaciones comerciales

- Fortalecer las estrategias de retención y fidelización del segmento de uso medio.
- Evaluar oportunidades de upselling en clientes del plan Básico con alto consumo.
- Revisar el aprovechamiento de los beneficios del plan Premium.
- Evaluar planes y ofertas personalizados según el comportamiento de consumo.
- Monitorear patrones de uso atípicos.
- Implementar controles para mejorar la calidad de los datos.
- Incorporar métricas de churn, ARPU y rentabilidad en futuros análisis.

Estas recomendaciones deben validarse con información adicional de consumo mensual, datos móviles, ingresos y costos.

## ▶️ Cómo ejecutar el proyecto

1. Descargar el notebook de este repositorio.
2. Abrirlo en Jupyter Notebook o Google Colab.
3. Instalar las librerías necesarias:

   ```bash
   pip install pandas numpy seaborn matplotlib
   ```

4. Obtener los tres datasets originales proporcionados por TripleTen.
5. Colocar los archivos en una carpeta accesible.
6. Ajustar las rutas de carga de los archivos CSV según el entorno utilizado.
7. Ejecutar todas las celdas del notebook en orden.

## 🧠 Competencias desarrolladas

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Quality
- Descriptive Statistics
- Data Visualization
- Outlier Detection
- Customer Segmentation
- Business Analytics
- Customer Retention Analysis
- Data Storytelling

## 🎓 Contexto académico

- Institución: TripleTen
- Programa: Data Analyst
- Sprint: 7
- Proyecto: 6 – Análisis de una empresa de telecomunicaciones
- Año: 2026

## 👨‍💻 Autor

**Jorge Gómez**

Profesional de Customer Success y analista de datos en formación, enfocado en transformar datos en información útil para la toma de decisiones, la retención de clientes y la mejora continua del negocio.

GitHub: https://github.com/jorgegomez-analytics
