![Javascript](https://github.com/PaulaLuinaFernandez/M4C7/assets/152091955/51d0a236-b9b9-4c02-aeee-93ac6dc4ed6a)
# 1. JavaScript
**JavaScript** es un lenguaje de programación **dinámico** que se puede utilizar para crear interactividad en sitios web. Fue creado por **Netscape** en los años 90 con el nombre de LiveScript, pero más tarde fue renombrado a JavaScript.

### Características Únicas de JavaScript

- **Interpretado y basado en prototipos**: A diferencia de lenguajes compilados, JavaScript se ejecuta en tiempo real en el navegador, lo que significa que el código se ejecuta conforme se va cargando la página.
- **Manipulación del DOM**: JavaScript puede manipular el Document Object Model (DOM), permitiendo cambios dinámicos en el contenido, la estructura y el estilo de una página web.
- **Eventos**: JavaScript responde a eventos del usuario como clics, movimientos del ratón y pulsaciones de teclas, lo que permite crear una experiencia de usuario interactiva.
- **Asíncrono**: Con características como `callbacks`, `promises` y `async/await`, JavaScript puede realizar operaciones de I/O sin bloquear el hilo principal de ejecución.
- **Versátil**: JavaScript no solo se usa en el navegador, sino también en el servidor (Node.js), en aplicaciones móviles (React Native), y en la creación de juegos y aplicaciones de escritorio.

### Ejemplo de Código

A continuación se muestra un jemplo simple de cómo JavaScript puede cambiar el contenido de una página web:

```javascript
document.getElementById("demo").innerHTML = "¡Hola, mundo!";
```

Este código busca un elemento con el ID `demo` y cambia su contenido HTML a "¡Hola, mundo!".

### Comparación con Otros Lenguajes

A diferencia de lenguajes de programación como C++ o Java, JavaScript no requiere compilación y está diseñado para ser más accesible y fácil de usar para la manipulación de páginas web. Mientras que otros lenguajes pueden requerir un entorno de desarrollo integrado (IDE) más complejo, JavaScript se puede escribir y probar directamente en el navegador.

### Buenas prácticas en JavaScript

- **Evitar variables globales**: Minimizar el uso de variables globales, ya que pueden ser sobrescritas por otros scripts. En su lugar, utilizar variables locales y aprender a trabajar con **cierres**.
- **Declarar siempre las variables locales**: Todas las variables utilizadas en una función deben declararse como variables locales. Utilizar las palabras clave `var`, `let` o `const`. El **modo estricto** no permite variables no declaradas.
- **Colocar las declaraciones al principio**: Es una buena práctica poner todas las declaraciones al principio de cada script o función. Esto proporciona un código más limpio y evita re-declaraciones no deseadas.
    ```javascript
    // Declaraciones al principio
    let firstName, lastName, price, discount, fullPrice;

    // Uso posterior
    firstName = "John";
    lastName = "Doe";
    price = 19.90;
    discount = 0.10;
    fullPrice = price - discount;
    ```
- **Inicializar las variables al declararlas**: Inicializar las variables cuando se declaran para evitar valores indefinidos.
    ```javascript
    let firstName = "";
    let lastName = "";
    let price = 0;
    let discount = 0;
    let fullPrice = 0;
    const myArray = [];
    const myObject = {};
    ```
- **Declarar objetos con `const`**: Utilizar `const` para declarar objetos y prevenir cambios accidentales de tipo.
    ```javascript
    const car = { type: "Fiat", model: "500", color: "white" };
    ```
- **Declarar arrays con `const`**: Declarar arrays con `const` evita cambios accidentales de tipo.
    ```javascript
    const cars = ["Saab", "Volvo", "BMW"];
    ```
- **Evitar usar `new Object()`, `new String()`, etc.**: En lugar de `new Object()`, utilizar `{}`, y en lugar de `new Array()`, utilizar `[]`.
    ```javascript
    let x1 = ""; // new string primitivo
    let x2 = 0; // new número primitivo
    let x3 = false; // new booleano primitivo
    const x4 = {}; // nuevo objeto
    const x5 = []; // nuevo array
    const x6 = /()/; // nuevo objeto RegExp
    const x7 = function() {}; // nuevo objeto función
    ```
- **Tener cuidado con las conversiones automáticas de tipo**: JavaScript es de tipado débil, por lo que una variable puede contener diferentes tipos de datos. Evitar conversiones no deseadas.
    ```javascript
    let x = "Hello"; // typeof x es una cadena
    x = 5; // cambia el tipo de x a número
    ```
 ### Conclusión

JavaScript es esencial para el desarrollo web moderno y su capacidad para interactuar con el DOM y responder a eventos lo hace único. Su sintaxis es relativamente fácil de aprender y su naturaleza interpretada lo hace muy accesible para principiantes y expertos por igual.

# 2. Tipos de datos
![Tipos_datos](https://github.com/PaulaLuinaFernandez/M4C7/assets/152091955/e2287115-e008-4593-a7d5-ad5afb9911ff)
1. **Cadenas (Strings)**:
   - Representan datos textuales y contienen una secuencia de caracteres.
   - Se pueden escribir entre comillas simples (`'`), comillas dobles (`"`), o a través de comillas invertidas (backticks) (\`).
   - Ejemplos:
     ```javascript
     let nombre = 'Juan'; // Comillas simples
     let mensaje = "¡Hola, mundo!"; // Comillas dobles
     let plantilla = `Bienvenido a ${nombre}`; // Comillas invertidas
     ```

2. **Números (Numbers)**:
   - Representan valores numéricos, tanto enteros como de punto flotante.
   - Ejemplos:
     ```javascript
     let edad = 30; // Entero
     let precio = 19.99; // Punto flotante
     ```

3. **BigInt**:
   - Permite representar enteros con precisión arbitraria (más allá del rango de los números regulares).
   - Ejemplos:
     ```javascript
     let numeroGrande = 900719925124740999n;
     let otroNumero = 1n;
     ```

4. **Booleanos (Boolean)**:
   - Representan dos valores: `true` o `false`.
   - Ejemplos:
     ```javascript
     let esVerdadero = true;
     let esFalso = false;
     ```

5. **Indefinido (Undefined)**:
   - Representa una variable que no ha sido inicializada.
   - Ejemplo:
     ```javascript
     let variableNoInicializada;
     ```

6. **Nulo (Null)**:
   - Indica la ausencia de valor.
   - Ejemplo:
     ```javascript
     let valorNulo = null;
     ```

7. **Símbolo (Symbol)**:
   - Crea valores únicos e inmutables.
   - Ejemplo:
     ```javascript
     let simbolo = Symbol('miSimbolo');
     ```

8. **Objetos (Object)**:
   - Representan colecciones de datos en forma de pares clave-valor.
   - Ejemplo:
     ```javascript
     let persona = { nombre: 'Ana', edad: 25 };
     ```

JavaScript también tiene tipos especiales como `Infinity`, `-Infinity` y `NaN` para representar valores numéricos especiales. Además, los tipos son dinámicos, lo que significa que una misma variable puede cambiar de tipo durante la ejecución del programa.

# 3. Tres funciones de String en JS

1. **charAt()**:
   - Esta función devuelve el carácter en la posición especificada de una cadena.
   - Si no se encuentra ningún carácter en esa posición, devuelve una cadena vacía.
   - Ejemplo:
     ```javascript
     let saludo = "¡Hola, mundo!";
     let letra = saludo.charAt(7); // Devuelve 'm'
     ```

2. **slice()**:
   - Extrae una sección de una cadena y devuelve una nueva cadena sin modificar la original.
   - Acepta dos argumentos: el índice inicial y el índice final (no incluido).
   - Ejemplo:
     ```javascript
     let frase = "El aprendizaje es un tesoro";
     let subcadena = frase.slice(3, 14); // Devuelve 'aprendizaje'
     ```

3. **toUpperCase()** / **toLowerCase()**:
   - `toUpperCase()` convierte toda la cadena a mayúsculas.
   - `toLowerCase()` convierte toda la cadena a minúsculas.
   - Son útiles para normalizar la entrada de texto antes de realizar comparaciones.
   - Ejemplos:
     ```javascript
     let mensaje = "JavaScript es divertido";
     let mayusculas = mensaje.toUpperCase(); // Devuelve 'JAVASCRIPT ES DIVERTIDO'
     let minusculas = mensaje.toLowerCase(); // Devuelve 'javascript es divertido'
     ```

Estas funciones son parte de las muchas herramientas que JavaScript proporciona para trabajar con cadenas de texto. Permiten manipular y obtener información de las cadenas de manera eficiente y son fundamentales para el manejo de datos en forma de texto.

# 4. ¿Qué es un condicional?
![If_else](https://github.com/PaulaLuinaFernandez/M4C7/assets/152091955/5fefe098-87bd-47b1-8192-0aaa312add3a)
Es una estructura que permite ejecutar diferentes bloques de código según si se cumple o no una condición. Estas estructuras son fundamentales para tomar decisiones en los programas. A continuación veremos los tipos más comunes de condicionales:

1. **`if` (si)**:
   - El condicional `if` evalúa una expresión y, si es verdadera, ejecuta un bloque de código.
   - Ejemplo:
     ```javascript
     let edad = 18;
     if (edad >= 18) {
         console.log("Eres mayor de edad");
     }
     ```

2. **`if...else` (si...si no)**:
   - El condicional `if...else` ejecuta un bloque de código si la expresión es verdadera y otro bloque si es falsa.
   - Ejemplo:
     ```javascript
     let hora = 14;
     if (hora < 12) {
         console.log("Buenos días");
     } else {
         console.log("Buenas tardes");
     }
     ```

3. **`if...else if...else` (si...si no, si...si no)**:
   - Permite evaluar múltiples condiciones en orden.
   - Ejemplo:
     ```javascript
     let nota = 75;
     if (nota >= 90) {
         console.log("Excelente");
     } else if (nota >= 70) {
         console.log("Aprobado");
     } else {
         console.log("Reprobado");
     }
     ```

4. **Operador ternario (más desarrollado en la siguiente pregunta):**
   - Es una forma concisa de escribir un condicional `if...else`.
   - Sintaxis: `condición ? resultado_verdadero : resultado_falso`
   - Ejemplo:
     ```javascript
     let esMayor = edad >= 18 ? "Sí" : "No";
     console.log(`¿Es mayor de edad? ${esMayor}`);
     ```

5. **`switch` (interruptor)**:
![Switch](https://github.com/PaulaLuinaFernandez/M4C7/assets/152091955/58d80694-51c2-43cb-af69-426cc7812229)
   - Evalúa una expresión y ejecuta un bloque de código según el valor de esa expresión.
   - Útil cuando tienes múltiples opciones.
   - Ejemplo:
     ```javascript
     let diaSemana = 3;
     switch (diaSemana) {
         case 1:
             console.log("Lunes");
             break;
         case 2:
             console.log("Martes");
             break;
         // ...
         default:
             console.log("Día no válido");
     }
     ```

Los condicionales nos permiten controlar el flujo del programa y tomar decisiones basadas en diferentes situaciones.

# 5. Operador ternario
![Ternary_operator](https://github.com/PaulaLuinaFernandez/M4C7/assets/152091955/00f4a9f3-439e-4446-a80b-b22073dda11a)
Es una forma abreviada de escribir una instrucción condicional `if...else`. Es muy útil para asignar un valor a una variable o para decidir qué valor devolver en una expresión, basándose en una condición. La sintaxis del operador ternario es la siguiente:

```javascript
condición ? expresión_si_verdadero : expresión_si_falso;
```

Cómo funciona:

1. Se evalúa la `condición`.
2. Si la `condición` es **verdadera** (`true`), se ejecuta la `expresión_si_verdadero`.
3. Si la `condición` es **falsa** (`false`), se ejecuta la `expresión_si_falso`.

Es como una forma compacta de decir: "Si esta condición es verdadera, usa este valor; de lo contrario, usa este otro valor".

### Ejemplos de Operador Ternario:

1. **Asignación Básica**:
   - Asignar un valor a una variable basado en una condición.
   ```javascript
   let edad = 20;
   let esMayorDeEdad = (edad >= 18) ? "Sí" : "No";
   console.log(esMayorDeEdad); // Salida: "Sí"
   ```

2. **Decisión de Flujo**:
   - Decidir qué función ejecutar.
   ```javascript
   let puntuacion = 75;
   let resultado = (puntuacion >= 50) ? aprobar() : reprobar();
   function aprobar() { return "¡Aprobado!"; }
   function reprobar() { return "Inténtalo de nuevo"; }
   ```

3. **Anidación de Operadores Ternarios**:
   - Podemos anidar operadores ternarios para evaluar múltiples condiciones.
   ```javascript
   let temperatura = 26;
   let estadoDelTiempo = (temperatura > 30) ? "Hace calor" :
                         (temperatura < 20) ? "Hace frío" :
                         "Es un día agradable";
   console.log(estadoDelTiempo); // Salida: "Es un día agradable"
   ```

El operador ternario es una herramienta poderosa y concisa que puede hacer que nuestro código sea más legible y eficiente. Sin embargo, es importante no abusar de su uso, especialmente con anidaciones complejas, ya que puede hacer que el código sea difícil de leer y mantener. 

# 6. Diferencia entre una declaración de función y una expresión de función
![Function](https://github.com/PaulaLuinaFernandez/M4C7/assets/152091955/9d5ce7f7-b06d-48c7-9859-8892db6a4a62)
La diferencia entre una **declaración de función** y una **expresión de función** en JavaScript es sutil pero importante, y tiene que ver con el **hoisting** (elevación) y la forma en que se pueden utilizar en el código.

### Declaración de Función (Function Declaration)
Una declaración de función define una función con un nombre específico. Se declara usando la palabra clave `function` seguida del nombre de la función, paréntesis para los parámetros y un bloque de código entre llaves `{}`.

- **Hoisting**: Las declaraciones de funciones son elevadas al principio del ámbito en el que se definen, lo que significa que puedes llamar a la función antes de que aparezca en el código.
- **Sintaxis**:
  ```javascript
  function nombreDeLaFuncion(parametros) {
    // Código a ejecutar
  }
  ```
- **Ejemplo**:
  ```javascript
  // Llamada a la función antes de su declaración
  console.log(saludar('Pedro'));

  // Declaración de la función
  function saludar(nombre) {
    return `Hola, ${nombre}!`;
  }
  ```

### Expresión de Función (Function Expression)
Una expresión de función puede ser anónima o nombrada y se crea dentro de una expresión o asignación. La función se asigna a una variable y, a menudo, se utiliza en contextos donde se requieren valores que son funciones, como argumentos de otras funciones o como IIFEs (Immediately Invoked Function Expressions).

- **Hoisting**: Las expresiones de función no son elevadas. La variable que contiene la función se eleva, pero sin su definición, por lo que no puedes llamar a la función antes de su definición en el código.
- **Sintaxis**:
  ```javascript
  let nombreDeLaVariable = function(parametros) {
    // Código a ejecutar
  };
  ```
- **Ejemplo**:
  ```javascript
  // Expresión de función anónima asignada a una variable
  let despedida = function(nombre) {
    return `Adiós, ${nombre}!`;
  };

  // Llamada a la función después de su definición
  console.log(despedida('Laura'));
  ```

### Comparación y Ejemplos
- **Declaración de función**:
  ```javascript
  // Funciona debido al hoisting
  console.log(sumar(5, 3)); // Salida: 8

  function sumar(a, b) {
    return a + b;
  }
  ```
- **Expresión de función**:
  ```javascript
  // No funciona si se llama antes de su definición
  // console.log(restar(5, 3)); // Error: restar no está definido

  let restar = function(a, b) {
    return a - b;
  };

  // Funciona correctamente después de su definición
  console.log(restar(5, 3)); // Salida: 2
  ```

En resumen, la principal diferencia entre ambos es el **momento en que la función se hace disponible para su uso** debido al hoisting. Las declaraciones de funciones están disponibles en todo el ámbito en el que se definen, incluso antes de que se declaren. Las expresiones de función solo están disponibles después de que se han definido.

# 7. ¿Qué es la palabra clave "this" en JS?

La palabra clave `this` en JavaScript es un concepto fundamental que se refiere al contexto actual en el que se está ejecutando un código. Es un poco como un pronombre en un idioma natural, que cambia su significado según el contexto. En JavaScript, `this` siempre se refiere a un objeto, pero el objeto exacto al que se refiere puede cambiar dependiendo de cómo y dónde se llame.

### Contextos de `this`
Hay varios contextos en los que `this` puede ser utilizado:

1. **En el ámbito global**: Fuera de cualquier función, `this` se refiere al objeto global. En un navegador, esto sería `window`.
   ```javascript
   console.log(this.document === window.document); // true
   ```

2. **Dentro de una función**: El valor de `this` dentro de una función depende de cómo se llama a la función.
   - **Función regular**: En una función regular, `this` se refiere al objeto global si no se especifica lo contrario.
     ```javascript
     function mostrar() {
       console.log(this); // Se refiere al objeto global o undefined en modo estricto
     }
     mostrar();
     ```
   - **Método de un objeto**: Cuando `this` se usa dentro de un método de un objeto, se refiere al objeto que contiene el método.
     ```javascript
     const persona = {
       nombre: 'Ana',
       saludar: function() {
         console.log(`Hola, soy ${this.nombre}`);
       }
     };
     persona.saludar(); // Hola, soy Ana
     ```

3. **En un constructor**: Cuando se utiliza `new` para crear una instancia de un objeto, `this` se refiere a la nueva instancia que se está creando.
   ```javascript
   function Persona(nombre) {
     this.nombre = nombre;
   }
   const ana = new Persona('Ana');
   console.log(ana.nombre); // Ana
   ```

4. **Con `call`, `apply`, y `bind`**: Estos métodos de función cambian explícitamente el valor de `this`.
   - `call` y `apply` llaman a una función con un valor `this` específico.
     ```javascript
     function decirNombre() {
       console.log(this.nombre);
     }
     const usuario = { nombre: 'Carlos' };
     decirNombre.call(usuario); // Carlos
     ```
   - `bind` crea una nueva función con un valor `this` específico.
     ```javascript
     const usuario = { nombre: 'Luisa' };
     const saludar = function() {
       console.log(`Hola, soy ${this.nombre}`);
     }.bind(usuario);
     saludar(); // Hola, soy Luisa
     ```

5. **Arrow functions**: Las funciones flecha no tienen su propio `this`. En su lugar, capturan el valor de `this` del ámbito circundante en el momento en que se crean.
   ```javascript
   const equipo = {
     miembros: ['Ana', 'Carlos'],
     mostrarMiembros: function() {
       this.miembros.forEach((miembro) => {
         console.log(`${miembro} es parte del equipo y this es:`, this);
       });
     }
   };
   equipo.mostrarMiembros();
   // Ana es parte del equipo y this es: objeto equipo
   // Carlos es parte del equipo y this es: objeto equipo
   ```

### Importancia de `this`
La palabra clave `this` es crucial porque permite a las funciones acceder y manipular datos dentro del objeto con el que están asociadas, lo que hace que el código sea más reutilizable y modular.

![Javascript_2](https://github.com/PaulaLuinaFernandez/M4C7/assets/152091955/2aefbfd0-8d59-4706-81c8-5019349cd3ef)

