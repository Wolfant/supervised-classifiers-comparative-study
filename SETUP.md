# Comandos de Configuración del Entorno

## Configuración Inicial (Ejecutar en Terminal)

### 1. Crear y activar entorno virtual
```bash
# Crear entorno virtual
python -m venv venv

# Activar (macOS/Linux)
source venv/bin/activate

# Activar (Windows)
venv\Scripts\activate
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Configurar kernel de Jupyter
```bash
# Instalar ipykernel
pip install ipykernel

# Agregar kernel
python -m ipykernel install --user --name=ml-classifiers --display-name="Python (ML Classifiers)"
```

### 4. Verificar instalación
```bash
# Listar kernels disponibles
jupyter kernelspec list

# Verificar que Python esté en el entorno correcto
which python
```

### 5. Iniciar Jupyter
```bash
# Notebook
jupyter notebook

# Lab
jupyter lab
```

## Comandos de Solución de Problemas

### Si falla la importación de módulos:
```bash
pip install -r requirements.txt --force-reinstall
```

### Si no aparece el kernel:
```bash
python -m ipykernel install --user --name=ml-classifiers --display-name="Python (ML Classifiers)" --force
```

### Si matplotlib no muestra gráficos:
```python
%matplotlib inline
import matplotlib.pyplot as plt
plt.rcParams['figure.figsize'] = [10, 6]
```

### Limpiar kernels antiguos:
```bash
# Listar kernels
jupyter kernelspec list

# Remover kernel específico
jupyter kernelspec uninstall kernel-name
```

## Verificación Final

Ejecutar en Python:
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.svm import SVC
from sklearn.tree import DecisionTreeClassifier

print(" Todas las librerías funcionan correctamente!")
```