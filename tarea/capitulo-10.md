# SlayerScript — Arrays Nivel 1
## Tarea práctica

### Objetivo
Practicar la declaración, manipulación y consulta de arrays en JavaScript.

**Reglas:**
- Resolver los ejercicios utilizando JavaScript.
- Mostrar los resultados con `console.log()`.
- No utilizar métodos que todavía no se hayan explicado.
- Cuando se solicite crear un nuevo array, conservar los originales.

---

## Ejercicio 1 — Declaración y manipulación

1. Crea un array llamado `animales` con cinco animales.
2. Muestra el primer y el tercer elemento mediante sus índices.
3. Reemplaza al segundo animal por otra.
5. Agrega un animal al final y elimina el primero.
6. Muestra el resultado final.

## Ejercicio 2 — Buscar elementos

Dado el siguiente array:

```javascript
const videojuegos = [
  "Resident Evil",
  "Silent Hill",
  "Doom",
  "Final Fantasy",
  "Castlevania"
];
```

1. Comprueba si `"Doom"` existe utilizando `includes()`.
2. Comprueba si `"Minecraft"` existe.
3. Obtén el índice de `"Final Fantasy"` utilizando `indexOf()`.
4. Obtén el índice de `"Sonic"`.
5. Explica por qué la búsqueda de `"Sonic"` devuelve `-1`.

## Ejercicio 3 — Combinar arrays

Crea los siguientes arrays:

```javascript
const juegosAccion = ["Doom", "Devil May Cry"];
const juegosTerror = ["Silent Hill", "Resident Evil"];
```

1. Combina ambos arrays utilizando `concat()`.
2. Guarda el resultado en `todosLosJuegos`.
3. Muestra el array combinado.
4. Muestra los arrays originales.
5. Explica si `concat()` modificó los arrays originales.

## Ejercicio 4 — Extraer elementos

Dado el siguiente array:

```javascript
const numeros = [10, 20, 30, 40, 50, 60, 70];
```

1. Utiliza `slice()` para obtener `[20, 30, 40]`.
2. Obtén `[50, 60, 70]` en otro array.
3. Muestra ambos resultados.
4. Muestra el array original.
5. Explica si `slice()` modificó el array original.

## Ejercicio 5 — Desafío integrador

Crea un array llamado `peliculas` con cinco títulos.

A partir de ese array:

1. Muestra el array.
2. Comprueba si una película elegida por ti existe utilizando `includes()`.
3. Busca el índice de otra película mediante `indexOf()`.
4. Extrae tres películas utilizando `slice()` y guarda el resultado en un nuevo array.
5. Crea otro array con dos películas adicionales y combínalo con el original utilizando `concat()`.
6. Convierte los títulos del array original en una cadena de texto mediante `join()`.
7. Muestra todos los resultados y comprueba que el array original permanezca intacto.

---

### Criterios de evaluación

- Manipulación de elementos mediante `push()`, `pop()`, `shift()` o `unshift()`.
- Uso correcto de `includes()`, `indexOf()`, `concat()`, `slice()` y `join()`.
- Comprensión de qué métodos modifican el array original y cuáles no.
- Capacidad para explicar el código escrito.
