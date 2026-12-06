## Prompt 1

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```

## 1. Contexto y rol

Actúa como ingeniero de software senior especializado en auditoría
de sistemas legacy, análisis de impacto y verificación funcional
dentro del proyecto Blog Corriente.

Lee README.md y CLAUDE.md completos antes de comenzar.

Estamos realizando el ejercicio del Módulo 6 de AI4Devs.
El presupuesto total de la auditoría es de 45 minutos.

## 2. Objetivo

Realiza una auditoría preliminar exclusivamente sobre la feature
de comentarios, de punta a punta:

- Creación.
- Edición.
- Eliminación.
- Listado.
- Recuento de comentarios.

Analiza su comportamiento en backend, base de datos y frontend,
contrastándolo con las reglas de negocio documentadas.

Identifica un máximo de cinco hallazgos candidatos que podamos
comprobar personalmente antes de establecer su prioridad definitiva.

## 3. Criterios de éxito

- Identifica las rutas, tablas, componentes y consumidores relacionados
  con la feature de comentarios.
- Distingue hechos comprobables, riesgos derivados y opiniones.
- Incluye únicamente hechos y riesgos sustentados por evidencia.
- Proporciona la ruta exacta, número de línea y fragmento literal
  que demuestra cada hallazgo.
- Agrupa en un único hallazgo transversal las instancias que
  compartan una misma causa, enumerando sus ubicaciones.
- Identifica el daño concreto y quién lo experimenta.
- Cuenta los sitios que habría que modificar y enuméralos.
- Determina si un revert sería suficiente para deshacer el cambio.
- Identifica dependencias de precedencia entre hallazgos.
- Deja en blanco las casillas que no puedas determinar con evidencia.
- Proporciona comandos de solo lectura para que pueda comprobar
  personalmente cada hallazgo.

## 4. Restricciones

- Trabaja exclusivamente en modo de solo lectura.
- No modifiques ningún archivo.
- No crees ni modifiques tests.
- No alteres datos ni ejecutes operaciones destructivas.
- No corrijas bugs ni refactorices código.
- No ejecutes el comando /refactor.
- No modifiques el arnés existente.
- No amplíes la auditoría a otras features del blog.
- No conviertas preferencias arquitectónicas en defectos funcionales.
- No inventes archivos, líneas, consumidores ni dependencias.
- No estimes el radio de impacto: cuenta los sitios identificados.
- No asignes puntuaciones arbitrarias de gravedad.
- No establezcas todavía el orden definitivo de los hallazgos.
- No hagas commits ni abras un pull request.

## 5. Recursos y referencias

- Instrucciones del ejercicio: README.md
- Reglas de ingeniería y negocio: CLAUDE.md
- Rutas y lógica actual: backend/start/routes.ts
- Migraciones: backend/database/migrations/
- Datos de referencia: backend/database/seeders/blog_seeder.ts
- Código del backend: backend/app/
- Tests existentes: backend/tests/
- Código del frontend: frontend/
- Rama actual: auditoria-cihr
- Commit base: faf90f4
- Línea base de pruebas: 1 de 1 aprobada.

Utiliza estos recursos como punto de partida e identifica
las dependencias adicionales que sean necesarias dentro del alcance.

## 6. Resultado esperado

Presenta una tabla provisional con una fila por hallazgo y
exactamente las seis columnas exigidas por el README:

1. Qué es.
2. Dónde está, con la línea que lo demuestra.
3. Qué se rompe, y quién lo nota.
4. Cuántos sitios hay que tocar.
5. ¿Se deshace con un revert?
6. ¿Bloquea o desbloquea a otro hallazgo?

Fuera de la tabla, informa:

- Número total de hallazgos devueltos.
- Partes de la feature inspeccionadas.
- Aspectos que quedaron sin comprobar.
- Comandos para verificar personalmente cada hallazgo.
- Confirmación de que no modificaste archivos ni datos.

Detente después de presentar los resultados preliminares.
No generes todavía docs/auditoria/comentarios.md.

Primero realizaremos la verificación humana y después
estableceremos la priorización definitiva.


```

**Qué salió:** Claude Code respetó el alcance, devolvió exactamente cinco hallazgos y distinguió entre hechos, riesgos y aspectos que no pudo comprobar.



## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```

## 1. Contexto y rol

Continúa actuando como ingeniero de software senior especializado
en auditoría de sistemas legacy y análisis de impacto.

## 2. Objetivo

Revisa y prioriza los cinco hallazgos de la auditoría preliminar
de comentarios, incorporando las correcciones y observaciones
obtenidas durante la verificación humana.

Determina el orden de resolución atendiendo a precedencia,
daño y radio de impacto, utilizando la reversibilidad para
determinar las precauciones necesarias durante la ejecución.

## 3. Criterios de éxito

- Corrige las referencias incorrectas de la auditoría preliminar.
- Distingue daño demostrado de riesgo potencial.
- Distingue dependencias de implementación de relaciones entre riesgos.
- Establece la precedencia antes de ordenar por daño y radio.
- No utilices puntuaciones numéricas arbitrarias de gravedad.
- Distingue sitios de código que requieren cambios de registros
  afectados por una migración.
- Distingue la reversibilidad del código de la reversibilidad
  de los datos y de las consecuencias del defecto.
- Cuando un daño requiera atención inmediata pero su solución
  definitiva tenga dependencias, evalúa separar la contención
  de la solución definitiva.
- Justifica el orden propuesto con evidencia.
- Deja en blanco las casillas que no puedan determinarse.

## 4. Restricciones

- Mantén el alcance exclusivamente en comentarios.
- Trabaja en modo de solo lectura.
- No modifiques código, archivos, tests ni datos.
- No incorpores nuevos hallazgos ajenos a los cinco originales.
- Puedes dividir un hallazgo existente si contiene problemas
  independientes o requiere separar contención y solución definitiva.
  Conserva la trazabilidad con su identificador original.
- No inventes reglas de negocio ni decisiones funcionales.
- No presentes comportamientos deducidos del código como
  comportamientos reproducidos mediante ejecución.
- No redactes las reflexiones personales en nombre del usuario.
- No generes todavía los archivos entregables.
- No hagas commits ni abras un pull request.

## 5. Recursos y referencias

Utiliza README.md, CLAUDE.md, la auditoría preliminar y los
siguientes resultados de la verificación humana.

### H1. Exposición de correos

Confirmado mediante lectura de routes.ts:153,171,330,333,389,392.

La respuesta real de GET /posts/:slug contiene autor_email
en los comentarios con ID 1 y 2.

POST y PATCH se comprobaron mediante lectura del código,
no mediante ejecución.

La exposición facilita el riesgo de H5, pero esto no demuestra
una dependencia obligatoria de implementación.

Un revert no recupera información previamente divulgada.

### H2. Estados inconsistentes

Confirmado mediante la migración de comentarios, línea 18,
la semilla y una consulta SQLite de solo lectura.

Distribución real:
- aprobado: 4
- Aprobado: 2
- ok: 1
- pendiente: 2

La semilla indica que Aprobado procede del panel antiguo
de moderación y ok de un script de importación de 2024.

No se pudo confirmar inequívocamente que ok signifique aprobado.

Los tres registros afectados no equivalen a tres sitios de código.
El radio definitivo de la solución requiere determinarse.

### H3. Recuento inconsistente

Confirmado mediante routes.ts:75-76,153,223.

Resultados de las consultas de solo lectura:
Post 1: listado 4, detalle 2.
Post 2: listado 1, detalle 1.
Post 4: listado 1, detalle 1.
Post 6: listado 1, detalle 0.

Es posible unificar el criterio de recuento antes de normalizar
los datos de H2. No des por obligatoria esa precedencia.

Evalúa si conviene una contención inmediata o esperar
a la normalización definitiva.

### H4. Contadores independientes

Confirmado mediante lectura completa de ambos componentes.

Las referencias originales a DetallePost.jsx:129 y :162
eran incorrectas: el archivo termina en la línea 126.

Referencias correctas:
- DetallePost.jsx:30,38,71,123.
- Comentarios.jsx:11,23,39,54.

El contador de la sección aumenta al crear un comentario
pendiente, mientras el de la cabecera no se actualiza.

El comportamiento se deduce del código; no se reprodujo
mediante una operación de escritura.

### H5. Autorización insegura y divergente

Confirmado mediante routes.ts:25,339-360,366-392.

DELETE admite una clave de moderación incrustada en código
o una comparación normalizada del correo.

PATCH compara el correo exactamente y exige estado pendiente.

No se observa una comprobación de identidad autenticada
en los handlers inspeccionados.

La clave aparece en el historial desde el commit e0e0943.

El abuso potencial no fue reproducido.

No existe una regla de negocio escrita que determine si
los permisos de edición y eliminación deben ser idénticos.

Evalúa si el hallazgo agrupa problemas independientes.

## 6. Resultado esperado

Presenta una propuesta de tabla priorizada con exactamente
las seis columnas exigidas por el README:

1. Qué es.
2. Dónde está, con la línea que lo demuestra.
3. Qué se rompe, y quién lo nota.
4. Cuántos sitios hay que tocar.
5. ¿Se deshace con un revert?
6. ¿Bloquea o desbloquea a otro hallazgo?

Identifica cada hallazgo dentro de la primera columna.

Debajo de la tabla, explica brevemente:

- Orden propuesto y justificación.
- Dependencias reales entre hallazgos.
- Contenciones inmediatas, si corresponde.
- Decisiones funcionales pendientes.
- Casillas que no pudieron determinarse.

Detente después de presentar la propuesta.

El usuario decidirá el orden definitivo y sus reflexiones
personales antes de generar los entregables.

```

**Qué salió:** Claude Code corrigió las referencias de DetallePost.jsx, dividió H3 en contención y solución definitiva y H5 en tres problemas (H5a, H5b, H5c), distinguió daño demostrado, deducido y potencial, y propuso un orden con las dependencias, contenciones, decisiones funcionales y casillas sin determinar.


## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```

## 1. Contexto y rol

Continúa como ingeniero de software senior responsable de
documentar la auditoría de comentarios del Módulo 6 de AI4Devs.


## 2. Objetivo

Genera los dos entregables finales del ejercicio:

- docs/auditoria/comentarios.md

Utiliza exclusivamente la evidencia ya recopilada y las
decisiones definitivas del usuario.

## 3. Criterios de éxito

La tabla de auditoría debe contener exactamente las seis
columnas exigidas por README.md.

El orden definitivo aprobado por el usuario es:

1. H1: Exposición de correos.
2. H5a: Clave de moderación incrustada.
3. H5b: Autorización basada en el correo.
4. H3: Recuento inconsistente.
5. H4: Contadores independientes.
6. H2: Estados inconsistentes.
7. H5c: Reglas de autorización divergentes.

Conserva H3 como un único hallazgo, sin dividirlo en
contención y solución definitiva.

Adelanta H5a y H5b por el riesgo de suplantación y pérdida
de datos, aunque el abuso no haya sido reproducido.

Conserva H5c como comportamiento divergente pendiente de
validación funcional, no como incumplimiento confirmado.

No establezcas dependencias técnicas obligatorias que no
hayan sido demostradas.

Distingue los sitios identificados del radio total.
Deja en blanco las casillas que no pudieron determinarse.

Incluye debajo de la tabla las tres reflexiones confirmadas
por el usuario:

- El agente devolvió inicialmente 5 hallazgos y comprobé
  personalmente los 5 abriendo los archivos. La tabla final
  contiene 7 filas porque H5 se dividió en tres problemas.
- Me costó priorizar H2 porque no tenía claro si debía
  normalizar primero los estados o corregir el recuento
  de comentarios de H3 de forma independiente.
- No pude confirmar ni refutar que el estado histórico
  'ok' represente un comentario aprobado. La semilla
  explica su procedencia, pero no su significado funcional.

## 4. Restricciones

- No realices investigaciones adicionales.
- No incorpores nuevos hallazgos.
- No corrijas bugs ni refactorices código.
- No modifiques tests, datos ni el arnés.
- Modifica exclusivamente los dos archivos entregables.
- No inventes evidencias, referencias ni decisiones.
- No completes casillas mediante suposiciones.
- No hagas commits ni abras un pull request.

## 5. Recursos y referencias

- README.md.
- CLAUDE.md.
- Auditoría preliminar del Prompt 1.
- Verificación humana proporcionada en el Prompt 2.
- Propuesta priorizada del Prompt 2.
- Decisiones definitivas de este Prompt 3.
- Rama: auditoria-cihr.
- Commit base: faf90f4.
- Modelo: Claude Opus 5.5.
- Herramienta: Claude Code.

## 6. Resultado esperado

Genera docs/auditoria/comentarios.md con la tabla priorizada
y las tres reflexiones personales.

Actualiza prompts.md respetando su formato original,
eliminando el ejemplo e incluyendo los tres prompts reales
de forma íntegra, literal y cronológica, con modelo y
herramienta.

Comprueba únicamente:

- Que la tabla tenga exactamente seis columnas.
- Que existan las tres reflexiones.
- Que prompts.md contenga los tres prompts completos.
- git diff --check.
- git status --short.

Informa del resultado y detente.

```

**Qué salió:** Claude Code generó docs/auditoria/comentarios.md con la tabla de siete filas en el orden aprobado y las tres reflexiones, y completó prompts.md con los tres prompts.
