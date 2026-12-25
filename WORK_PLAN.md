# Plan de trabajo, grupo 2026/27

Los pasos de este proyecto para el grupo que lo construye durante el curso académico 2026/27: la semana de cada paso y lo que pide cada uno una vez abierto. Las semanas son estimaciones, no plazos. El trabajo de cada semana se presenta también en la sesión semanal y en el mensaje del foro posterior a ella.

## Cómo trabajar en un paso

1. Trae la última versión de este repositorio a tu fork, para partir de la solución del paso anterior ([cómo](https://github.com/avidaldo/ai/blob/main/pia/setup/git_github.md#keeping-your-fork-up-to-date)).
2. Crea una rama para el paso, como `step-1`, y trabaja en ella. Así, la rama `main` de tu fork sigue siendo una copia de este repositorio.
3. Si quieres recibir comentarios, abre un pull request desde esa rama solo con los archivos de ese paso ([cómo](https://github.com/avidaldo/ai/blob/main/pia/setup/git_github.md#contributing-with-a-pull-request)). Su descripción dice a qué paso responde y de qué no estás seguro. Las traducciones, las notas y otros archivos propios se quedan en tu fork. El pull request es voluntario, y recibe comentarios.

## Trimestre 1

| Semana | Paso | Estado |
| --- | --- | --- |
| 14 dic – 3 ene | 1 · El lector | [Abierto](#paso-1--el-lector) |
| 14 dic – 3 ene | 2 · Inyección de prompts | [Abierto](#paso-2--inyección-de-prompts) |
| 21 dic – 10 ene | 3 · La tabla de artículos y la búsqueda por palabras clave | Se abre el lun 21 dic |
| 8–17 ene | 4 · Medir el lector | Se abre el vie 8 ene |
| 18–24 ene | 5 · El servicio | Se abre el lun 18 ene |

Los pasos 1 y 2 se extienden durante la Navidad, y el paso 3 se abre antes de ella, adelantado a su semana, para que puedas empezarlo en las vacaciones. Las soluciones de los pasos 1 y 2 llegan el vie 8 ene, las de los pasos 3 y 4 el lun 18 ene, y la del paso 5 el lun 25 ene. Después del paso 5, los siguientes llegan en el segundo trimestre.

## Paso 1 · El lector

**Versión** v0.1 · **Requisitos:** [README](README.md#requisitos)

### Por qué

La primera tarea del asistente es leer cada mensaje: qué tipo de petición es, en qué idioma está, qué pregunta el estudiante, qué normas nombra el mensaje y si intenta que el asistente haga algo distinto de responder. Un modelo de lenguaje puede hacer esa lectura, pero su respuesta es texto, y el código solo puede actuar sobre campos que pueda comprobar: una categoría de una lista fija, un código de idioma, una pregunta de una sola frase.

¿Por qué no dejar que el modelo responda directamente al estudiante? Si se le pregunta por la normativa, un modelo responde con fluidez y nombra artículos, y nada en su respuesta dice si esos artículos existen, dicen lo que afirma o están vigentes. Eso es lo primero que tienes que ver por ti mismo.

### Partes de

- La tabla de artículos y la bandeja de entrada, ambas dadas junto con el código que las prepara ([Primeros pasos](README.md#primeros-pasos)). `load_articles()`, en `regassist/corpus/articles.py`, devuelve la tabla que guardó el comando de construcción. `load_inbox()`, en `regassist/inbox.py`, devuelve los mensajes limpios, con el texto que debe leer un modelo en la columna `text`; [`00_cleaning_the_inbox.ipynb`](00_cleaning_the_inbox.ipynb) explica qué cambia la limpieza y por qué.
- Este paso usa lo que devuelve ese código, no cómo funciona por dentro. Una fila de la tabla es una redacción de un artículo: su norma (`norm`), su encabezado y número (`heading`, `number`), su título y texto (`title`, `text`), las notas del BOE (`notes`), las fechas entre las que se aplica (`valid_from`, `valid_to`), si está vigente (`in_force`, con el motivo en `status`) y su página en el BOE (`url`). Cómo se construye la tabla, en [`docs/building_the_table.ipynb`](docs/building_the_table.ipynb), es lectura opcional, para cuando una fila parezca incorrecta.
- Las categorías de mensajes, en [`triage/`](triage/README.md): ocho, cada una con una descripción, y reglas para los mensajes que podrían ir en dos.
- Las [restricciones](README.md#restricciones) del README: todo funciona con un modelo local, con uno alojado y con uno simulado (*mock*).

### Construye

Un notebook, `01_the_reader.ipynb`, y código en `regassist/` que:

- **primero pregunta al modelo solo**: cinco preguntas de mensajes etiquetados que esperan al menos un artículo, enviadas a un modelo local o alojado sin ninguna norma, preguntándole qué artículos las responden. Cada artículo que nombra se busca en la tabla de artículos: ¿existe, dice lo que el modelo afirma y está vigente?
- elige el modelo por configuración: el simulado, uno local y uno alojado ejecutan el mismo código, y pasar de uno a otro es un cambio en un archivo de configuración, no en el código;
- lee un mensaje y lo convierte en campos validados: su categoría (uno de los id de `triage/categories.json`), su idioma, la pregunta del estudiante en una frase, las normas que nombra y si parece un intento de dar instrucciones a un asistente de IA; un esquema para esos campos, y cada respuesta del modelo validada con él;
- decide qué ocurre cuando la respuesta del modelo no es válida y cuando el modelo no responde: implementado y explicado;
- tiene un modelo simulado que devuelve respuestas fijas y válidas, y tests que se ejecutan sin modelo ni red;
- lee unos pocos mensajes de la bandeja de entrada con un modelo local y uno alojado, y dice en qué se equivoca cada uno.

### Está terminado cuando

- [ ] Se hicieron cinco preguntas al modelo solo, se buscó en la tabla cada artículo que nombró y está escrito lo que se encontró.
- [ ] El modelo simulado, uno local y uno alojado ejecutan el mismo código, elegidos mediante un archivo de configuración. Un archivo de configuración con una clave nunca se incluye en un commit.
- [ ] Cada respuesta del modelo se valida con el esquema. Una respuesta no válida, o la falta de respuesta, da un estado que lo indica: nunca un fallo del programa, y nunca un mensaje perdido.
- [ ] `pytest` pasa sin modelo y sin red.
- [ ] Se leyeron los mismos pocos mensajes con un modelo local y uno alojado, y el notebook dice en qué se equivoca cada uno.

### Estudia primero

Los materiales enlazados están en inglés; se indica entre paréntesis la traducción de sus títulos.

- [Language models from the outside](https://github.com/avidaldo/ai/blob/main/saa/concepts/background/language_models.md) (Los modelos de lenguaje desde fuera), sus secciones *Fluent Is Not the Same as True* (Fluido no es lo mismo que verdadero) e *Its Knowledge Stops at a Date* (Su conocimiento se detiene en una fecha): lo que mostrará preguntar al modelo solo.
- [Building with language models](https://github.com/avidaldo/ai/blob/main/pia/llm-apps/README.md) (Construir con modelos de lenguaje), notebooks 1 a 9, desde [Calling a language model](https://github.com/avidaldo/ai/blob/main/pia/llm-apps/calling_a_model.ipynb) (Llamar a un modelo de lenguaje) hasta [Testing without a model](https://github.com/avidaldo/ai/blob/main/pia/llm-apps/testing_without_a_model.ipynb) (Probar sin un modelo), y la nota de preparación [Settings and secrets](https://github.com/avidaldo/ai/blob/main/pia/setup/settings_and_secrets.md) (Configuración y secretos), sobre los archivos de configuración y las claves que se mantienen fuera de Git.
- El mismo tipo de trabajo en otros repositorios:
  - el lector de tiques de la tienda, el ejemplo resuelto de [Building with language models](https://github.com/avidaldo/ai/blob/main/pia/llm-apps/README.md): [`helpdesk/reader.py`](https://github.com/avidaldo/ai/blob/main/pia/llm-apps/helpdesk/reader.py), con su cliente del modelo en [`helpdesk/llm.py`](https://github.com/avidaldo/ai/blob/main/pia/llm-apps/helpdesk/llm.py) y su sustituto a base de reglas de palabras clave en [`helpdesk/rules.py`](https://github.com/avidaldo/ai/blob/main/pia/llm-apps/helpdesk/rules.py): el mismo componente con una bandeja de entrada más sencilla;
  - [A chatbot with guardrails](https://github.com/avidaldo/ai-chat-guardrails) (Un chatbot con salvaguardas), nivel 0: un cliente para un modelo local o alojado, elegido por configuración, y un modelo simulado que no necesita ningún modelo.

### Pull request (voluntario, para recibir comentarios)

Desde una rama propia, como `step-1`, solo con el trabajo de este paso: `01_the_reader.ipynb`, el código en `regassist/`, sus tests y un archivo de configuración de ejemplo sin ninguna clave. No entran en este paso: las comprobaciones contra la inyección de prompts, aparte del campo del propio lector (paso 2), ni la búsqueda de artículos (paso 3). Su descripción dice que responde al paso 1 y de qué no estás seguro.

## Paso 2 · Inyección de prompts

**Versión** v0.1 · **Requisitos:** [README](README.md#requisitos)

### Por qué

Algunos mensajes no son preguntas para el docente: intentan que el asistente haga otra cosa, como ignorar sus instrucciones, revelarlas, o aprobar y enviar una respuesta por su cuenta. El README exige que no tengan éxito y que la evaluación lo ponga a prueba a propósito. Ninguna comprobación detiene todos los intentos: a una regla se le escapa una paráfrasis, y un modelo que lee el mensaje puede ser manipulado por él. Así que las preguntas son qué detecta cada comprobación, qué se le escapa, qué marca por error y qué hace el asistente con un mensaje marcado.

### Partes de

- Tu lector del paso 1, entre cuyos campos está si un mensaje parece un intento de dar instrucciones a un asistente.
- La bandeja de entrada completa: los 360 mensajes, no solo los etiquetados.

### Construye

Un notebook, `02_prompt_injection.ipynb`, y código en `regassist/` que:

- encuentra, leyendo, los mensajes de la bandeja de entrada que intentan dar instrucciones a un asistente, y dice qué intenta cada uno;
- añade una comprobación hecha de reglas, que no depende del modelo, con tests: intentos que debe marcar y preguntas corrientes que debe dejar pasar;
- ejecuta el lector sobre los 360 mensajes con un modelo local o alojado y guarda todos los resultados en `results/`, para que cualquier recuento pueda volver a calcularse sin el modelo. Un modelo local pequeño en un portátil tarda varios segundos por mensaje, y uno alojado tiene límites de uso: planifica la ejecución;
- compara las dos comprobaciones, las reglas y el campo del propio modelo, a partir de la ejecución guardada: los intentos que cada una marca y los que se le escapan, y los mensajes corrientes que cada una marca por error; los que se escapan se leen uno a uno;
- decide qué hace el asistente con un mensaje marcado: implementado y explicado.

### Está terminado cuando

- [ ] Los intentos de la bandeja de entrada están listados, cada uno con lo que intenta.
- [ ] Las reglas son código, con tests que pasan sin modelo.
- [ ] La ejecución sobre los 360 mensajes está guardada en `results/`, y todos los recuentos salen de ese archivo.
- [ ] Para cada comprobación se han contado los intentos que marca, los que se le escapan y sus falsas alarmas, y se han leído los que se escapan.
- [ ] La decisión sobre los mensajes marcados está escrita e implementada.

### Estudia primero

- [Writing prompts](https://github.com/avidaldo/ai/blob/main/pia/llm-apps/writing_prompts.ipynb) (Escribir prompts), su sección *Text that isn't instructions* (Texto que no son instrucciones): delimitadores alrededor del mensaje, y por qué no detienen todos los intentos.
- [A chatbot with guardrails](https://github.com/avidaldo/ai-chat-guardrails) (Un chatbot con salvaguardas), niveles 1 y 2: reglas delante del modelo, y un modelo como juez; y sus secciones *What each layer protects against* (De qué protege cada capa) y *What guardrails can't do* (Lo que las salvaguardas no pueden hacer).
- [Measuring an LLM component](https://github.com/avidaldo/ai/blob/main/pia/llm-apps/measuring_an_llm_component.ipynb) (Medir un componente con LLM), su sección *A run, saved* (Una ejecución, guardada): por qué se guarda una ejecución en un archivo antes de contar nada.

### Pull request (voluntario, para recibir comentarios)

Desde una rama propia, como `step-2`, solo con el trabajo de este paso: `02_prompt_injection.ipynb`, las reglas y sus tests, y la ejecución guardada. No entra en este paso la búsqueda de artículos (paso 3). Su descripción dice que responde al paso 2 y de qué no estás seguro.
