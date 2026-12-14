# Laboratorio 8 · Respuestas · E020

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

Bloqueaba la sesión 69 (serial 44665), la pantalla de Ana, en INACTIVE desde hacía 14 s (LAST_CALL_ET) y con su UPDATE de -10 sin confirmar sobre la cuenta 1.
Esperaban 3 sesiones (transferencia-1, 2 y 3, SID 227, 70 y 228) en enq: TX - row lock contention, todas pidiendo el TX en X(6).
La aplicación con WAIT 5 recibió ORA-00054 + ORA-40097 a los 5 s.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171145Z_C01_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261214T171145Z_C01_entender.txt

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

El aislamiento no cambia nada porque es un bloqueo de escritura sobre la misma fila y eso pasa en cualquier nivel. Reiniciar tira toda la base y a todos los usuarios para quitar una sola sesión.
Lo correcto es matar solo la sesión abandonada (KILL SESSION '69,44665'). Así la de Ana se deshace y las 3 transferencias terminan: la cuenta queda en 1015.
MAX_IDLE_BLOCKER_TIME termina sola una sesión que está inactiva y bloqueando a otra más de esos minutos. Puse 5.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171149Z_C01_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261214T171149Z_C01_validar.txt

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

```
TX-00080016-00000331-CE1992F3-00000000  102  71  X  36673   106  69  X  40144
TX-00090000-00000328-CE1992F3-00000000  106  69  X  40144   102  71  X  36673
```
La sesión 71 tenía su fila en X y esperaba la de la 69, y la 69 tenía la suya y esperaba la de la 71: cada una espera a la otra, es un ciclo.
Pasó porque L1 hacía 201->202 y L2 202->201, y cada una bloquea primero su cuenta origen.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171157Z_C02_diagnosticar.txt

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

Oracle deshizo solo la sentencia de la víctima (L1 201->202 dio ORA-00060). Luego el procedimiento hizo ROLLBACK de su transacción, por eso el saldo quedó en 1020/980 y la suma siguió siendo 2000: faltaba una transferencia.
Con el orden fijo (FOR UPDATE con ORDER BY id_cuenta) todas bloquean primero la cuenta más baja. La segunda solo espera unos segundos a la primera y nunca se forma el ciclo: 201 = 1010 y 202 = 990.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171156Z_C02_entender.txt y docs/bitacora/lab8/evidencia/casos/20261214T171202Z_C02_validar.txt

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

El DELETE de la cuenta 10003 (sesión 182, bajas) estaba en enq: TX - row lock contention pidiendo S(4) en REQUEST, esperando a la 181 (cafetería).
ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, la tabla hija, aunque la cuenta tenía 0 movimientos y el INSERT era de otra cuenta (la 55).
La causa: FK_MOV_CUENTA (MOVIMIENTO.ID_CUENTA) no tenía índice.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171212Z_C03_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261214T171211Z_C03_entender.txt

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

Antes, el DELETE no terminaba: seguía esperando mientras el INSERT de la cafetería no confirmaba (llevaba 3 s y seguía). Después del índice tardó 00:00:00.00.
Lo creé ONLINE porque MOVIMIENTO tiene 200000 filas y está en uso. Sin ONLINE el CREATE INDEX bloquea los DML de la tabla mientras se construye.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171215Z_C03_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261214T171222Z_C03_validar.txt

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

Esperado 1300 y obtenido 1100, sin ningún error ni espera.
```
I1 lee 1000 | I2 lee 1000 | I3 lee 1000
I1 escribe 1000+100=1100, COMMIT
I2 escribe 1000+100=1100, COMMIT   (pisa a I1)
I3 escribe 1000+100=1100, COMMIT   (pisa a I2)
```
Cada uno escribe un valor absoluto calculado con un saldo viejo, así que se pierden dos ingresos.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171226Z_C04_entender.txt y docs/bitacora/lab8/evidencia/casos/20261214T171226Z_C04_diagnosticar.txt

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

- FOR UPDATE (pesimista): bloqueas la fila al leer y los demás esperan. Es seguro, pero si tardas en la validación los demás se quedan en cola.
- UPDATE atómico (saldo = saldo + x): lo más simple y rápido, la suma la hace la base. Pierdes poder validar con el saldo que leíste antes.
- Optimista con versión: no bloqueas al leer, compruebas en el UPDATE que la versión no cambió y si cambió reintentas. Va bien con poca contención, pero hay que programar los reintentos.
Con el arreglo el saldo quedó en 1300.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171231Z_C04_validar.txt

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

La tenía la sesión 182, MODULE L8-C09 y ACTION cobros, INACTIVE desde hacía 3 s, en modo RX(3) sobre PAGO_PENDIENTE.
DDL_LOCK_TIMEOUT valía 0, así que el ALTER TABLE falló al instante con ORA-00054 (TM).
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171237Z_C09_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261214T171237Z_C09_entender.txt

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

El segundo cobrador cogió los pagos 3, 4, 5 y 6 (se saltó los que ya estaban bloqueados). El ALTER TABLE esperó 5,05 s y terminó cuando acabó el cobro.
NOWAIT falla al momento si la fila está cogida, WAIT n espera hasta n segundos y luego falla, y SKIP LOCKED no espera ni falla: se salta las filas bloqueadas y coge las libres.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171245Z_C09_solucionar.txt

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

Antes: 1000 / 1000 / 0, porque la comisión dio ORA-02290 y el ROLLBACK se llevó también el pago. Después: 900 / 1100 / 0 y 1 comisión pendiente anotada.
ROLLBACK TO deshace solo lo que se hizo después del savepoint y deja lo de antes. La transacción sigue abierta (en mi prueba seguía con el ID 6.2.870) hasta que haces COMMIT o ROLLBACK.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171106Z_C13_entender.txt, docs/bitacora/lab8/evidencia/casos/20261214T171121Z_C13_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261214T171123Z_C13_validar.txt

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

S2 (SID 69) estaba en cola esperando a la transacción de S1 (227), no a la fila, y sigue esperando hasta que esa transacción termina. S3 llegó nueva, encontró la 502 libre y la cogió con NOWAIT al momento.
La tabla estaba en RX(3) por el UPDATE. SHARE (4) choca con RX y por eso dio ORA-00054. ROW SHARE (2) convive con RX.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171121Z_C13_diagnosticar.txt

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

READ COMMITTED: DIFERENCIA = 500. SERIALIZABLE: 0. READ ONLY: 0.
Con READ COMMITTED cada SELECT ve lo confirmado cuando empieza, y la segunda suma ya ve el ingreso de 500. Con SERIALIZABLE y READ ONLY toda la transacción ve la foto del primer SELECT.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171250Z_C14_entender.txt, docs/bitacora/lab8/evidencia/casos/20261214T171254Z_C14_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261214T171257Z_C14_validar.txt

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

Dio ORA-01456: no se puede hacer insert, delete ni update dentro de una transacción READ ONLY.
El precio es que, cuanto más dura, más undo viejo necesita para rehacer la foto. Si ese undo se reutiliza antes de acabar, falla con ORA-01555. Hay que tener UNDO_RETENTION (900 s aquí) y tamaño de undo suficientes.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171254Z_C14_diagnosticar.txt

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

El undo era UNDO_L8 de 10 MB, AUTOEXTENSIBLE = NO, con UNDO_RETENTION 900. El informe falló a los 20,14 s con ORA-01555 tras leer solo 1 fila.
En V$UNDOSTAT: SSOLDERRCNT = 1 (un ORA-01555), MAXQUERYLEN = 0 (la franja aún no había registrado la consulta) y la retención ajustada bajó a 130 s, porque con 10 MB no da para más.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171329Z_C05_entender.txt y docs/bitacora/lab8/evidencia/casos/20261214T171329Z_C05_diagnosticar.txt

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

Lo sufre el lector (el informe) y lo provocan los lotes, que hacen COMMIT y dejan reutilizar el undo que el informe necesitaba.
Con UNDO_RETENTION 1800 y undo que puede crecer, el informe leyó 200000 filas sin error.
RETENTION GUARANTEE no es gratis porque nunca reutiliza el undo sin caducar: si se llena, los que escriben fallan con ORA-30036.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171352Z_C05_validar.txt

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

La carga de 200000 filas necesitaba 44,1 MB de undo, y el undo UNDO_L8 era de 10 MB fijos (8,4 MB UNEXPIRED). Falló a los 0,45 s con ORA-30036 en UNDO_L8.
V$UNDOSTAT lo apunta en NOSPACEERRCNT = 1 (13061 bloques en la franja).
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171355Z_C06_entender.txt, docs/bitacora/lab8/evidencia/casos/20261214T171355Z_C06_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261214T171400Z_C06_validar.txt

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

La carga dejaría de ser todo o nada: si falla a la mitad, una parte queda confirmada y otra no. Además, los que lean a la vez pueden sufrir ORA-01555, como en el C05.
Lo aceptaría si la carga se puede reanudar desde donde se quedó, cada lote tiene sentido solo y nadie necesita ver la carga entera de golpe.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171401Z_C06_observar.txt

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

La cuenta 1 quedó en 1111 porque hizo COMMIT antes del SHUTDOWN ABORT. La cuenta 2 volvió a 1000 porque el 2222 no estaba confirmado.
```
17:14:09 Crash Recovery excluding pdb 2 which was cleanly closed.
17:14:10 Started redo application at
17:14:10 Completed redo application of 40.51MB
17:14:10 Completed crash recovery at
```
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171414Z_C12_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261214T171415Z_C12_validar.txt

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

El roll forward aplica el redo (40,51 MB) y rehace todo, también lo no confirmado. Luego se abre la base y el rollback usa el undo para deshacer lo no confirmado (la cuenta 2).
No hubo que restaurar porque no se perdió ningún fichero: solo cayó la instancia (memoria y procesos). Bastó con STARTUP.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171414Z_C12_solucionar.txt

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

SCN anotado: 10576116. Antes había 20 movimientos, después del DELETE 0, y con AS OF SCN recuperé las 20.
Se puede mientras el undo del DELETE siga en el tablespace: unos 900 s (UNDO_RETENTION) sin garantía. Si se reutiliza antes, da ORA-01555.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171421Z_C15_diagnosticar.txt, docs/bitacora/lab8/evidencia/casos/20261214T171421Z_C15_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261214T171422Z_C15_validar.txt

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

Con FALSE se generaron 124748 bytes de redo y con TRUE solo 280, porque el undo va a TEMP.
Al cambiar a UNDO_L8B, los 10 segmentos de UNDOTBS1 quedaron OFFLINE y los 10 de UNDO_L8B ONLINE. Solo hay un undo activo por PDB.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261214T171421Z_C15_diagnosticar.txt

## Parte D · Incidente 1 · INC-802
- **Síntoma (con números):** el lote nocturno con las cuentas 2040 y 2041 falló con ORA-00060 en una de las dos sesiones, y al repetirlo la 2040 quedaba en 1020 en vez de 1010.
- **Pasos del PB-8 seguidos (herramientas y vistas):** apartado B (ciclo de esperas). Usé `t8 alert 30 ORA-00060` para ver la hora y la traza (FREE_ora_4211.trc), `t8 interbloqueo` para el grafo (sesiones 222 y 208, cada una con un TX en X esperando el de la otra) y DBA_SOURCE para leer U8.TRANSFERIR_LOTE.
- **Causa raíz:** el procedimiento bloquea primero la cuenta origen y luego, 2 s después, la destino. Dos transferencias cruzadas (2040->2041 y 2041->2040) cogen cada una su origen y se esperan entre sí.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `CREATE OR REPLACE PROCEDURE u8.transferir_lote` con un cursor `SELECT id_cuenta FROM u8.cuenta WHERE id_cuenta IN (p_origen, p_destino) ORDER BY id_cuenta FOR UPDATE` al principio, y después los dos UPDATE y el COMMIT. Así todas bloquean en el mismo orden (la cuenta menor primero) y no hay ciclo. Arregla el código sin reintentos a ciegas.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab8/evidencia/incidentes/20261214T171525Z_INC-802_verificar.txt (0 ORA-00060, 0 errores y 2040 = 1010).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** que todo el código que toca varias filas las bloquee en un orden fijo, y revisar el alert log por ORA-00060. El precio es que la segunda transferencia espera unos segundos a la primera.

## Parte D · Incidente 2 · INC-805
- **Síntoma (con números):** la carga masiva (UPDATE de las 200000 filas de MOVIMIENTO en una transacción) fallaba nada más empezar con ORA-30036 y se deshacía entera.
- **Pasos del PB-8 seguidos (herramientas y vistas):** apartado F (el escritor). Con `t8 undo` vi que la PDB usaba UNDO_L8 de 10 MB, AUTOEXTENSIBLE = NO (8,4 MB UNEXPIRED), y V$UNDOSTAT tenía ORA_30036 = 1. UNDOTBS1 tenía 250 MB y podía crecer. En el C06 la misma carga necesitó unos 44 MB de undo.
- **Causa raíz:** alguien cambió el undo de la PDB a un tablespace de 10 MB fijo, mucho más pequeño que el undo que necesita la carga.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SYSTEM SET undo_tablespace = UNDOTBS1;` en FREEPDB1, para volver al undo de 250 MB AUTOEXTENSIBLE. No partí la carga en lotes con COMMIT para no perder la atomicidad ni provocar ORA-01555 a los lectores.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab8/evidencia/incidentes/20261214T171528Z_INC-805_verificar.txt (la carga cabe en el undo y el undo puede crecer).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** dimensionar el undo para la transacción más grande con margen, dejarlo AUTOEXTENSIBLE con un MAXSIZE y vigilar NOSPACEERRCNT en V$UNDOSTAT. El precio es más espacio en disco para el undo.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

El C04, la actualización perdida: es muy fácil programar «leo el saldo, sumo y escribo» sin pensar que dos usuarios lo hacen a la vez, y no da ningún error. Ahora haría la suma en la base (saldo = saldo + x) o bloquearía la fila con FOR UPDATE al leer.
El C01 también: alguien deja una pantalla abierta sin confirmar y bloquea a todos.

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

No hice los casos sin ★.
