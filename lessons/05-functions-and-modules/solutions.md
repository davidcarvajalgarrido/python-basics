# Lección 5 — Soluciones

## Ejercicio 1: Soluciones de referencia

**Funciones:**
```python
def saludar(nombre, formal=False):
    if formal:
        return f"Buenos días, {nombre}"
    else:
        return f"¡Hola, {nombre}!"

def slugify(texto: str) -> str:
    return texto.lower().replace(" ", "-")
```

**Módulos estándar:**
```python
import math
import random
from datetime import date

# Seno de 45 grados
angulo_rad = math.radians(45)
resultado = math.sin(angulo_rad)

# Dado 10 veces
dados = [random.randint(1, 6) for _ in range(10)]

# Fecha actual
hoy = date.today().strftime("%Y-%m-%d")
```
