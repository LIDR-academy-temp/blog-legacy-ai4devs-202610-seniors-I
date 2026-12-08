# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

## Cómo rellenarlo

- Un apartado `## Prompt N` por cada prompt.
- **Pega el prompt tal cual lo lanzaste**, dentro del bloque de código, aunque ocupe diez líneas
  y aunque tenga faltas. No lo reescribas para que quede bien: el que arreglaste mentalmente
  después no es el que lanzaste.
- Incluye también los que **no funcionaron**. Suelen ser los más útiles de leer.
- `Modelo` y `Herramienta` en todos. Si cambiaste de una a otra a mitad, se nota aquí.

Borra el ejemplo de abajo cuando escribas el primero.

---

## Prompt 1

**Modelo:** Claude Sonnet 5.5
**Herramienta:** Claude Code

```
ayúdame a escribir el primer prompt
```

## Prompt 2

**Modelo:** Claude Sonnet 5.5
**Herramienta:** Claude Code

```
Audita solo la feature de comentarios de este blog, de punta a punta: sus rutas y controladores en la API, su tabla en la base de datos y lo que la web muestra de ella (crear, editar, borrar y listar). No audites posts, autores, categorías ni etiquetas, salvo donde afecten directamente a comentarios.

No modifiques código. El único archivo que puedes escribir es docs/auditoria/comentarios.md.

Escribe una tabla con una fila por hallazgo y estas seis columnas:
1. Qué es (una sola frase; si necesitas más, son dos hallazgos)
2. Dónde está: archivo y línea que lo demuestra. Sin evidencia, no hay fila
3. Qué se rompe y quién lo nota ("nadie todavía" es válido)
4. Cuántos sitios hay que tocar, contados, no estimados
5. ¿Se deshace con un revert? Sí o no; si no, por qué
6. A qué otro hallazgo bloquea o desbloquea, o "ninguno"

Orden: primero la precedencia (lo que abarata o desbloquea a otro va antes) y, dentro de cada nivel, daño dividido por radio. Si un hallazgo tiene el mayor daño y la menor precedencia, pártelo en dos filas: contención y arreglo de fondo.

Las propuestas que nadie ha medido van fuera de la tabla, indicando qué habría que medir.

Si no puedes comprobar algo, dilo y no lo rellenes con suposiciones.
```

## Prompt 3

**Modelo:** Claude Sonnet 5.5
**Herramienta:** Claude Code

```
ayúdame a comprobar los hallazgos y escribir las tres líneas
```
