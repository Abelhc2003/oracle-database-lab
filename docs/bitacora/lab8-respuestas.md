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
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

## Parte D · Incidente 1 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte D · Incidente 2 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
