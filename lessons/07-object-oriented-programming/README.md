# 07. Programación orientada a objetos

- [Introducción](#introducción)
- [Clases y objetos](#clases-y-objetos)
- [Métodos especiales y representación](#métodos-especiales-y-representación)
- [Herencia básica y reutilización](#herencia-básica-y-reutilización)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Clases, objetos, métodos y herencia básica para modelar entidades del dominio de forma estructurada.

## Clases y objetos
Una clase define el molde; los objetos son sus instancias. El método `__init__` inicializa estado y `self` referencia al propio objeto. Empezar con atributos sencillos y métodos cortos mantiene la cohesión. Si una clase empieza a "saber demasiado", quizás deba dividirse en dos.

## Métodos especiales y representación
Implementar `__str__` o `__repr__` mejora la depuración y la experiencia de uso en consola. Estos métodos no son "adornos": facilitan rastrear el estado y entender salidas. Vale la pena definir al menos uno en las clases principales.

## Herencia básica y reutilización
La herencia permite especializar comportamiento sin duplicar código. Usa `super()` para llamar métodos de la clase padre cuando quieras extender, no reemplazar completamente.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.python.org/3/tutorial/classes.html" target="_blank">Classes</a>
- <a href="https://docs.python.org/3/reference/datamodel.html#special-method-names" target="_blank">Datamodel (special methods)</a>
- <a href="https://realpython.com/python3-object-oriented-programming/" target="_blank">Real Python — OOP in Python</a>
