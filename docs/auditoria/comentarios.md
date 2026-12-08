# Auditoría de la feature de comentarios

Alcance: crear, editar, borrar y listar comentarios en la API, la tabla `comentarios` y lo que la web muestra de ellos. Posts, autores, categorías y etiquetas solo aparecen donde afectan a comentarios. No se ha modificado código.

## Cómo leer la tabla

- **Evidencia.** `routes` = `backend/start/routes.ts`; `Comentarios` = `frontend/src/componentes/Comentarios.jsx`. «(ejecutado)» significa reproducido contra una copia del backend y de la base fuera del repositorio; el resto sale de leer el código.
- **Sitios.** Puntos que hay que editar, enumerados. No incluyen los tests que acompañen a cada arreglo.
- **Revert.** Si el arreglo, una vez aplicado, se deshace con `git revert`.
- **Orden.** Primero por nivel de precedencia (N1 abarata o desbloquea a lo que viene después) y, dentro del nivel, por daño / sitios. El daño es una valoración de 1 a 5 (5: datos personales expuestos o contenido borrado por terceros; 4: función principal inservible, fuga interna o pérdida irrecuperable; 3: contenido o cifra incorrectos a la vista; 2: confusión o abuso menor; 1: cosmético). Es juicio, no medida.

| Nivel | Filas, con daño/sitios |
|---|---|
| N1 | H01 5/1 · H02 3/1 · H03 5/3 |
| N2 | H04 3/4 · H05 2/6 |
| N3 | H06 3/1 · H07 3/1 · H08 3/2 · H09 2/4 |
| N4 | H10 4/1 · H11 4/1 · H12 3/1 · H13 5/2 · H14 4/2 · H15 a H21 2/1 · H22 2/2 · H23 2/2 · H24 1/1 · H25 1/4 |
| N5 | H26 2/1 · H27 1/1 |

El hallazgo de mayor daño (la autoría se decide con un correo que la propia API publica) está partido en dos: **H01 (contención)** y **H13 (arreglo de fondo)**.

## Hallazgos

| 1. Qué es | 2. Dónde está | 3. Qué se rompe y quién lo nota | 4. Sitios | 5. ¿Revert? | 6. Bloquea / desbloquea |
|---|---|---|---|---|---|
| **N1** | | | | | |
| **H01 · Contención:** el detalle público de un post devuelve el correo de cada comentarista. | `routes:153` (`select *`) y `routes:171` (ejecutado) | Cualquier visitante recoge los correos y con ellos borra comentarios ajenos (se borró el comentario 1 con el correo leído del `GET`). Lo notan los comentaristas. Incumple la regla 6. | 1: `routes:153` (la web no usa `autor_email`) | Sí | Reduce la urgencia de H13, no lo sustituye |
| **H02** · La única prueba de comentarios cubre el alta feliz y afirma solo el estado y el nombre. | `backend/tests/functional/comentarios.spec.ts:15-43` (suite: 1/1 en verde, ejecutado) | Cualquier arreglo puede romper edición, borrado o contrato sin que nada avise. Nadie todavía. | 1: ese archivo | Sí | Desbloquea H05 y todo arreglo de la API |
| **H03** · La clave de moderación está escrita en el código fuente. | `routes:25` y `routes:351` (ejecutado) | Quien lea el repositorio borra cualquier comentario con la cabecera `x-clave-moderacion`. Lo notan los comentaristas y quien modera. | 3: `routes:25`, `routes:351`, `backend/start/env.ts` | Sí (la clave antigua sigue en el historial: hay que usar una nueva) | Desbloquea H10 |
| **N2** | | | | | |
| **H04** · `estado` es texto libre y «aprobado» está escrito de tres formas. | `backend/database/migrations/1769000000005_create_comentarios_table.ts:18`; `backend/database/seeders/blog_seeder.ts:510,522,575`; `routes:153` | Los comentarios `Aprobado` y `ok` (ids 3, 4 y 9) no se ven en el detalle. Lo notan sus autores y los lectores. | 4: una migración nueva y `blog_seeder.ts:510,522,575` | No: los valores originales se sobrescriben y la migración aplicada no la deshace un revert | Desbloquea H08, H10 y H11 |
| **H05** · Las reglas, el SQL y la validación de comentarios viven dentro de las rutas. | `routes:75-76,152-155,222-225,295-393` | Las reglas ya han divergido (H08, H22). Lo nota quien mantiene el código. | 6 bloques: los tres de lectura y los tres manejadores (`routes:295,339,366`) | Sí | Bloqueado por H02; abarata H06, H09, H13 y H14 |
| **N3** | | | | | |
| **H06** · `padre_id` se guarda sin comprobar que exista, sea del mismo post o sea un número. | `routes:308,326` (ejecutado con `99999`, `6` de otro post y `"abc"`) | Quedan respuestas que la web nunca pinta. Nadie todavía: en la base actual no hay ninguna. | 1: `routes:308` | Sí | Desbloquea H15 y H27 |
| **H07** · Borrar un comentario deja sus respuestas colgando de un padre inexistente. | `routes:359` (ejecutado: tras borrar el 1, el 2 sigue con `padre_id: 1`) | La respuesta aprobada desaparece de la web pero sigue contando. Lo notan su autor y los lectores. | 1: `routes:359` | Sí si se bloquea o se conserva el hilo; no si se borra en cascada, porque lo borrado no vuelve | Desbloquea H15 |
| **H08** · Listado y relacionados cuentan lo «no pendiente», y el detalle muestra solo lo «aprobado». | `routes:75-76,223` frente a `routes:153` (ejecutado) | El post 1 anuncia 4 comentarios y enseña 2; el post 6 anuncia 1 y enseña 0. Lo notan los lectores. Incumple la regla 5. | 2: `routes:75-76`, `routes:223` | Sí | Bloqueado por H04 (corregirlo antes baja las cifras en vez de recuperar comentarios); desbloquea H11 |
| **H09** · El alta responde sus rechazos con cuatro formas de cuerpo distintas. | `routes:311,314,317,320` (ejecutado) | Cada cliente tiene que adivinar la clave (`error`, `message`, `errores`, `motivo`). Lo nota quien integra; en la web, ver H21. | 4: esas líneas | Sí, aunque rompe a quien ya dependa de las claves actuales (no consta ninguno fuera de la web) | Desbloquea H18 y H21 |
| **N4** | | | | | |
| **H10** · Ninguna ruta permite aprobar un comentario. | `routes:326` crea en `pendiente`; `routes:388` solo actualiza `cuerpo` (ejecutado: `estado` enviado en el `PATCH` se ignora) | Ningún comentario nuevo llega a verse por la vía de la API. Lo notan quienes comentan. Ver «No comprobado» sobre un panel externo. | 1: una ruta nueva en `routes` | Sí el código; los estados ya cambiados se quedan | Bloqueado por H03 y H04 |
| **H11** · El borrado es físico y no deja rastro. | `routes:359` | Un borrado abusivo o erróneo no se recupera desde la aplicación. Lo notan autor y moderación. | 1: `routes:359` (usando un estado nuevo) | No: lo borrado antes del cambio no vuelve, y al revertir, los marcados como borrados quedarían visibles en las cifras si no está H08 | Bloqueado por H04 y H08 |
| **H12** · La web pinta solo un nivel de respuestas, pero el total cuenta todos. | `Comentarios:23,50,63-64` | Una respuesta a una respuesta, o a un padre no aprobado, cuenta y no se ve. Nadie todavía con los datos actuales. | 1: `Comentarios:50-74` | Sí | Ninguno |
| **H13 · Arreglo de fondo:** la autoría para borrar y editar se demuestra solo con el correo, que no es un secreto. | `routes:350-353,378-379` (ejecutado; también vale por query string en el `DELETE`) | Quien conozca o adivine un correo borra o edita (si sigue pendiente) comentarios ajenos. Lo notan los comentaristas. | 2 comprobaciones existentes; el mecanismo sustituto no está decidido y sus sitios no están contados | No si añade una credencial guardada: requiere migración, y los comentarios anteriores no la tendrán | Bloqueado por H01, H02 y H05; desbloquea H22 y H26 |
| **H14** · Un valor que no es texto provoca un 500 que devuelve la sentencia SQL, también en producción. | `routes:305-308,383` sin validación de tipo (ejecutado en desarrollo y con `NODE_ENV=production`) | Se expone el esquema y la consulta; en desarrollo, además, rutas del disco. Lo nota quien explote la API. | 2: `routes:305-308`, `routes:383` | Sí | Bloqueado por H05 (el validador es su sitio) |
| **H15** · La tabla no tiene claves foráneas en `post_id` ni en `padre_id`. | `backend/database/migrations/1769000000005_create_comentarios_table.ts:14,20` | La base admite huérfanos. Nadie todavía. | 1: una migración nueva | No: la migración aplicada necesita `migration:rollback`, y los huérfanos que se limpien no vuelven | Bloqueado por H06 y H07 |
| **H16** · El alta no limita la frecuencia ni los duplicados. | `routes:295-327` (ejecutado: 50 envíos idénticos, 50 respuestas 201) | La tabla se puede inundar. Nadie todavía. | 1: `routes:295` (si se usa un paquete, su configuración no está contada) | Sí | Ninguno |
| **H17** · La edición no aplica el mínimo de 5 caracteres del alta. | `routes:319` frente a `routes:384` (ejecutado: `"a"` responde 200) | Quedan comentarios que el alta habría rechazado. Lo notaría quien modera. | 1: `routes:384` | Sí | Ninguno |
| **H18** · Un cuerpo demasiado corto se rechaza con estado 200. | `routes:320` (ejecutado) | Un cliente que mire solo el estado cree que se publicó. Nadie todavía: la web mira el cuerpo. | 1: `routes:320` | Sí | Desbloqueado por H09 |
| **H19** · Al enviar, la web suma 1 al total aunque el comentario quede pendiente y no se muestre. | `Comentarios:39,54`; `frontend/src/componentes/DetallePost.jsx:30,38,71` | La sección dice un número más que la cabecera y que la lista. Lo nota quien comenta. | 1: `Comentarios:39` | Sí | Ninguno |
| **H20** · Si falla la carga de comentarios, la web muestra «0 comentarios». | `Comentarios:19-25` | El fallo se confunde con un post sin comentarios. Lo notan los lectores. | 1: `Comentarios:19-25` | Sí | Ninguno |
| **H21** · La web no lee la clave `errores`, así que el correo inválido sale como error genérico. | `Comentarios:44` frente a `routes:317` | Quien comenta ve «No se ha podido enviar.» sin saber qué corregir. | 1: `Comentarios:44` | Sí | Bloqueado por H09 |
| **H22** · Editar y borrar aplican reglas de autoría distintas. | `routes:351-355` frente a `routes:379` (ejecutado) | Con el correo en minúsculas se puede borrar pero no editar, y la clave de moderación no permite editar. Lo notan autor y moderación. | 2: `routes:351-355`, `routes:379` | Sí | Bloqueado por H13 |
| **H23** · El cuerpo no tiene longitud máxima propia. | `routes:319,384`; migración `:17` (ejecutado: 900 000 caracteres, 201) | Un comentario gigante se guarda y se serviría entero al aprobarlo. Nadie todavía. | 2: `routes:319`, `routes:384` | Sí | Ninguno |
| **H24** · Un correo se da por válido si contiene `@`. | `routes:316` (ejecutado: `"@"` responde 201) | Entran correos inservibles como identidad. Nadie todavía. | 1: `routes:316` | Sí el código; lo ya guardado se queda | Ninguno |
| **H25** · La web escribe «1 comentarios». | `Comentarios:54`; `DetallePost.jsx:71`; `ListaPosts.jsx:57`; `PostsRelacionados.jsx:32` | Error de concordancia visible. Lo notan los lectores. | 4: esas líneas | Sí | Ninguno |
| **N5** | | | | | |
| **H26** · La web no permite editar ni borrar un comentario. | `Comentarios:28-48,56-74` (la única escritura es el `POST`) | Quien comenta no puede corregir ni retirar lo suyo desde el blog. | 1: `Comentarios` | Sí | Bloqueado por H13 |
| **H27** · La web no permite responder a un comentario, aunque la API y la lista lo admiten. | `Comentarios:33` (no envía `padre_id`) | Los hilos solo se crean fuera de la web. Nadie todavía. | 1: `Comentarios` | Sí | Bloqueado por H06 |

## Propuestas sin medir

| Propuesta | Qué habría que medir antes |
|---|---|
| Índice sobre `comentarios.post_id` (y `estado`), hoy sin índices | Número real de filas, y plan y tiempo de las consultas de `routes:75-76,153,223` |
| Endpoint propio de comentarios, para no pedir el post entero dos veces (`Comentarios:19`, `DetallePost.jsx:34`) | Peso y latencia de la segunda petición |
| Contar los comentarios de los relacionados en una sola consulta (`routes:222-225`) | Tiempo de la ruta; hoy `MAX_RELACIONADOS` es 2 |
| Paginar los comentarios del detalle | Máximo de comentarios por post en producción |
| Captcha o campo trampa además del límite de frecuencia | Volumen de spam recibido (la semilla trae un ejemplo, no un volumen) |
| Claves estables en vez del índice (`Comentarios:57,66`) | Si llega a reordenarse o borrarse la lista en pantalla; hoy no ocurre |

## No comprobado

- **La web no se ha abierto en un navegador.** H12, H19, H20, H21, H25, H26 y H27 salen de leer el código.
- **Respuesta equivocada con altas simultáneas.** `routes:329-330` devuelve «la última fila» y no la insertada, lo que en teoría puede entregar a alguien el comentario y el correo de otra persona. Con 30 altas en paralelo en un solo proceso no se reprodujo (0 de 30). No se ha probado con varios procesos.
- **Moderación fuera de este repositorio.** La semilla menciona un «panel viejo de moderación» (`blog_seeder.ts:509`). Si existe, H10 cambia de gravedad.
- **Producción.** No se conocen sus datos, su volumen ni su despliegue. El `.env` está bloqueado por permisos y no se ha leído: los sondeos usaron variables de prueba.
- **Claves foráneas en SQLite.** No se ha comprobado que la conexión las haga cumplir; H15 debe verificarlo.

## Comprobado y sin hallazgo

- Las consultas de comentarios usan parámetros (`routes:153,223,325,340,359,367,388`).
- La web pinta nombre y cuerpo como texto, no como HTML (`Comentarios:59-70`).

## Parte B

1. El agente devolvió 27 hallazgos; comprobé 3 abriendo el archivo (H01, H03 y H13).
2. No supe priorizar H13: es de los más graves, pero depende de otros hallazgos que van antes.
3. No pude verificar si existe el «panel viejo de moderación» que menciona la semilla: si existe, H10 cambia de gravedad, y desde este repositorio no se puede confirmar ni descartar.
