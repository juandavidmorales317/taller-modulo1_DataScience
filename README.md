# Taller Módulo 1 — Análisis de Salud Mundial 🌍

**Autor:** Juan David Morales 
**Máster:** IA & Data Science — DevSeniorCode  
**Fecha:** 1 Mayo 2026

---

## Descripción

Este proyecto es el taller integrador del Módulo 1 del Máster en IA & Data Science de DevSeniorCode. El objetivo es demostrar el dominio de los fundamentos de Python, el manejo de datos con Pandas y el uso de Git como herramienta de control de versiones.

Para lograrlo se trabajó con un dataset real de indicadores de salud pública de 159 países, aplicando limpieza de datos, estadísticas descriptivas, filtrado, agrupaciones y análisis exploratorio completo.

---

## Dataset

El archivo `salud_mundial.csv` contiene información de **159 países** con **13 indicadores de salud pública**, incluyendo esperanza de vida, gasto en salud, mortalidad infantil, cobertura de vacunación, número de médicos por habitante, entre otros. Los datos están organizados por región geográfica (África, Américas, Asia, Europa, Oceanía) y por nivel de ingresos (Low, Medium, High, Very High).

El dataset incluye valores nulos intencionales para practicar limpieza de datos, tal como ocurre en proyectos reales.

| Columna | Descripción |
|---|---|
| `pais` | Nombre del país |
| `region` | Continente o región geográfica |
| `nivel_ingresos` | Nivel económico del país |
| `esperanza_vida` | Esperanza de vida al nacer (años) |
| `gasto_salud_usd` | Gasto per cápita en salud (USD/año) |
| `mortalidad_infantil` | Muertes por cada 1,000 nacidos vivos |
| `medicos_por_1000` | Médicos por cada 1,000 habitantes |
| `vacunacion_pct` | % de cobertura de vacunación |
| ... | ... |

---

## Cómo ejecutar

1. Clona el repositorio:
   ```bash
   git clone https://github.com/juandavidmorales317/taller-modulo1_DataScience.git
   cd taller-modulo1
   ```

2. Instala las dependencias necesarias:
   ```bash
   pip install pandas jupyter
   ```

3. Asegúrate de que el archivo `salud_mundial.csv` esté en la misma carpeta que el notebook.

4. Abre Jupyter Notebook:
   ```bash
   jupyter notebook taller_modulo1.ipynb
   ```

5. Ejecuta todas las celdas en orden: **Kernel → Restart & Run All**

---

## Hallazgos principales

- **Europa lidera en esperanza de vida** con un promedio de 77.65 años, mientras que África se encuentra en el extremo opuesto con apenas 63.51 años. La diferencia de 14 años entre ambas regiones refleja desigualdades profundas en acceso a servicios de salud, nutrición e infraestructura.

- **El gasto en salud y la esperanza de vida tienen una correlación moderada-alta de 0.665**, lo que confirma que invertir más en salud está asociado a vivir más años. Sin embargo, la relación no es perfecta: existen países con gasto medio y esperanza de vida alta, lo que sugiere que la eficiencia y equidad del sistema importan tanto como el presupuesto.

- **Solo el 39.62% de los países tiene una esperanza de vida "Alta" (≥75 años)**, mientras que casi la mitad del mundo (49.69%) se encuentra en categoría "Media" (60-74 años) y un 10.69% todavía en categoría "Baja" (menos de 60 años). Esto pone en perspectiva cuánto camino queda por recorrer en salud global.

- **La mortalidad infantil en países de bajos ingresos es dramáticamente mayor**: un promedio de 63 muertes por cada 1,000 nacidos vivos, frente a valores de un dígito en países con ingresos muy altos. Este indicador es quizás el más crudo para medir la desigualdad sanitaria global.

---

## Tecnologías

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.x-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Git](https://img.shields.io/badge/Git-GitHub-black)

- **Python 3.11** — Lenguaje principal
- **Pandas** — Análisis y manipulación de datos
- **Jupyter Notebook** — Entorno interactivo
- **Git & GitHub** — Control de versiones y repositorio remoto

---

## Estructura del repositorio

```
taller-modulo1/
├── taller_modulo1.ipynb   # Notebook principal con todo el análisis
├── salud_mundial.csv      # Dataset de 159 países
└── README.md              # Este archivo
```
