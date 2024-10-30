# TRABAJO DE CONSULTA 
## NOMBRE: Valentina Samaniego
##  FECHA: 29/10/24
### Consulta sobre las funciones sin nombre y como se debe implementar en Scala
Una función sin nombre se define sin asignarle un nombre, son útiles en Scala porque permiten escribir código más compacto y claro, especialmente en situaciones donde la función solo se necesita en un lugar. Estas funciones se usan comúnmente en operaciones de procesamiento de datos, programación funcional, y especialmente en métodos como map, filter, reduce, entre otros. Al usar estas funciones sin nombre lo que hacemos es reducir la cantidad de código eliminando la necesidad de definir nombres y tipos repetidamente, son ideales para tareas específicas donde la función no se reutiliza en otras partes del programa.
- Las funciones sin nombre en Scala se definen utilizando el operador => 
- (parametro1: Tipo1, parametro2: Tipo2) => define los parámetros y el tipo de retorno de la función

**POR EJEMPLO:**

val suma = (a: Int, b: Int) => a + b

println(suma(3, 5))


Aquí la función sin nombre sería (a: Int, b: Int) => a + b
que representa una función que toma dos parámetros a y b y devuelve su suma

### Comparación con las funciones con nombre 
Las funciones con nombre por otro lado se utilizan cuando se necesita invocar la función en varias partes del código y se le quiere dar un nombre significativo. No se utiliza el operador =>, en su lugar, se usa la palabra clave def para definir la función, y se especifica el cuerpo de la función entre llaves {} si es más de una expresión o directamente después de = si es una expresión simple.

**POR EJEMPLO**

def sumar(a: Int, b: Int): Int = a + b

println(sumar(3, 5))

Aquí def sumar(a: Int, b: Int): Int = a + b es la función con nombre
La función sumar ahora puede ser llamada en cualquier lugar del código como sumar(3, 5), y devolverá 8

Entonces, como comparación entre las funciones sin nombre y las funciones con nombre, sería que:

- Las funciones con nombre se definen usando def, facilitando su identificación y reutilización en distintos puntos del código, mientras que las funciones sin nombre se asignan a una variable con val y se utilizan para operaciones puntuales y temporales.
En las funciones sin nombre, el tipo de retorno generalmente no se especifica, ya que Scala lo infiere automáticamente, optimizando la sintaxis para tareas rápidas; en cambio, en funciones con nombre, aunque también puede inferirse, suele ser buena práctica declararlo para aportar claridad en códigos complejos.
- Las funciones sin nombre destacan por su brevedad, lo que las hace ideales para expresiones de una sola línea dentro de métodos de orden superior como map, filter o reduce, mientras que las funciones con nombre permiten expresar operaciones más complejas y detalladas con un nombre significativo.
Para operaciones simples y directas, las funciones sin nombre permiten escribir código más conciso y orientado a lo funcional, reduciendo el ruido visual en el código, mientras que las funciones con nombre son preferibles cuando la lógica requiere un contexto que el nombre ayuda a capturar, mejorando así la legibilidad.
- Las funciones con nombre se destacan cuando se necesita una operación compleja que pueda reutilizarse en distintos módulos o funciones, asegurando consistencia y fácil mantenimiento del código, mientras que las funciones sin nombre son la elección para funciones rápidas y temporales, diseñadas para usarse solo en un contexto específico.

**TRANSFORMAR LA FUNCION CON NOMBRE A SIN NOMBRE**

def f(n: Int) = (1 to n).product

a sin nombre

val calcularProducto = (n: Int) => (1 to n).product
