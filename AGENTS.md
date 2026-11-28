# AGENTS.md

## Comandos

- Tests: `python -m pytest`
- Reporte: `python reporte.py`

## Reglas

- No modificar `catalogo.py` ni `reporte.py`.
- Solo la biblioteca estándar de Python (pytest solo para los tests). No agregar dependencias.
- Los mensajes de error deben ser exactamente los de los docstrings.
- El dinero se maneja en céntimos enteros (nunca float).
- Nunca cambiar un test para que pase: si un test falla, se corrige el código.
- TDD: primero el test (RED, commit aparte), luego la implementación (GREEN, commit aparte).
- Los valores esperados de los tests salen de los docstrings, no de lo que devuelve el código.
- Si el código provisto tiene un error, se corrige en su origen, no se compensa en otra función.
- No subir `prestamos.json`.
