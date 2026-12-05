# Taller 3: Manejo de Arrays en Logica de Programacion

**Asignatura:** Logica de Programacion

**Nombre del estudiante:** Andres David Orjuela

**Programa de formacion:** ADSO

**Ficha:** 3601847

**Centro de formacion:** SENA - CEET

**Instructor:** Diego Casallas


---

## Parte 1: Resumen

Un arreglo es una forma de guardar muchos datos del mismo tipo bajo un solo nombre. En vez de crear una variable distinta para cada nota o cada numero, se crea una sola y cada dato queda guardado en una posicion. Segun el libro de Omar Ivan Trejos Buritica, cada dato se encuentra por su posicion contando desde el primero, igual que en una fila del banco cuando el cajero llama a la quinta persona.

Las caracteristicas principales de un arreglo son estas: todos los datos son del mismo tipo (por ejemplo, todos enteros), tiene un nombre, se define de cuantos espacios va a ser y cada espacio se busca con un numero de posicion que se llama indice. El libro tambien recomienda no hacerlos mas grandes de lo que se necesita, para no gastar memoria de mas.

Hay dos clases de arreglos. El vector es como una sola fila de casillas, y para encontrar un dato solo se necesita un numero, por ejemplo notas(3). La matriz es como una tabla con filas y columnas, y para encontrar un dato se necesitan dos numeros, la fila y la columna, por ejemplo tabla(2,3). Esa es la diferencia: el vector usa una posicion y la matriz usa dos.

Los arreglos se recorren con la instruccion Para, que repite los pasos una vez por cada posicion. Esto ahorra mucho trabajo cuando hay muchos datos, porque se escribe una sola vez lo que hay que hacer con cada uno.

---

## Parte 2: Ejercicios

### Nivel Basico (Vectores)

#### Ejercicio 1: Llenar y mostrar un vector

**Enunciado:** Leer 8 numeros enteros en un vector y mostrarlos en pantalla en el mismo orden en que fueron ingresados.

**Codigo:**

    Algoritmo Ejercicio1
        Definir v, i Como Entero
        Dimension v(8)

        Para i <- 1 Hasta 8 Con Paso 1 Hacer
            Escribir "Digite el numero ", i, ":"
            Leer v(i)
        FinPara

        Escribir "Los numeros ingresados son:"
        Para i <- 1 Hasta 8 Con Paso 1 Hacer
            Escribir Sin Saltar v(i), " "
        FinPara
        Escribir ""
    FinAlgoritmo

---

#### Ejercicio 2: Suma de un vector

**Enunciado:** Leer 6 numeros reales en un vector y calcular la suma de todos sus elementos. Mostrar el resultado.

**Codigo:**

    Algoritmo Ejercicio2
        Definir v, suma Como Real
        Definir i Como Entero
        Dimension v(6)

        suma <- 0
        Para i <- 1 Hasta 6 Con Paso 1 Hacer
            Escribir "Digite el numero real ", i, ":"
            Leer v(i)
            suma <- suma + v(i)
        FinPara

        Escribir "La suma de los elementos es: ", suma
    FinAlgoritmo

---

#### Ejercicio 3: Contar numeros pares

**Enunciado:** Leer 10 numeros enteros en un vector y contar cuantos son pares y cuantos son impares. Mostrar ambos resultados.

**Codigo:**

    Algoritmo Ejercicio3
        Definir v, i, pares, impares Como Entero
        Dimension v(10)

        pares <- 0
        impares <- 0
        Para i <- 1 Hasta 10 Con Paso 1 Hacer
            Escribir "Digite el numero ", i, ":"
            Leer v(i)
            Si v(i) MOD 2 = 0 Entonces
                pares <- pares + 1
            SiNo
                impares <- impares + 1
            FinSi
        FinPara

        Escribir "Cantidad de pares: ", pares
        Escribir "Cantidad de impares: ", impares
    FinAlgoritmo

---

#### Ejercicio 4: Promedio de un vector

**Enunciado:** Leer 5 notas (reales) en un vector y calcular su promedio. Mostrar el promedio.

**Codigo:**

    Algoritmo Ejercicio4
        Definir notas, suma, promedio Como Real
        Definir i Como Entero
        Dimension notas(5)

        suma <- 0
        Para i <- 1 Hasta 5 Con Paso 1 Hacer
            Escribir "Digite la nota ", i, ":"
            Leer notas(i)
            suma <- suma + notas(i)
        FinPara

        promedio <- suma / 5
        Escribir "El promedio es: ", promedio
    FinAlgoritmo

---

#### Ejercicio 5: Mostrar en orden inverso

**Enunciado:** Leer 7 numeros enteros en un vector y mostrarlos en pantalla en orden inverso (del ultimo al primero).

**Codigo:**

    Algoritmo Ejercicio5
        Definir v, i Como Entero
        Dimension v(7)

        Para i <- 1 Hasta 7 Con Paso 1 Hacer
            Escribir "Digite el numero ", i, ":"
            Leer v(i)
        FinPara

        Escribir "Los numeros en orden inverso son:"
        Para i <- 7 Hasta 1 Con Paso -1 Hacer
            Escribir Sin Saltar v(i), " "
        FinPara
        Escribir ""
    FinAlgoritmo

---

### Nivel Intermedio (Vectores con logica)

#### Ejercicio 6: Buscar el menor

**Enunciado:** Leer 8 numeros enteros en un vector y determinar cual es el menor y en que posicion se encuentra.

**Codigo:**

    Algoritmo Ejercicio6
        Definir v, i, menor, posicion Como Entero
        Dimension v(8)

        Para i <- 1 Hasta 8 Con Paso 1 Hacer
            Escribir "Digite el numero ", i, ":"
            Leer v(i)
        FinPara

        menor <- v(1)
        posicion <- 1
        Para i <- 2 Hasta 8 Con Paso 1 Hacer
            Si v(i) < menor Entonces
                menor <- v(i)
                posicion <- i
            FinSi
        FinPara

        Escribir "El menor es ", menor, " y esta en la posicion ", posicion
    FinAlgoritmo

---

#### Ejercicio 7: Contar un valor especifico

**Enunciado:** Leer 10 numeros enteros en un vector, luego leer un numero adicional y determinar cuantas veces aparece ese numero en el vector.

**Codigo:**

    Algoritmo Ejercicio7
        Definir v, i, buscado, cantidad Como Entero
        Dimension v(10)

        Para i <- 1 Hasta 10 Con Paso 1 Hacer
            Escribir "Digite el numero ", i, ":"
            Leer v(i)
        FinPara

        Escribir "Digite el numero a contar:"
        Leer buscado

        cantidad <- 0
        Para i <- 1 Hasta 10 Con Paso 1 Hacer
            Si v(i) = buscado Entonces
                cantidad <- cantidad + 1
            FinSi
        FinPara

        Escribir "El numero ", buscado, " aparece ", cantidad, " vez(veces)"
    FinAlgoritmo

---

#### Ejercicio 8: Vector de factoriales

**Enunciado:** Leer 5 numeros enteros en un vector y calcular el factorial de cada uno, almacenandolos en otro vector. Mostrar ambos vectores.

**Codigo:**

    Algoritmo Ejercicio8
        Definir v, i, j Como Entero
        Definir fact Como Real
        Dimension v(5), fact(5)

        Para i <- 1 Hasta 5 Con Paso 1 Hacer
            Escribir "Digite el numero entero (>= 0) ", i, ":"
            Leer v(i)
        FinPara

        Para i <- 1 Hasta 5 Con Paso 1 Hacer
            fact(i) <- 1
            Para j <- 2 Hasta v(i) Con Paso 1 Hacer
                fact(i) <- fact(i) * j
            FinPara
        FinPara

        Escribir "Vector original:"
        Para i <- 1 Hasta 5 Con Paso 1 Hacer
            Escribir Sin Saltar v(i), " "
        FinPara
        Escribir ""

        Escribir "Vector de factoriales:"
        Para i <- 1 Hasta 5 Con Paso 1 Hacer
            Escribir Sin Saltar fact(i), " "
        FinPara
        Escribir ""
    FinAlgoritmo

---

#### Ejercicio 9: Invertir un vector

**Enunciado:** Leer 6 numeros enteros en un vector y crear un nuevo vector con los elementos en orden inverso. Mostrar ambos vectores.

**Codigo:**

    Algoritmo Ejercicio9
        Definir v, inv, i Como Entero
        Dimension v(6), inv(6)

        Para i <- 1 Hasta 6 Con Paso 1 Hacer
            Escribir "Digite el numero ", i, ":"
            Leer v(i)
        FinPara

        Para i <- 1 Hasta 6 Con Paso 1 Hacer
            inv(i) <- v(7 - i)
        FinPara

        Escribir "Vector original:"
        Para i <- 1 Hasta 6 Con Paso 1 Hacer
            Escribir Sin Saltar v(i), " "
        FinPara
        Escribir ""

        Escribir "Vector invertido:"
        Para i <- 1 Hasta 6 Con Paso 1 Hacer
            Escribir Sin Saltar inv(i), " "
        FinPara
        Escribir ""
    FinAlgoritmo

---

#### Ejercicio 10: Suma de vectores

**Enunciado:** Leer dos vectores de 5 elementos cada uno y crear un tercer vector que contenga la suma de los elementos correspondientes. Mostrar el vector resultante.

**Codigo:**

    Algoritmo Ejercicio10
        Definir a, b, c, i Como Entero
        Dimension a(5), b(5), c(5)

        Escribir "Primer vector:"
        Para i <- 1 Hasta 5 Con Paso 1 Hacer
            Escribir "a(", i, "):"
            Leer a(i)
        FinPara

        Escribir "Segundo vector:"
        Para i <- 1 Hasta 5 Con Paso 1 Hacer
            Escribir "b(", i, "):"
            Leer b(i)
        FinPara

        Para i <- 1 Hasta 5 Con Paso 1 Hacer
            c(i) <- a(i) + b(i)
        FinPara

        Escribir "Vector suma:"
        Para i <- 1 Hasta 5 Con Paso 1 Hacer
            Escribir Sin Saltar c(i), " "
        FinPara
        Escribir ""
    FinAlgoritmo

---

### Nivel Avanzado (Matrices)

#### Ejercicio 11: Llenar y mostrar una matriz

**Enunciado:** Leer una matriz de 3x3 (9 numeros enteros) y mostrarla en pantalla en forma de tabla.

**Codigo:**

    Algoritmo Ejercicio11
        Definir m, i, j Como Entero
        Dimension m(3,3)

        Para i <- 1 Hasta 3 Con Paso 1 Hacer
            Para j <- 1 Hasta 3 Con Paso 1 Hacer
                Escribir "Digite el valor para [", i, "][", j, "]:"
                Leer m(i,j)
            FinPara
        FinPara

        Escribir "La matriz ingresada es:"
        Para i <- 1 Hasta 3 Con Paso 1 Hacer
            Para j <- 1 Hasta 3 Con Paso 1 Hacer
                Escribir Sin Saltar m(i,j), "   "
            FinPara
            Escribir ""
        FinPara
    FinAlgoritmo

---

#### Ejercicio 12: Suma de filas y columnas

**Enunciado:** Leer una matriz de 4x4 y calcular la suma de cada fila y la suma de cada columna. Mostrar los resultados.

**Codigo:**

    Algoritmo Ejercicio12
        Definir m, i, j, sumaFila, sumaCol Como Entero
        Dimension m(4,4)

        Para i <- 1 Hasta 4 Con Paso 1 Hacer
            Para j <- 1 Hasta 4 Con Paso 1 Hacer
                Escribir "Digite el valor para [", i, "][", j, "]:"
                Leer m(i,j)
            FinPara
        FinPara

        Escribir "Suma de cada fila:"
        Para i <- 1 Hasta 4 Con Paso 1 Hacer
            sumaFila <- 0
            Para j <- 1 Hasta 4 Con Paso 1 Hacer
                sumaFila <- sumaFila + m(i,j)
            FinPara
            Escribir "Fila ", i, ": ", sumaFila
        FinPara

        Escribir "Suma de cada columna:"
        Para j <- 1 Hasta 4 Con Paso 1 Hacer
            sumaCol <- 0
            Para i <- 1 Hasta 4 Con Paso 1 Hacer
                sumaCol <- sumaCol + m(i,j)
            FinPara
            Escribir "Columna ", j, ": ", sumaCol
        FinPara
    FinAlgoritmo

---

#### Ejercicio 13: Buscar un valor en una matriz

**Enunciado:** Leer una matriz de 3x3, luego leer un numero adicional y determinar si ese numero se encuentra en la matriz y en que posicion (fila, columna).

**Codigo:**

    Algoritmo Ejercicio13
        Definir m, i, j, buscado Como Entero
        Definir encontrado Como Logico
        Dimension m(3,3)

        Para i <- 1 Hasta 3 Con Paso 1 Hacer
            Para j <- 1 Hasta 3 Con Paso 1 Hacer
                Escribir "Digite el valor para [", i, "][", j, "]:"
                Leer m(i,j)
            FinPara
        FinPara

        Escribir "Digite el numero a buscar:"
        Leer buscado

        encontrado <- Falso
        Para i <- 1 Hasta 3 Con Paso 1 Hacer
            Para j <- 1 Hasta 3 Con Paso 1 Hacer
                Si m(i,j) = buscado Entonces
                    Escribir "Encontrado en la fila ", i, ", columna ", j
                    encontrado <- Verdadero
                FinSi
            FinPara
        FinPara

        Si encontrado = Falso Entonces
            Escribir "El numero ", buscado, " no se encuentra en la matriz"
        FinSi
    FinAlgoritmo

---

#### Ejercicio 14: Transponer una matriz

**Enunciado:** Leer una matriz de 3x3 y crear su matriz transpuesta (intercambiar filas por columnas). Mostrar ambas matrices.

**Codigo:**

    Algoritmo Ejercicio14
        Definir m, t, i, j Como Entero
        Dimension m(3,3), t(3,3)

        Para i <- 1 Hasta 3 Con Paso 1 Hacer
            Para j <- 1 Hasta 3 Con Paso 1 Hacer
                Escribir "Digite el valor para [", i, "][", j, "]:"
                Leer m(i,j)
            FinPara
        FinPara

        Para i <- 1 Hasta 3 Con Paso 1 Hacer
            Para j <- 1 Hasta 3 Con Paso 1 Hacer
                t(j,i) <- m(i,j)
            FinPara
        FinPara

        Escribir "Matriz original:"
        Para i <- 1 Hasta 3 Con Paso 1 Hacer
            Para j <- 1 Hasta 3 Con Paso 1 Hacer
                Escribir Sin Saltar m(i,j), "   "
            FinPara
            Escribir ""
        FinPara

        Escribir "Matriz transpuesta:"
        Para i <- 1 Hasta 3 Con Paso 1 Hacer
            Para j <- 1 Hasta 3 Con Paso 1 Hacer
                Escribir Sin Saltar t(i,j), "   "
            FinPara
            Escribir ""
        FinPara
    FinAlgoritmo

---

#### Ejercicio 15: Contar numeros primos en una matriz

**Enunciado:** Leer una matriz de 4x4 y contar cuantos de sus elementos son numeros primos. Mostrar el total.

**Codigo:**

    Algoritmo Ejercicio15
        Definir m, i, j, contador Como Entero
        Dimension m(4,4)

        Para i <- 1 Hasta 4 Con Paso 1 Hacer
            Para j <- 1 Hasta 4 Con Paso 1 Hacer
                Escribir "Digite el valor para [", i, "][", j, "]:"
                Leer m(i,j)
            FinPara
        FinPara

        contador <- 0
        Para i <- 1 Hasta 4 Con Paso 1 Hacer
            Para j <- 1 Hasta 4 Con Paso 1 Hacer
                Si EsPrimo(m(i,j)) Entonces
                    contador <- contador + 1
                FinSi
            FinPara
        FinPara

        Escribir "La matriz tiene ", contador, " numeros primos"
    FinAlgoritmo

    Funcion resp <- EsPrimo(n)
        Definir resp Como Logico
        Definir k Como Entero

        Si n < 2 Entonces
            resp <- Falso
        SiNo
            resp <- Verdadero
            k <- 2
            Mientras k * k <= n Y resp = Verdadero Hacer
                Si n MOD k = 0 Entonces
                    resp <- Falso
                FinSi
                k <- k + 1
            FinMientras
        FinSi
    FinFuncion

---

## Reflexion final

Con este taller aprendi que un arreglo sirve para guardar muchos datos bajo un solo nombre, y que con el Para se pueden recorrer todos de una vez. Al principio me confundia con las posiciones y con la matriz, porque hay que pensar en fila y en columna, pero al hacer los ejercicios lo entendi mejor. Tambien vi que los arreglos ahorran mucho trabajo, porque sin ellos tendria que crear una variable para cada dato. Creo que son importantes en programacion porque casi todos los programas manejan listas de datos, como notas, precios o productos.
