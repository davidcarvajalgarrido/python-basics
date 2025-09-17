# 08. Proyecto final: gestor de tareas por consola

- [Introducción](#introducción)
- [Diseño del CLI y estructura del proyecto](#diseño-del-cli-y-estructura-del-proyecto)
- [Persistencia en JSON y rutas portables](#persistencia-en-json-y-rutas-portables)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Integra todo lo visto construyendo un mini gestor de tareas que persiste en disco. Sin dependencias externas.

## Diseño del CLI y estructura del proyecto
El proyecto final integrará conceptos del curso en una aplicación práctica: un gestor de tareas por línea de comandos. Manejaremos una lista de tareas con estados (pendiente, completada), persistencia en JSON y una interfaz intuitiva.

La interfaz se diseñará con argumentos de línea de comandos para que el uso sea reproducible: comandos como `add`, `list`, `done` y `remove` aceptarán parámetros claros. Empezaremos con funciones puras (añadir/listar/filtrar) y luego las conectaremos con E/S (leer/escribir JSON).

## Persistencia en JSON y rutas portables
Cada tarea será un diccionario con id, texto, estado y fecha. El archivo de datos vivirá en una ubicación predecible usando `pathlib`. Al arrancar, cargaremos el estado; al modificar, guardaremos inmediatamente.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.python.org/3/library/pathlib.html" target="_blank">pathlib — rutas</a>
- <a href="https://docs.python.org/3/library/json.html" target="_blank">json — encoder and decoder</a>
- <a href="https://docs.python.org/3/library/argparse.html" target="_blank">argparse — parsing arguments</a>
- <a href="https://realpython.com/command-line-interfaces-python-argparse/" target="_blank">Real Python — argparse</a>
