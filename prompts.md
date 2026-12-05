# Prompts

Prompts lanzados para el ejercicio de auditoría de la feature de comentarios, en orden.

---

## Prompt 1

**Modelo:** DeepSeek V4.1 Flash Free
**Herramienta:** OpenCode

```
siguiendo el archivo @README.md , parte A, tenemos que hacer una auditoria sobre la feature de comentarios (solo esa feature).
El formato que debería tener con los hallazgos encontrados seria una tabla con las siguientes columnas:
Qué es. Una frase. Si necesitas tres, es que hay dos hallazgos.
Dónde está, con la línea que lo demuestra. Sin esta casilla, la fila no se escribe.
Qué se rompe, y quién lo nota. El efecto concreto y a quién le llega. "Nadie todavía" es una respuesta válida y buena.
Cuántos sitios hay que tocar. Contados, no estimados.
¿Se deshace con un revert? Sí o no, y si es que no, por qué no.
¿Bloquea o desbloquea a otro hallazgo? Nombrando al otro. "A ninguno" es la respuesta más frecuente.
```

**Qué salió:** devolvió 15 hallazgos con línea

---

## Prompt 2

**Modelo:** DeepSeek V4.1 Flash Free
**Herramienta:** OpenCode

```
H2 es una opinion de mejora o un error en sí? porque si que se comprueba la x-clave-moderacion para borrar un comentario, es decir si, no esta en los headers da error la operacion de borrar
```

**Qué salió:** aclaró que el header de moderación es opcional y que, sin él, un `autor_email` correcto sigue permitiendo borrar; H2 quedó como hallazgo de seguridad, no como violación de las seis reglas.

---

## Prompt 3

**Modelo:** DeepSeek V4.1 Flash Free
**Herramienta:** OpenCode

```
en H5, se comprueba realmente el email en mayusculas? la comparacion con el DELETE se nombra en algún lugar?
```

**Qué salió:** confirmó que PATCH compara el correo con `!==` sin normalizar y que la referencia a DELETE no está escrita en el código; la comparación es una lectura de las dos implementaciones.

---
