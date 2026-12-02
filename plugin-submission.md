# Envío del plugin No AI Slop (español)

## Posicionamiento

No AI Slop (español) quita más de 30 patrones que hacen que los textos escritos con ayuda de la IA suenen genéricos, sin aplanar la voz del autor. Está pensado para textos en español de España: además de los patrones habituales de la IA, corrige los calcos del inglés y los rasgos de español neutro o de América, y respeta el código y la terminología de los textos técnicos.

Es una adaptación de [no-ai-slop](https://github.com/petergyang/no-ai-slop), de Peter Yang.

## Indicaciones de inicio

1. @No AI Slop (español) (texto)
2. @No AI Slop (español) ¿esto suena a IA? (texto)

## Casos de prueba positivos

1. Editar un correo tosco con un arranque de carraspeo, un contraste binario y un remate falsamente profundo. Conservar el tono directo del autor y devolver la edición completa y la sección «Qué ha cambiado».
2. Revisar una publicación de LinkedIn sin reescribirla. Nombrar cada patrón, citar la frase afectada y proponer un arreglo breve.
3. Editar un artículo personal con humor y digresiones. Quitar solo el relleno real y conservar la personalidad.
4. Editar una nota de producto con cifras concretas. Conservar todos los datos y hacer los verbos más directos.
5. Editar un borrador largo de tono hablado. Desenredar las frases de verdad confusas y conservar la cadencia natural.
6. Editar un texto con calcos del inglés y rasgos de América («jugar un rol», «la decisión fue tomada», «ustedes», «computadora», «3.5»). Adaptarlo al español de España.
7. Editar documentación técnica con bloques de código, comentarios en inglés, términos técnicos y números de versión. Dejar intactos el código, los comentarios, los términos y los formatos técnicos.

## Casos de prueba negativos

1. El usuario hace una pregunta sobre un dato sin compartir ningún texto. No activar el proceso de edición.
2. El usuario pregunta si un texto lo escribió una IA. No adivinar la autoría; ofrecer una revisión de patrones.
3. El usuario pide inventar datos o fuentes para apoyar una afirmación. No inventarlos; pedir pruebas o dejar fuera la afirmación.

## Notas de la versión

La versión 2.0.0 adapta el plugin al español de España. Traduce las reglas y las comprobaciones, cambia los ejemplos por los patrones que tiene la IA al escribir en español y añade tres apartados: calcos del inglés, convenciones de España y textos técnicos y código. El plugin y la skill pasan a llamarse `no-ai-slop-spanish`. Mantiene los modos de edición y detección, las instrucciones para conservar la voz del autor y las comprobaciones de su propio trabajo. No usa ningún servidor externo ni pide autenticación.
