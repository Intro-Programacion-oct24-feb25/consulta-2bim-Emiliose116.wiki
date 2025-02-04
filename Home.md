# Recursividad
La recursividad es una técnica fundamental en matemáticas y programación que implica que una función o algoritmo se llame a sí mismo para resolver un problema, esta metodología permite descomponer problemas complejos en subproblemas más simples y manejables.
## Recursividad en Matemáticas

En matemáticas, la recursividad se utiliza para definir secuencias o estructuras donde cada término se construye a partir de los anteriores. Un ejemplo clásico es el cálculo del factorial de un número entero positivo n, denotado como n!, que se define como el producto de todos los números enteros positivos desde 1 hasta n. Esta definición puede expresarse recursivamente de la siguiente manera:

> Para n > 1: n! = n × (n - 1)! 

> Caso base: 1! = 1

Esta definición establece que el factorial de n es n multiplicado por el factorial de (n - 1), y se detiene cuando n es 1. Otro ejemplo notable es el problema de las Torres de Hanoi, que implica mover una serie de discos entre postes siguiendo reglas específicas. La solución óptima a este problema se logra mediante una estrategia recursiva que descompone el problema en movimientos más simples.
## Recursividad en Programación

![image](https://github.com/user-attachments/assets/0bcb76ff-ba26-4253-a1f3-de3fe601db55)

En programación, la recursividad es una técnica en la que una función se llama a sí misma para resolver un problema que puede descomponerse en subproblemas más simples del mismo tipo.or ejemplo, para calcular el factorial de un número en un lenguaje de programación, se puede implementar una función recursiva que siga la misma lógica que la definición matemática:

Esta función verifica si n es 1 (caso base) y, de ser así, devuelve 1, de lo contrario, se llama a sí misma con n - 1 y multiplica el resultado por n. La recursividad es especialmente útil en problemas que involucran estructuras de datos jerárquicas, como árboles o grafos, y en algoritmos que se benefician de una descomposición natural en subproblemas similares.

## Ventajas y Consideraciones

La recursividad puede conducir a soluciones más limpias y legibles en comparación con las iteraciones tradicionales, especialmente cuando el problema tiene una naturaleza recursiva inherente. Sin embargo, es crucial definir correctamente las condiciones de parada para evitar llamadas infinitas que puedan provocar un desbordamiento de la pila de ejecución. Además, aunque la recursividad puede simplificar la lógica del código, en algunos casos puede ser menos eficiente en términos de uso de memoria y tiempo de ejecución en comparación con enfoques iterativos.
n resumen, la recursividad es una herramienta poderosa en matemáticas y programación que permite abordar problemas complejos mediante la descomposición en subproblemas más simples, facilitando soluciones elegantes y efectivas cuando se utiliza adecuadamente.

## Referencias
KeepCoding. (s.f.). Recursividad en programación e iteración. KeepCoding. https://keepcoding.io/blog/recursividad-en-programacion-e-iteracion/

Matemáticas en tu mundo. (s.f.). Problemas de recursividad. Matemáticas en tu mundo. https://matematicasentumundo.es/PROBLEMAS/problemas_recursividad.htm