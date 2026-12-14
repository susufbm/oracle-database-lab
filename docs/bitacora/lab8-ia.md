He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E020

## Entrada 1
- **Herramienta:** Claude (Claude Code)
- **Prompt (literal, copiado tal cual):**
```text
lo haces tu por eso ya que no cuenta pero con mis palabras para que siga un orden y sin rastro de AI
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
cp "/mnt/c/Users/yisus/Downloads/P2_Lab8_v1.0_Estudiante.zip" ~/
cd ~ && unzip -o -q P2_Lab8_v1.0_Estudiante.zip -d ~/lab8-entrega
cd ~/oracle-database-lab && git switch main && git pull
cp -r ~/lab8-entrega/repo-kit/. .
bash scripts/t8/instalar.sh
caso8 --preparar && caso8 --lista
gh issue create --title "Lab 8 · Concurrencia y undo" ...
git switch -c conc/16-concurrencia
cp docs/plantillas/IA.md docs/bitacora/lab8-ia.md
cp docs/plantillas/lab8-respuestas.md docs/bitacora/lab8-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte A (A.1 a A.4)
- **Propósito (para qué lo necesitaba):** Como el lab ya no contaba porque había pasado la fecha, lo usé para que me montara el punto de partida y no perder el hilo para el siguiente laboratorio.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Copia el zip a Ubuntu y pone el kit t8 en mi repo. instalar.sh comprueba Docker, el contenedor, la base y mi código E020 y crea los alias caso8, t8 e incidente8. caso8 --preparar crea el banco U8 (10000 cuentas y 200000 movimientos). Después se abre el issue #16, la rama y se copian las plantillas.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/20261214T171041Z_00_preparar.txt

## Entrada 2
- **Herramienta:** Claude (Claude Code)
- **Prompt (literal, copiado tal cual):**
```text
lo haces tu por eso ya que no cuenta pero con mis palabras para que siga un orden y sin rastro de AI
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
for c in C13 C01 C02 C03 C04 C09 C14 C05 C06 C12 C15; do caso8 $c; done
```
- **Dónde lo usé (parte, script o pregunta):** Partes B y C (los 11 casos ★)
- **Propósito (para qué lo necesitaba):** Para pasar las seis fases de cada caso seguidas y tener toda la evidencia.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Para cada caso ejecuta provocar, entender, diagnosticar, solucionar, validar y observar del kit, una detrás de otra. Cada fase guarda su salida con mi cabecera en docs/bitacora/lab8/evidencia/casos. Todos los validar salieron en OK.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/ (por ejemplo 20261214T171123Z_C13_validar.txt y 20261214T171422Z_C15_validar.txt)

## Entrada 3
- **Herramienta:** Claude (Claude Code)
- **Prompt (literal, copiado tal cual):**
```text
lo haces tu por eso ya que no cuenta pero con mis palabras para que siga un orden y sin rastro de AI
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
CREATE OR REPLACE PROCEDURE u8.transferir_lote (p_origen NUMBER, p_destino NUMBER, p_importe NUMBER) AS
  CURSOR c IS SELECT id_cuenta FROM u8.cuenta
              WHERE id_cuenta IN (p_origen, p_destino) ORDER BY id_cuenta FOR UPDATE;
BEGIN
  FOR r IN c LOOP NULL; END LOOP;
  UPDATE u8.cuenta SET saldo = saldo - p_importe WHERE id_cuenta = p_origen;
  DBMS_SESSION.SLEEP(2);
  UPDATE u8.cuenta SET saldo = saldo + p_importe WHERE id_cuenta = p_destino;
  COMMIT;
END;
/
ALTER SYSTEM SET undo_tablespace = UNDOTBS1;
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidentes INC-802 e INC-805
- **Propósito (para qué lo necesitaba):** Para arreglar mis dos incidentes después de mirarlos con t8 alert, t8 interbloqueo y t8 undo.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El procedimiento primero bloquea las dos cuentas con FOR UPDATE ordenadas por id (la más baja primero), así dos transferencias cruzadas ya no se esperan en círculo. Luego resta al origen, espera 2 s, suma al destino y confirma. El ALTER SYSTEM vuelve a poner el undo de la PDB en UNDOTBS1, que es de 250 MB y puede crecer, en vez del UNDO_L8 de 10 MB fijo donde no cabía la carga.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/20261214T171525Z_INC-802_verificar.txt y docs/bitacora/lab8/evidencia/incidentes/20261214T171528Z_INC-805_verificar.txt

## Entrada 4
- **Herramienta:** Claude (Claude Code)
- **Prompt (literal, copiado tal cual):**
```text
lo haces tu por eso ya que no cuenta pero con mis palabras para que siga un orden y sin rastro de AI
y has quitado tu rastro y has escrito las cosas con mis palabras como habiamos dicho simplemente  para llevar el hilo
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (es texto: docs/bitacora/lab8-respuestas.md)
- **Dónde lo usé (parte, script o pregunta):** Parte E, todas las respuestas, los dos postmortems y la reflexión
- **Propósito (para qué lo necesitaba):** Para tener las respuestas como apuntes con mis números y llevar el hilo para el siguiente lab y el examen.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Las respuestas las redactó la IA a partir de mis evidencias, imitando cómo escribí el Lab 7. Cada una lleva mis cifras y el archivo de evidencia de donde salen. Las tengo que repasar yo.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica

## Entrada 5
- **Herramienta:** Claude (Claude Code)
- **Prompt (literal, copiado tal cual):**
```text
lo haces tu por eso ya que no cuenta pero con mis palabras para que siga un orden y sin rastro de AI
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso8 --preparar
bash scripts/lab8/09-verificacion-final.sh | tee docs/bitacora/lab8/evidencia/09-verificacion-final.txt
git push -u origin conc/16-concurrencia
gh pr create --base main --head conc/16-concurrencia --title "Lab 8 · Concurrencia y undo" ...
gh pr merge conc/16-concurrencia --merge
git switch main && git pull && git tag lab8-final && git push --tags
```
- **Dónde lo usé (parte, script o pregunta):** Parte E (verificación final, PR y etiqueta)
- **Propósito (para qué lo necesitaba):** Para cerrar el lab y dejar la base limpia para el siguiente laboratorio.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** caso8 --preparar deja U8 como nuevo, con el undo en UNDOTBS1 y MAX_IDLE_BLOCKER_TIME a 0. La verificación hace las mismas comprobaciones que el profesor: solo falló por 4 ficheros .ora de los Labs 4 y 6 que están en Git. Después se sube la rama, se abre y fusiona el PR #17 y se pone la etiqueta lab8-final.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/09-verificacion-final.txt
