# Lección 3 — Soluciones

## Ejercicio 1: Soluciones de referencia

**Clasificador:**
```python
nota = float(input("Introduce tu nota (0-10): "))

if nota < 0 or nota > 10:
    print("Nota inválida")
elif nota < 5:
    print("Suspenso")
elif nota < 7:
    print("Aprobado")
elif nota < 9:
    print("Notable")
else:
    print("Sobresaliente")
```

**Múltiplos:**
```python
suma = 0
for i in range(1, 1000):
    if i % 3 == 0 or i % 5 == 0:
        suma += i
print(f"Suma: {suma}")
```

**Adivina el número:**
```python
import random

numero_secreto = random.randint(1, 100)
intentos = 0

while True:
    intentos += 1
    intento = int(input("Adivina el número (1-100): "))
    
    if intento == numero_secreto:
        print(f"¡Correcto! Lo adivinaste en {intentos} intentos")
        break
    elif intento < numero_secreto:
        print("Demasiado bajo")
    else:
        print("Demasiado alto")
```
