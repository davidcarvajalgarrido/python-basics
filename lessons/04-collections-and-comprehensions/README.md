# 04. Colecciones y comprensiones

- [Introducción](#introducción)
- [Listas y tuplas: orden y mutabilidad](#listas-y-tuplas-orden-y-mutabilidad)
- [Diccionarios: mapeos clave–valor](#diccionarios-mapeos-clave″valor)
- [Conjuntos y eliminación de duplicados](#conjuntos-y-eliminación-de-duplicados)
- [Comprensiones: transformar y filtrar con claridad](#comprensiones-transformar-y-filtrar-con-claridad)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Listas, tuplas, diccionarios y conjuntos para modelar datos, junto con comprensiones para transformaciones expresivas.

## Listas y tuplas: orden y mutabilidad
Las listas son contenedores mutables y ordenados; las tuplas, inmutables. Elegimos lista cuando esperamos cambiar elementos, y tupla cuando queremos fijar una estructura (por ejemplo, coordenadas). Operaciones como `append`, `extend` o `sort` modifican la lista; en cambio, ordenar una tupla requiere crear una nueva secuencia. Recordar esta diferencia evita bugs sutiles.

## Diccionarios: mapeos clave–valor
Los diccionarios almacenan pares clave-valor sin orden específico (aunque desde Python 3.7+ mantienen el orden de inserción):

```python
persona = {
    "nombre": "Luis",
    "edad": 28,
    "ciudad": "Madrid"
}
print(persona["nombre"])  # "Luis"
persona["profesion"] = "Programador"  # Añadir clave
```

## Conjuntos y eliminación de duplicados
Los sets almacenan elementos únicos y permiten operaciones de teoría de conjuntos (`|`, `&`, `-`). Para deduplicar manteniendo el orden de aparición podemos combinar un set auxiliar con una lista, o usar comprensiones según el caso.

## Comprensiones: transformar y filtrar con claridad
Las list comprehensions son una forma concisa de crear listas aplicando una expresión a cada elemento, opcionalmente con filtros.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.python.org/3/tutorial/datastructures.html" target="_blank">Data Structures</a>
- <a href="https://docs.python.org/3/library/stdtypes.html" target="_blank">Built-in Types — dict, set, list, tuple</a>
- <a href="https://realpython.com/list-comprehension-python/" target="_blank">Real Python — List Comprehensions</a>
- <a href="https://www.w3schools.com/python/python_dictionaries.asp" target="_blank">W3Schools — Python Dictionaries</a>
