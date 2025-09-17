# Lección 6 — Soluciones

## Ejercicio 1: Soluciones de referencia

**Contador:**
```python
from pathlib import Path

archivo = Path("ejemplo.txt")
with archivo.open(encoding='utf-8') as f:
    lineas = 0
    palabras = 0
    for linea in f:
        lineas += 1
        palabras += len(linea.split())

print(f"Líneas: {lineas}, Palabras: {palabras}")
```

**Diario:**
```python
from pathlib import Path
from datetime import datetime

def log_evento(mensaje):
    log_dir = Path("logs")
    log_dir.mkdir(exist_ok=True)
    
    with (log_dir / "eventos.log").open("a", encoding='utf-8') as f:
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        f.write(f"{timestamp} - {mensaje}
")
```
