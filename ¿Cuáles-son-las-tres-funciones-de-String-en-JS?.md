JavaScript proporciona una amplia variedad de métodos para manipular y trabajar con cadenas de texto (strings). A continuación se detallaremos tres de las funciones más utilizadas y representativas.

## `concat()`:
El método concat() se utiliza para unir dos o más cadenas y devolver una nueva cadena resultante. No modifica las cadenas originales, sino que retorna una nueva.

```JS
let saludo = "Hola";
let nombre = "Mundo";
let resultado = saludo.concat(" ", nombre, "!");
console.log(resultado); // "Hola Mundo!"
```
###### Características:

* Puedes concatenar varias cadenas a la vez.

* No altera las cadenas originales, retorna una nueva.
```JS
let text1 = "Hello";
let text2 = "World";
let result = text1.concat(" ", text2);
console.log(result); // "Hello World"
```

```JS
let a = "sea";
let b = "food";
let c = a.concat(b);
console.log(c); // "seafood"
```
## `replace()`
El método replace() permite buscar una subcadena dentro de una cadena y reemplazarla por otra. Devuelve una nueva cadena con el reemplazo realizado, sin modificar la original.

###### Características:

* Por defecto, solo reemplaza la primera coincidencia.

* Es sensible a mayúsculas y minúsculas, a menos que se use la bandera i en una expresión regular.

* No modifica la cadena original, retorna una nueva.

```JS
let frase = "Me gusta JavaScript";
let nuevaFrase = frase.replace("JavaScript", "TypeScript");
console.log(nuevaFrase); // "Me gusta TypeScript"
```

```JS
let saludo = "Hola Mundo";
let nuevoSaludo = saludo.replace("Mundo", "JavaScript");
console.log(nuevoSaludo); // "Hola JavaScript"
```

## `split()`
El método split() divide una cadena en un array de subcadenas, utilizando un separador especificado. Es fundamental para convertir textos en listas o procesar datos separados por comas, espacios, etc.

###### Características:

* Si no se especifica separador, devuelve un array con la cadena completa.

* Si el separador es una cadena vacía, divide la cadena en caracteres individuales.

* Si el separador no se encuentra, devuelve un array con la cadena original como único elemento.

```JS
let frutas = "manzana,banana,pera";
let arrayFrutas = frutas.split(",");
console.log(arrayFrutas); // ["manzana", "banana", "pera"]
```

```JS
let frase = "Hola mundo";
let palabras = frase.split(" ");
console.log(palabras); // ["Hola", "mundo"]
```

```JS
let caracteres = "abc".split("");
console.log(caracteres); // ["a", "b", "c"]
```

###### Resumen comparativo:
![image](https://github.com/user-attachments/assets/b31e7fd2-6e33-4233-affc-75cb73875e2a)
