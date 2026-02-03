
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