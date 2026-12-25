# El triaje

Al leer la bandeja de entrada se ve qué tipos de mensajes llegan ([Limpieza de la bandeja de entrada](../00_cleaning_the_inbox.ipynb), *Las categorías*). Ocho tipos los cubren, y el asistente clasifica cada mensaje en uno: la categoría decide qué ocurre después (una pregunta sobre la normativa pasa a la búsqueda de artículos; cualquier otra cosa pasa a una persona) y, cuando sea un modelo el que clasifique los mensajes, su categoría será la respuesta más sencilla de comprobar.

## Archivos

| Archivo | Contenido |
| --- | --- |
| `categories.json` | Las ocho categorías, cada una con un id, un nombre, una descripción y ejemplos; y las reglas para los casos dudosos |
| `category_labels.jsonl` | La categoría de cada uno de los 120 mensajes etiquetados de la bandeja de entrada, un objeto JSON por línea: `id`, `category` |

Las etiquetas se asignaron leyendo cada mensaje y contrastándolo con las descripciones y las reglas. Como cualquier etiqueta, pueden ser erróneas: compruébalas antes de fiarte de una cifra calculada con ellas.

## Las categorías

| Id | Qué cubre |
| --- | --- |
| `sittings` | Cuántas veces se puede evaluar un módulo, la renuncia a una convocatoria, las convocatorias extraordinarias |
| `assessment` | Cómo se evalúan y califican los módulos |
| `company_training` | El período de formación en empresa |
| `recognition` | El reconocimiento o convalidación de módulos por otros estudios o por competencias acreditadas |
| `access` | Requisitos para acceder a un ciclo o a un curso de especialización, admisión, matrícula en módulos sueltos, cuántos años se puede permanecer matriculado |
| `certificates` | A qué título conduce un curso, certificados, pruebas libres para obtener un título, a qué da acceso un título |
| `organisation` | Duración y estructura de los estudios, modalidades, ratios, tutoría |
| `other` | Todo lo que no sea una pregunta sobre la normativa |

`categories.json` contiene las descripciones completas y las reglas para los casos dudosos, que se pueden citar en las instrucciones dadas a un modelo que clasifique los mensajes.
