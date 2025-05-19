# Qué son tipos de datos: 
Un tipo de datos es un conjunto de valores que comparten unos determinados atributos, sobre los que podemos hacer unas determinadas operaciones. Los lenguajes de programación usan los tipos de datos para definir y acotar los valores que podrían contener las variables y definir qué tipos de operaciones que podríamos realizar con ellos.

Existen tipos de datos clásicos que se encuentran en la mayoría de los lenguajes de programación, como los tipos de datos numéricos, las cadenas de caracteres o los tipos de datos boleanos. A estos tipos de datos se les conoce como tipos de datos primitivos. Pero también existen tipos de datos un poco más avanzados, como los arrays u objetos, a los que se les suele llamar tipos de datos compuestos.

# Tipos de datos primitivos en Javascript
Los tipos de datos simples o tipos de datos primitivos que distingue Javascript son tres. 

### Tipo de datos numérico
En este lenguaje sólo existe un tipo de datos numérico, al contrario que ocurre en la mayoría de los lenguajes más conocidos. Todos los números son por tanto del tipo numérico, independientemente de si son números reales (con decimales) o números enteros (sin decimales), incluso independientemente de la precisión que tengan.

###### Ejemplos: 
```JS
let entero = 42;
let decimal = 3.14;
let negativo = -100;
let cientifico = 1.2e3; // 1200
```

### Tipo Boleano (Boolean)
sirve para guardar un valor lógico: si o no. Dicho de otro modo los tipos boleanos permiten solamente dos tipos de valores, verdadero o falso. Se utiliza para realizar operaciones lógicas, generalmente para realizar acciones si el contenido de una variable es verdadero o falso.

###### Ejemplo:
```JS
let esActivo = true;
let esMayor = false;
````

### Tipo de datos cadena de caracteres (String)
El último tipo de datos primitivo que existe en Javascript de manera tradicional es el que sirve para guardar un texto, lo que solemos llamar cadena de caracteres o string en inglés.

Javascript sólo tiene un tipo de datos para guardar texto y en el se pueden introducir cualquier número de caracteres. Un texto puede estar compuesto de números, letras y cualquier otro tipo de caracteres y signos. Los textos se escriben entre comillas, dobles o simples.

###### Ejemplo:
```JS
let saludo = 'Hola';
let nombre = "Juan";
let mensaje = `Hola, ${nombre}!`;
```
Todo lo que se coloca entre comillas es tratado como una cadena de caracteres independientemente de lo que coloquemos en el interior de las comillas. Por ejemplo, en una variable de texto podemos guardar números y en ese caso tenemos que tener en cuenta que las variables de tipo texto y las numéricas no son la misma cosa y mientras que las de numéricas nos sirven para hacer cálculos matemáticos las de texto no.

# Otros tipos de datos primitivos en Javascript
En Javascript existen otros tipos de datos primitivos, que no son tan importantes como los que hemos visto anteriormente.

### Undefined
Este es el tipo de datos que tiene Javascript cuando una variable ha sido declarada pero no ha sido inicializada.

```JS
let sinValor;
console.log(sinValor); // undefined
```
Como no hemos asignado todavía ningún valor a la variable, no tiene un tipo de datos definido. En este caso Javascript asume que tendrá el tipo de datos "undefined".

### BigInt
Este es un tipo de datos agregado más recientemente al lenguaje Javascript. Simplemente permite almacenar números mayores en él.

Tienes que tener en cuenta que los números en Javascript o en cualquier otro lenguaje tienen una capacidad, que la define el propio lenguaje o el tipo de hardware sobre el que se ejecuta un programa. Los números enteros en Javascript no son ajenos a estas limitaciones. Permiten números grandes, pero no llegan a todas partes.

El tipo BigInt se creó para ampliar el rango de valores posibles en los tipos enteros soportados tradicionalmente por Javascript. Con BingInt podemos operar con números enormes de manera segura. Para poder definir valores del tipo de datos bigInt tenemos que agregar una "n" al final del valor.

```JS
let big = 1234567890123456789012345678901234567890n;
```

### Symbol
Este tipo de datos es bastante raro y no demasiado usado. También es un tipo de datos agregado a Javascript de manera reciente. Su función consiste en permitir tener un valor inmutable y que se garantiza que será diferente a cualquier otro valor que pueda crearse en cualquier otro momento en un programa.

```JS
let miSymbol = Symbol('hohoho');
```
# Tipos de datos compuestos
Estos tipos de datos son aquellos un poco más complejos, que no están compuestos generalmente por un único valor. Es decir, cuando guardamos un número en una variable tenemos un único valor, pero el lenguaje es capaz de guardar en variables valores que tienen distintos datos. Es el caso de los objetos o los arrays.

### Objetos
Los objetos son un tema un poco más avanzado y los vamos a tratar más adelante con todo detalle. No obstante te adelantamos que son valores que se colocan entre llaves y donde tenemos distintos elementos. Cada uno de los elementos de un objeto tiene una clave y un valor. Se dice que son compuestos porque en un objeto puedo tener distintas claves con distintos valores. No hay límite, es decir, puedo tener un objeto con una única clave y un único valor y objetos con miles de claves.

```JS
let persona = {
  nombre: 'Miguel Angel',
  apellidos: 'Alvarez Sanchez',
  profesion: 'Informático'
}
```
Además, si lo consideramos necesario, los valores de algunas claves pueden ser otros objetos, en cualquier nivel de anidación que sea oportuno.
```JS
let empresa = {
  nombre: 'EscuelaIT',
  CIF: 'B12345678',
  direccion: {
    calle: 'C/ Valencia',
    numero: 2,
    codigoPostal: '12345'
  },
  empresaActiva: true
}
```

###  Arrays
Arrays en JavaScript
Un array es una estructura de datos que permite almacenar múltiples valores en una sola variable. Los arrays en JavaScript son dinámicos y pueden contener cualquier tipo de dato, incluso mezclados (números, cadenas, objetos, otros arrays, etc.).
```JS
// Array unidimensional
let numeros = [1, 2, 3, 4, 5];

// Array mixto
let mixto = [42, "Hola", true, { nombre: "Juan" }, [10, 20]];

// Array vacío
let vacio = [];
```

### Tipo null
El valor null representa la ausencia intencional de cualquier objeto o valor. Su uso habitual es inicializar una variable a un valor "vacío" conocido.
```JS
// Inicializar una variable vacía
let usuario = null;

// Comprobar si una variable está vacía
if (usuario === null) {
  console.log("No hay usuario definido");
}

// Diferencia entre undefined y null
let a;
console.log(a); // undefined
a = null;
console.log(a); // null

```

### Funciones
Las funciones son otro de los tipos de datos que maneja Javascript. Las funciones son una de las piezas fundamentales para estructurar el código de las aplicaciones y poder reutilizarlo.
```JS
function saludar() { return "Hola"; }
```

