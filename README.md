# LI22 - Proyecto Final de Machine Learning: Detección de Anomalías en Redes Informáticas (Caso 12)

- **Estudiante:** Ronald Joel Saavedra Vargas
- **Universidad:** Universidad del Valle — LI22 (Proyecto ML + Exposición)
- **Docente:** `efrainf.luna@gmail.com`
- **Dataset:** UNSW-NB15 (`UNSW_NB15_training-set.csv`, UNSW Canberra Cyber Range Lab)

---

## Descripción del Proyecto
Este proyecto aborda la **detección de anomalías en redes informáticas** integrando tres enfoques complementarios de Machine Learning sobre tráfico de red real/simulado del dataset **UNSW-NB15** (`175,341` registros originales $\rightarrow$ `107,740` registros únicos tras deduplicación, `45` columnas originales $\rightarrow$ `71` variables procesadas):

1. **Aprendizaje Supervisado — Regresión Logística (`03_supervised_model.ipynb`):**
   - Clasificación binaria (Normal vs. Sospechoso/Ataque) mediante `Pipeline(StandardScaler + LogisticRegression(C=10.0))`.
   - **Resultados en Test (`n=21,548`):** Accuracy `90.57%`, Precision `86.05%`, Recall `97.65%`, F1-score `91.48%`, ROC-AUC `97.12%`.
2. **Aprendizaje No Supervisado — K-Means (`04_unsupervised_model.ipynb`):**
   - Agrupamiento estrictamente **sin etiquetas** (`K=3`, Silhouette `0.99674`) y detección de registros atípicos por distancia euclidiana al centroide (`P90=662.08`, `P95=1,607.37`, `ROC-AUC=0.5500`).
3. **Aprendizaje por Refuerzo — Monte Carlo (`05_reinforcement_learning.ipynb`):**
   - Entorno interactivo simulado `NetworkIncidentEnv` (18 estados discretos, 3 acciones: `Permitir`, `Monitorear`, `Bloquear`, `T_max=20` o brecha crítica).
   - **Resultados (1,000 episodios de evaluación):** Recompensa media `+52.875` (superando a `always_block`: `+35.187`, `random`: `-24.559` y `always_allow`: `-39.462`), con tasa de brechas de apenas `0.20%`.

---

## Estructura del Repositorio

```text
Final_TecEmer_SaavedraJoel/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/
│   │   └── UNSW_NB15_training-set.csv
│   └── processed/
│       ├── X_train.csv, X_test.csv
│       ├── y_train.csv, y_test.csv
│       ├── attack_cat_train.csv, attack_cat_test.csv
│       ├── preprocessor.joblib
│       └── metrics_supervised.json, metrics_unsupervised.json, metrics_rl.json
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_supervised_model.ipynb
│   ├── 04_unsupervised_model.ipynb
│   ├── 05_reinforcement_learning.ipynb
│   └── 06_model_comparison.ipynb
└── docs/
    ├── figures/               # Gráficas generadas (16 figuras PNG a 150 dpi)
    ├── informe_final.pdf      # Informe técnico completo (19 páginas)
    └── presentacion.pdf       # Presentación ejecutiva para defensa (12 diapositivas)
```

---

## Reproducción del Entorno

```powershell
# 1. Crear y activar entorno virtual
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Registrar kernel de Jupyter (opcional)
python -m ipykernel install --user --name=ml_case12 --display-name="Python (ML Case 12)"
```

Los notebooks en `notebooks/` están ejecutados secuencialmente del `01` al `06` con todas sus salidas y visualizaciones guardadas.
