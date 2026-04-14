# 📞 Análisis de Rentabilidad: Megaline Telecom 
![Analysis](https://img.shields.io/badge/Business_Intelligence-Data_Analysis-orange?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)

## 📋 Resumen del Proyecto
El departamento comercial de **Megaline**, un operador de telecomunicaciones, busca ajustar su presupuesto de publicidad basándose en el comportamiento de los clientes. Este análisis compara dos planes de tarifas principales: **Surf** y **Ultimate**, para determinar cuál de ellos genera más ingresos.

El objetivo principal es validar si la diferencia de ingresos es estadística significativa o fruto del azar, permitiendo a la empresa optimizar sus estrategias de marketing.

---

## 🎯 Objetivos Principales
* **Limpieza de Datos:** Procesamiento de datos de llamadas, SMS y consumo de datos (MB).
* **Análisis de Comportamiento:** Estudiar cuántos minutos, mensajes y gigabytes consumen los usuarios de cada plan al mes.
* **Pruebas de Hipótesis (A/B Testing):**
    1. El ingreso promedio de los usuarios de las tarifas Ultimate y Surf difiere.
    2. El ingreso promedio de los usuarios de la zona NY-NJ es diferente al de otras regiones.

---

## 📊 Visualizaciones e Insights
<img width="831" height="492" alt="image" src="https://github.com/user-attachments/assets/3d511f44-e3a6-4e64-b935-35fb7858eb71" />


### Descubrimientos Clave:
* **Consumo de Datos:** Los usuarios del plan Surf suelen exceder su límite con frecuencia, generando ingresos adicionales por cargos extra.
* **Rentabilidad:** Aunque el plan Ultimate es más caro, el plan Surf puede resultar más lucrativo por los recargos individuales si el usuario no controla su consumo.

---

## 🛠️ Herramientas Utilizadas
* **Pandas:** Estructuración y limpieza de datasets.
* **Matplotlib / Seaborn:** Visualización de distribuciones y outliers.
* **Scipy.stats:** Ejecución de pruebas T de Student para validación de hipótesis.

