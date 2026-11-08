# Capítulo 10 – Arrays en JavaScript

## Introducción

En este capítulo se estudian los **arrays (arreglos)** en JavaScript, una de las estructuras fundamentales para almacenar, organizar y manipular colecciones de datos.

El contenido está dividido en tres bloques principales, que abarcan desde la declaración de arrays hasta sus métodos más utilizados para modificar, buscar y transformar información.

---

## 1. Declaración y reasignación de Arrays

Los arrays son estructuras que permiten almacenar múltiples valores dentro de una misma variable. Estos valores pueden ser de distintos tipos de datos y se organizan mediante índices numéricos.

### Conceptos principales

- **Declaración con `const`:** Es la opción recomendada para declarar arrays cuando no se necesita reasignar la variable. Aunque se utilice `const`, es posible modificar su contenido interno.
- **Índices (Zero-indexed):** Los arrays utilizan índices que comienzan en `0`. Por lo tanto, el primer elemento ocupa la posición `0`, el segundo la posición `1` y así sucesivamente.
- **`console.table()`:** Permite visualizar los elementos de un array en formato de tabla, mostrando sus índices y valores.
- **Reasignación de elementos:** Se desaconseja modificar manualmente posiciones alejadas del tamaño actual del array (por ejemplo, `lista[9] = "valor"`), ya que esto puede generar espacios vacíos y una estructura poco consistente.

---

## 2. Métodos de modificación

JavaScript proporciona métodos específicos para agregar y eliminar elementos de un array sin necesidad de modificar manualmente sus índices.

| Método | Función |
|---|---|
| `push()` | Agrega uno o más elementos al final del array. |
| `pop()` | Elimina el último elemento del array. |
| `shift()` | Elimina el primer elemento del array. |
| `unshift()` | Agrega uno o más elementos al inicio del array. |

Estos cuatro métodos permiten administrar el contenido de una lista de manera sencilla y controlada.

---

## 3. Métodos de búsqueda y transformación

Además de modificar su contenido, los arrays cuentan con métodos que permiten consultar información, combinar listas y generar nuevas estructuras.

| Método | Función |
|---|---|
| `includes()` | Comprueba si un valor existe dentro del array. Devuelve `true` o `false`. |
| `indexOf()` | Devuelve el índice del elemento buscado. Si no existe, devuelve `-1`. |
| `concat()` | Combina dos o más arrays y devuelve uno nuevo, sin modificar los originales. |
| `join()` | Convierte los elementos de un array en una cadena de texto (`string`), permitiendo establecer un separador. |
| `slice()` | Extrae una porción del array y devuelve una nueva estructura sin modificar el original. |

---

## 4. Desafío integrador y práctica

El capítulo concluye con un desafío práctico que propone combinar los métodos y conceptos estudiados.

**Objetivos del desafío:**

- Declarar y trabajar con arrays.
- Comprender cómo funcionan los índices.
- Agregar y eliminar elementos utilizando los métodos correspondientes.
- Buscar valores dentro de una lista.
- Combinar y transformar arrays.
- Aplicar los conocimientos en un ejercicio integrador.

La finalidad es consolidar el manejo de arrays antes de avanzar hacia el estudio de los **objetos (Objects)** y estructuras de datos más complejas.

---

## 5. Contenidos del capítulo

- [x] Declaración de arrays con `const`.
- [x] Índices y funcionamiento de los arrays.
- [x] Visualización mediante `console.table()`.
- [x] Modificación de elementos.
- [x] Métodos `push()`, `pop()`, `shift()` y `unshift()`.
- [x] Métodos `includes()` e `indexOf()`.
- [x] Métodos `concat()`, `join()` y `slice()`.


**SlayerScript – Material de estudio de JavaScript**
