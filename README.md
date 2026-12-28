# 🌾 Trabajo Final — Maestría en Ciencia de Datos (Universidad Austral)

Construcción y validación de un **Índice de Clima de Negocios Agropecuario en Argentina (2019–2026)** a partir de técnicas de Procesamiento de Lenguaje Natural (NLP) aplicadas a noticias de cuatro portales de referencia: **Agrofy News**, **Agrositio**, **Bichos de Campo** y **La Nación**.

> El proyecto recorre todo el ciclo de vida de Ciencia de Datos: desde la recolección masiva de noticias y su validación, hasta la clasificación de sentimiento (comparando léxicos, transformers, Llama 3.1 y SLMs contra una muestra de expertos) y la construcción del índice mensual agregado frente a *AgBarometer Austral*.

---

## 🗺️ Flujo del Pipeline

```text
[1. Obtención de datos] 
        │
        ▼
[2. Validación, Enriquecimiento y EDA]
        │
        ▼
[3. Análisis de sentimiento: Llama | Léxicon | Transformers | SLM]
        │
        ▼
[4. Construcción del índice]
```

---

## 📁 Estructura del repositorio

```text
Trabajo_Final_MCD/
├── scripts/
│   ├── 01_API_Agrofy.ipynb
│   ├── 01_Scraper_Agrositio.ipynb
│   ├── 01_Scraper_Bichos_de_campo.ipynb
│   ├── 01_Scraper_LN.ipynb
│   ├── 02_Preprocesamiento.ipynb
│   ├── 02_Validación.ipynb
│   ├── 03_Features_con_llama3.ipynb
│   ├── 03_Features_manuales.ipynb
│   ├── 04_Análisis_exploratorio.ipynb
│   ├── 05_Muestra_Expertos.ipynb
│   ├── 05_Sentimiento_llama3.ipynb
│   ├── 05_Evaluación_llama.ipynb
│   ├── 06_Lexicon.ipynb
│   ├── 07_Transformers_basicos.ipynb
│   ├── 07_Fine_tuning.ipynb
│   ├── 07_Comparación_y_combinación_de_modelos.ipynb
│   ├── 07_Validación_final.ipynb
│   ├── 08_SLMs_clasificación.ipynb
│   ├── 08_SLMs_validación.ipynb
│   └── 09_Indice.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🚀 Etapas del proyecto (`scripts/`)

> **Referencias de entorno:** 💻 **Local** (incluido en `requirements.txt`) · ☁️ **Remoto / Colab (GPU)**

### 1) Obtención de datos
Recolección automatizada de noticias agropecuarias desde APIs y scraping web.

| Notebook | Entorno | Descripción |
| :--- | :---: | :--- |
| `01_API_Agrofy.ipynb` | 💻 Local | Consumo de API para descarga de noticias de Agrofy News. |
| `01_Scraper_Agrositio.ipynb` | ☁️ Remoto / Colab | Scraping de artículos de Agrositio. |
| `01_Scraper_Bichos_de_campo.ipynb` | ☁️ Remoto / Colab | Scraping de artículos de Bichos de Campo. |
| `01_Scraper_LN.ipynb` | ☁️ Remoto / Colab | Scraping de noticias agropecuarias de La Nación. |

---

### 2) Validación, Enriquecimiento y Análisis exploratorio
Limpieza, auditoría de calidad, generación de variables y exploración estadística del corpus.

| Notebook | Entorno | Descripción |
| :--- | :---: | :--- |
| `02_Preprocesamiento.ipynb` | 💻 Local | Unificación de fuentes, limpieza de texto, normalización de fechas y preparación del corpus. |
| `02_Validación.ipynb` | 💻 Local | Auditoría de integridad, duplicados, valores nulos y consistencia temporal. |
| `03_Features_manuales.ipynb` | 💻 Local | Creación de variables derivadas mediante reglas locales. |
| `03_Features_con_llama3.ipynb` | ☁️ Colab / GPU | Enriquecimiento semántico mediante Llama 3.1. |
| `04_Análisis_exploratorio.ipynb` | 💻 Local | Estadísticas descriptivas, evolución temporal, n-gramas, nubes de palabras y redes de co-ocurrencia. |

---

### 3) Análisis de sentimiento (Llama, Léxicon, Transformers y SLM)
Etiquetado, modelado comparativo y validación frente a la muestra anotada por expertos (*gold standard*).

| Subetapa | Notebook | Entorno | Descripción |
| :--- | :--- | :---: | :--- |
| **Llama** | `05_Muestra_Expertos.ipynb` | 💻 Local | Selección de la muestra para anotación humana (*gold standard*). |
| **Llama** | `05_Sentimiento_llama3.ipynb` | ☁️ Colab / GPU | Clasificación de sentimiento con Llama 3.1 8B (*silver standard*). |
| **Llama** | `05_Evaluación_llama.ipynb` | 💻 Local | Evaluación del desempeño de Llama 3.1 frente a las etiquetas de expertos. |
| **Léxicon** | `06_Lexicon.ipynb` | 💻 Local | Clasificación de sentimiento basada en diccionarios/léxicos como *baseline*. |
| **Transformers** | `07_Transformers_basicos.ipynb` | 💻 Local | Inferencia base con modelos transformer preentrenados. |
| **Transformers** | `07_Fine_tuning.ipynb` | ☁️ Colab / GPU | *Fine-tuning* y validación cruzada de modelos transformer. |
| **Transformers** | `07_Comparación_y_combinación_de_modelos.ipynb` | 💻 Local | Comparación de métricas y combinación de predicciones (ensambles). |
| **Transformers** | `07_Validación_final.ipynb` | 💻 Local | Evaluación final sobre los splits de validación/prueba. |
| **SLM** | `08_SLMs_clasificación.ipynb` | ☁️ Colab / GPU | Clasificación de sentimiento con SLMs (p. ej. Qwen3 4B). |
| **SLM** | `08_SLMs_validación.ipynb` | 💻 Local | Validación y comparación de resultados frente a los demás modelos. |

---

### 4) Construcción del índice
Agregación temporal de las predicciones de sentimiento y contraste contra indicadores de referencia.

| Notebook | Entorno | Descripción |
| :--- | :---: | :--- |
| `09_Indice.ipynb` | 💻 Local | Cálculo de índices mensuales candidatos (balance, ponderaciones por relevancia/influencia, filtrados, construcción por sitio), análisis por temática, estacionalidad y correlación con *AgBarometer Austral*. |

---

## ⚙️ Ejecución local

### 1. Clonar el repositorio

```bash
git clone https://github.com/FedericoBorbiconi/Trabajo_Final_MCD.git
cd Trabajo_Final_MCD
```

### 2. Crear e instalar el entorno virtual

```bash
python -m venv .venv

# En Windows (PowerShell / Anaconda Prompt):
.venv\Scripts\activate

# En Linux/macOS:
# source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Alcance de `requirements.txt`
El archivo `requirements.txt` incluye únicamente las dependencias necesarias para correr los notebooks marcados como **💻 Local**, con versiones estables y compatibles entre sí. Las librerías exclusivas de scraping remoto, *fine-tuning* y ejecución de LLMs/SLMs están documentadas como comentarios al final del archivo.

### 4. Datos y variables de entorno
Los datasets crudos, intermedios y credenciales (`.env`) no se versionan en el repositorio por razones de tamaño y seguridad (ver `.gitignore`).