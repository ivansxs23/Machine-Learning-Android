# Machine-Learning-Android

# Detección de Malware en Android con Deep Learning (TUANDROMD)

Este proyecto implementa un flujo de carga, limpieza y clasificación binaria utilizando redes neuronales artificiales (TensorFlow/Keras) para detectar aplicaciones maliciosas (**malware**) frente a aplicaciones legítimas (**goodware**) en Android, empleando el conjunto de datos **TUANDROMD** (*Tezpur University Android Malware Dataset*).

## 📋 Características del Script

El pipeline actual automatiza las siguientes tareas:
1. **Reproducibilidad:** Fija semillas aleatorias (`SEED = 42`) en `NumPy` y `TensorFlow` para garantizar resultados consistentes.
2. **Gestión inteligente de archivos:** 
   - Crea automáticamente los directorios `data/` y `plots/`.
   - Detecta si existe un archivo corrupto o un `.zip` mal renombrado en `data/TUANDROMD.csv` y lo limpia.
   - Permite cargar el dataset tanto desde el entorno local como de forma interactiva en **Google Colab** (`files.upload()`), soportando archivos `.csv` o `.zip` comprimidos.
3. **Limpieza y Normalización:**
   - Elimina registros con valores nulos (`NaN`).
   - Estandariza la columna objetivo bajo el nombre `Label`.
   - Convierte las etiquetas a formato binario: **`1` = Malware** | **`0` = Goodware**.
4. **Análisis Exploratorio:** Muestra en consola el conteo de registros brutos, registros válidos y la distribución de clases.

---

## 🛠️ Requisitos e Instalación

El código está diseñado para ejecutarse en **Google Colab** o en un entorno local de Python 3.8+.

### Dependencias principales
```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
