# Lección 4 — Soluciones

## Ejercicio 1: Soluciones de referencia

**Limpieza:**
```python
datos = [1, 2, None, 2, 3, None, 1, 4]
# Eliminar None y duplicados
limpios = list(set(x for x in datos if x is not None))
print(limpios)
```

**Frecuencias:**
```python
texto = "Hola mundo mundo hola Python"
palabras = texto.lower().split()
frecuencias = {}
for palabra in palabras:
    frecuencias[palabra] = frecuencias.get(palabra, 0) + 1

mas_frecuente = max(frecuencias, key=frecuencias.get)
print(f"Palabra más frecuente: {mas_frecuente}")
```

**Comprensiones:**
```python
# Cuadrados de pares
cuadrados_pares = [x**2 for x in range(1, 21) if x % 2 == 0]

# Diccionario de cuadrados
cuadrados_dict = {x: x**2 for x in range(1, 11)}
```
