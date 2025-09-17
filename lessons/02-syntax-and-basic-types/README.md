# 02. Sintaxis y tipos básicos

- [Introducción](#introducción)
- [Variables y números](#variables-y-números)
- [Cadenas de texto y formateo](#cadenas-de-texto-y-formateo)
- [Funciones built-in clave](#funciones-built-in-clave)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Variables, números, cadenas y funciones built-in esenciales. Practicaremos operaciones frecuentes y salidas por pantalla.

## Variables y números
Python es dinámicamente tipado: las variables no declaran tipo, lo infieren del valor asignado. Usa nombres descriptivos y sigue la convención `snake_case`:

```python
edad = 25
precio = 19.99
nombre = "Ana"
activo = True
```

Python maneja enteros arbitrariamente grandes y `float` de doble precisión (IEEE 754). Para controlar decimales en salida, podemos formatear con `round()` o con f-strings, que veremos en la siguiente sección.

## Cadenas de texto y formateo
Las cadenas se delimitan con comillas simples o dobles. Para incluir variables, las f-strings son la opción más legible:

```python
nombre = "Carlos"
edad = 30
mensaje = f"Hola {nombre}, tienes {edad} años"
print(mensaje)
# Salida: Hola Carlos, tienes 30 años
```

También puedes usar `.format()` o el operador `%`, pero f-strings son más directas y eficientes desde Python 3.6.

## Funciones built-in clave
Python incluye funciones esenciales sin importar nada:

```python
len("hola")        # 4
type(42)          # <class 'int'>
str(123)          # "123"
int("456")        # 456
input("Nombre: ") # Lee entrada del usuario
```

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.python.org/3/tutorial/introduction.html#numbers" target="_blank">Python Tutorial — Numbers y más</a>
- <a href="https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str" target="_blank">Tipos de secuencias de texto (str)</a>
- <a href="https://docs.python.org/3/library/functions.html" target="_blank">Built-in Functions</a>
- <a href="https://www.w3schools.com/python/python_strings.asp" target="_blank">W3Schools — Python Strings</a>
- <a href="https://realpython.com/python-strings/" target="_blank">Real Python — Strings</a>
