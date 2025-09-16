# Análisis Estadístico de Frecuencias Cardíacas: Estudio Placebo vs Intervención

## 📊 Descripción del Proyecto

Este proyecto presenta un análisis estadístico comprehensivo de un estudio experimental diseñado para evaluar el efecto de una intervención activa sobre la frecuencia cardíaca en comparación con un grupo placebo. El análisis se basa en datos de 166 participantes y utiliza técnicas estadísticas rigurosas para determinar la significancia de las diferencias observadas.

## 🎯 Objetivos

- **Objetivo Principal**: Evaluar si existe una diferencia estadísticamente significativa en la frecuencia cardíaca entre el grupo placebo y el grupo intervención
- **Objetivos Específicos**:
  - Caracterizar la distribución de frecuencias cardíacas en ambos grupos
  - Verificar supuestos estadísticos para la selección apropiada de pruebas
  - Calcular intervalos de confianza para la diferencia de medias
  - Determinar la magnitud del efecto (significancia práctica)

## 📁 Estructura del Proyecto

```
📦 data-science-env/vscode_agent
├── 📊 Analysis2.ipynb          # Notebook principal con análisis completo
├── 📊 Analysis.ipynb           # Notebook preliminar
├── 📄 unequalVarianceTTestData.csv  # Conjunto de datos
└── 📖 README.md               # Este archivo
```

## 📈 Conjunto de Datos

**Archivo**: `unequalVarianceTTestData.csv`

### Características:

- **n = 166** participantes
- **Variables**:
  - `Frecuencia cardíaca (lpm)`: Variable continua (latidos por minuto)
  - `Grupo`: Variable categórica (Grupo Placebo, Grupo Intervención)
- **Distribución**: 88 participantes placebo (53.0%), 78 participantes intervención (47.0%)
- **Rango**: 69.1 - 109.5 lpm

## 🔬 Metodología Estadística

### Análisis Descriptivo

- Medidas de tendencia central y dispersión
- Visualizaciones exploratorias (histogramas, boxplots, Q-Q plots)
- Identificación de valores atípicos

### Verificación de Supuestos

- **Normalidad**: Prueba de Shapiro-Wilk
- **Homogeneidad de varianzas**: Prueba de Levene
- **Selección de pruebas**: Basada en cumplimiento de supuestos

### Análisis Inferencial

- **Prueba principal**: Mann-Whitney U (no paramétrica)
- **Pruebas complementarias**: t-test de Student y Welch
- **Nivel de significancia**: α = 0.05

### Estimación por Intervalos

- Intervalo de confianza del 95% para la diferencia de medias
- Método de Welch para varianzas desiguales

### Tamaño del Efecto

- d de Cohen para cuantificar la magnitud práctica
- Interpretación según criterios estándar

## 📊 Resultados Principales

### Estadísticas Descriptivas

| Grupo        | n   | Media (lpm) | DE (lpm) | Mediana (lpm) |
| ------------ | --- | ----------- | -------- | ------------- |
| Placebo      | 88  | 90.25       | 5.17     | 90.80         |
| Intervención | 78  | 88.31       | 8.42     | 88.75         |

### Resultados Inferenciales

- **Diferencia observada**: 1.94 lpm (Placebo > Intervención)
- **Mann-Whitney U**: U = 3924, p = 0.112
- **Intervalo de confianza 95%**: [-0.56, 4.96] lpm
- **d de Cohen**: 0.157 (efecto trivial)

### Conclusión Principal

> **No existe evidencia estadísticamente significativa** de que la intervención produzca cambios en la frecuencia cardíaca comparada con el placebo (p = 0.112 > 0.05).

## 🛠️ Tecnologías Utilizadas

### Lenguajes y Entornos

- **Python 3.x**
- **Jupyter Notebook**

### Librerías Principales

```python
# Análisis de datos
import pandas as pd
import numpy as np

# Visualización
import matplotlib.pyplot as plt
import seaborn as sns

# Estadística
from scipy import stats
from scipy.stats import ttest_ind, mannwhitneyu, levene, shapiro
```

## 🚀 Cómo Ejecutar el Análisis

### Prerrequisitos

1. Python 3.7+ instalado
2. Jupyter Notebook o JupyterLab
3. Librerías requeridas (ver `requirements.txt` si está disponible)

### Instalación de Dependencias

```bash
pip install pandas numpy matplotlib seaborn scipy
```

### Ejecución

1. Clonar o descargar el repositorio
2. Abrir `Analysis2.ipynb` en Jupyter
3. Ejecutar todas las celdas secuencialmente
4. Revisar resultados y visualizaciones

## 📝 Estructura del Notebook

El notebook `Analysis2.ipynb` está organizado en las siguientes secciones:

1. **Configuración Inicial**: Setup de alta resolución para gráficos
2. **Importación de Librerías**: Carga de dependencias necesarias
3. **Carga y Preparación**: Lectura y limpieza de datos
4. **Análisis Exploratorio**: Inspección inicial del dataset
5. **Estadística Descriptiva**: Caracterización por grupos
6. **Visualización**: Gráficos exploratorios y comparativos
7. **Evaluación de Supuestos**: Pruebas de normalidad y homogeneidad
8. **Análisis Inferencial**: Pruebas de hipótesis
9. **Intervalos de Confianza**: Estimación por intervalos
10. **Tamaño del Efecto**: Significancia práctica
11. **Conclusiones**: Síntesis de resultados

## 🔍 Interpretación de Resultados

### Significancia Estadística

- **p-valor = 0.112** > α = 0.05 → No se rechaza H₀
- No hay evidencia suficiente para concluir diferencias entre grupos

### Significancia Práctica

- **d de Cohen = 0.157** → Efecto trivial según criterios estándar
- La diferencia observada carece de relevancia clínica

### Intervalo de Confianza

- **IC 95%: [-0.56, 4.96] lpm** incluye el cero
- Confirma la ausencia de diferencia significativa

## 🎯 Recomendaciones

1. **Tamaño muestral**: Considerar incrementar n si se sospecha un efecto de menor magnitud
2. **Variables de confusión**: Explorar factores adicionales que puedan influir en la frecuencia cardíaca
3. **Diseño experimental**: Evaluar la potencia estadística del estudio actual
4. **Análisis de equivalencia**: Considerar pruebas de equivalencia si el objetivo es demostrar que no hay diferencia

## 👨‍💻 Autor

**Luciano Sica**  
_Fecha de análisis: 16 de septiembre de 2025_

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

---

_Para consultas o git init sobre el análisis, por favor contactar al autor._
