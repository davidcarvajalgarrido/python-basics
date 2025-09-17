# 06. Manejo de archivos

- [Introducción](#introducción)
- [Apertura segura con context managers](#apertura-segura-con-context-managers)
- [Lectura eficiente y procesamiento](#lectura-eficiente-y-procesamiento)
- [Rutas con pathlib](#rutas-con-pathlib)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Lectura y escritura segura con `with`, rutas portables con `pathlib` y consideraciones de codificación.

## Apertura segura con context managers
Abrir archivos con `with` garantiza el cierre incluso ante errores. Elegir el modo correcto (`'r'`, `'w'`, `'a'`, `'rb'`, etc.) y la codificación adecuada evita pérdidas de datos y caracteres "raros". En textos, `encoding='utf-8'` es la opción más robusta y portable hoy en día.

## Lectura eficiente y procesamiento
Para archivos grandes conviene iterar línea a línea en lugar de cargar todo en memoria. El patrón "leer → transformar → escribir" se apoya bien en funciones pequeñas y expresivas. Si el formato es CSV o JSON, la librería estándar aporta módulos específicos; aquí practicaremos una lectura básica para fijar fundamentos.

## Rutas con pathlib
`pathlib.Path` es más legible y portable que manejar cadenas de rutas manualmente.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files" target="_blank">Reading and Writing Files</a>
- <a href="https://docs.python.org/3/library/pathlib.html" target="_blank">pathlib — Object-oriented filesystem paths</a>
- <a href="https://realpython.com/working-with-files-in-python/" target="_blank">Real Python — Working With Files in Python</a>
