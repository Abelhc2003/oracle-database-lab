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
Con 1 sesión: 6,2 llamadas/s y p95 de 165 ms. Con 2 sesiones: 11,5 llamadas/s y p95 de 296 ms. Con 8 sesiones: 11,1 llamadas/s y p95 de 1153 ms. Recomiendo 2 sesiones, igual que CPU_COUNT (2): con 8 no atiendo más llamadas y la latencia se multiplica por 4. (Evidencia: casos/20261126T165350Z_C01_entender.txt y 20261126T165548Z_C01_validar.txt)
2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
Con 8 sesiones domina resmgr:cpu quantum (244 de 327 muestras, 74,6 %), y el AAS sube a 8 con solo 2 CPU. En Oracle Free es el gestor de recursos limitando a 2 CPU: el trabajo no va más rápido, hace cola. (Evidencia: casos/20261126T165405Z_C01_diagnosticar.txt)
3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
N = X · R: con 1 sesión 6,2 × 0,159 s = 0,99 ≈ 1; con 2 sesiones 11,5 × 0,172 s = 1,98 ≈ 2; con 8 sesiones 11,1 × 0,715 s = 7,9 ≈ 8. Las tres salen casi exactas. (Evidencia: casos/20261126T165553Z_C01_observar.txt)

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
Con literales: 5033 hard parses y 3100 ms (0,62 ms por ficha), el 92 % del tiempo analizando. Con variables de enlace: 28 hard parses y 170 ms (0,034 ms por ficha). Con CURSOR_SHARING = FORCE: 28 hard parses y 240 ms (0,048 ms por ficha). (Evidencia: casos/20261126T165842Z_C03_observar.txt)
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
FORCE es un puente porque cambia todos los literales de la sesión, también los que dan selectividad al optimizador, y oculta el defecto: la aplicación sigue sin usar variables. En V$SQL se ve por la FORCE_MATCHING_SIGNATURE: una misma firma con 5000 SQL_ID distintos ejecutados una sola vez. (Evidencia: casos/20261126T165823Z_C03_diagnosticar.txt)

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
Antes (informe heredado): 5456 bloques escritos en TEMP (42,6 MB), pasada ONE PASS y 2220 ms. Después (PGA automática): 0 bloques en TEMP y 770 ms el informe completo, y 100 ms el TOP 100. El disparador T6.C04_LEGADO se ejecutaba al iniciar sesión la cuenta de informes y forzaba workarea_size_policy = MANUAL y sort_area_size = 1 MB, así que ordenaba con 1 MB aunque la PGA sobrara. Lo arreglé con DROP TRIGGER. (Evidencia: casos/20261126T170658Z_C04_diagnosticar.txt y 20261126T170706Z_C04_solucionar.txt)
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
El TOP 100 solo necesita guardar 100 filas (KB, SORT ORDER BY STOPKEY) y se resuelve OPTIMAL en memoria. El informe completo ordena un millón de filas y necesitaba unos 48 MB. Reducir antes de ordenar vale más que ordenar mejor. (Evidencia: casos/20261126T170715Z_C04_observar.txt)

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
El predicado es filter(TO_NUMBER("CODIGO_POSTAL")=:B1) en el plan real (DISPLAY_CURSOR). Sale porque la V1 pasa la variable como NUMBER (30038) contra una columna VARCHAR2: Oracle convierte la columna, no el valor, fila a fila, y el índice IX_T6_PED_CP no sirve. El resultado es TABLE ACCESS FULL. (Evidencia: casos/20261201T155723Z_C07_diagnosticar.txt)
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
V1: 5227 lecturas por búsqueda y p95 de 79,8 ms. V2: 96 lecturas y p95 de 0,4 ms. EXPLAIN PLAN no lo vio porque no ejecuta ni mira el tipo de la variable (la trata como texto), así que predijo INDEX RANGE SCAN cuando en realidad hacía FULL. (Evidencia: casos/20261201T155804Z_C07_validar.txt)

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
Antes: el optimizador estimaba 3 clientes y eran 56, y arriba, en el NESTED LOOPS de la línea 1, estimaba 28 filas frente a 599 reales. Después del grupo de columnas (CIUDAD, COMUNIDAD): estima 50 clientes y son 56, y el NESTED LOOPS de la línea 1 estima 496 frente a 599. Se separan por primera vez en la línea 3, TABLE ACCESS BY INDEX ROWID BATCHED sobre CLIENTE (el filtro de ciudad y comunidad). (Evidencia: casos/20261201T160007Z_C08_diagnosticar.txt y 20261201T160011Z_C08_solucionar.txt)
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
Multiplicaba las dos selectividades como si fueran independientes (100 000 × 1/2000 × 1/17 ≈ 3). Pero cada ciudad está en una sola comunidad (máximo 1), así que COMUNIDAD no filtra nada más: la correlación hace que el optimizador subestime. (Evidencia: casos/20261201T160002Z_C08_entender.txt)

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
Las estadísticas decían 100 filas en CARRITO y había 200 100 (error de 2000 veces, STALE = YES). Antes: NESTED LOOPS y 211 376 lecturas lógicas. Después de recoger estadísticas: HASH JOIN y 5923 lecturas (STALE = NO). (Evidencia: casos/20261201T160135Z_C12_diagnosticar.txt y 20261201T160155Z_C12_validar.txt)
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
La tarea automática recoge en la ventana de mantenimiento (TUESDAY_WINDOW a las 22:00, 4 h), de noche, y la carga llega antes, así que el informe de primera hora usaría estadísticas viejas. Debe recoger el proceso que carga, al terminar la carga, con GATHER_TABLE_STATS en el propio job (runbook RB-2). (Evidencia: casos/20261201T160159Z_C12_observar.txt)

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
(1) PUBLISH = FALSE con SET_TABLE_PREFS y recoger como pendientes: lo compruebo con DBA_TAB_STATISTICS (publicadas, 16:02:42) frente a DBA_TAB_PENDING_STATS (pendientes, 16:02:57). (2) Probar en mi sesión con optimizer_use_pending_statistics = TRUE y EXPLAIN PLAN: la estimación pasó a 185 277, igual que las reales. (3) Publicar con PUBLISH_PENDING_STATS y volver PUBLISH a TRUE. (4) Restaurar con RESTORE_TABLE_STATS a un instante de DBA_TAB_STATS_HISTORY (retención de 31 días): ESTADO volvió a HISTOGRAM = NONE en DBA_TAB_COL_STATISTICS. (5) Bloquear con LOCK_TABLE_STATS: STATTYPE_LOCKED = ALL. (Evidencia: casos/20261201T160302Z_C13_solucionar.txt y 20261201T160314Z_C13_observar.txt)
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
Al recoger sobre estadísticas bloqueadas salió ORA-20005: object statistics are locked (stattype = ALL). Si de verdad hace falta, se recoge con force => TRUE (decisión consciente) o se desbloquea antes con UNLOCK_TABLE_STATS, que es lo que hice. (Evidencia: casos/20261201T160314Z_C13_observar.txt)

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
Antes: 5267 lecturas lógicas y 18,8 ms por apertura del panel. Después: 118 lecturas y 0,37 ms. Creé IX_T6_C14_PEND (ESTADO, CANAL, FECHA_PEDIDO) INVISIBLE ONLINE y lo probé solo en mi sesión con ALTER SESSION SET optimizer_use_invisible_indexes = TRUE: INDEX RANGE SCAN y 116 buffers. Como convenció, lo publiqué con ALTER INDEX ... VISIBLE. (Evidencia: casos/20261201T160434Z_C14_solucionar.txt y 20261201T160437Z_C14_validar.txt)
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
Redo de cambiar el canal de 20 000 pedidos: 9008 KB sin mantener el índice, 10 403 KB con el índice INVISIBLE y 10 403 KB con el índice VISIBLE. Demuestra que invisible cuesta lo mismo que visible al escribir (cada DML lo mantiene, un 15 % más de redo): invisible protege del cambio de plan, no del coste de escritura. (Evidencia: casos/20261201T160443Z_C14_observar.txt)

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
SLI: llamadas por segundo y latencia p95 de la web. SLO: p95 menor de 20 ms. V1: p95 de 770,4 ms (INCUMPLE) y 2590 llamadas. V2: p95 de 0,7 ms y 33 337 búsquedas con la misma carga. Instantáneas AWR 236 → 237 (V1_INI y V1_FIN) para el intervalo de V1. (Evidencia: casos/20261201T161916Z_C17_entender.txt y 20261201T162143Z_C17_validar.txt)
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
ASH señaló el SQL 0dbx7196jdajy de la web, en ON CPU (384 muestras) y resmgr:cpu quantum (184). AWR: ese SQL con 2510 ejecuciones, 410,6 s y 5209 lecturas por ejecución. ADDM: Top SQL (98,18 %) y Resource Manager CPU Throttling (50 %), y recomendaba el SQL Tuning Advisor. No podían decirme POR QUÉ: eso lo dio el plan real (filter(TO_NUMBER("CODIGO_POSTAL")=:B1)). El ÚNICO cambio fue desplegar la V2, que llama a buscar_cp_v2(TO_CHAR(:cp)) con VARCHAR2: pasó a 95 lecturas por ejecución. (Evidencia: casos/20261201T161932Z_C17_diagnosticar.txt y 20261201T162202Z_C17_observar.txt)

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
Lunes: plan 1767728868, 195 lecturas por ejecución y 4,6 ms (con histograma en ESTADO). Martes: plan 2571571058, 5227 lecturas y 17,9 ms (sin histograma). Con la línea base: plan 1767728868, 192 lecturas y 7,4 ms. (Evidencia: casos/20261201T162239Z_C18_provocar.txt y 20261201T163035Z_C18_solucionar.txt)
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
La evolución ejecutó los dos planes: el nuevo (SQL_PLAN_0a27u7nan424b95a18d93) falló el criterio de beneficio porque era 0,14 veces tan bueno (peor) que el de la línea base, y no se aceptó. Queda pendiente arreglar la causa: la preferencia METHOD_OPT = FOR ALL COLUMNS SIZE 1 de PEDIDO, que borra el histograma de ESTADO en cada recogida nocturna (C13, RB-2). SPM solo da tiempo. (Evidencia: casos/20261201T163045Z_C18_observar.txt)

## Parte G · Incidente 1 · INC-606
- **Síntoma (con números):** ticket de que la búsqueda por código postal iba lenta y nadie había desplegado nada. La consulta 53mx77snb43uw hacía 5290 lecturas por ejecución y tardaba 29,9 ms, y después del arreglo hace 95.
- **Playbook y pasos seguidos (herramientas y vistas):** PB-2 (una consulta va lenta). Con t6 top 5 gets t6_cp localicé la consulta 53mx77snb43uw (5290 lecturas por ejecución). Con t6 indices PEDIDO (vista de STATUS e índices de DBA_INDEXES) vi que IX_T6_PED_CP estaba UNUSABLE.
- **Causa raíz:** en t6 indices PEDIDO (vista del STATUS de los índices), IX_T6_PED_CP salía UNUSABLE. El índice existía pero no se podía usar.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** ALTER INDEX T6.IX_T6_PED_CP REBUILD ONLINE; Lo elegí porque es lo que dice RB-3 para un índice UNUSABLE, es el cambio mínimo y con ONLINE no bloquea la tabla.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261201T163718Z_INC-606_verificar.txt, todo en OK.
- **Prevención (qué evitaría que se repita):** Después de cualquier mantenimiento sobre la tabla (como un MOVE) hay que reconstruir los índices o hacerlo con la opción de actualizar los índices, y comprobar con t6 indices PEDIDO que ninguno queda en UNUSABLE. Además, programar una comprobación diaria que lance SELECT index_name, status FROM dba_indexes WHERE status = 'UNUSABLE'; y avise si sale alguna fila. Así no dependemos de que un usuario note la lentitud, porque Oracle no da error cuando un índice está UNUSABLE, solo hace que la consulta vaya más lenta (en mi caso, con el índice roto, 5290 lecturas por búsqueda frente a las 95 de después del arreglo).

## Parte G · Incidente 2 · INC-610
- **Síntoma (con números):** varias pantallas de la web iban lentas a la vez desde la mañana (búsqueda por código postal, panel de pendientes...). La búsqueda 53mx77snb43uw pasó de 95 lecturas por ejecución (0,4 ms) a 5678 (31 ms), y su plan cambió de 2982358210 a 2571571058, con TABLE ACCESS FULL sobre PEDIDO en lugar de usar IX_T6_PED_CP. Tras el arreglo, la V2 vuelve a usar el índice.
- **Playbook y pasos seguidos (herramientas y vistas):** PB-3 (el plan cambió). t6 salud salió verde (AAS 0 con CPU_COUNT 2, no era falta de CPU). t6 plan 53mx77snb43uw mostró dos plan_hash distintos para el mismo SQL_ID. Como cambiaron varias consultas a la vez, busqué una causa común mirando los parámetros de la PDB en V$SYSTEM_PARAMETER (valor actual) y V$SPPARAMETER (si está guardado en el SPFILE).
- **Causa raíz:** en FREEPDB1, optimizer_index_cost_adj valía 5400 (por defecto 100) y estaba guardado en el SPFILE de la PDB (ISSPECIFIED = TRUE). Con ese valor el optimizador ve los índices muy caros y deja de usarlos.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=BOTH; en FREEPDB1. Usé RESET y no poner 100 a mano porque quita el valor guardado en el SPFILE de la PDB, no solo el de mi sesión, y así vuelve de verdad al valor por defecto.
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
El cambio con más mejora por menos riesgo fue el de C17 (y C07): pasar el código postal como VARCHAR2 en la V2 (buscar_cp_v2(TO_CHAR(:cp))). De 5209 a 95 lecturas por ejecución y de un p95 de 770,4 ms a 0,7 ms, con un solo cambio en la aplicación, sin tocar parámetros ni estadísticas de la base y con marcha atrás inmediata (volver a la V1). En C01 también fue barato (pasar de 8 a 2 sesiones bajó el p95 de 1153 a 296 ms sin tocar nada del SQL), pero la mejora fue menor.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
No he hecho ningún caso sin ★ .
