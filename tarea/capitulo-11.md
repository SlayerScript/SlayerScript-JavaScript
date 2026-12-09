# Tarea práctica – JavaScript: Objetos (Nivel 1)

**Objetivo:** poner en práctica la creación, modificación y manipulación de objetos mediante situaciones ficticias.

### 1. Ficha de personaje
Estás desarrollando un videojuego RPG. Creá un objeto llamado `personaje` con las siguientes propiedades:

- `nombre`
- `clase`
- `nivel`
- `vida`
- `arma`

Luego:
- Mostrá el nombre y el arma utilizando notación de punto.
- Mostrá la clase utilizando notación de corchetes.

### 2. ¡Tenemos un problema!
Durante una batalla, tu personaje consigue un arma nueva y pierde parte de su salud.

Utilizando el objeto anterior:

- Modificá su cantidad de vida.
- Cambiá su arma.
- Agregá una propiedad llamada `experiencia`.
- Eliminá la propiedad `clase`.

Mostrá el objeto actualizado por consola.

### 3. Una conversación sospechosa
Creá un objeto llamado `NPC` (personaje no jugable) que contenga:

- `nombre`
- `profesion`
- `ubicacion`

Agregá un método llamado `dialogar()` que utilice `this` para mostrar un mensaje como:

"Hola, soy [nombre], trabajo como [profesion] y podés encontrarme en [ubicacion]".

Ejecutá el método.

### 4. Expediente secreto
La policía está investigando a un sospechoso. Creá un objeto llamado `sospechoso` con las siguientes propiedades:

- `nombre`
- `edad`
- `ocupacion`
- `nivelDePeligrosidad`

Utilizá los siguientes métodos:

- `Object.keys()` para obtener las claves.
- `Object.values()` para obtener sus valores.
- `Object.entries()` para obtener las propiedades y sus respectivos valores.
- `Object.hasOwn()` para comprobar si existe la propiedad `recompensa`.

¿Qué devuelve cada método?

### 5. Supervivencia: el último refugio
Estás desarrollando un videojuego de supervivencia zombi. Creá un objeto llamado `refugio` con las siguientes propiedades:

- `nombre`
- `capacidad`
- `recursos`
- `nivelDeSeguridad`

Luego realizá las siguientes operaciones:

1. Modificá el nivel de seguridad.
2. Agregá una propiedad llamada `sobrevivientes`.
3. Crear un método para el refugio. Dentro del objeto refugio, creá un método llamado mostrarEstado() que utilice this para mostrar por consola el nombre, la capacidad, los recursos disponibles y el nivel de seguridad del refugio. Finalmente, ejecutá el método.
4. Utilizá `Object.keys()`, `Object.values()` y `Object.entries()` para consultar sus datos.
5. Utilizá `Object.hasOwn()` para comprobar si existe la propiedad `sobrevivientes`.
