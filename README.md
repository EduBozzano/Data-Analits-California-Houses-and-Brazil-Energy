# 📊 Análisis Exploratorio de Datos: Mercado Inmobiliario y Consumo Energético

## 📝 Descripción del Proyecto
Este repositorio contiene un proyecto completo de Análisis Exploratorio de Datos (EDA) dividido en dos fases. El objetivo es aplicar técnicas de limpieza, feature engineering y visualización de datos usando Python para extraer *insights* de negocio a partir de datos brutos.

1. **Fase 1 - Mercado Inmobiliario (California):** Análisis geográfico y de correlación de variables para entender qué factores influyen en el precio de las viviendas.
2. **Fase 2 - Mercado Energético (Brasil):** Análisis de series temporales para evaluar la evolución del consumo eléctrico segmentado por sectores económicos.

## 🛠️ Herramientas Utilizadas
* **Lenguaje:** Python 3
* **Análisis de Datos:** Pandas, NumPy
* **Visualización:** Matplotlib, Seaborn
* **Entorno:** Jupyter Notebook (VS Code)

## 💡 Hallazgos Principales (Insights)

### 🏡 Precios de Viviendas en California
* **El poder adquisitivo manda:** A través de un mapa de calor de correlaciones, se demostró que el ingreso medio (`median_income`) es el factor que más fuertemente predice el valor de una vivienda, superando a la ubicación o el tamaño.
* **Sesgos en los datos:** Se detectó un límite artificial (*capping*) en los precios máximos. Las propiedades valuadas por encima de los $500,000 USD fueron agrupadas en un único valor máximo, lo cual genera una anomalía estadística visible en la distribución.
* **El factor océano:** Los análisis segmentados (Boxplots) confirman que las propiedades en islas o cerca de la costa tienen un precio significativamente mayor que las ubicadas en el interior.

### ⚡ Consumo de Energía en Brasil
* **Dominio Industrial:** El sector industrial es históricamente el mayor consumidor de energía en el país, superando ampliamente a los sectores comercial y residencial.
* **El Efecto COVID-19 (El dato histórico):** El análisis de series temporales reveló una anomalía sin precedentes en 2020. Debido a los confinamientos por la pandemia, el consumo industrial sufrió una caída drástica, permitiendo que, por primera vez, el sector residencial igualara y superara brevemente al industrial debido al trabajo remoto y el encierro poblacional.

## 🚀 Cómo ejecutar este proyecto
1. Clona este repositorio: `git clone [Enlace del repositorio]`
2. Instala las dependencias necesarias:
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl
3. Los datasets ya se encuentran incluidos dentro de la carpeta /data de este repositorio, por lo que puedes ejecutar el Notebook directamente.