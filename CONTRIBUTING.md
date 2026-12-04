# Contribuir

Gracias por ayudar a mejorar GitHub Repo Health Check. Lee primero el [README](README.md)
y el [alcance del producto](docs/alcance-inicial.md).

## Antes de proponer un cambio

- Revisa las issues abiertas antes de empezar.
- Mantén cada cambio acotado y explica cualquier decisión que altere el alcance.
- No agregues dependencias sin justificar por qué son necesarias.
- El proyecto consulta datos públicos en modo de solo lectura: no añadas autenticación,
  secretos ni operaciones que modifiquen repositorios.
- Las pruebas deben usar respuestas simuladas y ejecutarse sin acceso a la red.

## Preparar el entorno

    py -m venv .venv
    .venv\Scripts\Activate.ps1
    python -m pip install --upgrade pip
    pip install -e ".[dev]"

## Verificaciones antes de enviar

    pytest
    ruff check .
    ruff format --check .

Describe el comportamiento que cambia, las verificaciones ejecutadas y cualquier decisión
pendiente en tu pull request.
