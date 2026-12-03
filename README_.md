# LungSeg WebViewer

Sistema de visión por computadora para segmentar y cuantificar tejido pulmonar dañado por COVID-19 en tomografías (TC) de tórax: segmentación de pulmones (R231), segmentación de lesión (COPLE-Net con fine-tuning propio), clasificador de pacientes a partir de las máscaras y visor web para explorar los resultados.

> Las máscaras son salida de modelos experimentales. **Uso académico, no es un dispositivo médico.**

Proyecto final: Sistema de visión por computadora completo · Universidad de Guadalajara, Centro Universitario de Guadalajara (CUCEI/CUGDL), Licenciatura en Inteligencia Artificial y Ciencia de los Datos.

---

## 1. Problema y usuario

**Problema.** Medir cuánto pulmón está afectado en una TC de tórax implica revisar cientos de cortes y marcar la lesión a mano. Es lento y varía entre observadores. Este sistema automatiza la medición: calcula volumen pulmonar, volumen de tejido dañado y porcentaje afectado, y deja las máscaras listas para revisarlas visualmente.

**Sector.** Salud, imagen médica.

**Usuario previsto.** Personal de investigación y docencia en imagen médica que necesita explorar y cuantificar segmentaciones de TC con COVID-19. No está pensado para decisiones clínicas ni diagnóstico (ver sección 9).

**Tarea de visión.** Segmentación 3D (pulmones y lesión) y clasificación del paciente a partir de características de las máscaras.

---

## 2. Integrantes

| Nombre completo | Código | Usuario de GitHub |
|---|---|---|
| Miguel Flores | [completar código] | MiguelF-AI |
| Adin Rosas | [completar código] | adinrosas9280 |
| Dennis Rubén [completar apellidos] | [completar código] | dennisrubenam01-netizen |

> Completa nombres completos y códigos antes de la entrega: el README debe listarlos tal cual.

---

## 3. Conjunto de datos

Se usan dos conjuntos de datos públicos, cada uno para una etapa distinta.

| Conjunto | Uso | Contenido | Fuente |
|---|---|---|---|
| InRad (InLab COVID-19 CT/X-ray), AWS Open Data | Segmentación a gran escala y entrenamiento del clasificador | TC de tórax en NIfTI con `clinicaldata.csv` (etiqueta del paciente: 0 sano, 1 otra enfermedad, 2 COVID-19). Corrida de referencia: 1,251 casos (650 no COVID, 601 COVID-19) | <https://registry.opendata.aws/inlab-covid-19-images-dataset/> |
| COVID-19 CT scans (Kaggle, andrewmvd) | Fine-tuning y evaluación de COPLE-Net | 20 TC con máscaras de expertos de pulmón e infección | <https://www.kaggle.com/datasets/andrewmvd/covid19-ct-scans> |

Los datos están anonimizados y no se versionan en el repositorio. Se descargan con los scripts de cada etapa (`segmentacion/process_dataset.py`) o desde Kaggle con `kagglehub` (`Finetuning.ipynb`).

Datasheet completo (origen, etiquetado, distribución de clases, licencia y subgrupos): [`docs/datasheet.md`](docs/datasheet.md).

---

## 4. Arquitectura y justificación

### Diagrama

```mermaid
flowchart LR
    A[TC .nii<br/>InRad / AWS] --> B[Orientación LPS<br/>SimpleITK]
    B --> C[R231 lungmask<br/>máscara de pulmón]
    C --> D[Recorte al pulmón<br/>+ ventana HU -650/1500]
    D --> E[COPLE-Net fine-tuned<br/>ventana deslizante MONAI<br/>ROI 96, solape 0.5]
    E --> F[Lesión limitada al pulmón<br/>relleno de huecos]
    F --> G[Volúmenes y %<br/>result.json]
    F --> H[Bucket S3/R2<br/>máscaras]
    H --> I[Clasificador<br/>sano / otra / COVID-19]
    H --> J[Visor web<br/>FastAPI + React + NiiVue]
```

### Componentes

1. **R231 (`lungmask`)**: U-Net preentrenada que segmenta pulmón derecho (1) e izquierdo (2). Se usa tal cual; el pulmón sirve para recortar el volumen y para descartar lesión fuera del parénquima.
2. **COPLE-Net**: red de segmentación de lesiones de neumonía por COVID-19 (≈10.5 M de parámetros). Se hace **fine-tuning propio** (`Finetuning.ipynb`) sobre el conjunto de Kaggle.
3. **Clasificador** (`train/train_classifier.py`): modelo tabular sobre 20 características extraídas de las máscaras.
4. **Visor web**: backend FastAPI y frontend React + Vite + TypeScript + NiiVue.

### Justificación y evidencia de experimentos propios

| Decisión | Alternativa evaluada | Evidencia |
|---|---|---|
| COPLE-Net con fine-tuning parcial y learning rates diferenciales (encoder 1e-4, decoder 3e-4) | COPLE-Net preentrenado sin ajuste | Mejora el Dice, el IoU, la sensibilidad y el error de volumen en la TC de prueba (sección 5) |
| Pérdida Dice + entropía cruzada, 70 % de parches centrados en lesión | Muestreo uniforme | La lesión es una fracción pequeña del pulmón; el sobremuestreo evita que el modelo aprenda a predecir solo fondo |
| Parches 2D de 96x96 | Volumen completo | Es lo que ve el modelo en inferencia (ventana deslizante de 96³) y cabe en una GPU T4 de Colab |
| Clasificador sobre características de las máscaras | Dummy, regresión logística, Random Forest, Gradient Boosting | Validación cruzada estratificada 5x3 (sección 5); los modelos simples rinden casi igual que los de ensamble |
| Visor FastAPI + React + NiiVue | Visor solo en el navegador | El navegador no puede listar carpetas ni calcular métricas de volumen; decisiones en [`docs/PLAN.md`](docs/PLAN.md) |

El notebook define tres estrategias de ajuste (`cabeza`, `parcial`, `completo`); la corrida reportada usa `parcial`.

---

## 5. Resultados principales

### 5.1 Fine-tuning de COPLE-Net (segmentación de lesión)

Partición por tomografía (nunca por cortes): 17 para entrenamiento, 2 para validación y 1 de prueba (`coronacases_org_004`), con `SEED = 42`. Early stopping con paciencia de 4 validaciones. Mejor Dice de validación: **0.7624 (época 32)** frente a 0.7375 del modelo preentrenado; entrenamiento total de 4.6 minutos en Colab con GPU.

Métricas en la tomografía de prueba, frente a la máscara de los expertos:

| Métrica | Preentrenado | Fine-tuned | Cambio |
|---|---|---|---|
| Dice | 0.7150 | 0.7592 | +0.0442 |
| IoU | 0.5564 | 0.6118 | +0.0554 |
| Sensibilidad | 0.6180 | 0.7566 | +0.1386 |
| Precisión | 0.8481 | 0.7617 | -0.0864 |
| Especificidad | 0.9984 | 0.9966 | -0.0018 |
| HD95 (mm, menor es mejor) | 8.04 | 29.37 | +21.33 (peor) |
| Error del volumen de lesión | -27.14 % | -0.67 % | mejora |

El fine-tuning recupera lesión que el modelo base omitía (más sensibilidad y volumen casi exacto), a cambio de menor precisión y de una distancia de Hausdorff mayor.

### 5.2 Clasificador de pacientes (COVID-19 vs resto)

1,251 casos (650 no COVID, 601 COVID-19), 20 variables, validación cruzada estratificada 5x3:

| Modelo | Balanced accuracy | AUC |
|---|---|---|
| Dummy (clase mayoritaria) | 0.500 | 0.500 |
| Regresión logística | 0.834 ± 0.021 | 0.895 |
| Random Forest | 0.822 ± 0.023 | 0.896 |
| Gradient Boosting | 0.824 ± 0.021 | 0.899 |

Balanced accuracy en un 25 % reservado: 0.840.

---

## 6. Instalación y reproducción (5 comandos o menos)

Requisito: credenciales de **solo lectura** del bucket con los resultados (ver `train/env.example`).

```bash
git clone -b seg/train https://github.com/MiguelF-AI/lungseg.git && cd lungseg/train
pip install -r requirements-train.txt
cp env.example .env              # completar credenciales del bucket
python train_classifier.py --no-subir
```

Fine-tuning de COPLE-Net: abrir `Finetuning.ipynb` en Google Colab con GPU y ejecutar todas las celdas (descarga el dataset de Kaggle y los pesos preentrenados; semilla `SEED = 42`).

Hardware usado: segmentación del dataset en una RTX 3090 (24 GB) en vast.ai, unas 5 horas; fine-tuning en Colab con GPU; clasificador en CPU. Detalle por etapa en el anexo.

---

## 7. Cómo correr la demo (un comando)

Copia a `Data/` los archivos `{id}_lung.nii.gz`, `{id}_cople_lesion.nii.gz` y, opcionalmente, `{id}.nii`, y ejecuta:

```bash
docker compose up --build
```

La interfaz queda disponible en <http://localhost>.

---

## 8. Video de respaldo

[Pegar aquí el enlace al video de 1 a 2 minutos de la demo funcionando.]

---

## 9. Limitaciones

- La evaluación del fine-tuning se hizo en **una sola tomografía de prueba** de un conjunto de 20; las métricas tienen alta incertidumbre.
- Varias tomografías del conjunto de Kaggle (las de Radiopaedia) no vienen en unidades Hounsfield y se normalizan con min-max, lo que difiere de la ventana con la que se entrenó COPLE-Net.
- Tras el fine-tuning, la distancia de Hausdorff (HD95) empeora y baja la precisión: el modelo segmenta más lesión pero con más falsos positivos.
- Las máscaras de la corrida completa las produce un modelo automático, no son anotaciones médicas; sus errores, incluidos los de R231, se propagan al clasificador.
- El conjunto InRad está anonimizado y no permite comprobar si un mismo paciente aparece en varias tomografías; de ser así, la validación cruzada estaría inflada.
- Las clases podrían diferir en equipo o protocolo de adquisición. Las variables del escáner se excluyen por defecto, pero no se evalúa si otras variables, como el volumen pulmonar, arrastran ese sesgo.
- La aplicación es un visor interactivo de estudios; no procesa cámara web ni video en flujo continuo.
- No es un dispositivo médico ni sustituye la valoración de un profesional de la salud.

---

## 10. Uso de IA generativa y créditos

**IA generativa.**

- Modelo de lenguaje con visión de NVIDIA (`nvidia/nemotron-3.5-super-vl-120b-a12b`, build.nvidia.com): opcional en la etapa de segmentación para redactar una conclusión por caso. No se usó en la corrida de referencia y su salida no es entrada del clasificador, porque su prompt incluía la etiqueta.
- Agentes de código para el desarrollo del visor (el repositorio incluye `AGENTS.md` y `opencode.json`): [completar qué herramienta y para qué partes].
- Este README fue redactado con ayuda de Claude (Anthropic) a partir del contenido del repositorio y de la guía del proyecto final.

**Modelos y librerías de terceros.**

- COPLE-Net: Wang et al., arquitectura y pesos preentrenados (<https://github.com/hilab-git/cople-net>).
- R231: librería `lungmask` (Hofmanninger et al.).
- MONAI (inferencia por ventana deslizante), PyTorch, SimpleITK, NiiVue.

**Datos.**

- InRad, Hospital das Clínicas (HCFMUSP), Facultad de Medicina de la Universidad de São Paulo, vía [AWS Open Data](https://registry.opendata.aws/inlab-covid-19-images-dataset/). Consulta su licencia y cómo citarlo en el registro del dataset.
- COVID-19 CT scans, autor andrewmvd, en Kaggle.

---

# Anexo: estructura del repositorio y detalle por etapa

## Estructura del repositorio

```
lungseg/
├── README.md
├── AGENTS.md                  instrucciones para agentes de código y humanos
├── opencode.json
├── Dockerfile
├── compose.yaml
├── pyproject.toml             dependencias del backend (uv)
├── uv.lock
├── Finetuning.ipynb           fine-tuning de COPLE-Net con el dataset de Kaggle
├── segmentacion/              etapa 1: segmentación en GPU
│   ├── process_dataset.py
│   ├── run_parallel.sh
│   ├── requirements.txt
│   ├── env.example
│   └── README_segmentacion.md
├── train/                     etapa 2: clasificador de pacientes
│   ├── train_classifier.py
│   ├── requirements-train.txt
│   ├── env.example
│   └── README.md
├── backend/                   etapa 3: API FastAPI
│   ├── lungseg_api/
│   └── tests/
├── frontend/                  etapa 3: React + Vite + TypeScript + NiiVue
└── docs/                      PLAN.md, HANDOFF.md, PROGRESS.md, defensa.pdf, reference/
```

## Flujo completo del proyecto

El proyecto se divide en tres etapas:

1. **Segmentación** (`/segmentacion`): procesa las tomografías del dataset público de InRad con R231 y COPLE-Net en GPU y sube los resultados al almacenamiento.
2. **Entrenamiento del clasificador** (`/train`): lee esos resultados del bucket y entrena un modelo que predice la etiqueta del paciente (otra enfermedad / COVID-19). El fine-tuning de COPLE-Net se hace aparte en `Finetuning.ipynb`.
3. **Aplicación de visualización** (carpeta raíz): visor web para explorar la CT original junto con las máscaras derivadas, con cortes en 3 planos, render 3D, métricas de volumen y descarga de resultados.

---

## Etapa 1: Segmentación (`/segmentacion`)

Por cada tomografía (`.nii`) del bucket público de AWS:

1. Segmenta los pulmones con **R231** (`lungmask`): 1 = pulmón derecho, 2 = izquierdo.
2. Recorta el volumen a la región pulmonar y segmenta el **tejido dañado** con **COPLE-Net** (ventana deslizante MONAI, ROI 96³, solape 0.5; ventana de intensidad nivel −650 / ancho 1500 HU). La lesión se limita al interior del pulmón (con relleno de huecos).
3. Calcula volumen pulmonar, volumen de tejido dañado y porcentaje que representa.
4. Busca la etiqueta del paciente en `clinicaldata.csv` (0 = sano, 1 = otra enfermedad, 2 = COVID-19).
5. Genera dos imágenes 2D con el contorno de la lesión en rojo: una cuadrícula de 12 cortes axiales y una vista ortogonal (axial, coronal, sagital).
6. Opcionalmente envía métricas e imágenes a un LLM de NVIDIA y guarda una breve conclusión (en la corrida de referencia no se hizo, para optimizar tiempos).
7. Sube todo al almacenamiento y escribe un `result.json` por caso.

| Archivo | Para qué sirve |
|---|---|
| `process_dataset.py` | Pipeline completo y todas las opciones de línea de comandos |
| `run_parallel.sh` | Lanza varios procesos en la misma GPU y reconstruye el índice al final |
| `requirements.txt` | Dependencias de Python (PyTorch viene aparte) |
| `env.example` | Plantilla de variables de entorno |
| `README_segmentacion.md` | Documentación detallada de esta etapa |

**Requisitos.** GPU NVIDIA con PyTorch/CUDA (probado en una RTX 3090 de 24 GB); pesos de COPLE-Net `coplenet_pretrain.pt` (≈126 MB, [descarga](https://drive.google.com/file/d/1vdDADnmzFgj3Wvn65OUzTGsqCXovErVm/view?usp=drive_link)); bucket compatible con S3 (Cloudflare R2, AWS S3, Backblaze B2, MinIO...) con permisos de lectura y escritura; API key de NVIDIA solo si se usa el LLM. El script borra cada tomografía al terminar su segmentación.

```bash
# 1) Prueba en carpeta local, sin nube
python process_dataset.py --hash <HASH> --storage local --skip-llm

# 2) Un caso a tu bucket
python process_dataset.py --hash <HASH>

# 3) Todo el dataset, un solo proceso
python process_dataset.py --all

# 4) Todo el dataset, varios procesos en la misma GPU (recomendado)
./run_parallel.sh 3 --skip-original-upload
```

Los `<HASH>` disponibles están en la columna `image_id` de `clinicaldata.csv`. Rendimiento de referencia: RTX 3090 de 24 GB en vast.ai, 5 horas para todo el dataset. Consulta `segmentacion/README_segmentacion.md` para la instalación en vast.ai, variables de entorno, reanudación y solución de problemas.

## Fine-tuning de COPLE-Net (`Finetuning.ipynb`)

Notebook para Google Colab con GPU. Descarga el dataset de Kaggle y los pesos preentrenados, parte por tomografía en entrenamiento, validación y prueba, detecta la orientación correcta de las imágenes (8 variantes, elige la de mayor Dice), entrena con parches 2D de 96x96 (Dice + entropía cruzada, AdamW, AMP, early stopping) y compara el modelo preentrenado contra el fine-tuned en la tomografía de prueba con Dice, IoU, sensibilidad, precisión, especificidad, HD95 y volumen. Guarda `coplenet_finetuned_covid19ct.pt` (≈42 MB) en el mismo formato que el checkpoint original, listo para usarse en `process_dataset.py`.

## Etapa 2: Entrenamiento del clasificador (`/train`)

Lee los `result.json` del bucket, extrae características de las máscaras y entrena un clasificador que predice la etiqueta del paciente.

| Archivo | Para qué sirve |
|---|---|
| `train_classifier.py` | Entrenamiento y evaluación del clasificador |
| `requirements-train.txt` | Dependencias de `train_classifier.py` |
| `env.example` | Plantilla de variables de entorno |
| `README.md` (en `/train`) | Documentación detallada de esta etapa |

```bash
pip install -r requirements-train.txt
python train_classifier.py                       # COVID vs resto, todos los casos
python train_classifier.py --modo 3_clases       # 0 sano · 1 otra enfermedad · 2 COVID-19
python train_classifier.py --max-casos 40        # prueba rápida
python train_classifier.py --sin-mascaras        # solo las métricas de result.json
python train_classifier.py --no-subir            # no escribe nada en el bucket
python train_classifier.py --help
```

Guarda en `resultados/` (cambiable con `--salida`): validación cruzada (`cv_{modo}.csv`), resumen (`resumen_{modo}.json`), matriz de confusión y curvas ROC, importancia de variables, boxplots, modelo final (`modelo_{modo}.joblib`) y log de entrenamiento. La etiqueta nunca es una entrada, y las variables del escáner se excluyen por defecto para evitar que delaten la clase. Consulta `train/README.md` para las características usadas y los resultados de referencia.

## Etapa 3: Aplicación de visualización (carpeta raíz)

Visor web para explorar la CT original junto con las máscaras derivadas (pulmón derecho, pulmón izquierdo, tejido dañado), con cortes axial/coronal/sagital, render 3D, métricas de volumen, centrado en lesión y exportación de máscaras a ZIP.

**Datos.** Copia a `Data/` los archivos que genera el pipeline:

- `{id}_lung.nii.gz`: máscara pulmonar (derivada de R231)
- `{id}_cople_lesion.nii.gz`: máscara de tejido dañado (COPLE-Net)
- `{id}.nii`: CT original (opcional, para el visor de cortes)

Variable opcional: `LUNGSEG_DATA_DIR` para cambiar la carpeta de datos. Los datos médicos (`.nii`, `.nii.gz`), `Data/` y `storage/` no entran en la imagen Docker (`.dockerignore`).

**Arranque local.**

```bash
# Backend
uv sync                                                          # deps Python
uv run uvicorn lungseg_api.main:app --reload --port 8000         # API (docs en /docs)

# Frontend (en otra terminal)
cd frontend && npm install && npm run dev                        # UI en :5173 (proxy /api → :8000)
```

La API expone, entre otros: `/api/health`, `/api/studies`, `/api/studies/{id}`, `GET/HEAD /api/studies/{id}/files/{layer}.nii.gz`, `GET /api/studies/{id}/metrics` y `GET /api/studies/{id}/export.zip`.

## Despliegue completo con Docker Compose

Requiere [Docker Compose](https://docs.docker.com/compose/). Levanta ambos servicios de forma reproducible.

```bash
docker compose up --build   # construye y levanta API + frontend (nginx) en http://localhost
docker compose up -d        # en segundo plano
docker compose down         # detiene y elimina contenedores
```

| Servicio | Descripción | Puerto |
|---|---|---|
| `api` | Backend FastAPI | 8000 (solo interno a la red de compose) |
| `web` | Frontend React + Vite compilado servido por nginx; reenvía `/api` al backend | 80 (expuesto al host) |

`./Data` se monta de solo lectura en `/data` y `./storage` (derivados/caché) en `/storage`. Sobrescribe `LUNGSEG_DATA_DIR` / `LUNGSEG_STORAGE_DIR` en `compose.yaml` si usas otras rutas.

## Checks antes de dar un ticket por terminado

```bash
uv run ruff check backend && uv run ruff format --check backend && uv run pyright && uv run pytest
cd frontend && npm run build                                     # tsc -b && vite build
```
