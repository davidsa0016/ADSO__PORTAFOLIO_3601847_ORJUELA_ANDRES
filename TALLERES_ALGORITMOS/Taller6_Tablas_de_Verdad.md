# Taller: Tablas de Verdad y Operadores Logicos en Logica de Programacion


**Asignatura:** Logica de Programacion

**Nombre del estudiante:** Andres David Orjuela

**Programa de formacion:** ADSO

**Ficha:** 3601847

**Centro de formacion:** SENA - CEET

**Instructor:** Diego Casalla

---

## Objetivo del Taller

Comprender el funcionamiento de los operadores logicos (Y, O, NO) a traves de sus tablas de verdad, y aplicar este conocimiento en la construccion de condiciones complejas dentro de algoritmos. El estudiante aprendera a evaluar expresiones logicas y a determinar cuando una condicion compuesta es verdadera o falsa.

---

## Parte 1: Contextualizacion Teorica

### 1.1. ¿Que es una tabla de verdad?

Una **tabla de verdad** es una herramienta que muestra todos los resultados posibles de una expresion logica, combinando los valores de verdad (Verdadero o Falso) de sus componentes. En programacion, se usa para evaluar condiciones que involucran mas de un operador logico.

### 1.2. Los operadores logicos basicos

En logica de programacion, los operadores booleanos permiten conectar expresiones relacionales (como `a > b`, `x = 5`, etc.). Los tres operadores fundamentales son:

| Operador     | Nombre            | Simbolo en pseudocodigo | Ejemplo                |
| :----------- | :---------------- | :------------------------ | :--------------------- |
| **Y**  | AND (conjuncion) | `Y`                     | `(a > 5) Y (b < 10)` |
| **O**  | OR (disyuncion)  | `O`                     | `(a > 5) O (b < 10)` |
| **NO** | NOT (negacion)   | `NO`                    | `NO (a > 5)`         |

### 1.3. Tablas de verdad de los operadores

#### Operador Y (AND)

La expresion es **Verdadera** solo si **ambas** condiciones son Verdaderas.

| Condicion 1 | Condicion 2 | Condicion 1 **Y** Condicion 2 |
| :----------: | :----------: | :-----------------------------------: |
|      F      |      F      |              **F**              |
|      F      |      V      |              **F**              |
|      V      |      F      |              **F**              |
|      V      |      V      |              **V**              |

**Ejemplo del libro:** "Traigame una gaseosa **Y** un pan de $1000". Solo se cumple la orden si se traen ambas cosas.

#### Operador O (OR)

La expresion es **Verdadera** si **al menos una** de las condiciones es Verdadera.

| Condicion 1 | Condicion 2 | Condicion 1 **O** Condicion 2 |
| :----------: | :----------: | :-----------------------------------: |
|      F      |      F      |              **F**              |
|      F      |      V      |              **V**              |
|      V      |      F      |              **V**              |
|      V      |      V      |              **V**              |

**Ejemplo del libro:** "Traigame una gaseosa **O** una bolsa de leche". Se cumple la orden si se trae al menos una de las dos cosas.

#### Operador NO (NOT)

Invierte el valor de verdad de una condicion.

| Condicion | **NO** Condicion |
| :--------: | :---------------------: |
|     F     |       **V**       |
|     V     |       **F**       |

**Ejemplo:** `NO (a > 5)` es Verdadero cuando `a` NO es mayor que 5 (es decir, cuando `a <= 5`).

### 1.4. Combinacion de operadores

Las tablas de verdad se pueden extender para expresiones con mas de dos condiciones. Por ejemplo, para `(A Y B) O C`, se evalua primero `A Y B` y luego se combina con `C` usando `O`.

| A | B | C | A Y B | (A Y B) O C |
| :-: | :-: | :-: | :---: | :---------: |
| F | F | F |   F   | **F** |
| F | F | V |   F   | **V** |
| F | V | F |   F   | **F** |
| F | V | V |   F   | **V** |
| V | F | F |   F   | **F** |
| V | F | V |   F   | **V** |
| V | V | F |   V   | **V** |
| V | V | V |   V   | **V** |

---

## Parte 2: Ejemplos Resueltos

### Ejemplo 1: Evaluacion de una condicion con Y

**Enunciado:** Un usuario puede ingresar a un evento si tiene entrada **Y** es mayor de edad. Dado `tiene_entrada = Verdadero` y `es_mayor = Falso`, ¿puede ingresar?

**Solucion:**

- `tiene_entrada = V`
- `es_mayor = F`
- `V Y F = F`

**Conclusion:** No puede ingresar, porque aunque tiene entrada, no es mayor de edad. La condicion `Y` exige que ambas sean Verdaderas.

---

### Ejemplo 2: Evaluacion de una condicion con O

**Enunciado:** Un estudiante aprueba si saca mas de 7 en el examen **O** si entrega todos los trabajos. Dado `nota = 6` (Falso, porque no es > 7) y `trabajos_entregados = Verdadero`, ¿aprueba?

**Solucion:**

- `nota > 7 = F`
- `trabajos_entregados = V`
- `F O V = V`

**Conclusion:** Si aprueba, porque aunque la nota no es suficiente, entrego todos los trabajos. La condicion `O` solo necesita que una sea Verdadera.

---

### Ejemplo 3: Evaluacion con NO

**Enunciado:** Un sistema muestra un mensaje si el usuario **NO** esta registrado. Dado `registrado = Falso`, ¿se muestra el mensaje?

**Solucion:**

- `registrado = F`
- `NO (registrado) = NO (F) = V`

**Conclusion:** Si se muestra el mensaje, porque el usuario no esta registrado.

---

### Ejemplo 4: Condicion compuesta en un algoritmo

**Pseudocodigo:**

```text
Algoritmo Evaluar_Acceso
Variables
    Logico: tiene_entrada, es_mayor, tiene_permiso
Inicio
    Escriba "¿Tiene entrada? (Verdadero/Falso):"
    Lea tiene_entrada
    Escriba "¿Es mayor de edad? (Verdadero/Falso):"
    Lea es_mayor
    Escriba "¿Tiene permiso de sus padres? (Verdadero/Falso):"
    Lea tiene_permiso
  
    Si (tiene_entrada Y es_mayor) O tiene_permiso Entonces
        Escriba "Puede ingresar al evento."
    Sino
        Escriba "No puede ingresar al evento."
    Fin_Si
Fin
```

**Tabla de verdad para la condicion `(tiene_entrada Y es_mayor) O tiene_permiso`:**

| tiene_entrada | es_mayor | tiene_permiso | (tiene_entrada Y es_mayor) | Resultado final |
| :-----------: | :------: | :-----------: | :------------------------: | :-------------: |
|       F       |    F    |       F       |             F             |   **F**   |
|       F       |    F    |       V       |             F             |   **V**   |
|       F       |    V    |       F       |             F             |   **F**   |
|       F       |    V    |       V       |             F             |   **V**   |
|       V       |    F    |       F       |             F             |   **F**   |
|       V       |    F    |       V       |             F             |   **V**   |
|       V       |    V    |       F       |             V             |   **V**   |
|       V       |    V    |       V       |             V             |   **V**   |

**Conclusion:** El usuario puede ingresar si tiene entrada y es mayor de edad, o si tiene permiso de sus padres (aunque no tenga entrada o no sea mayor).

---

### Ejemplo 5: Aplicacion en un algoritmo de calificaciones

**Enunciado:** Un estudiante aprueba si su nota es mayor o igual a 7 **Y** asistio al 80% de las clases, **O** si su nota es mayor o igual a 9 (sin importar la asistencia).

**Pseudocodigo:**

```text
Algoritmo Aprobar_Estudiante
Variables
    Real: nota
    Real: asistencia
Inicio
    Escriba "Digite la nota del estudiante:"
    Lea nota
    Escriba "Digite el porcentaje de asistencia (0 a 100):"
    Lea asistencia
  
    Si (nota >= 7 Y asistencia >= 80) O (nota >= 9) Entonces
        Escriba "El estudiante APROBO."
    Sino
        Escriba "El estudiante REPROBO."
    Fin_Si
Fin
```

**Tabla de verdad (simplificada):**

| nota >= 7 | asistencia >= 80 | nota >= 9 | (nota>=7 Y asist>=80) | Resultado final |
| :-------: | :--------------: | :-------: | :-------------------: | :-------------: |
|     F     |        F        |     F     |           F           |   **F**   |
|     F     |        F        |     V     |           F           |   **V**   |
|     F     |        V        |     F     |           F           |   **F**   |
|     F     |        V        |     V     |           F           |   **V**   |
|     V     |        F        |     F     |           F           |   **F**   |
|     V     |        F        |     V     |           F           |   **V**   |
|     V     |        V        |     F     |           V           |   **V**   |
|     V     |        V        |     V     |           V           |   **V**   |

---

## Parte 3: Ejercicios Propuestos

**Instruccion:** Para cada ejercicio, construye la tabla de verdad correspondiente y determina el resultado final. Luego, escribe el pseudocodigo del algoritmo que evalua la condicion.

### Nivel Basico (Operadores simples)

**Ejercicio 1: Operador Y**

- Condicion: `(edad >= 18) Y (tiene_licencia = Verdadero)`
- Completa la tabla de verdad y determina en que casos una persona puede conducir.

**Ejercicio 2: Operador O**

- Condicion: `(dia = "sabado") O (dia = "domingo")`
- Completa la tabla de verdad y determina en que casos es fin de semana.

**Ejercicio 3: Operador NO**

- Condicion: `NO (esta_lloviendo)`
- Completa la tabla de verdad y determina en que casos se puede salir sin paraguas.

**Ejercicio 4: Combinacion de Y con NO**

- Condicion: `(tengo_dinero) Y NO (esta_cerrado)`
- Completa la tabla de verdad y determina en que casos puedo comprar en la tienda.

**Ejercicio 5: Combinacion de O con NO**

- Condicion: `NO (tengo_tarea) O (es_fin_de_semana)`
- Completa la tabla de verdad y determina en que casos puedo salir a jugar.

---

### Nivel Intermedio (Condiciones compuestas)

**Ejercicio 6: Acceso a un sistema**

- Un usuario puede acceder si su contraseña es correcta **Y** su cuenta no esta bloqueada.
- Variables: `password_correcta`, `cuenta_bloqueada`.
- Condicion: `password_correcta Y NO (cuenta_bloqueada)`.
- Construye la tabla de verdad y escribe el pseudocodigo.

**Ejercicio 7: Descuento en una tienda**

- Un cliente recibe descuento si su compra es mayor a $100 **Y** es cliente frecuente, **O** si su compra es mayor a $200.
- Variables: `compra_mayor_100`, `cliente_frecuente`, `compra_mayor_200`.
- Condicion: `(compra_mayor_100 Y cliente_frecuente) O compra_mayor_200`.
- Construye la tabla de verdad y escribe el pseudocodigo.

**Ejercicio 8: Aprobacion de un credito**

- Un credito se aprueba si el solicitante tiene ingresos mayores a $1000 **Y** no tiene deudas, **O** si tiene un fiador.
- Variables: `ingresos_mayores_1000`, `sin_deudas`, `tiene_fiador`.
- Condicion: `(ingresos_mayores_1000 Y sin_deudas) O tiene_fiador`.
- Construye la tabla de verdad y escribe el pseudocodigo.

**Ejercicio 9: Validacion de un triangulo**

- Tres lados forman un triangulo si la suma de dos de ellos es mayor que el tercero. Para los lados `a`, `b`, `c`, la condicion es: `(a + b > c) Y (a + c > b) Y (b + c > a)`.
- Construye la tabla de verdad (puedes simplificarla) y escribe el pseudocodigo.

**Ejercicio 10: Clasificacion de un numero**

- Un numero es "especial" si es positivo **Y** es par, **O** si es negativo **Y** es impar.
- Variables: `es_positivo`, `es_par`, `es_negativo`, `es_impar`.
- Condicion: `(es_positivo Y es_par) O (es_negativo Y es_impar)`.
- Construye la tabla de verdad y escribe el pseudocodigo.

---

### Nivel Avanzado (Aplicacion en algoritmos)

**Ejercicio 11: Sistema de login con multiples condiciones**

- Un usuario puede iniciar sesion si:
  - Su nombre de usuario es correcto **Y** su contraseña es correcta, **Y**
  - Su cuenta no esta bloqueada, **Y**
  - Ha verificado su correo electronico **O** ha verificado su telefono.
- Variables: `usuario_correcto`, `password_correcta`, `cuenta_bloqueada`, `correo_verificado`, `telefono_verificado`.
- Condicion: `usuario_correcto Y password_correcta Y NO (cuenta_bloqueada) Y (correo_verificado O telefono_verificado)`.
- Construye la tabla de verdad (puedes agrupar variables) y escribe el pseudocodigo.

**Ejercicio 12: Elegibilidad para una beca**

- Un estudiante es elegible para una beca si:
  - Tiene un promedio mayor o igual a 8.5 **Y** no tiene materias reprobadas, **O**
  - Tiene un promedio mayor o igual a 9.0 **Y** tiene al menos 2 publicaciones.
- Variables: `promedio_ge_8_5`, `sin_reprobadas`, `promedio_ge_9_0`, `tiene_publicaciones`.
- Condicion: `(promedio_ge_8_5 Y sin_reprobadas) O (promedio_ge_9_0 Y tiene_publicaciones)`.
- Construye la tabla de verdad y escribe el pseudocodigo.

**Ejercicio 13: Control de acceso a una sala VIP**

- Una persona puede entrar a la sala VIP si:
  - Tiene invitacion **Y** es mayor de edad, **O**
  - Es socio del club **Y** NO esta acompañado de menores.
- Variables: `tiene_invitacion`, `es_mayor`, `es_socio`, `acompanado_menores`.
- Condicion: `(tiene_invitacion Y es_mayor) O (es_socio Y NO (acompanado_menores))`.
- Construye la tabla de verdad y escribe el pseudocodigo.

**Ejercicio 14: Validacion de una contraseña segura**

- Una contraseña es segura si:
  - Tiene al menos 8 caracteres **Y** contiene al menos una mayuscula, **Y**
  - Contiene al menos un numero, **Y**
  - Contiene al menos un caracter especial.
- Variables: `longitud_ok`, `tiene_mayuscula`, `tiene_numero`, `tiene_especial`.
- Condicion: `longitud_ok Y tiene_mayuscula Y tiene_numero Y tiene_especial`.
- Construye la tabla de verdad (puedes simplificarla) y escribe el pseudocodigo.

**Ejercicio 15: Sistema de alerta de temperatura**

- Se activa una alarma si:
  - La temperatura es mayor a 40°C **Y** la humedad es mayor al 80%, **O**
  - La temperatura es menor a 0°C **Y** hay viento fuerte.
- Variables: `temp_mayor_40`, `humedad_mayor_80`, `temp_menor_0`, `viento_fuerte`.
- Condicion: `(temp_mayor_40 Y humedad_mayor_80) O (temp_menor_0 Y viento_fuerte)`.
- Construye la tabla de verdad y escribe el pseudocodigo.

---

## Entregables

El estudiante debe entregar un documento (Word, PDF o Markdown) con:

1. **Portada** (nombre, fecha, titulo del taller).
2. **Parte 1:** Un resumen de media pagina sobre que es una tabla de verdad y para que sirve en logica de programacion (basado en el libro y en tu investigacion).
3. **Parte 2:** Los **15 ejercicios propuestos** resueltos, cada uno con:
   - La tabla de verdad completa.
   - El pseudocodigo del algoritmo que evalua la condicion.
   - Una breve conclusion: ¿en que casos la condicion es Verdadera?
4. **Reflexion final:** Un parrafo sobre que aprendiste al construir tablas de verdad y por que crees que son importantes para escribir condiciones en algoritmos.

---

## Rubrica de Evaluacion (Sugerida)

| Criterio                                    | Excelente (5)                                                                         | Bueno (4)                                               | Regular (3)                                             | Insuficiente (2)                              |
| :------------------------------------------ | :------------------------------------------------------------------------------------ | :------------------------------------------------------ | :------------------------------------------------------ | :-------------------------------------------- |
| **Comprension de tablas de verdad**  | El resumen demuestra dominio del tema, cita al autor y explica los tres operadores.   | El resumen es correcto pero superficial.                | El resumen es confuso o incompleto.                     | No presenta resumen.                          |
| **Construccion de tablas de verdad** | Las 15 tablas estan completas y correctas.                                           | La mayoria de las tablas estan completas y correctas. | Algunas tablas estan incompletas o tienen errores.     | No presenta tablas o son incorrectas.         |
| **Aplicacion en pseudocodigo**      | Los 15 pseudocodigos usan correctamente los operadores logicos.                     | La mayoria de los pseudocodigos son correctos.        | Algunos pseudocodigos son correctos, pero con errores. | No presenta pseudocodigos o son incorrectos. |
| **Conclusiones**                      | En cada ejercicio se concluye correctamente en que casos la condicion es Verdadera. | En la mayoria se concluye correctamente.               | En algunos se concluye correctamente.                   | No se concluye o se concluye mal.             |
| **Presentacion y orden**             | Documento impecable, bien redactado, tablas claras.                                   | Documento ordenado con pequeños errores.               | Documento desordenado pero legible.                     | Documento desordenado e ilegible.             |

---

## Consejos del Autor (para tener en cuenta)

> *"Cuando utilizamos un operador AND, solamente genera Verdadero si ambas condiciones se cumplen... y en cualquier otro caso genera Falso."*

> *"Cuando el operador OR une dos condiciones, toda la expresion es verdadera si, al menos, una de las dos es verdadera."*

> *"El tercer operador booleano es el operador NOT. Este operador actua sobre una sola expresion y lo que hace es que invierte el sentido de la condicion."*

> *"Con estos tres operadores booleanos podemos construir una gran cantidad de decisiones y permitir que el computador las ejecute correctamente."*

---

**Nota:** Si tienes dudas sobre como construir tablas de verdad, revisa el Capitulo 4.4.3 del libro de Omar Ivan Trejos Buritica o consulta los ejemplos resueltos de este taller.
