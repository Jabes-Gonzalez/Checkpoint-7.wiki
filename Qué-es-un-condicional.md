Los condicionales en JavaScript, al igual que en otros lenguajes de programación, son una herramienta fundamental para controlar el flujo de un programa. Estas estructuras nos permiten tomar decisiones basadas en ciertas condiciones, y en función de si se cumplen o no, ejecutar diferentes acciones.

Por ejemplo, imagina que estás desarrollando una aplicación web y quieres mostrar un mensaje de bienvenida solo a los usuarios registrados. Un condicional te permitiría verificar si el usuario está registrado y, en función de eso, decidir si mostrar o no el mensaje.

En esencia, un condicional en JavaScript evalúa una expresión y, dependiendo de si el resultado es verdadero o falso, ejecuta un bloque de código u otro. Esta capacidad de "tomar decisiones" hace que los condicionales sean esenciales para cualquier programa, ya que nos permiten adaptar nuestro código a diferentes situaciones.

Existen varios tipos de condicionales en JavaScript, cada uno con su propósito y características:

###  `if:`
La estructura más básica. Evalúa una condición y, si es verdadera, ejecuta el bloque de código asociado.
```JS
let edad = 19;
if (edad >= 18) {
  console.log("Eres mayor de edad");
}

// Eres mayor de edad
```
```JS
const nombre = "Victoria";

if (nombre == "Victoria") {
console.log("Hola Victoria");
}

// Hola Victoria
```

### `else`
Permite ejecutar un bloque de código cuando la condición es verdadera y otro diferente cuando es falsa.

```JS
let nota = 3;
if (nota >= 5) {
  console.log("¡Estoy aprobado!");
} else {
  console.log("Estoy suspendido");
}

// Estoy suspendido
```
```JS
if (10 < 9) {
console.log("Entro seguro");
} else {
console.log("No entro");
}

// No entro
```
### else if
Permite manejar múltiples condiciones, evaluando cada una en orden hasta que una sea verdadera.

```JS
let score = 85;
if (score >= 90) {
  console.log("Aprobaste con A");
} else if (score >= 80) {
  console.log("Aprobaste con B");
} else {
  console.log("Aprobaste con C o menos");
}

// Aprobaste con B
```
```JS
const nombre = "Juan";

if (nombre == "Victoria") {
console.log("Hola Victoria");
} else if (nombre == "Juan") {
console.log("Hola Juan");
} else {
console.log("Hola desconocido");
}

// Hola Juan
```

###### Para qué sirven los condicionales:
* Permiten tomar decisiones en tiempo de ejecución.

* Ayudan a crear ramificaciones en la lógica del software.

* Permiten ejecutar acciones diferentes dependiendo de si una condición es verdadera o falsa.

###### Buenas prácticas y errores comunes
* Uso de llaves {}: Aunque JavaScript permite omitir las llaves si el bloque condicional tiene solo una línea, es recomendable siempre incluirlas para mejorar la legibilidad y evitar errores inesperados, especialmente cuando se agregan nuevas líneas en el futuro.

* Evitar anidamientos excesivos: Anidar demasiadas estructuras condicionales puede dificultar la lectura y el mantenimiento del código. Es preferible dividir la lógica en funciones más pequeñas y claras cuando sea posible.

