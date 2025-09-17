# 03. Estructuras de control

- [Introducción](#introducción)
- [Condicionales claros](#condicionales-claros)
- [Bucles for y el patrón 'recorrer colección'](#bucles-for-y-el-patrón-'recorrer-colección')
- [Bucles while y control fino](#bucles-while-y-control-fino)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Condicionales, bucles y control de flujo para tomar decisiones y repetir tareas de forma segura.

## Condicionales claros
Un `if` bien escrito expresa una decisión de negocio en términos legibles. Evitar anidaciones innecesarias mejora la claridad; la cláusula `elif` encadena alternativas mutuamente excluyentes. Las comparaciones pueden combinarse con `and`/`or`, y `in` ayuda a pertenencia en colecciones. Recuerda que las ramas devuelven valores igualmente válidos si se trata de expresiones; sin embargo, en Python el `if` es una sentencia, y su uso principal en este nivel es controlar el flujo de ejecución.

## Bucles for y el patrón 'recorrer colección'
El `for` en Python itera sobre elementos, no índices. Esto es más natural y menos propenso a errores:

```python
frutas = ["manzana", "pera", "plátano"]
for fruta in frutas:
    print(f"Me gusta la {fruta}")

# Para índices, usa enumerate()
for i, fruta in enumerate(frutas):
    print(f"{i}: {fruta}")
```

## Bucles while y control fino
Usa `while` cuando no sepas cuántas iteraciones necesitas. Combina con `break` para salidas tempranas y `continue` para saltar a la siguiente iteración.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.python.org/3/tutorial/controlflow.html" target="_blank">Control Flow — if, for, while</a>
- <a href="https://www.w3schools.com/python/python_conditions.asp" target="_blank">W3Schools — Python If...Else</a>
- <a href="https://realpython.com/python-for-loop/" target="_blank">Real Python — Loops</a>
