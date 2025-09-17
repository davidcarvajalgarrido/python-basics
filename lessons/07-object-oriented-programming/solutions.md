# Lección 7 — Soluciones

## Ejercicio 1: Soluciones de referencia

**Clase base:**
```python
class Producto:
    def __init__(self, nombre, precio, categoria):
        self.nombre = nombre
        self._precio = precio  # Uso _ para indicar "protegido"
        self.categoria = categoria
    
    @property
    def precio(self):
        return self._precio
    
    @precio.setter
    def precio(self, valor):
        if valor < 0:
            raise ValueError("El precio no puede ser negativo")
        self._precio = valor
    
    def precio_con_iva(self, tasa=0.21):
        return self.precio * (1 + tasa)
    
    def __str__(self):
        return f"{self.nombre} ({self.categoria}): €{self.precio}"

class ProductoDigital(Producto):
    def __init__(self, nombre, precio, categoria, tamaño_mb):
        super().__init__(nombre, precio, categoria)
        self.tamaño_mb = tamaño_mb
    
    def __str__(self):
        base = super().__str__()
        return f"{base} - {self.tamaño_mb}MB"
```
