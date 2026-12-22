# Laboratorio 8 · Respuestas · E032

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?
En el diagnóstico, la que bloqueaba era la sesión 218 (pantalla-ana), INACTIVE desde hacía 46 s, con el TX en X(6) y BLOCK = 1. Esperaban 3 sesiones (53, 210 y 211) en enq: TX - row lock contention, todas por la cuenta 1. (casos/20261203T164518Z_C01_diagnosticar.txt)
2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?
El bloqueo dura hasta que Ana haga COMMIT o ROLLBACK, da igual el aislamiento. Reiniciar tira a todo el mundo; basta con matar la 218 (KILL '218,15882'), que solo deshace su −10. Las transferencias terminan y el saldo queda en 1015. MAX_IDLE_BLOCKER_TIME corta solo una sesión inactiva que bloquea a otras más de N minutos; puse 5. (casos/20261203T164545Z_C01_validar.txt)

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
TX-00030016-000007CB-CE1992F3-00000000  93  211  X  62723  95  209  X  59103
TX-000A0017-0000065C-CE1992F3-00000000  95  209  X  59103  93  211  X  62723
La 211 tiene un TX y la 209 lo espera; la 209 tiene el otro y la 211 lo espera. Cada una tiene la cuenta que necesita la otra, así que ninguna avanza. (casos/20261203T164638Z_C02_diagnosticar.txt)
2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?
Solo la sentencia de L1 (ORA-00060); luego su manejador hizo ROLLBACK de la transferencia. L2 terminó: 1020 / 980. Con ORDER BY id_cuenta FOR UPDATE las dos piden primero la 201, la segunda espera a la primera y no hay ciclo: 0 errores y 1010 / 990. (casos/20261203T164710Z_C02_validar.txt)

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
enq: TX - row lock contention, pidiendo S(4) sobre el TX de la cafetería (sesión 209). ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, aunque el DELETE no toca ninguna fila de esa tabla. La FK FK_MOV_CUENTA no tenía índice. (casos/20261203T164913Z_C03_diagnosticar.txt)
2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?
Antes llevaba 7 s esperando y no acababa; después, 0,00 s con el INSERT aún abierto. El índice tardó 0,53 s. ONLINE para no bloquear los INSERT de MOVIMIENTO mientras se crea. (casos/20261203T164930Z_C03_validar.txt)

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
Esperado 1300, obtenido 1100.
I1 lee 1000 / I2 lee 1000 / I3 lee 1000 / I1 escribe 1100 / I2 escribe 1100 / I3 escribe 1100.
Los tres leen antes de que nadie escriba, así que cada uno pisa al anterior. Sin esperas ni errores. (casos/20261203T165119Z_C04_entender.txt)
2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.
FOR UPDATE: siempre correcto, pero se esperan entre ellos (los tres ingresos tardaron 4 s). saldo = saldo + x: rápido, pero solo vale si no tienes que decidir con el saldo leído. Versión: no bloquea, pero si alguien cambió la fila hay que reintentar. (casos/20261203T165139Z_C04_validar.txt)

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
La sesión 210, L8-C09 / cobros, INACTIVE, con PAGO_PENDIENTE en RX(3). DDL_LOCK_TIMEOUT valía 0, por eso el ALTER TABLE falló al momento. (casos/20261203T165732Z_C09_diagnosticar.txt)
2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?
Cogió los pagos 3, 4, 5 y 6. El ALTER TABLE esperó 5,07 s y la columna quedó en VARCHAR2(12). NOWAIT falla enseguida, WAIT n espera n segundos y luego falla, y SKIP LOCKED se salta las filas ocupadas y devuelve las libres. (casos/20261203T165746Z_C09_solucionar.txt)

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
Antes: 1000 / 1000 / 0 (falló la comisión y el ROLLBACK se llevó el pago). Después: 900 / 1100 / 0 y una comisión pendiente. ROLLBACK TO quita solo lo de después del savepoint (la comisión) y deja el pago. La transacción sigue abierta porque solo COMMIT o ROLLBACK la cierran. (casos/20261203T164311Z_C13_validar.txt)
2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?
S2 (218) estaba esperando a que terminara la transacción de S1 (210), no a la fila, así que siguió esperando. S3 llegó nueva y cogió la 502 al momento. CUENTA estaba en RX(3): SHARE choca con RX y da ORA-00054; ROW SHARE es compatible. (casos/20261203T164220Z_C13_diagnosticar.txt)

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
500 con READ COMMITTED, 0 con SERIALIZABLE y 0 con READ ONLY. En READ COMMITTED la segunda suma empieza después del ingreso y lo ve. Con los otros dos, toda la transacción ve los datos del principio, gracias al undo. (casos/20261203T165824Z_C14_diagnosticar.txt)
2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?
ORA-01456: no se puede hacer UPDATE en una transacción READ ONLY. No bloquea a nadie (el ingreso entró y la cuenta 1 quedó en 1500), pero si dura mucho necesita undo antiguo, y si ya se ha reutilizado falla con ORA-01555. (casos/20261203T165833Z_C14_validar.txt)


## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
UNDO_L8 de 10 MB, AUTOEXTENSIBLE NO, UNDO_RETENTION 900. El informe falló a los 20,23 s tras leer 1 fila (ORA-01555, segmento _SYSSMU12_2967849781$), mientras los lotes acababan en 1,02 s. En V$UNDOSTAT, la franja 17:01-17:09 tiene SSOLDERRCNT = 1 (un ORA-01555), MAXQUERYLEN = 0 y 6169 bloques de undo. Todo el undo estaba UNEXPIRED (9 MB). (casos/20261203T170934Z_C05_diagnosticar.txt)
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?
Lo sufre el lector (el informe) y lo provocan los escritores (los lotes): cada COMMIT libera su undo y, con 10 MB fijos, se sobrescribe enseguida. El informe ya no puede reconstruir su foto. Con 200 MB autoextensibles y 1800 s, el informe leyó 200000 filas. GUARANTEE no deja reutilizar el undo UNEXPIRED, así que, si se llena, los que escriben fallan con ORA-30036. (casos/20261203T171030Z_C05_validar.txt)

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
La carga de 200000 filas necesitaba 5651 bloques (44,1 MB) de undo. Cuando falló, UNDO_L8 tenía 10 MB fijos (AUT = NO): 8,4 MB UNEXPIRED y 0,6 MB EXPIRED. Dio ORA-30036 a los 0,62 s y V$UNDOSTAT marcó NOSPACEERRCNT = 1. Con 200 MB autoextensibles la carga entró entera. (casos/20261203T171238Z_C06_diagnosticar.txt y casos/20261203T171249Z_C06_validar.txt)
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?
Se pierde: si falla a mitad, unas filas quedan cambiadas y otras no, y un ROLLBACK ya no lo arregla. Además, el problema pasa a los lectores (ORA-01555, como en C05). Solo lo aceptaría si la carga se puede relanzar sin duplicar nada (sabiendo qué filas ya están hechas) y no coincide con informes largos.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
Cuenta 1 = 1111 (confirmada antes del SHUTDOWN ABORT) y cuenta 2 = 1000 (el 2222 no estaba confirmado y se deshizo). Lo confirmado está en el redo en disco desde el COMMIT.
Crash Recovery excluding pdb 2 which was cleanly closed.
Started redo application at
Completed redo application of 54.73MB
Completed crash recovery at
(casos/20261203T171318Z_C12_solucionar.txt y casos/20261203T171320Z_C12_validar.txt)
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?
El roll forward aplica todo el redo en línea (54,73 MB), también el 2222 sin confirmar. Después se abre la base y el rollback usa el undo para deshacer lo no confirmado. No hubo que restaurar porque no se perdió ningún fichero, solo murió la instancia: bastó con STARTUP. MTTR estimado: 3 s. (casos/20261203T171325Z_C12_observar.txt)

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
SCN 8917908. Antes había 20 movimientos, después del DELETE 0, y con AS OF SCN recuperé los 20. Se pueden recuperar mientras el undo del DELETE siga ahí: UNDO_RETENTION = 900, unos 15 min, y sin garantía porque UNDOTBS1 está en NOGUARANTEE. Después, ORA-01555. (casos/20261210T164626Z_C15_diagnosticar.txt y casos/20261210T164630Z_C15_solucionar.txt)
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?
20000 filas: 125096 bytes de redo con FALSE y 280 con TRUE, porque el undo de la tabla temporal va a TEMP y casi no genera redo. Al cambiar a UNDO_L8B, UNDOTBS1 quedó con 10 segmentos OFFLINE y UNDO_L8B con 10 ONLINE. No salió PENDING OFFLINE porque no había transacciones abiertas en el antiguo. (casos/20261210T164626Z_C15_diagnosticar.txt)

## Parte D · Incidente 1 · INC-807
- **Síntoma (con números):** el script /tmp/t8/mantenimiento_807.sql falla al momento con ORA-00054 (lock TM, objeto 79238 = PAGO_PENDIENTE). El primer verificar: ESTADO en 10 (se esperaba 14) y 1 sesión con PAGO_PENDIENTE bloqueada.
- **Pasos del PB-8 seguidos (herramientas y vistas):** apartado C (ORA-00054). Ejecuté el script como U8 para ver el error completo, y luego t8 locks PAGO_PENDIENTE, t8 transacciones y t8 parametros.
- **Causa raíz:** la sesión 45 (SERIAL# 30037, módulo INC-807, el cobro) tenía PAGO_PENDIENTE en RX(3) y un TX X(6) sin confirmar (1 registro de undo), INACTIVE desde las 16:49:29. Con ddl_lock_timeout = 0, el ALTER TABLE no espera y falla.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `t8 matar 45` y, como U8, `ALTER SESSION SET ddl_lock_timeout = 30;` + `@/tmp/t8/mantenimiento_807.sql` → Table altered. La corté porque llevaba minutos inactiva sin trabajar: solo se deshace ese cobro pendiente. Los 30 s son para que el DDL espere a transacciones cortas en vez de fallar.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab8/evidencia/incidentes/20261210T170157Z_INC-807_verificar.txt (ESTADO 14, 0 sesiones bloqueando).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** poner `ALTER SESSION SET ddl_lock_timeout = 30;` dentro del script y MAX_IDLE_BLOCKER_TIME (estaba en 0) para cortar sesiones inactivas que bloquean. Precio: el script puede tardar hasta 30 s, y quien deje una transacción abierta y se vaya la pierde.

## Parte D · Incidente 2 · INC-804
- **Síntoma (con números):** el informe de cierre falla a los 20,6 s tras 1 fila con ORA-01555 (segmento _SYSSMU11_3229452084$) mientras corren los lotes. UNDO_RETENTION = 300 s, cuando los informes duran hasta 32 min (1920 s), y el undo no puede crecer (AUTOEXTENSIBLE 0). (incidentes/20261210T170835Z_INC-804_verificar.txt)
- **Pasos del PB-8 seguidos (herramientas y vistas):** apartado E (ORA-01555). t8 undo y t8 parametros (tablespace, tamaño, AUTOEXTENSIBLE, retención y V$UNDOSTAT), y la consulta del fichero de UNDO_L8 en DBA_DATA_FILES.
- **Causa raíz:** la «optimización» dejó el undo de la PDB en UNDO_L8, pequeño y fijo, con la retención en 5 min. Los lotes confirman, su undo se reutiliza y el informe ya no puede reconstruir su foto.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** como sysdba en FREEPDB1, sobre el fichero de UNDO_L8 que da DBA_DATA_FILES: `ALTER DATABASE DATAFILE ... RESIZE 200M;` y `ALTER DATABASE DATAFILE ... AUTOEXTEND ON NEXT 50M MAXSIZE 2G;`, y después `ALTER SYSTEM SET undo_retention = 1920;`. 1920 s = 32 min × 60. Hace falta también el espacio, porque con un fichero fijo la retención es solo un objetivo.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab8/evidencia/incidentes/20261210T171620Z_INC-804_verificar.txt (INFORME OK con 200000 filas en 20,9 s, retención 1920, AUTOEXTENSIBLE 1).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** ajustar la retención al informe más largo con margen y vigilar V$UNDOSTAT (SSOLDERRCNT, MAXQUERYLEN). No cambiar el undo sin mirar cuánto duran los informes. Precio: hasta 2 GB de disco para undo. No pongo GUARANTEE para no dar ORA-30036 a los lotes.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
El C04, la actualización perdida. En mis prácticas de apps es normal leer un valor, cambiarlo en el código y guardarlo, que es justo lo que hacían los tres ingresos que se pisaban (1100 en vez de 1300). Ahora lo haría con un UPDATE atómico (saldo = saldo + x) o, si tengo que decidir con el valor leído, con SELECT ... FOR UPDATE.
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
No he hecho ninguno de los casos sin ★.
