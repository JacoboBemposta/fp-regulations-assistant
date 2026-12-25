# Arquitectura

Para qué sirve cada archivo del repositorio y cómo se conectan las partes; los docstrings y los tests de cada módulo dan más detalles.

## De qué parte el asistente

Antes de que el asistente pueda leer un mensaje o citar un artículo, deben estar listas dos entradas: la tabla de artículos y la bandeja de entrada limpia. Prepararlas es un trabajo de *ETL* (*extract, transform, load*, «extraer, transformar, cargar»: tomar los datos de donde se publican, darles otra forma y guardarlos donde los lee el resto del código), que hace el código de `regassist/corpus/` y `regassist/inbox.py`.

- **La tabla de artículos** se extrae de la API del BOE, se transforma en una fila por cada redacción de cada artículo y se carga en `data/articles.parquet` con un solo comando, `python -m regassist.corpus.build`, que se ejecuta una vez tras clonar y de nuevo para actualizar la tabla. Se guarda porque construirla requiere la red y porque qué redacción está vigente depende del día en que se construye.
- **La bandeja de entrada** la lee de `inbox/inbox.jsonl` y la limpia `load_inbox()` cada vez que se la llama: es un archivo local pequeño, así que no se guarda nada.

Todo lo demás parte de sus resultados, `load_articles()` y `load_inbox()`. [`00_cleaning_the_inbox.ipynb`](../00_cleaning_the_inbox.ipynb) muestra los mensajes y explica su limpieza. [`building_the_table.ipynb`](building_the_table.ipynb), en esta carpeta, es lectura opcional: ejecuta las funciones del comando paso a paso y explica cada una, y no hace falta para usar la tabla.

## Las carpetas

```text
regassist/           el paquete de Python del proyecto; el nombre abrevia "regulations assistant"
    corpus/          la tabla de artículos: descargar las normas, dividirlas en artículos, decidir qué está vigente
    inbox.py         la bandeja de entrada, cargada y limpia
tests/               tests de regassist/, que se ejecutan sin red
*.ipynb              los notebooks, numerados en orden de lectura; 00_ muestra la bandeja de entrada y su limpieza
norms.toml           las normas del corpus
inbox/               los mensajes, tal como se exportaron de un buzón
triage/              las categorías de mensajes, y la categoría de cada mensaje etiquetado
docs/                esta página, y cómo se construye la tabla de artículos (lectura opcional)
data/                la crea el código, no está en el repositorio: las normas descargadas y la tabla de artículos
```

Los notebooks explican y miden. El código que necesita más de un notebook, o que se ejecuta sin notebook, como un comando, va en `regassist/`, con sus tests en `tests/`.

## Para qué sirve cada archivo

| Ruta | Qué es |
| --- | --- |
| [`norms.toml`](../norms.toml) | Las normas del corpus: para cada una, su identificador del BOE, su nombre corto, de dónde se descarga y la versión del repositorio en la que se incorpora al corpus |
| [`regassist/corpus/boe.py`](../regassist/corpus/boe.py) | La API de legislación consolidada del BOE: los metadatos de una norma, su XML guardado en `data/raw/`, y el XML dividido en un registro por versión de cada bloque de tipo precepto, con las notas del BOE separadas del texto |
| [`regassist/corpus/articles.py`](../regassist/corpus/articles.py) | La tabla de artículos: una fila por versión, qué versión se aplica en una fecha dada y si está vigente, y `validate`, con las garantías en las que se apoya el resto del código |
| [`regassist/corpus/build.py`](../regassist/corpus/build.py) | El comando que construye `data/articles.parquet` a partir de las normas de `norms.toml`: `python -m regassist.corpus.build` |
| [`docs/building_the_table.ipynb`](building_the_table.ipynb) | Lectura opcional: cómo construye el comando la tabla de artículos, paso a paso, qué hay en los datos de la API que no es lo que parece, y las decisiones |
| [`inbox/`](../inbox/README.md) | La bandeja de entrada sintética, `inbox.jsonl`, y la descripción de sus campos |
| [`regassist/inbox.py`](../regassist/inbox.py) | `load_inbox`: la bandeja de entrada como tabla, cada campo con su tipo, el texto que lee un modelo, los pasos de limpieza que lo cambiaron y el mensaje que repite cada duplicado |
| [`triage/`](../triage/README.md) | Las ocho categorías de mensajes, con las reglas para los casos dudosos, y la categoría de cada mensaje etiquetado |
| [`00_cleaning_the_inbox.ipynb`](../00_cleaning_the_inbox.ipynb) | Los problemas de la bandeja de entrada, la decisión sobre cada uno, los tipos de mensajes que llegan y las categorías |
| [`tests/test_corpus.py`](../tests/test_corpus.py) | Tests del código de la tabla, con muestras guardadas en `tests/fixtures/`, sin red |
| [`tests/test_inbox.py`](../tests/test_inbox.py) | Tests de la carga y la limpieza de la bandeja de entrada, con mensajes escritos en los propios tests |
| [`requirements.txt`](../requirements.txt), [`pyproject.toml`](../pyproject.toml) | Las bibliotecas que importa el código, con sus versiones mínimas |
| `data/` | No está en el repositorio: la crea el código, con las normas descargadas y la tabla de artículos |

## Cómo encajan las partes

```text
norms.toml
    │  regassist/corpus/build.py
    │  (boe.py lee la API, articles.py convierte las versiones en filas)
    ▼
data/articles.parquet
```

La bandeja de entrada tiene su propio recorrido:

```text
inbox/inbox.jsonl
    │  regassist/inbox.py: load_inbox
    ▼
la bandeja de entrada limpia: una tabla, reconstruida en cada llamada
    │  with_category_labels
    ▼
los mensajes etiquetados con sus categorías, de triage/
```
