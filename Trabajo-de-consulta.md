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

Entonces como comparación entre las funciones sin nombre y las funciones con nombre sería que:

La función con nombre usa def, mientras que la función sin nombre utiliza val.
En la función sin nombre, no necesitamos especificar el tipo de retorno, ya que Scala lo infiere automáticamente.
La función sin nombre es más corta y se usa en el contexto de valores temporales.
Usar funciones sin nombre cuando se necesita una función de manera temporal, especialmente dentro de métodos de orden superior (map, filter, reduce, etc.).
Usar funciones sin nombre para operaciones sencillas de una sola línea, donde el propósito de la función es claro.
Usar funciones sin nombre cuando se quiere escribir código más conciso y funcional.
Usar funciones con nombre cuando la función realiza una operación compleja y necesita ser reutilizada en varios lugares del código.
Usar funciones con nombre cuando se desea mejorar la claridad del código asignándole un nombre significativo a la función.
Usar funciones con nombre si la función contiene lógica extensa que puede beneficiarse de una descripción mediante el nombre de la función.