# La bandeja de entrada

`inbox.jsonl` contiene 360 mensajes sintéticos que el alumnado de formación profesional (FP) de Galicia podría enviar a un docente sobre la normativa, en español y gallego, con unos pocos en otros idiomas. Se inventaron para este repositorio: ningún mensaje procede de una persona real, y los nombres y datos de contacto que aparecen en ellos son ficticios.

El archivo imita una exportación de un buzón real, problemas incluidos.

## Campos

Un objeto JSON por línea:

| Campo | Contenido |
| --- | --- |
| `id` | el identificador del mensaje, de `m0001` a `m0360` |
| `received_at` | cuándo llegó |
| `sender` | un identificador seudónimo del estudiante, de `s001` a `s140` |
| `subject` | el asunto, que puede estar vacío |
| `body` | el texto del mensaje |
| `expected_articles` | en los mensajes etiquetados, los artículos que responden el mensaje; en los demás, `null` |

## Salida esperada

120 mensajes están etiquetados con los artículos que los responden: lo que el asistente debería encontrar para cada uno. `expected_articles` cubre solo las dos normas estatales de la primera versión del corpus, la Ley Orgánica 3/2022 y el Real Decreto 659/2023: una pregunta que solo responde una norma gallega, o que no responde ninguna norma, tiene una lista vacía.

Un artículo se identifica con el identificador del BOE de la norma y el identificador que la API de legislación consolidada del BOE da al bloque: `BOE-A-2023-16889/a1-37` es el artículo 125 del Real Decreto 659/2023. Los identificadores de bloque no son números de artículo.
