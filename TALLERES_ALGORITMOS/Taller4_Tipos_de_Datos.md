# Taller 4: Tipos de Datos en Logica de Programacion

**Asignatura:** Logica de Programacion

**Nombre del estudiante:** Andres David Orjuela

**Programa de formacion:** ADSO

**Ficha:** 3601847

**Centro de formacion:** SENA - CEET

**Instructor:** Diego Casallas


---

## Parte 1: Resumen

Cuando hacemos un programa necesitamos guardar datos, como edades, notas, nombres o precios. Para eso se usan las variables. El libro de Omar Ivan Trejos Buritica dice que las variables son como cajitas de diferentes tamanos, y por eso hay que decirle al computador que clase de dato va a guardar cada una antes de usarla.

Los tipos de datos que vimos son cinco. **Entero** es para numeros sin decimales, como la edad. **Real** es para numeros con decimales, como un precio o una nota. **Caracter** es para una sola letra o simbolo. **Cadena** es para textos mas largos, como un nombre. **Logico** es para Verdadero o Falso, y sirve para tomar decisiones.

Tambien aprendi que escoger bien el tipo cambia el resultado. Por ejemplo, 7 dividido entre 2 da 3 si las variables son Entero, pero da 3.5 si son Real. Y por dentro del computador cada tecla tiene un numero, por ejemplo la A es 65 y la a es 97.

Por eso es importante pensar bien el tipo de dato antes de programar: si uso uno equivocado, el programa puede dar resultados malos o perder informacion.

---

## Parte 2: Ejercicios

### Ejercicio 1: Calcular el area de un triangulo

**Enunciado:** Leer la base y la altura de un triangulo, y calcular su area (formula: base x altura / 2).

**Justificacion de los tipos de datos y respuestas a las preguntas:**

- Para la base y la altura uso **Real** (numeros con decimales), porque las medidas pueden tener decimales, por ejemplo 4.5 cm.
- Para el area tambien uso **Real**, porque al dividir entre 2 puede quedar con decimales (3 x 5 / 2 = 7.5).

**Pseudocodigo:**

    Algoritmo Area_Triangulo
    Variables
        Real: base, altura, area
    Inicio
        Escriba "Digite la base del triangulo:"
        Lea base
        Escriba "Digite la altura del triangulo:"
        Lea altura
        area = base * altura / 2
        Escriba "El area del triangulo es: ", area
    Fin

**PSeInt:**

    Algoritmo Area_Triangulo
        //Variables
        Definir base, altura, area Como Real;
        //Inicio
        Escribir "Digite la base del triangulo:";
        Leer base;
        Escribir "Digite la altura del triangulo:";
        Leer altura;
        area <- base * altura / 2;
        Escribir "El area del triangulo es: ", area;
    FinAlgoritmo

**Explicacion:**

- Creo tres variables de tipo **Real**: la base, la altura y el area.
- El programa pide la base y la altura, y calcula el area multiplicando la base por la altura y dividiendo entre 2.
- Al final muestra el area en pantalla.

---

### Ejercicio 2: Determinar si un numero es positivo

**Enunciado:** Leer un numero y determinar si es positivo. Mostrar un mensaje.

**Justificacion de los tipos de datos y respuestas a las preguntas:**

- Para el numero uso **Real**, asi sirve con numeros normales y con decimales (por ejemplo 2.5 o -0.3).
- Si uso una variable **Logico** llamada es_positivo. Esa variable solo guarda Verdadero o Falso, y la uso para guardar si el numero es mayor que 0 o no.

**Pseudocodigo:**

    Algoritmo Numero_Positivo
    Variables
        Real: numero
        Logico: es_positivo
    Inicio
        Escriba "Digite un numero:"
        Lea numero
        es_positivo = (numero > 0)
        Si es_positivo Entonces
            Escriba "El numero es positivo."
        Sino
            Escriba "El numero NO es positivo."
        Fin_Si
    Fin

**PSeInt:**

    Algoritmo Numero_Positivo
        //Variables
        Definir numero Como Real;
        Definir es_positivo Como Logico;
        //Inicio
        Escribir "Digite un numero:";
        Leer numero;
        es_positivo <- (numero > 0);
        Si es_positivo Entonces
            Escribir "El numero es positivo.";
        SiNo
            Escribir "El numero NO es positivo.";
        FinSi
    FinAlgoritmo

**Explicacion:**

- La variable numero es **Real** y es_positivo es **Logico**.
- A es_positivo se le guarda Verdadero si el numero es mayor que 0, y Falso si no lo es.
- Con el Si se muestra el mensaje que corresponde. Si el numero es 0, tambien dice que NO es positivo.

---

### Ejercicio 3: Convertir una letra a mayuscula

**Enunciado:** Leer una letra minuscula y convertirla a mayuscula usando el codigo ASCII (restar 32).

**Justificacion de los tipos de datos y respuestas a las preguntas:**

- Para la letra uso **Caracter**, porque guarda una sola letra o simbolo.
- Si el usuario escribe un numero en vez de una letra, restarle 32 no tiene sentido y saldria un simbolo raro. Por eso en PSeInt reviso que sea una letra minuscula y, si no lo es, muestro un mensaje de error.

**Pseudocodigo:**

    Algoritmo Letra_Mayuscula
    Variables
        Caracter: letra, letra_mayuscula
    Inicio
        Escriba "Digite una letra minuscula:"
        Lea letra
        // la a vale 97 y la A vale 65, entonces 97 - 32 = 65
        letra_mayuscula = letra - 32
        Escriba "La letra en mayuscula es: ", letra_mayuscula
    Fin

**PSeInt:**

    Algoritmo Letra_Mayuscula
        //Variables
        Definir letra Como Caracter;
        //Inicio
        Escribir "Digite una letra minuscula:";
        Leer letra;
        //En PSeInt no se puede restar 32 a una letra, por eso uso Mayusculas
        //Si la letra cambia al pasarla a mayuscula, entonces era una letra minuscula
        Si letra = Minusculas(letra) Y letra <> Mayusculas(letra) Entonces
            Escribir "La letra en mayuscula es: ", Mayusculas(letra);
        SiNo
            Escribir "Error: debe digitar una letra minuscula.";
        FinSi
    FinAlgoritmo

**Explicacion:**

- En el computador cada letra tiene un numero. La a minuscula vale 97 y la A mayuscula vale 65, o sea que hay 32 de diferencia.
- En el pseudocodigo se le resta 32 a la letra. En PSeInt no se le puede restar un numero a una letra, entonces uso Mayusculas(), que la cambia a mayuscula.
- Para saber si escribieron una letra minuscula, miro si cambia al pasarla a mayuscula. Un numero o un simbolo no cambia y entonces muestro el error.

---

### Ejercicio 4: Calcular el promedio de tres notas

**Enunciado:** Leer tres notas (pueden tener decimales) y calcular su promedio.

**Justificacion de los tipos de datos y respuestas a las preguntas:**

- Para las notas uso **Real**, porque pueden tener decimales (por ejemplo 3.5).
- Para el promedio tambien uso **Real**, porque al dividir entre 3 casi siempre quedan decimales (10 / 3 = 3.33).

**Pseudocodigo:**

    Algoritmo Promedio_Tres_Notas
    Variables
        Real: nota1, nota2, nota3, promedio
    Inicio
        Escriba "Digite la primera nota:"
        Lea nota1
        Escriba "Digite la segunda nota:"
        Lea nota2
        Escriba "Digite la tercera nota:"
        Lea nota3
        promedio = (nota1 + nota2 + nota3) / 3
        Escriba "El promedio es: ", promedio
    Fin

**PSeInt:**

    Algoritmo Promedio_Tres_Notas
        //Variables
        Definir nota1, nota2, nota3, promedio Como Real;
        //Inicio
        Escribir "Digite la primera nota:";
        Leer nota1;
        Escribir "Digite la segunda nota:";
        Leer nota2;
        Escribir "Digite la tercera nota:";
        Leer nota3;
        promedio <- (nota1 + nota2 + nota3) / 3;
        Escribir "El promedio es: ", promedio;
    FinAlgoritmo

**Explicacion:**

- Creo cuatro variables de tipo **Real**: las tres notas y el promedio.
- Se suman las tres notas dentro del parentesis y el resultado se divide entre 3.
- El parentesis es importante: si no lo pongo, solo se dividiria la ultima nota entre 3.

---

### Ejercicio 5: Validar si un usuario puede votar

**Enunciado:** Leer la edad de una persona y determinar si puede votar (mayor o igual a 18 anos). Mostrar un mensaje.

**Justificacion de los tipos de datos y respuestas a las preguntas:**

- Para la edad uso **Entero** (numeros sin decimales), porque la edad en anos es un numero completo.
- Si uso una variable **Logico** llamada puede_votar, que guarda Verdadero si la edad es 18 o mas, y Falso si no. Asi el Si queda mas facil de leer.

**Pseudocodigo:**

    Algoritmo Puede_Votar
    Variables
        Entero: edad
        Logico: puede_votar
    Inicio
        Escriba "Digite su edad:"
        Lea edad
        puede_votar = (edad >= 18)
        Si puede_votar Entonces
            Escriba "Puede votar."
        Sino
            Escriba "No puede votar todavia."
        Fin_Si
    Fin

**PSeInt:**

    Algoritmo Puede_Votar
        //Variables
        Definir edad Como Entero;
        Definir puede_votar Como Logico;
        //Inicio
        Escribir "Digite su edad:";
        Leer edad;
        puede_votar <- (edad >= 18);
        Si puede_votar Entonces
            Escribir "Puede votar.";
        SiNo
            Escribir "No puede votar todavia.";
        FinSi
    FinAlgoritmo

**Explicacion:**

- La variable edad es **Entero** y puede_votar es **Logico**.
- La comparacion edad >= 18 da Verdadero si la persona tiene 18 anos o mas.
- Segun ese resultado se muestra el mensaje que corresponde.

---

### Ejercicio 6: Concatenar nombre y apellido

**Enunciado:** Leer el nombre y el apellido de una persona, y mostrar el nombre completo.

**Justificacion de los tipos de datos y respuestas a las preguntas:**

- Uso **Cadena** (texto), porque un nombre tiene varias letras y un Caracter solo guarda una.
- Para unir dos textos se usa el signo **+**. Entre el nombre y el apellido hay que poner un espacio, que se escribe entre comillas: " ".

**Pseudocodigo:**

    Algoritmo Nombre_Completo
    Variables
        Cadena: nombre, apellido, nombre_completo
    Inicio
        Escriba "Digite su nombre:"
        Lea nombre
        Escriba "Digite su apellido:"
        Lea apellido
        nombre_completo = nombre + " " + apellido
        Escriba "Su nombre completo es: ", nombre_completo
    Fin

**PSeInt:**

    Algoritmo Nombre_Completo
        //Variables
        Definir nombre, apellido, nombre_completo Como Cadena;
        //Inicio
        Escribir "Digite su nombre:";
        Leer nombre;
        Escribir "Digite su apellido:";
        Leer apellido;
        nombre_completo <- nombre + " " + apellido;
        Escribir "Su nombre completo es: ", nombre_completo;
    FinAlgoritmo

**Explicacion:**

- Creo tres variables de tipo **Cadena** (texto).
- Con nombre + " " + apellido se pegan los dos textos dejando un espacio en medio.
- Si el nombre es "Juan" y el apellido es "Perez", queda "Juan Perez".

---

### Ejercicio 7: Diferencia entre aritmetica entera y real

**Enunciado:** Realizar a = 10 / 3 (con variables enteras) y b = 10.0 / 3.0 (con variables reales) y mostrar los resultados.

**Justificacion de los tipos de datos y respuestas a las preguntas:**

- La diferencia es que a da **3** y b da **3.3333...**
- Pasa porque una variable Entero no guarda decimales (los pierde) y una variable Real si los guarda.
- En PSeInt la division siempre da decimales, entonces uso Trunc() para quitarselos al resultado de a.

**Pseudocodigo:**

    Algoritmo Diferencia_Entero_Real
    Variables
        Entero: a
        Real: b
    Inicio
        a = 10 / 3
        b = 10.0 / 3.0
        Escriba "Resultado con enteros: ", a
        Escriba "Resultado con reales: ", b
    Fin

**PSeInt:**

    Algoritmo Diferencia_Entero_Real
        //Variables
        Definir a Como Entero;
        Definir b Como Real;
        //Inicio
        //Trunc le quita los decimales al resultado
        a <- Trunc(10 / 3);
        b <- 10.0 / 3.0;
        Escribir "Resultado con enteros: ", a;
        Escribir "Resultado con reales: ", b;
    FinAlgoritmo

**Explicacion:**

- a es **Entero**, por eso 10 / 3 queda en 3 (se pierden los decimales).
- b es **Real**, por eso 10.0 / 3.0 queda en 3.3333333333.
- Esto muestra por que hay que escoger bien el tipo de variable: si necesito los decimales, tengo que usar Real.

---

### Ejercicio 8: Calcular el salario neto

**Enunciado:** Leer el salario bruto de un empleado y el porcentaje de descuento (ej: 0.10 para 10%). Calcular y mostrar el salario neto.

**Justificacion de los tipos de datos y respuestas a las preguntas:**

- Uso **Real** para el salario y para el descuento, porque el descuento tiene decimales (0.10) y el salario puede tener centavos.
- Si el usuario escribe 10 en vez de 0.10, el programa descontaria 10 veces el salario y el resultado saldria negativo (2000 - 2000 x 10 = -18000). Lo arreglo con un Si: si el descuento es mayor que 1, lo divido entre 100.

**Pseudocodigo:**

    Algoritmo Salario_Neto
    Variables
        Real: salario_bruto, descuento, salario_neto
    Inicio
        Escriba "Digite el salario bruto:"
        Lea salario_bruto
        Escriba "Digite el descuento (ej: 0.10 para 10%):"
        Lea descuento
        Si descuento > 1 Entonces
            descuento = descuento / 100
        Fin_Si
        salario_neto = salario_bruto - (salario_bruto * descuento)
        Escriba "El salario neto es: ", salario_neto
    Fin

**PSeInt:**

    Algoritmo Salario_Neto
        //Variables
        Definir salario_bruto, descuento, salario_neto Como Real;
        //Inicio
        Escribir "Digite el salario bruto:";
        Leer salario_bruto;
        Escribir "Digite el descuento (ej: 0.10 para 10%):";
        Leer descuento;
        //Si escribieron 10 en vez de 0.10, lo arreglo
        Si descuento > 1 Entonces
            descuento <- descuento / 100;
        FinSi
        salario_neto <- salario_bruto - (salario_bruto * descuento);
        Escribir "El salario neto es: ", salario_neto;
    FinAlgoritmo

**Explicacion:**

- Las tres variables son **Real**.
- Lo que se descuenta es el salario bruto por el descuento, y eso se le resta al salario bruto.
- El Si descuento > 1 arregla el error de escribir 10 en vez de 0.10.

---

### Ejercicio 9: Determinar si un caracter es una vocal

**Enunciado:** Leer un caracter y determinar si es una vocal (a, e, i, o, u). Mostrar un mensaje.

**Justificacion de los tipos de datos y respuestas a las preguntas:**

- Uso **Caracter**, porque se lee una sola letra. Tambien uso una variable **Logico** llamada es_vocal, que guarda Verdadero si es vocal y Falso si no.
- Comparo la letra con cada vocal usando la palabra O: si es a, o e, o i, o o, o u, entonces es vocal. Antes la paso a minuscula para que tambien sirva con mayusculas.

**Pseudocodigo:**

    Algoritmo Es_Vocal
    Variables
        Caracter: letra
        Logico: es_vocal
    Inicio
        Escriba "Digite un caracter:"
        Lea letra
        es_vocal = (letra = 'a') O (letra = 'e') O (letra = 'i') O (letra = 'o') O (letra = 'u')
        Si es_vocal Entonces
            Escriba "El caracter es una vocal."
        Sino
            Escriba "El caracter NO es una vocal."
        Fin_Si
    Fin

**PSeInt:**

    Algoritmo Es_Vocal
        //Variables
        Definir letra Como Caracter;
        Definir es_vocal Como Logico;
        //Inicio
        Escribir "Digite un caracter:";
        Leer letra;
        //La paso a minuscula para que sirva con A y con a
        letra <- Minusculas(letra);
        es_vocal <- (letra = "a") O (letra = "e") O (letra = "i") O (letra = "o") O (letra = "u");
        Si es_vocal Entonces
            Escribir "El caracter es una vocal.";
        SiNo
            Escribir "El caracter NO es una vocal.";
        FinSi
    FinAlgoritmo

**Explicacion:**

- La variable letra es **Caracter** y es_vocal es **Logico**.
- Con la O basta con que una de las cinco comparaciones sea verdadera para que es_vocal quede en Verdadero.
- Uso Minusculas() para que la E y la e se traten igual.

---

### Ejercicio 10: Calcular el factorial de un numero

**Enunciado:** Leer un numero entero positivo y calcular su factorial (ej: 5! = 120). Mostrar el resultado.

**Justificacion de los tipos de datos y respuestas a las preguntas:**

- El numero n y el contador i son **Entero**. El factorial lo guardo en **Real**, porque el resultado crece muy rapido: 10! = 3628800 y 20! ya es 2432902008176640000.
- Si el numero es muy grande, una variable Entero se queda corta (desde 13! ya no le cabe el resultado) y el programa daria un valor malo. Por eso uso Real, que guarda numeros mas grandes.

**Pseudocodigo:**

    Algoritmo Factorial
    Variables
        Entero: n, i
        Real: factorial
    Inicio
        Escriba "Digite un numero entero positivo:"
        Lea n
        factorial = 1
        Para i = 2 Hasta n Hacer
            factorial = factorial * i
        Fin_Para
        Escriba "El factorial de ", n, " es: ", factorial
    Fin

**PSeInt:**

    Algoritmo Factorial
        //Variables
        Definir n, i Como Entero;
        Definir factorial Como Real;
        //Inicio
        Escribir "Digite un numero entero positivo:";
        Leer n;
        factorial <- 1;
        Para i <- 2 Hasta n Con Paso 1 Hacer
            factorial <- factorial * i;
        FinPara
        Escribir "El factorial de ", n, " es: ", factorial;
    FinAlgoritmo

**Explicacion:**

- La variable factorial empieza en 1, porque multiplicar por 1 no cambia el resultado.
- El Para repite desde 2 hasta n, y en cada vuelta multiplica factorial por el valor de i.
- Si n es 0 o 1, el Para no se repite y queda 1, que es lo correcto (0! = 1 y 1! = 1).

---

## Reflexion final

Con este taller aprendi que antes de escribir un programa hay que pensar que tipo de dato necesita cada variable. Al principio me parecia que todos los numeros se guardaban igual, pero me di cuenta de que si el numero tiene decimales y uso Entero, los decimales se pierden y el resultado sale mal. como pasaria con el promedio de las notas o con el salario. Tambien entendi para que sirve la variable Logico, porque ayuda a que las decisiones del programa queden mas claras. Creo que es importante hacerlo bien desde el principio porque asi el programa funciona correctamente y no hay que arreglarlo despues. Esto me va a servir cuando empiece a programar en un lenguaje de verdad.
