# 01. Introducción a Python

- [Introducción](#introducción)
- [Python en contexto: historia y filosofía](#python-en-contexto-historia-y-filosofía)
- [Instalación, versiones y entorno](#instalación-versiones-y-entorno)
- [REPL, scripts y argumentos de línea de comandos](#repl-scripts-y-argumentos-de-línea-de-comandos)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Contexto histórico, instalación multiplataforma y primeras ejecuciones en REPL y con scripts. Sentaremos la base para el resto del curso.

## Python en contexto: historia y filosofía
Python nace en los 90 con una idea muy práctica: que el código sea legible y la herramienta, productiva. La sintaxis clara y el enfoque "baterías incluidas" del estándar permiten resolver problemas sin depender constantemente de librerías externas. Esta filosofía se traduce en menos fricción para aprender y en una curva de progreso constante: primero resolvemos tareas pequeñas con el intérprete interactivo, luego pasamos a scripts y, más adelante, a programas estructurados.

Entender este contexto nos ayuda a priorizar. En un curso básico no buscamos optimizaciones micro ni trucos esotéricos: buscamos confianza en el lenguaje, comprensión de los mensajes de error y dominio del ciclo "editar → ejecutar → validar". Si aprendemos a leer el rastro del intérprete y a modular el código en funciones, el crecimiento posterior será natural.

## Instalación, versiones y entorno
Python tiene múltiples versiones activas y, según el sistema, puede convivir con otras instalaciones. En Windows la ruta de instalación y la adición al `PATH` son claves para que el comando `python` funcione en terminal. En macOS y Linux suele existir `python3` para distinguir del antiguo `python` del sistema. Comprueba la instalación ejecutando:

```
python --version
python -V
# o en algunos sistemas:
python3 --version
```

La coexistencia de versiones exige precisión al invocar el intérprete y al instalar paquetes con herramientas como `pip` (que abordaremos más adelante). Aunque los entornos virtuales no son el foco de esta unidad, vale la pena saber que existen para aislar dependencias por proyecto. Este curso se centra en escribir scripts puros, sin paquetes externos, para afianzar las bases.

## REPL, scripts y argumentos de línea de comandos
El intérprete interactivo (REPL: Read-Eval-Print Loop) es ideal para explorar sintaxis, probar funciones y experimentar con datos pequeños. Para entrar:

```
python
# o en algunos sistemas:
python3
```

Aparece el prompt `>>>` donde puedes escribir expresiones y ver resultados inmediatos. Sal con `exit()` o `Ctrl+D` (Unix) / `Ctrl+Z` (Windows).

Para automatizar y reutilizar, escribe scripts en archivos `.py`:

```python
# saludo.py
nombre = input("¿Cómo te llamas? ")
print(f"Hola, {nombre}!")
```

Ejecuta con `python saludo.py`. Para scripts más avanzados, el módulo `sys` permite acceder a argumentos pasados por línea de comandos (`sys.argv`), aunque esto queda fuera del alcance inicial.

Esta separación entre exploración (REPL) y automatización (scripts) marca el ritmo de aprendizaje: primero probamos ideas, luego las consolidamos en archivos reproducibles.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.python.org/3/using/windows.html" target="_blank">Using Python — Windows</a>
- <a href="https://docs.python.org/3/using/mac.html" target="_blank">Using Python — macOS</a>
- <a href="https://docs.python.org/3/using/unix.html" target="_blank">Using Python — Unix</a>
- <a href="https://docs.python.org/3/tutorial/interpreter.html#invoking-the-interpreter" target="_blank">Invoking the Interpreter</a>
- <a href="https://realpython.com/python-beginners-guide/" target="_blank">Real Python — What Is Python?</a>
