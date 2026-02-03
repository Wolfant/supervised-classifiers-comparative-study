# Estudio Comparativo de Clasificadores Supervisados

##  Objetivo General

Desarrollar, entrenar y comparar clasificadores supervisados usando **Random Forest**, **SVM**, **Árboles de Decisión** y **Regresión Logística**, aplicados a un caso técnico de detección de patrones en datos de comportamiento de usuarios en redes sociales.

##  Descripción del Proyecto

Este proyecto implementa y compara cuatro modelos de aprendizaje supervisado para predecir si un cliente realizará una compra basándose en características demográficas (edad, salario estimado y género). El análisis incluye:

- **Análisis exploratorio de datos (EDA)**
- **Preprocesamiento y escalado de variables**
- **Implementación de modelos supervisados**
- **Evaluación comparativa de rendimiento**
- **Visualización de fronteras de decisión**
- **Validación cruzada**

##  Estructura del Repositorio

```
supervised-classifiers-comparative-study/
│
├── README.md                                    # Documentación principal
├── requirements.txt                             # Dependencias del proyecto
├── Social_Network_Ads.csv                      # Dataset principal
│
├── Modelos_Supervisados_labGuiado.ipynb       # Notebook principal - CLASIFICACIÓN
├── Modelos_regresion_Supervisados_lab.ipynb   # Notebook complementario - REGRESIÓN
│
└── resultados/                                 # Gráficos y resultados (generados)
    ├── pairplot.png
    ├── correlation_matrix.png
    ├── confusion_matrix_*.png
    ├── decision_boundary_*.png
    └── cross_validation_comparison.png
```

##  Configuración del Entorno

### Requisitos Previos
- Python 3.8 o superior
- Jupyter Notebook o JupyterLab
- pip (gestor de paquetes de Python)

### 1. Clonar el Repositorio
```bash
git clone https://github.com/tu-usuario/supervised-classifiers-comparative-study.git
cd supervised-classifiers-comparative-study
```

### 2. Crear Entorno Virtual (Recomendado)

#### Usando venv:
```bash
# Crear entorno virtual
python -m venv venv

# Activar entorno virtual
# En macOS/Linux:
source venv/bin/activate
# En Windows:
venv\Scripts\activate
```

#### Usando conda:
```bash
# Crear entorno virtual
conda create -n ml-classifiers python=3.9
conda activate ml-classifiers
```

### 3. Instalar Dependencias
```bash
# Instalar todas las dependencias desde requirements.txt
pip install -r requirements.txt
```

### 4. Configuración del Kernel de Jupyter

#### Opción A: Usar el entorno virtual como kernel
```bash
# Instalar ipykernel en el entorno virtual
pip install ipykernel

# Agregar el entorno como kernel de Jupyter
python -m ipykernel install --user --name=ml-classifiers --display-name="Python (ML Classifiers)"
```

#### Opción B: Verificar que Jupyter esté instalado
```bash
# Si usaste conda
conda install jupyter

# Si usaste pip
pip install jupyter notebook jupyterlab
```

### 5. Iniciar Jupyter Notebook
```bash
# Iniciar Jupyter Notebook
jupyter notebook

# O Jupyter Lab
jupyter lab
```

### 6. Seleccionar el Kernel Correcto
1. Abrir el notebook `Modelos_Supervisados_labGuiado.ipynb`
2. En el menú: **Kernel → Change Kernel → Python (ML Classifiers)**
3. Verificar que todas las librerías se importan correctamente ejecutando la primera celda

##  Dataset

### Social Network Ads
- **Origen**: Dataset simulado de comportamiento de usuarios en redes sociales
- **Tamaño**: 400 muestras
- **Variables**:
  - `User ID`: Identificador único del usuario
  - `Gender`: Género (Male/Female)
  - `Age`: Edad (18-60 años)
  - `EstimatedSalary`: Salario estimado ($15,000 - $150,000)
  - `Purchased`: Variable objetivo (0: No compra, 1: Compra)

### Características del Problema
- **Tipo**: Problema de clasificación binaria supervisada
- **Objetivo**: Predecir si un usuario realizará una compra
- **Features**: Edad, género y salario estimado
- **Clases**: No compra (0) vs Compra (1)

##  Modelos Implementados

### 1. Random Forest Classifier
- **Algoritmo**: Ensemble de 100 árboles de decisión
- **Parámetros**: n_estimators=100, random_state=45
- **Ventajas**: Alta precisión, robusto al overfitting, maneja bien datos categóricos

### 2. Regresión Logística
- **Algoritmo**: Regresión logística con regularización L2
- **Interpretabilidad**: Alta (coeficientes lineales)
- **Ventajas**: Rápido, simple, probabilidades calibradas

### 3. Support Vector Machine (SVM)
- **Kernel**: RBF (Radial Basis Function)
- **Parámetros**: C=1.0, gamma='scale'
- **Ventajas**: Efectivo en alta dimensionalidad, robusto

### 4. Árbol de Decisión
- **Profundidad máxima**: 4 niveles
- **Criterio**: Gini impurity
- **Ventajas**: Altamente interpretable, captura relaciones no lineales

##  Métricas de Evaluación

### Métricas Principales
- **Precisión (Precision)**: TP / (TP + FP)
- **Recall (Sensibilidad)**: TP / (TP + FN)
- **F1-Score**: Media armónica de Precision y Recall
- **Accuracy**: (TP + TN) / (TP + TN + FP + FN)

### Métodos de Validación
- **Hold-out**: 80% entrenamiento, 20% prueba
- **Validación Cruzada**: 5-fold cross-validation
- **Matriz de Confusión**: Visualización de errores de clasificación

##  Metodología

### 1. Análisis Exploratorio (EDA)
- Estadísticas descriptivas
- Matriz de correlación
- Visualización de distribuciones
- Análisis de relaciones entre variables

### 2. Preprocesamiento
- Eliminación de columnas irrelevantes (User ID)
- Categorización avanzada de variables (Age_Group, Salary_Level)
- Codificación de variables categóricas (Gender: Female=0, Male=1)
- Escalado de características (StandardScaler)
- División train-test (80-20)

### 3. Entrenamiento y Evaluación
- Implementación de cada modelo
- Optimización de hiperparámetros
- Evaluación con múltiples métricas
- Análisis comparativo

### 4. Visualización
- Matrices de confusión
- Fronteras de decisión (2D)
- Gráficos comparativos de rendimiento
- Importancia de características

##  Resultados Esperados

### Tabla Comparativa de Modelos
| Modelo | Accuracy | Precision | Recall | F1-Score |
|--------|----------|-----------|---------|----------|
| Random Forest | ~0.92 | ~0.89 | ~0.85 | ~0.87 |
| SVM (RBF) | ~0.91 | ~0.87 | ~0.82 | ~0.84 |
| Regresión Logística | ~0.89 | ~0.84 | ~0.77 | ~0.80 |
| Árbol de Decisión | ~0.88 | ~0.82 | ~0.79 | ~0.80 |

### Interpretación de Resultados
- **Random Forest**: Mejor rendimiento general, excelente para datos categóricos
- **SVM**: Segundo mejor rendimiento, robusto ante ruido
- **Regresión Logística**: Balance entre interpretabilidad y rendimiento
- **Árbol de Decisión**: Máxima interpretabilidad, reglas claras

##  Ejecución del Proyecto

### Notebook Principal: Clasificación
```bash
# Abrir el notebook principal
jupyter notebook Modelos_Supervisados_labGuiado.ipynb
```

**Orden de ejecución:**
1. **Celdas 1-2**: Importación de librerías y carga de datos
2. **Celdas 3-5**: Análisis exploratorio y visualizaciones
3. **Celdas 6-7**: Preprocesamiento y división de datos  
4. **Celdas 8-11**: Entrenamiento de modelos individuales (RF, LR, SVM, Árbol)
5. **Celdas 12-13**: Comparación y validación cruzada
6. **Celdas 14-15**: Visualización de fronteras de decisión

### Notebook Complementario: Regresión
```bash
# Notebook adicional para regresión
jupyter notebook Modelos_regresion_Supervisados_lab.ipynb
```

##  Lista de Verificación

- [ ] Entorno virtual activado
- [ ] Dependencias instaladas (`pip install -r requirements.txt`)
- [ ] Kernel de Jupyter configurado
- [ ] Dataset `Social_Network_Ads.csv` en el directorio raíz
- [ ] Notebooks ejecutándose sin errores
- [ ] Gráficos generándose correctamente
- [ ] Métricas calculándose apropiadamente

## 🛠️ Solución de Problemas Comunes

### Error: "ModuleNotFoundError"
```bash
# Verificar que el entorno virtual esté activado
which python
pip list

# Reinstalar dependencias
pip install -r requirements.txt
```

### Error: Kernel no disponible
```bash
# Reinstalar el kernel
python -m ipykernel install --user --name=ml-classifiers --display-name="Python (ML Classifiers)" --force
```

### Error: Matplotlib no muestra gráficos
```bash
# Para Jupyter Notebook
%matplotlib inline

# Para sistemas sin GUI
import matplotlib
matplotlib.use('Agg')
```

##  Dependencias Principales

| Librería | Versión | Propósito |
|----------|---------|-----------|
| pandas | 3.0.0 | Manipulación de datos |
| numpy | 2.4.1 | Operaciones numéricas |
| scikit-learn | 1.8.0 | Modelos de ML |
| matplotlib | 3.10.8 | Visualización |
| seaborn | 0.13.2 | Visualización estadística |
| jupyter | - | Entorno de desarrollo |

##  Contribuciones

### Equipo de Desarrollo
- **Estudiante**: [Tu Nombre]
- **Institución**: [Tu Universidad]
- **Programa**: Maestría en [Tu Programa]
- **Fecha**: Febrero 2026

### Metodología de Trabajo
1. Implementación individual de modelos
2. Documentación detallada del proceso
3. Análisis comparativo riguroso
4. Validación estadística robusta

##  Conclusiones Técnicas

### Hallazgos Principales
1. **Random Forest** mostró el mejor rendimiento general con mayor estabilidad
2. **Variables categorizadas** (Age_Group, Salary_Level) mejoraron interpretabilidad
3. **Validación cruzada** confirma la robustez de todos los modelos
4. **Fronteras de decisión no lineales** capturan mejor los patrones

### Recomendaciones
- Usar **Random Forest** para máximo rendimiento y robustez
- Usar **SVM** para problemas de alta dimensionalidad
- Usar **Regresión Logística** cuando se requiera interpretabilidad
- **Árbol de Decisión** para explicabilidad completa del proceso

### Trabajo Futuro
- Implementar ensemble methods (Random Forest, Gradient Boosting)
- Explorar feature engineering avanzado
- Aplicar técnicas de balanceo de clases
- Validar en datasets adicionales

##  Contacto y Soporte

Para preguntas técnicas o problemas con la ejecución:
- **Email**: [antonio@insuasti.ec | efrain.insuasti@uees.edu.ec]
- **Repository Issues**: [GitHub Issues](https://github.com/Wolfant/supervised-classifiers-comparative-study/issues)

##  Licencia

Este proyecto está licenciado bajo la **MIT License** - ver el archivo [LICENSE](LICENSE) para más detalles.


**Nota**: Este proyecto fue desarrollado como parte de los requisitos académicos para la Maestría en Inteligencia Artificial. El código y la documentación están disponibles bajo MIT License.
