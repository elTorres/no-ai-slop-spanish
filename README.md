# No AI Slop (español de España)

Quita más de 30 patrones de texto generado por IA de lo que escribes en español, sin aplanar tu voz.

Es una adaptación al español de España de [no-ai-slop](https://github.com/petergyang/no-ai-slop), de Peter Yang. La original está pensada para textos en inglés. Esta conserva sus principios, cambia los ejemplos por los tics que tiene la IA cuando escribe en español y añade los calcos del inglés, las convenciones de España y reglas para textos técnicos.

## El problema

Con la IA es fácil generar textos limpios que suenan todos igual. Hasta los mejores modelos siguen escribiendo frases como estas:

- «No se trata de X, se trata de Y.»
- «Esto es lo que nadie te cuenta…»
- «El futuro no está por llegar. Ya está aquí.»

En español se suman los calcos del inglés («jugar un rol», «la decisión fue tomada», mayúsculas en cada palabra de los títulos) y un español neutro que no suena a España («ustedes», «computadora», «esta mañana terminé»).

Cuando usas la IA para editar, además, puede llevarse por delante el vocabulario, la cadencia, el humor y las imperfecciones que hacen que el texto suene a ti.

## Cómo instalarla

Pega esto en Claude Code, Codex, ChatGPT o tu agente de programación:

```text
Instala la skill /no-ai-slop-spanish de forma global desde https://github.com/elTorres/no-ai-slop-spanish
```

También puedes instalarla con `npx`:

```sh
npx skills add elTorres/no-ai-slop-spanish --skill no-ai-slop-spanish --global --yes
```

## Cómo usarla

### Editar un texto

```text
/no-ai-slop-spanish (tu texto)
```

La skill quita los patrones de IA, conserva tu voz y te dice qué ha cambiado.

### Detectar patrones

```text
/no-ai-slop-spanish ¿esto suena a IA? (tu texto)
```

La skill cita cada patrón que encuentra sin intentar adivinar si el texto lo escribió una IA.

### Generar paja de IA por diversión

```text
Escribe una publicación de LinkedIn llena de paja de IA sobre (tema)
```

Sirve para generar la paja más vergonzosa posible, en plan sátira.

## Qué detecta

Entre otros patrones:

1. **Contrastes binarios.** «No es X. Es Y.», «No se trata de X, se trata de Y»
2. **Arranques de carraspeo.** «Seamos sinceros», «Vamos a ser claros»
3. **Falsas revelaciones.** «Lo que nadie te cuenta», «Lo que la mayoría pasa por alto»
4. **Revelaciones con dos puntos.** «Lo mejor: aprende solo.»
5. **Preguntas que se responde el propio texto.** «¿El resultado? Un 40 % más de ventas.»
6. **Análisis superficial.** «reafirmando su compromiso con la innovación»
7. **Importancia inflada.** «supone un hito», «marca un antes y un después»
8. **Atribuciones vagas.** «los expertos coinciden», «diversos estudios demuestran»
9. **Rotación de sinónimos.** «El agente gestiona el correo. El asistente redacta respuestas.»
10. **Remates falsamente profundos.** «Al final, no va de tecnología, va de personas.»
11. **Calcos del inglés.** Gerundios de posterioridad, pasivas con «ser», posesivos de sobra, falsos amigos, mayúsculas en los títulos
12. **Español que no es de España.** «Ustedes» en lugar de «vosotros», «terminé» en lugar de «he terminado» para lo reciente, «computadora», «3.5» o «€25»

También revisa lo básico: empezar por la idea cuando conviene, usar la voz activa, desenredar las frases difíciles y preferir los detalles concretos a las abstracciones.

En los textos técnicos no toca el código, sus comentarios ni los términos técnicos en inglés.

## Qué contiene

- [`SKILL.md`](skills/no-ai-slop-spanish/SKILL.md) contiene las reglas de edición y el proceso.
- [`eval.md`](skills/no-ai-slop-spanish/eval.md) contiene las comprobaciones que la skill pasa a su propio trabajo.
- [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) contiene los metadatos del plugin para ChatGPT y Codex.
- [`build_plugin.py`](scripts/build_plugin.py) genera y valida el paquete del plugin.

## Licencia

MIT. © 2026 Fernando Torres. Basada en [no-ai-slop](https://github.com/petergyang/no-ai-slop), © 2026 Peter Yang.
