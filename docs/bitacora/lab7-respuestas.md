# Laboratorio 7 · Respuestas · E032

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?
2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
3. Comprueba la ley de Little (N = X · R) con tus tres medidas.

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

## Parte G · Incidente 1 · INC-606
- **Síntoma (con números):** ticket de que la búsqueda por código postal iba lenta y nadie había desplegado nada. La consulta 53mx77snb43uw hacía 5290 lecturas por ejecución y tardaba 29,9 ms, y después del arreglo hace 95.
- **Playbook y pasos seguidos (herramientas y vistas):** PB-2 (una consulta va lenta). Primero t6 top 5 gets t6_cp, luego t6 plan 53mx77snb43uw, luego t6 indices PEDIDO.
- **Causa raíz:** en t6 indices PEDIDO (vista del STATUS de los índices), IX_T6_PED_CP salía UNUSABLE. El índice existía pero no se podía usar.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** ALTER INDEX T6.IX_T6_PED_CP REBUILD ONLINE; (ponlo así, exacto). Lo elegiste porque es lo que dice RB-3 para un índice UNUSABLE, es el cambio mínimo y con ONLINE no bloquea la tabla.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261201T163718Z_INC-606_verificar.txt, todo en OK.
- **Prevención (qué evitaría que se repita):** Después de cualquier mantenimiento sobre la tabla (como un MOVE) hay que reconstruir los índices o hacerlo con la opción de actualizar los índices, y comprobar con t6 indices PEDIDO que ninguno queda en UNUSABLE. Además, programar una comprobación diaria que lance SELECT index_name, status FROM dba_indexes WHERE status = 'UNUSABLE'; y avise si sale alguna fila. Así no dependemos de que un usuario note la lentitud, porque Oracle no da error cuando un índice está UNUSABLE, solo hace que la consulta vaya más lenta (en mi caso, con el índice roto, 5290 lecturas por búsqueda frente a las 95 de después del arreglo).

## Parte G · Incidente 2 · INC-610
- **Síntoma (con números):** varias pantallas de la web iban lentas a la vez desde la mañana (búsqueda por código postal, panel de pendientes...). La búsqueda 53mx77snb43uw pasó de 95 lecturas por ejecución (0,4 ms) a 5678 (31 ms), y su plan cambió de 2982358210 a 2571571058, con TABLE ACCESS FULL sobre PEDIDO en lugar de usar IX_T6_PED_CP. Tras el arreglo, la V2 vuelve a usar el índice.
- **Playbook y pasos seguidos (herramientas y vistas):** PB-3 (el plan cambió). t6 salud salió verde (AAS 0 con CPU_COUNT 2, no era falta de CPU). t6 plan 53mx77snb43uw mostró dos plan_hash distintos para el mismo SQL_ID. Como cambiaron varias consultas a la vez, busqué una causa común mirando los parámetros de la PDB en V$SYSTEM_PARAMETER (valor actual) y V$SPPARAMETER (si está guardado en el SPFILE).
- **Causa raíz:** en FREEPDB1, optimizer_index_cost_adj valía 5400 (por defecto 100) y estaba guardado en el SPFILE de la PDB (ISSPECIFIED = TRUE). Con ese valor el optimizador ve los índices muy caros y deja de usarlos.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=BOTH; en FREEPDB1. Usé RESET y no poner 100 a mano porque quita el valor guardado en el SPFILE de la PDB, no solo el de mi sesión, y así vuelve de verdad al valor por defecto.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261201T165406Z_INC-610_verificar.txt, con los cuatro en OK.
- **Prevención (qué evitaría que se repita):** limitar quién puede hacer ALTER SYSTEM en la PDB y exigir que cualquier cambio de parámetros se pruebe y mida antes (como en RB-1: medir antes y después con la misma carga). Además, comprobar de forma periódica V$SPPARAMETER (ISSPECIFIED = TRUE) en los optimizer_* de la PDB contra una lista de valores esperados, para detectar cambios no autorizados.

## Parte G · Incidente 3 · INC-612
- **Síntoma (con números):** la pantalla «¿Olvidaste tu contraseña?» tardaba casi un segundo con pocos usuarios y subía la CPU. La búsqueda por correo (daghkj7nzq47f) hacía 1426 lecturas por ejecución con TABLE ACCESS FULL sobre CLIENTE. Tras el arreglo hace 4 lecturas y usa índice.
- **Playbook y pasos seguidos (herramientas y vistas):** PB-5 (análisis y CPU) y RB-3 (índices con red). t6 top 5 cpu no mostró la búsqueda (solo consultas internas), así que la localicé con t6 top 5 gets t6_inc612. t6 plan daghkj7nzq47f mostró TABLE ACCESS FULL con el filtro UPPER("EMAIL")=... y una estimación de 1000 filas frente a 1 real. t6 indices CLIENTE mostró que solo quedaban IX_T6_CLI_CIUDAD, IX_T6_CLI_EMAIL y la PK, sin ningún índice basado en función.
- **Causa raíz:** un compañero borró «los índices sin uso» y se llevó el índice basado en función sobre UPPER(EMAIL). IX_T6_CLI_EMAIL seguía ahí, pero no sirve porque la consulta aplica UPPER() a la columna.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** CREATE INDEX t6.ix_t6_cli_email_up ON t6.cliente (UPPER(email)) TABLESPACE tbs_t6; y después EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CLIENTE', method_opt => 'FOR ALL HIDDEN COLUMNS SIZE 1', no_invalidate => FALSE). Recreé el índice sobre la expresión exacta que usa la web y recogí estadísticas de la columna oculta para que el optimizador estime bien las filas.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261201T170052Z_INC-612_verificar.txt, con los cuatro en OK.
- **Prevención (qué evitaría que se repita):** no hacer DROP directo de un índice «porque no se usa»: primero INVISIBLE una temporada y, si nadie se queja, DROP. Mirar DBA_INDEX_USAGE durante semanas (no solo unos días) y comprobar antes si es un índice basado en función de una pantalla poco frecuente o si protege una restricción.

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
