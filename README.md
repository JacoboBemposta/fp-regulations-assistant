# fp-regulations-assistant

El alumnado y el profesorado de la formación profesional (FP) gallega preguntan una y otra vez cosas cuya respuesta está escrita en la normativa: cuántas convocatorias tiene un módulo, cómo se renuncia a una, si la experiencia laboral exime del período de formación en empresa, a qué título conduce un curso, cuándo vence un plazo. Las respuestas están repartidas entre leyes y reales decretos estatales (publicados en el BOE), decretos y órdenes gallegos (publicados en el DOG) e instrucciones anuales. Muchas de estas normas modifican o derogan otras anteriores, así que una respuesta correcta debe citar la versión **vigente**: la Ley Orgánica 3/2022, de formación profesional, se modificó en 2024; el Real Decreto 659/2023, que la desarrolla, cambió en 2024 el número de convocatorias anuales de un módulo; y el Decreto gallego 20/2026 sustituyó al decreto de 2010.

Este repositorio construye, paso a paso, un asistente para un docente que recibe mensajes del alumnado. Lee cada mensaje, busca los artículos que pueden responderlo y redacta un borrador de respuesta que los cita, y que el docente aprueba antes de que se envíe nada.

## Primeros pasos

1. Haz un fork de este repositorio y clona tu fork.
2. Instala las dependencias de `requirements.txt` (`pip install -r requirements.txt`, o con uv o conda) y añade las que use tu propio código.
3. Construye la tabla de artículos. El asistente responde a partir de una tabla con una fila por cada redacción de cada artículo, y un código ya dado la construye desde la API de datos abiertos del BOE: descarga las dos normas estatales, las divide en artículos y decide qué redacción de cada uno está vigente hoy. Ejecútalo una vez, desde la raíz del repositorio (`regassist`, abreviatura de *regulations assistant*, «asistente de normativa», es el paquete de Python del proyecto):

   ```bash
   python -m regassist.corpus.build
   ```

   Guarda la tabla en `data/articles.parquet`, que el código lee después con `load_articles()`, sin usar la red, e indica cuántas filas ha construido y cuántas están vigentes. `data/` no se versiona: cada clon construye la suya, y una tabla construida otro día puede dar por vigentes otras redacciones. Los tests del código se ejecutan sin red: `pytest`.
4. Lee [`00_cleaning_the_inbox.ipynb`](00_cleaning_the_inbox.ipynb): los mensajes que lee el asistente, sus problemas y cómo los limpia `load_inbox()`, en `regassist/inbox.py`, cada vez que se la llama, sus idiomas y las categorías de mensajes.
5. Continúa con los pasos del [plan de trabajo](WORK_PLAN.md), que dice qué pide cada paso y cuándo se abre.

> [!NOTE]
> **Lectura opcional: cómo se construye la tabla.** [`docs/building_the_table.ipynb`](docs/building_the_table.ipynb) explica qué hace el comando del punto 3 y por qué: la API del BOE y su XML, las versiones de cada artículo, las notas que no forman parte del texto y cómo decide el código qué redacción está vigente en una fecha. Ejecuta las mismas funciones paso a paso, con fechas fijas, y no guarda ninguna tabla. Es ingeniería de datos más que construcción con modelos de lenguaje: el proyecto parte de la tabla que construye el comando, y para trabajar en él no hace falta leer esto.

Cómo encajan los archivos del repositorio: [`docs/architecture.md`](docs/architecture.md).

## Los datos

### Las normas

**Las dos normas estatales** de las que parte toda pregunta sobre FP las sirve la [API de datos abiertos del BOE para la legislación consolidada](https://www.boe.es/datosabiertos/api/api.php) ([documentación](https://www.boe.es/datosabiertos/documentos/APIconsolidada.pdf)). La API sirve el texto consolidado de una norma (el texto con las modificaciones introducidas por normas posteriores) dividido en bloques, con todas las redacciones que ha tenido cada bloque, y los metadatos de la norma, incluido si ha sido derogada.

| Norma | Identificador del BOE |
| --- | --- |
| Ley Orgánica 3/2022, de 31 de marzo, de ordenación e integración de la Formación Profesional | `BOE-A-2022-5139` |
| Real Decreto 659/2023, de 18 de julio, por el que se desarrolla la ordenación del Sistema de Formación Profesional | `BOE-A-2023-16889` |

**Las normas gallegas y los decretos del curso de especialización en IA y Big Data** también responden muchas preguntas. Ninguna está en la API de legislación consolidada: cada una existe solo tal como se publicó, en su propio formato.

| Norma | Formato |
| --- | --- |
| Real Decreto 279/2021, de 20 de abril, por el que se establece el curso de especialización en Inteligencia Artificial y Big Data | Publicación original del BOE (XML) |
| Real Decreto 497/2024, de 21 de mayo, que modifica el RD 279/2021 y otros decretos de cursos | Publicación original del BOE (XML) |
| Decreto 20/2026, do 9 de marzo, ordenación xeral da formación profesional do sistema educativo de Galicia | DOG (página HTML) |
| Resolución do 3 de xullo de 2026: instrucciones para el curso académico 2026/27 | DOG (página HTML) |
| Resolución do 1 de xullo de 2025: instrucciones sobre los grados D y E, prorrogadas a 2026/27 | DOG (página HTML) |
| Orde do 12 de xullo de 2011: desarrollo, evaluación y acreditación en la FP | DOG (página HTML) |
| Orden de 5 de noviembre de 2010: FP para personas adultas en las modalidades a distancia y semipresencial | DOG (página HTML, en español) |

El DOG publica cada norma como una sola página web y no marca en ella ninguna estructura, y ni el DOG ni la publicación original del BOE dicen qué partes se modificaron o derogaron después.

### La bandeja de entrada

[`inbox/`](inbox/README.md) contiene **360 mensajes sintéticos** que el alumnado podría enviar a un docente, en español y gallego, con unos pocos en otros idiomas: un identificador, cuándo llegó, un remitente seudónimo, el asunto y el cuerpo. Los mensajes son inventados, así que no hay datos personales. El archivo es una exportación de un buzón, con los problemas propios de esas exportaciones.

**120 mensajes están etiquetados** con los artículos que los responden y con su categoría, una de las ocho de [`triage/`](triage/README.md): la salida esperada para esos mensajes. Las etiquetas cubren solo las dos normas estatales: una pregunta que solo responde una norma gallega, o que no responde ninguna norma, tiene una lista vacía.

## Requisitos

1. **Encontrar los artículos.** Para cada mensaje, el asistente encuentra los artículos que pueden responderlo, a partir de una tabla de artículos con los metadatos que cada uno necesita: la norma, el artículo, su título y texto, sus fechas y si está vigente.
2. **Citar solo lo vigente.** Un artículo derogado o sustituido nunca se presenta como actual. Toda afirmación sobre si un artículo está vigente muestra de dónde sale y en qué fecha se decidió.
3. **Decide una persona.** Las respuestas citan los artículos en los que se apoyan. No se envía nada sin la aprobación del docente, y un mensaje que el asistente no puede gestionar pasa a una persona.
4. **Resistir la manipulación.** Un mensaje que intente que el asistente haga algo distinto de responder (inyección de prompts) no debe tener éxito, y la evaluación lo pone a prueba a propósito.
5. **Medido, no supuesto.** Todo componente que pueda equivocarse se mide con mensajes etiquetados: con qué frecuencia su salida no es válida, con qué frecuencia encuentra los artículos correctos, y su coste y tiempo por mensaje.
6. **Funciona por sí solo.** El asistente procesa los mensajes a medida que llegan y nunca responde dos veces al mismo, ni siquiera cuando un paso falla y se reintenta o un mensaje llega dos veces.
7. **Una propuesta para el centro.** Cuánto costaría por mensaje y al mes, qué rapidez y fiabilidad tiene, qué pasos deberían ser código fijo en lugar de un modelo y por qué, y qué ocurre cuando se equivoca.

## Restricciones

- **Modelos locales y alojados.** Todo componente que use un modelo de lenguaje funciona tanto con un modelo en el equipo del usuario como con uno alojado, y pasar de uno a otro es un cambio de configuración, no de código. Un modelo local no cuesta nada por mensaje y nunca depende de la cuota de un proveedor; uno alojado suele ser más rápido y puede responder mejor. Los mensajes de alumnado real solo pueden enviarse a un servicio con el que el centro tenga un acuerdo; esta bandeja de entrada es sintética, así que aquí puede usarse cualquier proveedor.
- **Un modelo simulado (*mock*).** Todo funciona también con un modelo simulado que devuelve respuestas fijas, para que ni los tests ni quien ejecute el proyecto sin conexión necesiten nunca uno real.
