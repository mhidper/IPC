# Análisis y Predicción del IPC España 🇪🇸

Este proyecto está dedicado al análisis estadístico y la predicción del Índice de Precios de Consumo (IPC) en España. Utiliza datos oficiales del Instituto Nacional de Estadística (INE) y datos específicos de sectores clave (Energía y combustibles) y empresas representativas (Mercadona, Zara) para modelar la evolución de los precios.

## 📊 Descripción del Proyecto

El objetivo principal es entender cómo fluctúa el índice general de precios en función de sus componentes individuales. Mediante el uso de regresiones lineales (OLS) y transformaciones logarítmicas de las series temporales, el proyecto permite identificar los "motores" de la inflación en cada trimestre/mes.

## 📁 Estructura del Repositorio

- **`codigos/`**: Cuadernos de Jupyter con la lógica de análisis.
  - `ipc.ipynb`: Kernel principal de análisis general y modelado OLS.
  - `energía y combustibles.ipynb`: Análisis detallado del impacto energético.
  - `mercadona.ipynb` / `zara.ipynb`: Estudios de precios específicos por sector/empresa.
- **`Datos/`**: Almacén de fuentes de datos (Excel/CSV) organizadas por categoría:
  - `INE/`: Datos históricos oficiales.
  - `Mercadona/`, `Zara/`: Seguimiento de precios corporativos.
  - `Energía y combustibles/`: Datos de suministros y carburantes.
- **`Prediccion/`**: Resultados de las estimaciones y coeficientes de regresión almacenados en archivos Excel.
- **`CSVs/`**: Datos procesados y listos para su uso en visualizaciones o modelos adicionales.

## ⚙️ Metodología

1.  **Ingesta Automatizada**: El sistema identifica y carga automáticamente el archivo de datos más reciente en las carpetas de origen.
2.  **Transformación de Datos**:
    *   Tratamiento de valores nulos y limpieza de tipos.
    *   Cálculo de logaritmos naturales para estabilizar la varianza.
    *   Cálculo de primeras diferencias para obtener tasas de variación porcentual.
3.  **Modelado Estadístico**: Se aplican modelos de regresión `Least Squares` para ponderar la influencia de cada sub-índice sobre el IPC General.

## 🚀 Requisitos

- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Jupyter Notebook

---
*Este proyecto es una herramienta de análisis económico para monitorizar la evolución del coste de vida y las tendencias inflacionarias en el mercado español.*
