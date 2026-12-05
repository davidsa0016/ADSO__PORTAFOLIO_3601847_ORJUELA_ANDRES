# Taller 5: Pruebas de Escritorio en Logica de Programacion

**Asignatura:** Logica de Programacion

**Nombre del estudiante:** Andres David Orjuela

**Programa de formacion:** ADSO

**Ficha:** 3601847

**Centro de formacion:** SENA - CEET

**Instructor:** Diego Casallas


---

## Parte 1: Resumen

La prueba de escritorio es hacer a mano, en papel, lo mismo que haria el computador cuando ejecuta un algoritmo. Se hace paso a paso: se escoge un dato de prueba, se ejecuta cada instruccion en orden y se anota que valor va quedando en cada variable y que sale en la pantalla.

Segun el libro de Omar Ivan Trejos Buritica, un algoritmo que no ha pasado por una buena prueba de escritorio es solo un conjunto de ordenes que podria no tener sentido. El autor tambien dice que al hacerla no hay que razonar de mas, sino obedecer las ordenes tal como estan escritas, igual que un computador que no piensa.

Sirve para tres cosas: revisar que el algoritmo si haga lo que se pidio, encontrar errores antes de programar (es mas facil arreglarlos en papel que despues) y dejar claro como funciona el algoritmo.

Para hacerla se necesita el algoritmo, una tabla con las variables, un espacio para la pantalla, datos de prueba y mucha disciplina para no saltarse ninguna instruccion. Al final se compara lo que salio en la pantalla con lo que se esperaba. Si coincide, el algoritmo esta bien, y si no, hay un error que se debe corregir.

---

## Parte 2: Ejercicios

### Ejercicio 1: Area de un circulo

**Pseudocodigo:**

    Algoritmo Area_Circulo
    Variables
        Real: radio, area
        Real: pi = 3.1416
    Inicio
        Escriba "Digite el radio del circulo:"
        Lea radio
        area = pi * radio * radio
        Escriba "El area es: ", area
    Fin

**Prueba de escritorio (radio = 5):**

| Paso | Instruccion | Memoria (pi) | Memoria (radio) | Memoria (area) | Pantalla |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Inicio | 3.1416 | - | - | (vacia) |
| 2 | Escriba "Digite el radio del circulo:" | 3.1416 | - | - | "Digite el radio del circulo:" |
| 3 | Lea radio | 3.1416 | 5 | - | "Digite el radio del circulo:" |
| 4 | area = pi * radio * radio  (3.1416 * 5 * 5) | 3.1416 | 5 | 78.54 | "Digite el radio del circulo:" |
| 5 | Escriba "El area es: ", area | 3.1416 | 5 | 78.54 | "Digite el radio del circulo:"<br>"El area es: 78.54" |
| 6 | Fin | 3.1416 | 5 | 78.54 | "Digite el radio del circulo:"<br>"El area es: 78.54" |

**Conclusion:**

- Si cumple el objetivo. En la pantalla salio 78.54.
- Hecho a mano tambien da lo mismo: 3.1416 x 25 = 78.54. El resultado coincide.

---

### Ejercicio 2: Determinar el mayor de dos numeros

**Pseudocodigo:**

    Algoritmo Mayor_Dos_Numeros
    Variables
        Entero: a, b
    Inicio
        Escriba "Digite el primer numero:"
        Lea a
        Escriba "Digite el segundo numero:"
        Lea b
        Si a > b Entonces
            Escriba "El mayor es: ", a
        Sino
            Escriba "El mayor es: ", b
        Fin_Si
    Fin

**Prueba de escritorio (Caso 1: a = 10 y b = 7):**

| Paso | Instruccion | Memoria (a) | Memoria (b) | Pantalla |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Inicio | - | - | (vacia) |
| 2 | Escriba "Digite el primer numero:" | - | - | "Digite el primer numero:" |
| 3 | Lea a | 10 | - | "Digite el primer numero:" |
| 4 | Escriba "Digite el segundo numero:" | 10 | - | "Digite el primer numero:"<br>"Digite el segundo numero:" |
| 5 | Lea b | 10 | 7 | "Digite el primer numero:"<br>"Digite el segundo numero:" |
| 6 | Si a > b: se pregunta si 10 > 7, es Verdadero | 10 | 7 | "Digite el primer numero:"<br>"Digite el segundo numero:" |
| 7 | Escriba "El mayor es: ", a | 10 | 7 | "Digite el primer numero:"<br>"Digite el segundo numero:"<br>"El mayor es: 10" |
| 8 | Fin | 10 | 7 | "Digite el primer numero:"<br>"Digite el segundo numero:"<br>"El mayor es: 10" |

**Prueba de escritorio (Caso 2: a = 3 y b = 12):**

| Paso | Instruccion | Memoria (a) | Memoria (b) | Pantalla |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Inicio | - | - | (vacia) |
| 2 | Escriba "Digite el primer numero:" | - | - | "Digite el primer numero:" |
| 3 | Lea a | 3 | - | "Digite el primer numero:" |
| 4 | Escriba "Digite el segundo numero:" | 3 | - | "Digite el primer numero:"<br>"Digite el segundo numero:" |
| 5 | Lea b | 3 | 12 | "Digite el primer numero:"<br>"Digite el segundo numero:" |
| 6 | Si a > b: se pregunta si 3 > 12, es Falso | 3 | 12 | "Digite el primer numero:"<br>"Digite el segundo numero:" |
| 7 | Como es Falso se hace el Sino: Escriba "El mayor es: ", b | 3 | 12 | "Digite el primer numero:"<br>"Digite el segundo numero:"<br>"El mayor es: 12" |
| 8 | Fin | 3 | 12 | "Digite el primer numero:"<br>"Digite el segundo numero:"<br>"El mayor es: 12" |

**Prueba de escritorio (Caso extra, para la pregunta: a = 5 y b = 5):**

| Paso | Instruccion | Memoria (a) | Memoria (b) | Pantalla |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Inicio | - | - | (vacia) |
| 2 | Escriba "Digite el primer numero:" | - | - | "Digite el primer numero:" |
| 3 | Lea a | 5 | - | "Digite el primer numero:" |
| 4 | Escriba "Digite el segundo numero:" | 5 | - | "Digite el primer numero:"<br>"Digite el segundo numero:" |
| 5 | Lea b | 5 | 5 | "Digite el primer numero:"<br>"Digite el segundo numero:" |
| 6 | Si a > b: se pregunta si 5 > 5, es Falso | 5 | 5 | "Digite el primer numero:"<br>"Digite el segundo numero:" |
| 7 | Como es Falso se hace el Sino: Escriba "El mayor es: ", b | 5 | 5 | "Digite el primer numero:"<br>"Digite el segundo numero:"<br>"El mayor es: 5" |
| 8 | Fin | 5 | 5 | "Digite el primer numero:"<br>"Digite el segundo numero:"<br>"El mayor es: 5" |

**Conclusion:**

- Si cumple el objetivo. En el caso 1 salio 10 y en el caso 2 salio 12, los dos correctos.
- Si a es igual a b, la pregunta a > b es Falsa y se hace el Sino, que muestra b. Como los dos numeros son iguales (5 y 5), el resultado tambien es correcto, aunque el programa no avisa que son iguales.

---

### Ejercicio 3: Suma de los primeros N numeros

**Pseudocodigo:**

    Algoritmo Suma_N_Numeros
    Variables
        Entero: n, i, suma
    Inicio
        Escriba "Digite un numero entero positivo:"
        Lea n
        suma = 0
        Para i = 1 Hasta n Hacer
            suma = suma + i
        Fin_Para
        Escriba "La suma de 1 a ", n, " es: ", suma
    Fin

**Prueba de escritorio (Caso 1: n = 5):**

| Paso | Instruccion | Memoria (n) | Memoria (i) | Memoria (suma) | Pantalla |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Inicio | - | - | - | (vacia) |
| 2 | Escriba "Digite un numero entero positivo:" | - | - | - | "Digite un numero entero positivo:" |
| 3 | Lea n | 5 | - | - | "Digite un numero entero positivo:" |
| 4 | suma = 0 | 5 | - | 0 | "Digite un numero entero positivo:" |
| 5 | Para i = 1: suma = suma + i  (0 + 1) | 5 | 1 | 1 | "Digite un numero entero positivo:" |
| 6 | Para i = 2: suma = suma + i  (1 + 2) | 5 | 2 | 3 | "Digite un numero entero positivo:" |
| 7 | Para i = 3: suma = suma + i  (3 + 3) | 5 | 3 | 6 | "Digite un numero entero positivo:" |
| 8 | Para i = 4: suma = suma + i  (6 + 4) | 5 | 4 | 10 | "Digite un numero entero positivo:" |
| 9 | Para i = 5: suma = suma + i  (10 + 5) | 5 | 5 | 15 | "Digite un numero entero positivo:" |
| 10 | i pasa a 6, ya no se repite el Para | 5 | 5 | 15 | "Digite un numero entero positivo:" |
| 11 | Escriba "La suma de 1 a ", n, " es: ", suma | 5 | 5 | 15 | "Digite un numero entero positivo:"<br>"La suma de 1 a 5 es: 15" |
| 12 | Fin | 5 | 5 | 15 | "Digite un numero entero positivo:"<br>"La suma de 1 a 5 es: 15" |

**Prueba de escritorio (Caso extra, para la pregunta: n = 1):**

| Paso | Instruccion | Memoria (n) | Memoria (i) | Memoria (suma) | Pantalla |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Inicio | - | - | - | (vacia) |
| 2 | Escriba "Digite un numero entero positivo:" | - | - | - | "Digite un numero entero positivo:" |
| 3 | Lea n | 1 | - | - | "Digite un numero entero positivo:" |
| 4 | suma = 0 | 1 | - | 0 | "Digite un numero entero positivo:" |
| 5 | Para i = 1: suma = suma + i  (0 + 1) | 1 | 1 | 1 | "Digite un numero entero positivo:" |
| 6 | i pasa a 2, ya no se repite el Para | 1 | 1 | 1 | "Digite un numero entero positivo:" |
| 7 | Escriba "La suma de 1 a ", n, " es: ", suma | 1 | 1 | 1 | "Digite un numero entero positivo:"<br>"La suma de 1 a 1 es: 1" |
| 8 | Fin | 1 | 1 | 1 | "Digite un numero entero positivo:"<br>"La suma de 1 a 1 es: 1" |

**Conclusion:**

- Si cumple el objetivo. Con n = 5 el resultado es 15, que es 1 + 2 + 3 + 4 + 5.
- Con n = 1 el Para se repite una sola vez y la suma queda en 1, que tambien es correcto.
- Algo que note: si n fuera 0, el Para no se repetiria y la suma quedaria en 0.

---

### Ejercicio 4: Contar numeros pares e impares en un vector

**Pseudocodigo:**

    Algoritmo Contar_Pares_Impares
    Variables
        Entero: v[5], i, pares, impares
    Inicio
        Para i = 1 Hasta 5 Hacer
            Escriba "Digite el numero ", i, ":"
            Lea v[i]
        Fin_Para
        pares = 0
        impares = 0
        Para i = 1 Hasta 5 Hacer
            Si v[i] mod 2 = 0 Entonces
                pares = pares + 1
            Sino
                impares = impares + 1
            Fin_Si
        Fin_Para
        Escriba "Cantidad de pares: ", pares
        Escriba "Cantidad de impares: ", impares
    Fin

**Prueba de escritorio (v = [8, 3, 10, 7, 2]):**

| Paso | Instruccion | Memoria (i) | Memoria (v) | Memoria (pares) | Memoria (impares) | Pantalla |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Inicio | - | - | - | - | (vacia) |
| 2 | Para i = 1: Escriba "Digite el numero 1:" y Lea v[1] | 1 | [8, -, -, -, -] | - | - | "Digite el numero 1:" |
| 3 | Para i = 2: Escriba "Digite el numero 2:" y Lea v[2] | 2 | [8, 3, -, -, -] | - | - | "Digite el numero 1:"<br>"Digite el numero 2:" |
| 4 | Para i = 3: Escriba "Digite el numero 3:" y Lea v[3] | 3 | [8, 3, 10, -, -] | - | - | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:" |
| 5 | Para i = 4: Escriba "Digite el numero 4:" y Lea v[4] | 4 | [8, 3, 10, 7, -] | - | - | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:" |
| 6 | Para i = 5: Escriba "Digite el numero 5:" y Lea v[5] | 5 | [8, 3, 10, 7, 2] | - | - | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:" |
| 7 | pares = 0 | 5 | [8, 3, 10, 7, 2] | 0 | - | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:" |
| 8 | impares = 0 | 5 | [8, 3, 10, 7, 2] | 0 | 0 | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:" |
| 9 | Para i = 1: v[1] mod 2 = 8 mod 2 = 0, es par, pares = 1 | 1 | [8, 3, 10, 7, 2] | 1 | 0 | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:" |
| 10 | Para i = 2: v[2] mod 2 = 3 mod 2 = 1, es impar, impares = 1 | 2 | [8, 3, 10, 7, 2] | 1 | 1 | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:" |
| 11 | Para i = 3: v[3] mod 2 = 10 mod 2 = 0, es par, pares = 2 | 3 | [8, 3, 10, 7, 2] | 2 | 1 | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:" |
| 12 | Para i = 4: v[4] mod 2 = 7 mod 2 = 1, es impar, impares = 2 | 4 | [8, 3, 10, 7, 2] | 2 | 2 | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:" |
| 13 | Para i = 5: v[5] mod 2 = 2 mod 2 = 0, es par, pares = 3 | 5 | [8, 3, 10, 7, 2] | 3 | 2 | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:" |
| 14 | Escriba "Cantidad de pares: ", pares | 5 | [8, 3, 10, 7, 2] | 3 | 2 | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:"<br>"Cantidad de pares: 3" |
| 15 | Escriba "Cantidad de impares: ", impares | 5 | [8, 3, 10, 7, 2] | 3 | 2 | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:"<br>"Cantidad de pares: 3"<br>"Cantidad de impares: 2" |
| 16 | Fin | 5 | [8, 3, 10, 7, 2] | 3 | 2 | "Digite el numero 1:"<br>"Digite el numero 2:"<br>"Digite el numero 3:"<br>"Digite el numero 4:"<br>"Digite el numero 5:"<br>"Cantidad de pares: 3"<br>"Cantidad de impares: 2" |

**Conclusion:**

- Si cumple el objetivo. Hay 3 numeros pares (8, 10 y 2) y 2 impares (3 y 7).
- Eso es lo mismo que salio en la pantalla.

---

### Ejercicio 5: Validar contrasena con 3 intentos

**Pseudocodigo:**

    Algoritmo Login
    Variables
        Caracter: password[10]
        Entero: intentos
        Logico: acceso
    Inicio
        intentos = 0
        acceso = Falso
        Mientras intentos < 3 Y NO acceso Hacer
            Escriba "Digite la contrasena:"
            Lea password
            Si password = "12345" Entonces
                acceso = Verdadero
            Sino
                intentos = intentos + 1
                Escriba "Contrasena incorrecta. Intento ", intentos, " de 3"
            Fin_Si
        Fin_Mientras
        Si acceso Entonces
            Escriba "Bienvenido"
        Sino
            Escriba "Cuenta bloqueada"
        Fin_Si
    Fin

**Prueba de escritorio (Caso 1: el usuario escribe "12345" en el primer intento):**

| Paso | Instruccion | Memoria (intentos) | Memoria (acceso) | Memoria (password) | Pantalla |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Inicio | - | - | - | (vacia) |
| 2 | intentos = 0 | 0 | - | - | (vacia) |
| 3 | acceso = Falso | 0 | Falso | - | (vacia) |
| 4 | Mientras intentos < 3 Y NO acceso: (0 < 3) Y NO Falso es Verdadero | 0 | Falso | - | (vacia) |
| 5 | Escriba "Digite la contrasena:" | 0 | Falso | - | "Digite la contrasena:" |
| 6 | Lea password | 0 | Falso | "12345" | "Digite la contrasena:" |
| 7 | Si password = "12345" es Verdadero: acceso = Verdadero | 0 | Verdadero | "12345" | "Digite la contrasena:" |
| 8 | Mientras intentos < 3 Y NO acceso: (0 < 3) Y NO Verdadero es Falso, sale del Mientras | 0 | Verdadero | "12345" | "Digite la contrasena:" |
| 9 | Si acceso: es Verdadero | 0 | Verdadero | "12345" | "Digite la contrasena:" |
| 10 | Escriba "Bienvenido" | 0 | Verdadero | "12345" | "Digite la contrasena:"<br>"Bienvenido" |
| 11 | Fin | 0 | Verdadero | "12345" | "Digite la contrasena:"<br>"Bienvenido" |

**Prueba de escritorio (Caso 2: el usuario escribe "111", "222" y "333"):**

| Paso | Instruccion | Memoria (intentos) | Memoria (acceso) | Memoria (password) | Pantalla |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Inicio | - | - | - | (vacia) |
| 2 | intentos = 0 | 0 | - | - | (vacia) |
| 3 | acceso = Falso | 0 | Falso | - | (vacia) |
| 4 | Mientras intentos < 3 Y NO acceso: (0 < 3) Y NO Falso es Verdadero | 0 | Falso | - | (vacia) |
| 5 | Escriba "Digite la contrasena:" | 0 | Falso | - | "Digite la contrasena:" |
| 6 | Lea password | 0 | Falso | "111" | "Digite la contrasena:" |
| 7 | Si password = "12345" es Falso: intentos = intentos + 1 | 1 | Falso | "111" | "Digite la contrasena:" |
| 8 | Escriba "Contrasena incorrecta. Intento ", intentos, " de 3" | 1 | Falso | "111" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3" |
| 9 | Mientras intentos < 3 Y NO acceso: (1 < 3) Y NO Falso es Verdadero | 1 | Falso | "111" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3" |
| 10 | Escriba "Digite la contrasena:" | 1 | Falso | "111" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:" |
| 11 | Lea password | 1 | Falso | "222" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:" |
| 12 | Si password = "12345" es Falso: intentos = intentos + 1 | 2 | Falso | "222" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:" |
| 13 | Escriba "Contrasena incorrecta. Intento ", intentos, " de 3" | 2 | Falso | "222" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 2 de 3" |
| 14 | Mientras intentos < 3 Y NO acceso: (2 < 3) Y NO Falso es Verdadero | 2 | Falso | "222" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 2 de 3" |
| 15 | Escriba "Digite la contrasena:" | 2 | Falso | "222" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 2 de 3"<br>"Digite la contrasena:" |
| 16 | Lea password | 2 | Falso | "333" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 2 de 3"<br>"Digite la contrasena:" |
| 17 | Si password = "12345" es Falso: intentos = intentos + 1 | 3 | Falso | "333" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 2 de 3"<br>"Digite la contrasena:" |
| 18 | Escriba "Contrasena incorrecta. Intento ", intentos, " de 3" | 3 | Falso | "333" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 2 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 3 de 3" |
| 19 | Mientras intentos < 3 Y NO acceso: (3 < 3) Y NO Falso es Falso, sale del Mientras | 3 | Falso | "333" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 2 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 3 de 3" |
| 20 | Si acceso: es Falso | 3 | Falso | "333" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 2 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 3 de 3" |
| 21 | Se hace el Sino: Escriba "Cuenta bloqueada" | 3 | Falso | "333" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 2 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 3 de 3"<br>"Cuenta bloqueada" |
| 22 | Fin | 3 | Falso | "333" | "Digite la contrasena:"<br>"Contrasena incorrecta. Intento 1 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 2 de 3"<br>"Digite la contrasena:"<br>"Contrasena incorrecta. Intento 3 de 3"<br>"Cuenta bloqueada" |

**Conclusion:**

- Si cumple el objetivo.
- En el caso 1 aparece el mensaje Bienvenido, porque la contrasena fue correcta en el primer intento.
- En el caso 2 aparece Cuenta bloqueada, porque fallo las 3 veces y el contador intentos llego a 3.

---

## Reflexion final

Con este taller aprendi que la prueba de escritorio sirve para ver como funciona un programa por dentro, paso a paso. Al hacerla me di cuenta de que es facil equivocarse si uno se salta una instruccion, por eso hay que ir con calma y en orden. Tambien pude ver como van cambiando los valores en la memoria, por ejemplo el contador de intentos en el ejercicio de la contrasena. Creo que es importante hacerla antes de programar porque asi se encuentran los errores a tiempo y se ahorra trabajo despues. Me parece una buena costumbre para los programas que voy a hacer en el SENA.
