# 05. Funciones y módulos

- [Introducción](#introducción)
- [Funciones: propósito, parámetros y retorno](#funciones-propósito-parámetros-y-retorno)
- [Ámbito y valores por defecto](#ámbito-y-valores-por-defecto)
- [Módulos estándar: reutilizar en vez de reescribir](#módulos-estándar-reutilizar-en-vez-de-reescribir)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Definición de funciones, parámetros y retorno. Importación de módulos estándar para ampliar capacidades sin dependencias externas.

## Funciones: propósito, parámetros y retorno
Una función encapsula una tarea con un nombre claro. Los parámetros permiten variaciones y el valor de retorno entrega el resultado. La legibilidad mejora si escribimos funciones cortas, con nombres verbales y una única responsabilidad. Las anotaciones de tipo documentan intención y ayudan a herramientas, aunque el intérprete no las impone en tiempo de ejecución.

## Ámbito y valores por defecto
Las variables definidas dentro de una función no son visibles fuera de ella (ámbito local). Los valores por defecto se evalúan una sola vez en la definición; por eso, para valores mutables conviene usar `None` como indicador y construir el contenedor dentro de la función.

## Módulos estándar: reutilizar en vez de reescribir
Python incluye una biblioteca estándar extensa. Algunos módulos útiles: `math` para operaciones matemáticas, `random` para números aleatorios, `datetime` para fechas, `json` para serialización.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.python.org/3/tutorial/controlflow.html#defining-functions" target="_blank">Defining Functions</a>
- <a href="https://docs.python.org/3/tutorial/modules.html" target="_blank">Modules</a>
- <a href="https://docs.python.org/3/library/" target="_blank">Standard Library — math, random, datetime</a>
- <a href="https://realpython.com/defining-your-own-python-function/" target="_blank">Real Python — Defining Your Own Python Function</a>
