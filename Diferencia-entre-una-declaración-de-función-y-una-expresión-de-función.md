En JavaScript, existen dos formas principales de definir funciones: declaración de función y expresión de función. Aunque ambas permiten crear funciones reutilizables, presentan diferencias clave en su sintaxis, comportamiento y momento de disponibilidad en el código.

### Declaración de función (Function Declaration)
###### Sintaxis:
Se define utilizando la palabra clave function, seguida del nombre de la función, una lista de parámetros entre paréntesis y el cuerpo de la función entre llaves.
```JS
function saludar(nombre) {
  console.log("Hola, " + nombre);
}
```
###### Características principales:

* Hoisting: Las declaraciones de función se elevan (hoisting) al inicio del ámbito en el que están definidas. Esto significa que puedes invocar la función antes de su declaración en el código.
```JS
miFuncion(); // "Hola desde una función declarada"
function miFuncion() {
  console.log("Hola desde una función declarada");
}
```
* Nombre obligatorio: La función debe tener un nombre identificador.

* Ámbito: Se definen en el flujo principal del código y son accesibles en todo el ámbito donde fueron declaradas.

### Expresión de función (Function Expression)
###### Sintaxis:
Se crea asignando una función (que puede ser anónima o nombrada) a una variable. La función puede ser anónima (sin nombre) o tener un nombre interno útil para depuración.

```JS
// Función anónima
const saludar = function(nombre) {
  console.log("Hola, " + nombre);
};

// Función nombrada (menos común)
const saludar = function saludarInterno(nombre) {
  console.log("Hola, " + nombre);
};
```
###### Características principales:

* No hay hoisting: Las expresiones de función solo están disponibles después de que la línea de asignación ha sido ejecutada. Si intentas invocarlas antes, obtendrás un error.
```JS
saludar(); // Error: Cannot access 'saludar' before initialization
const saludar = function() { console.log("Hola"); };
```
* Puede ser anónima: No requiere nombre, aunque puede tenerlo.

* Ámbito: Solo están disponibles en el ámbito donde se asignan y después de esa asignación.

### Consideraciones avanzadas
* Arrow functions: Las funciones flecha (=>) son siempre expresiones de función y heredan el comportamiento de hoisting y ámbito de las expresiones tradicionales.

* Depuración: Las funciones nombradas (aunque sean expresiones) pueden facilitar la depuración, ya que su nombre aparecerá en los stack traces.

* Flexibilidad: Las expresiones de función permiten crear funciones en tiempo de ejecución, pasarlas como argumentos y usarlas en contextos donde se espera un valor.

###### Diferencias clave resumidas
![image](https://github.com/user-attachments/assets/9b97a26b-c809-4235-9344-5f24cce755f7)
