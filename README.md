# ChurnAI — Predicción de abandono de clientes

Proyecto académico ACA 1: preparación de datos, análisis exploratorio, comparación de Regresión Logística, Random Forest y MLP, evaluación y aplicación Streamlit.

## Requisitos
- Python 3.10–3.12 recomendado
- VS Code con extensión Python y Jupyter, o Anaconda
- Internet solo para descargar el dataset inicialmente

## Dataset
Descargar el dataset IBM Telco Customer Churn (archivo `WA_Fn-UseC_-Telco-Customer-Churn.csv`) y guardarlo en `data/`.
Fuente de referencia: IBM Sample Data Sets / Kaggle Telco Customer Churn. El dataset no se redistribuye en este paquete.

## Instalación en Windows (PowerShell)
```powershell
cd Proyecto_ChurnAI
pip install -r requirements.txt
python -m pip install --upgrade pip
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```
Si PowerShell bloquea la activación, ejecutar:
`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`

## Entrenar modelos
```powershell
python app/train.py
```
Se generan `models/churn_pipeline_*.joblib` y `results/metricas_modelos.csv`.

## Ejecutar Streamlit
```powershell
streamlit run app/app.py
```
La app se abrirá en el navegador local, normalmente `http://localhost:8501`.

## Notebook
Abrir `notebooks/ACA1_Churn_Analisis_Modelado.ipynb` desde VS Code (extensiones Python y Jupyter) o Jupyter:
```powershell
jupyter notebook
```

## Estructura
- `data/`: dataset local, no incluido
- `app/train.py`: limpieza, entrenamiento, métricas y exportación
- `app/app.py`: interfaz interactiva y predicción
- `notebooks/`: notebook reproducible
- `models/`: modelos serializados
- `results/`: métricas y gráficos
- `poster/`: plantilla de póster académico
- `video/`: guion de sustentación

Importante: el paquete incluye código y plantilla, no resultados experimentales precalculados. Ejecutar entrenamiento con el dataset para obtener métricas reales.
