# diabetes-regression-lab

Descripción
-----------
Proyecto laboratorio para practicar un pipeline completo de regresión supervisada aplicado al dataset de diabetes. El objetivo es aprender desde el análisis de datos y preprocesado hasta el entrenamiento, evaluación y despliegue mínimo de un modelo de regresión.

Objetivos
---------
- Construir un pipeline reproducible para regresión (preprocesado, entrenamiento, evaluación).
- Aprender a usar `scikit-learn`, `pandas` y herramientas de experimentación.
- Guardar y versionar modelos y resultados.
- Preparar el proyecto para un futuro despliegue y MLOps básico.

Dataset
-------
Usaremos el dataset `diabetes` incluido en `scikit-learn` para los primeros experimentos. Más adelante puedes reemplazarlo por un CSV propio en la carpeta `data/`.

Quickstart (Windows, PowerShell)
--------------------------------
1. Activar el entorno:

```powershell
cd C:\Users\DGOMEZ\Documents\experimentos\experimento-ia
.\.venv\Scripts\Activate.ps1
```

2. Instalar dependencias (si no están):

```powershell
pip install -r requirements.txt
```

3. Abrir JupyterLab y ejecutar el notebook de ejemplo:

```powershell
jupyter lab
```

Estructura del repositorio
---------------------------
- `notebooks/01_regresion_lineal.ipynb` — notebook con ejemplo paso a paso.
- `src/` — código modular (`data.py`, `train.py`, `model.py`).
- `data/` — datasets locales (gitignored).
- `models/` — modelos entrenados (gitignored).
- `requirements.txt` — dependencias reproducibles.
- `README.md` — este archivo.

Cómo reproducir el experimento (script)
-------------------------------------
Si existe `src/train.py`, ejecutar:

```powershell
python src/train.py --config config/train.yaml
```

Buenas prácticas y notas
-----------------------
- Añade `data/` y `models/` a `.gitignore`.
- Documenta cada experimento en `notebooks/` y añade resultados en `results/` si se crea.
- Usa branches para features o experimentos grandes.

Licencia y contacto
-------------------
Proyecto personal. Contacto: danielgs2929@gmail.com
# diabetes-regression-lab
