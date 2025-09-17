# Lección 2 — Soluciones

## Ejercicio 1: Soluciones de referencia

**Áreas y conversiones:**
```python
# Área del círculo
radio = 5
area = 3.14159 * radio ** 2
print(f"Área: {area}")

# Fahrenheit a Celsius
fahrenheit = 100
celsius = (fahrenheit - 32) * 5/9
print(f"{fahrenheit}°F = {celsius:.1f}°C")

# Descomponer segundos
segundos_totales = 3725
minutos = segundos_totales // 60
segundos = segundos_totales % 60
print(f"{segundos_totales} segundos = {minutos} min {segundos} seg")
```

**Cadenas:**
```python
nombre_completo = "Ana García López"
partes = nombre_completo.split()
print(f"Nombre: {partes[0]}, Apellidos: {partes[1]} {partes[2]}")

fecha = "31-12-2025"
año = fecha[-4:]  # Últimos 4 caracteres
print(año)  # "2025"
```
