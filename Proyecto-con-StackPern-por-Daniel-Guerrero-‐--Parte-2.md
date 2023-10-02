<p align="center">
    <img width="280" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
    <img width="420" src="https://www.freecodecamp.org/news/content/images/size/w2000/2020/03/PERN.png">
</p>

# init.sql:

**La sentencia SQL proporcionada crea una tabla llamada "tareas" con las siguientes características:**

**id SERIAL PRIMARY KEY:** Define una columna llamada "id" que es la clave primaria de la tabla. El tipo de datos "SERIAL" es un número entero autogenerado que aumenta automáticamente. Esto asegura que cada fila tenga un valor de "id" único. La "PRIMARY KEY" indica que esta columna es la clave primaria de la tabla, lo que significa que es única y se utiliza para identificar de manera única cada fila.

**titulo VARCHAR(255) UNIQUE NOT NULL:** Define una columna llamada "titulo" de tipo "VARCHAR" que almacena cadenas de hasta 255 caracteres. La restricción "UNIQUE" asegura que los valores en esta columna sean únicos, es decir, no puede haber dos filas con el mismo valor en la columna "titulo". La restricción "NOT NULL" significa que esta columna no puede tener valores nulos, lo que implica que siempre debe contener datos.

**descripcion TEXT:** Define una columna llamada "descripcion" de tipo "TEXT" que puede almacenar texto de longitud variable. No se aplican restricciones de unicidad o nulidad a esta columna, lo que significa que puede contener valores nulos o duplicados.

En resumen, esta sentencia SQL crea una tabla llamada "tareas" que almacena registros con un "id" único, un "titulo" único y una "descripcion" opcional. La columna "id" se genera automáticamente y se utiliza como clave primaria para identificar de manera única cada tarea.

# auth.controller.js:

**El código proporcionado exporta cuatro funciones controladoras para rutas web en una aplicación.**

**signin:** Responde con "ingresando" cuando se accede a la ruta correspondiente.

**signup:** Responde con "registrando" cuando se accede a la ruta correspondiente.

**signout:** Responde con "Cerrando sesion" cuando se accede a la ruta correspondiente.

**profile:** Responde con "Perfil de usuario" cuando se accede a la ruta correspondiente.

Estas funciones controladoras se utilizan típicamente en una aplicación web para manejar solicitudes HTTP y devolver respuestas apropiadas cuando los usuarios acceden a las rutas relacionadas con la autenticación y el perfil de usuario.

# tareas.controller.js:

**El código exporta varias funciones controladoras para manejar operaciones en una base de datos relacionadas con tareas.**

Este código maneja operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en una base de datos de tareas:

**listarTareas:** Obtiene todas las tareas de la base de datos y las devuelve en formato JSON.

**listarTarea:** Busca una tarea por su ID en la base de datos y la devuelve en formato JSON. Si la tarea no existe, devuelve un código de estado 404.

**crearTarea:** Crea una nueva tarea en la base de datos con el título y la descripción proporcionados. Si ya existe una tarea con el mismo título, devuelve un código de estado 409.

**actualizarTarea:** Actualiza una tarea existente en la base de datos con el título y la descripción proporcionados. Si no encuentra la tarea por su ID, devuelve un código de estado 400.

**eliminarTarea:** Elimina una tarea por su ID de la base de datos. Si no encuentra la tarea por su ID, devuelve un código de estado 404.

# auth.routes.js:

**El código define rutas para autenticación y perfil de usuario en una aplicación Express utilizando un enrutador**

**import { Router } from "express";:** Importa el enrutador de Express para definir rutas.

**import { signin, signup, signout, profile } from "../controllers/auth.controller.js";:** Importa las funciones controladoras desde un archivo llamado "auth.controller.js".

**const router = Router();:** Crea una instancia de un enrutador Express.

**router.post("/signin", signin);:** Define una ruta HTTP POST "/signin" que llama a la función signin cuando se accede.

**router.post("/signup", signup);:** Define una ruta HTTP POST "/signup" que llama a la función signup cuando se accede.

**router.post("/signout", signout);:** Define una ruta HTTP POST "/signout" que llama a la función signout cuando se accede.

**router.get("/profile", profile);:** Define una ruta HTTP GET "/profile" que llama a la función profile cuando se accede.

Este código configura las rutas para las operaciones de inicio de sesión, registro, cierre de sesión y perfil de usuario en la aplicación utilizando Express. Cada ruta está asociada a una función controladora específica para manejar las solicitudes HTTP correspondientes.

# tareas.routes.js:

**El código define rutas relacionadas con operaciones CRUD en tareas utilizando Express.**

**import Router from "express-promise-router";:** Importa el enrutador de Express para definir rutas.

**import { actualizarTarea, crearTarea, eliminarTarea, listarTarea, listarTareas } from "../controllers/tareas.controller.js";:** Importa las funciones controladoras desde un archivo llamado "tareas.controller.js".

**const router = Router();:** Crea una instancia de un enrutador Express.

**router.get('/tareas', listarTareas);:** Define una ruta HTTP GET "/tareas" que llama a la función listarTareas cuando se accede.

**router.get('/tareas/:id', listarTarea);:** Define una ruta HTTP GET "/tareas/:id" que llama a la función listarTarea cuando se accede, pasando el parámetro de ID en la URL.

**router.post('/tareas', crearTarea);:** Define una ruta HTTP POST "/tareas" que llama a la función crearTarea cuando se accede.

**router.put('/tareas/:id', actualizarTarea);:** Define una ruta HTTP PUT "/tareas/:id" que llama a la función actualizarTarea cuando se accede, pasando el parámetro de ID en la URL.

**router.delete('/tareas/:id', eliminarTarea);:** Define una ruta HTTP DELETE "/tareas/:id" que llama a la función eliminarTarea cuando se accede, pasando el parámetro de ID en la URL.

Este código configura las rutas para realizar operaciones CRUD en tareas utilizando Express, y cada ruta está asociada a una función controladora específica para manejar las solicitudes HTTP correspondientes. 

# app.js:

**El código configura una aplicación Express que utiliza middlewares y define rutas para tareas y autenticación.**

Este código configura una aplicación Express con los siguientes elementos clave:

**Middlewares:** Utiliza el middleware morgan para registrar solicitudes y respuestas en modo "dev". También utiliza express.json() para el manejo de datos JSON y express.urlencoded() para el manejo de datos codificados en URL.

**Ruta de bienvenida:** Define una ruta raíz que responde con un mensaje de bienvenida.

**Rutas para tareas y autenticación:** Utiliza las rutas definidas en tareasRoutes y authRoutes bajo el prefijo "/api" para manejar las solicitudes relacionadas con tareas y autenticación.

**Manejo de errores:** Define un middleware para manejar errores internos del servidor y responde con un mensaje de error y un código de estado 500.

En resumen, este código configura una aplicación Express con middlewares, rutas y manejo de errores para crear un servicio web que maneja solicitudes relacionadas con tareas y autenticación.

# db.js:

**El código establece una conexión a una base de datos PostgreSQL utilizando el paquete pg.**

Este código crea una instancia de pg.Pool para administrar conexiones a la base de datos PostgreSQL con los siguientes detalles de conexión:

**Puerto:** 5432 (el puerto predeterminado de PostgreSQL).

**Host:** "localhost" (la dirección del servidor de la base de datos).

**Usuario:** "postgres" (el nombre de usuario de la base de datos).

**Contraseña:** "admin" (la contraseña del usuario de la base de datos).

**Base de datos:** "PERN" (el nombre de la base de datos a la que se conectará).

El evento pool.on("connect", ...) se utiliza para imprimir un mensaje en la consola cuando se establece una conexión exitosa con la base de datos.

En resumen, este código configura una conexión a una base de datos PostgreSQL utilizando el paquete pg, que luego puede ser utilizada en la aplicación para realizar consultas y operaciones en la base de datos.

# index.js:

**El código importa una aplicación Express desde app.js y realiza una consulta a la base de datos PostgreSQL utilizando pool de db.js.**

Este código hace lo siguiente:

**Importa la aplicación Express desde app.js.**

**Realiza una consulta a la base de datos PostgreSQL utilizando pool.query(). En este caso, se ejecuta una consulta simple para obtener la fecha y hora actual ("SELECT NOW()").**

**Imprime cualquier error y los resultados de la consulta en la consola.**

**Inicia la aplicación Express para que escuche en el puerto 3000 (app.listen(3000)).**

**Imprime un mensaje indicando que el servidor está en funcionamiento en el puerto 3000.**

**Finaliza la conexión a la base de datos utilizando pool.end().**

En resumen, este código importa la aplicación Express, realiza una consulta de prueba a la base de datos y luego inicia el servidor web para que escuche en el puerto 3000.

**URL:** https://github.com/CodeSystem2022/ChacoDevsTeam-ProyectoStackPern/tree/master/Pern-Stack