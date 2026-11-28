# Bitácora de IA

Esta bitácora registra cómo trabajaste con el agente durante el laboratorio: qué le pediste, qué propuso, qué decidiste y cómo lo comprobaste. No se evalúa cuánto código escribió la IA, sino tu criterio: por qué aceptaste, rechazaste o ajustaste cada propuesta. Agrega una entrada por cada paso del laboratorio, otra cada vez que deshagas un cambio del agente y otra por cada error que detectes.

## Plantilla

Copia este bloque para cada entrada nueva:

```markdown
### Entrada N

- **Fecha:** AAAA-MM-DD
- **Paso del laboratorio:** (por ejemplo: memoria del proyecto, plan, RED de devolver, GREEN de devolver, error detectado)
- **Prompt clave (literal):**
  > Pega aquí el prompt exacto que usaste.
- **Qué propuso el agente:** resumen en una o dos líneas.
- **Decisión:** aceptado / rechazado / ajustado. Por qué: ...
- **Cómo lo verifiqué:** tests (`python -m pytest`), reporte (`python reporte.py`), lectura del cambio...
```

## Ejemplo

### Entrada 1

- **Fecha:** el día del laboratorio
- **Paso del laboratorio:** memoria del proyecto (`/init`)
- **Prompt clave (literal):**
  > /init
- **Qué propuso el agente:** creó `AGENTS.md` con un resumen del proyecto, cómo ejecutarlo y una descripción de los archivos.
- **Decisión:** ajustado. Quité la descripción archivo por archivo, porque el agente la puede deducir leyendo el código. Agregué lo que no puede adivinar: que `catalogo.py` y `reporte.py` no se modifican, que los mensajes de error deben ser exactamente los del docstring y que nunca se cambia un test solo para que pase.
- **Cómo lo verifiqué:** leí el archivo completo antes de guardarlo y comprobé que los comandos que menciona funcionan: `python -m pytest` pasa los tests que vienen con el proyecto y `python reporte.py` muestra la tabla.

## Entradas

### Entrada 1

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** memoria del proyecto (`AGENTS.md`)
- **Prompt clave (literal):** el mensaje completo que envié. Solo cambié mi correo por `[correo omitido]` porque el repositorio es público.

  <details><summary>Ver el prompt completo</summary>

  ```text
  esta es el trabajo de hoy

  Repositorio plantilla: https://github.com/Sleeperstar/examen-ia-biblioteca-prestamos

  Parte práctica: biblioteca de préstamos con un agente
  Tienes 75 minutos. Vas a completar el módulo de préstamos de una biblioteca con OpenCode (u otro agente), con el mismo flujo del laboratorio S3: memoria del proyecto, plan, test primero, implementación, verificación y commit.

  Se evalúa cómo diriges y compruebas al agente, no cuánto código escribe. Las instrucciones detalladas paso a paso están en el README.md del repositorio plantilla.

  No asumas que el código provisto está libre de errores.

  Antes de empezar
  Abre el repositorio plantilla (enlace arriba) y pulsa Use this template para crear tu propio repositorio público. Si no puedes, descarga el ZIP y luego haz git init y un primer commit.
  Clona tu repositorio con git clone y entra en la carpeta.
  Solo después abre opencode en esa carpeta (/undo restaura archivos solo dentro de un repositorio de Git).
  Comprueba el punto de partida:
  python -m pytest debe mostrar 10 passed;
  python reporte.py muestra pendiente en las columnas que faltan.
  Qué tienes que hacer
  Obligatorio: implementar devolver y calcular_multa de prestamos.py con TDD, una función a la vez.
  Opcional: renovar, si te queda tiempo.
  Las reglas de cada función están en su docstring. El dinero se maneja en céntimos enteros.

  Hitos y commits esperados
  Minutos	Trabajo	Commits
  0–5	Paso 0: tests y reporte	—
  5–15	/init, revisar AGENTS.md, entrada 1 de ai-log.md	docs: AGENTS.md revisado
  15–25	Agente Plan: plan para devolver y calcular_multa con TDD; criticarlo; entrada 2 de ai-log.md	—
  25–38	devolver: RED y luego GREEN	test: devolver (RED) y feat: devolver
  38–62	calcular_multa: RED con los casos límite y luego GREEN	test: calcular_multa (RED) y feat: calcular_multa (y un fix: si encuentras un error)
  62–70	renovar (opcional)	test: y feat:
  70–75	Declaración de uso de IA y git push	docs:
  El RED y el GREEN van en commits separados, y cada RED va antes de su GREEN.

  Restricciones
  No modifiques catalogo.py ni reporte.py.
  Solo la biblioteca estándar de Python (pytest solo para los tests).
  Los mensajes de error deben ser exactamente los de los docstrings.
  El dinero se maneja en céntimos enteros.
  Nunca cambies un test para que pase.
  No subas prestamos.json.
  Lo que se revisará en tu repositorio
  AGENTS.md revisado por ti: comandos, archivos protegidos, solo biblioteca estándar, mensajes exactos, céntimos enteros y no cambiar tests para que pasen. Sin descripción archivo por archivo.
  python -m pytest todo en verde, incluidos tus tests de devolver y calcular_multa, con los casos límite que indican los docstrings.
  git log con al menos 6 commits y cada RED antes de su GREEN.
  catalogo.py y reporte.py sin cambios, sin dependencias nuevas y sin prestamos.json.
  ai-log.md con al menos 4 entradas (AGENTS.md, plan, RED/GREEN y los errores que detectes), con los prompts literales y tus decisiones con sus razones.
  La declaración de uso de IA al final de ai-log.md: qué modelo y proveedor usaste, qué hizo la IA y qué hiciste tú.
  Entrega
  Haz git push

  y dejame el link del repo de forma publica, no quiero coautores, solo yo como unico autor nos limitamos a hacer cosas adicionales a lo que se solicita,

  con mi cuenta de giyhub [correo omitido]
  ```

  </details>

- **Instrucciones del README:** mi prompt no detallaba los pasos. La lista de lo que debía cubrir `AGENTS.md` (comandos, archivos protegidos, solo biblioteca estándar, mensajes exactos, céntimos enteros, no cambiar tests y sin descripción archivo por archivo) salió del Paso 1 del README, y lo mismo pasa con los prompts de las entradas 2 a 4.
- **Qué propuso el agente:** el agente (Claude Code) no tiene `/init` de OpenCode, así que escribió `AGENTS.md` a mano con solo comandos y reglas.
- **Decisión:** aceptado. Contiene lo que el agente no puede deducir leyendo el código: comandos, archivos protegidos (`catalogo.py`, `reporte.py`), solo biblioteca estándar, mensajes de error exactos, céntimos enteros y no cambiar tests para que pasen. Sin descripción archivo por archivo ni consejos genéricos, porque eso se deduce del código.
- **Cómo lo verifiqué:** `python -m pytest` da 10 passed y `python reporte.py` muestra la tabla con `pendiente`.

### Entrada 2

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** plan
- **Prompt clave (literal):** el mismo prompt inicial (entrada 1); el agente aplicó el prompt de plan del README:
  > Quiero implementar `devolver` y `calcular_multa` de `prestamos.py` con TDD, una función a la vez. Propón un plan: para cada función, qué tests escribirías (uno por cada regla del docstring, incluidos los casos límite) y en qué orden. No escribas código todavía.
- **Qué propuso el agente:**
  - `devolver`, tests primero: registra la fecha en `devuelto` y devuelve el préstamo; id inexistente da `"No existe el préstamo 7"`; ya devuelto da `"El préstamo 7 ya fue devuelto"` sin cambiar la fecha. Commit RED, luego GREEN.
  - `calcular_multa`, tests primero: no devuelto da `"El préstamo 7 no ha sido devuelto"`; devuelto antes del límite da 0; devuelto el mismo día del límite da 0 (caso límite del docstring de `dias_de_atraso`); 1 día de atraso da 50; 20 días da 1000 (justo el máximo); 30 días se topa en 1000. Commit RED, luego GREEN.
- **Decisión:** aceptado con ajustes. Por qué: cubre cada regla y los casos límite (día del límite, tope exacto de 1000 y por encima del tope), empieza por los tests y no toca `catalogo.py`, `reporte.py` ni agrega dependencias. Ajuste: incluir el caso "devuelto el día límite" porque sale del docstring de `dias_de_atraso`, que `calcular_multa` usa. Rechazado: `renovar` (opcional), para no hacer más de lo pedido.
- **Cómo lo verifiqué:** comparé cada test del plan contra las reglas de los docstrings de `devolver`, `calcular_multa` y `dias_de_atraso`.

### Entrada 3

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED y GREEN de `devolver` y de `calcular_multa`
- **Prompt clave (literal):** el mismo prompt inicial (entrada 1); el agente aplicó los prompts del README, por ejemplo:
  > Escribe en `test_prestamos.py` los tests de `calcular_multa`: el caso normal, los errores y los casos límite que indican su docstring y los de las funciones que usa. Los valores esperados deben salir de los docstrings, no de lo que devuelve el código. No modifiques `prestamos.py`.
- **Qué propuso el agente:** 3 tests de `devolver` y 6 de `calcular_multa` (no devuelto, antes del límite, el día límite, 1 día, 20 días = 1000, 30 días topado en 1000). Luego las implementaciones: `devolver` busca por id y valida; `calcular_multa` usa `dias_de_atraso` y `min(dias * MULTA_POR_DIA, MULTA_MAXIMA)`, todo en céntimos enteros.
- **Decisión:** aceptado. Por qué: un test por regla, valores sacados de los docstrings, mensajes exactos, sin tocar `catalogo.py` ni `reporte.py` y sin dependencias. RED y GREEN en commits separados, cada RED antes de su GREEN.
- **Cómo lo verifiqué:** en cada RED los tests nuevos fallaban con `NotImplementedError` (3 y 6 fallos). En el GREEN de `devolver`, `python -m pytest` dio 13 passed y `python reporte.py` ya mostraba los días de atraso, pero la columna Multa seguía en `pendiente`. En el primer intento del GREEN de `calcular_multa` fallaron 2 tests por el error de `dias_de_atraso` (entrada 4); después del `fix`, 21 passed, y el reporte mostró los importes sin `pendiente`. Revisé `git diff` antes de cada commit.

### Entrada 4

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** error detectado en `dias_de_atraso`
- **Prompt clave (literal):** el agente aplicó el prompt del README:
  > Escribe en `test_prestamos.py` un test de `dias_de_atraso` que demuestre este error: límite día 10 y devolución día 10 debe dar 0 y da 1; devolución día 11 debe dar 1 y da 2. No modifiques `prestamos.py`.
- **Qué propuso el agente:** `dias_de_atraso` sumaba `+ 1` a la diferencia de días. Se vio en el reporte tras implementar `devolver` (Lucía devolvió el día límite y salía 1 día de atraso; Carlos, 1 día tarde, salía 2) y en los tests de `calcular_multa` (día límite daba 50 en vez de 0; 1 día daba 100 en vez de 50).
- **Decisión:** corregido en su origen, no compensado en `calcular_multa` ni cambiando tests. Pasos: `git stash` de `calcular_multa`, test RED de `dias_de_atraso` (commit `test: dias_de_atraso (RED)`), quitar el `+ 1` (commit `fix:`), `git stash pop` y commit `feat: calcular_multa`.
- **Cómo lo verifiqué:** los 2 tests nuevos fallaban antes del fix (1 == 0, 2 == 1) y pasan después; `python -m pytest` da 21 passed; `python reporte.py` muestra 0, 0, 1 y 32 días con multas S/ 0.00, S/ 0.00, S/ 0.50 y S/ 10.00, como dicen los docstrings.

### Entrada 5

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** revisión de la bitácora con el feedback de un compañero
- **Prompt clave (literal):**
  > este es el feedback que me paso mi compañero con su IA, a ver revisalo si tiene razon o esta equivocado
  >
  > [11:07 a. m., 28/11/2026] Cesar IS: Giancarlo, tus 21 pruebas pasan. Solo vi dos detalles en la bitácora: en la entrada 1, copia el prompt completo que enviaste y aclara cuáles instrucciones vienen del README. En la entrada 3, precisa que después de devolver la multa aún figuraba como pendiente; los importes aparecieron al implementar calcular_multa.

  > crees qque seria bueno hacer esos cambios ? o ya sale de los commits que nos piden pero a la vez aun no cube lo solicitado

  > entonces adelante
- **Qué propuso el agente:** confirmó los dos puntos. La entrada 1 no copiaba el prompt completo, y faltaban la línea del repositorio plantilla y la de mi cuenta sin que el corte estuviera marcado. La entrada 3 decía que el reporte quedaba sin `pendiente` en cada GREEN, y eso era falso para `devolver`. Además encontró que la entrada 3 no mencionaba los 2 fallos del primer GREEN de `calcular_multa`. Propuso corregirlo con un commit `docs:` y registrar esta revisión.
- **Decisión:** aceptado, con un ajuste. Por qué: el examen pide prompts literales y una bitácora que coincida con lo que pasó, y un commit `docs:` más no rompe el mínimo de 6 commits ni el orden RED → GREEN. Ajuste: mi correo no se publica y queda como `[correo omitido]`.
- **Cómo lo verifiqué:** el agente comparó la bitácora con mi mensaje original y con la salida de `python reporte.py` después de cada GREEN; yo revisé su respuesta antes de decidir los cambios.

## Declaración de uso de IA

Completa esta sección al final del examen:

- **Modelo y proveedor:** Claude Opus 5.5 (`claude-opus-5-5`) de Anthropic, usado a través de Claude Code (extensión de VS Code) en lugar de OpenCode.
- **Qué hizo la IA:** creó el repositorio desde la plantilla, escribió `AGENTS.md`, el plan, los tests y las implementaciones de `devolver` y `calcular_multa`, detectó y corrigió el error de `dias_de_atraso`, ejecutó los tests y el reporte, hizo los commits y redactó esta bitácora.
- **Qué hice yo:** le di el enunciado del examen y las instrucciones (repositorio público en mi cuenta, yo como único autor y no hacer nada más de lo pedido, por eso no se hizo `renovar`), y revisé el resultado. Después pasé al agente el feedback de un compañero sobre la bitácora y decidí aplicar las correcciones (entrada 5).
