<p align="center">
    <img width="300" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
    <img width="450" src="https://www.freecodecamp.org/news/content/images/size/w2000/2020/03/PERN.png">
</p>

# Renzo Espinola

import {pool} from "../db.js"

export const signin = (req, res) => res.send("ingresando");

export const signup = (req, res) => res.send("registrando");
export const signup = async (req, res) => {
    const {name, email, password} = req.body;
    res.send("Registrando");

    const result = await pool.query("INSERT INTO usuarios (name, email, password) VALUES ($1, $2, $3)", [name, email, password]);
    console.log(result);
};

export const signout = (req, res) => res.send("Cerrando sesion");

export const profile = (req, res) => res.send("Perfil de usuario");

El código define varias funciones controladoras que se asocian a rutas en una aplicación web. A continuación, explicaré cada parte paso a paso:

1. Importación de `pool`:
   ```javascript
   import {pool} from "../db.js"
   ```
   - Esto importa una variable llamada `pool` desde un módulo denominado `"../db.js"`. Esta variable parece ser una conexión a una base de datos y se utiliza en las funciones controladoras.

2. Controlador `signin`:
   ```javascript
   export const signin = (req, res) => res.send("ingresando");
   ```
   - Este es un controlador para la ruta de inicio de sesión. Cuando se accede a esta ruta, responde con un mensaje de "ingresando". Esto es una respuesta de ejemplo y generalmente se utilizaría para autenticar a los usuarios.

3. Controlador `signup`:
   ```javascript
   export const signup = async (req, res) => {
       const {name, email, password} = req.body;
       res.send("Registrando");

       const result = await pool.query("INSERT INTO usuarios (name, email, password) VALUES ($1, $2, $3)", [name, email, password]);
       console.log(result);
   };
   ```
   - Este es un controlador para la ruta de registro de usuarios. Cuando se accede a esta ruta, realiza lo siguiente:
     - Extrae los datos `name`, `email` y `password` del cuerpo de la solicitud (`req.body`), que se espera que sean proporcionados por el cliente.
     - Responde con un mensaje "Registrando".
     - Lleva a cabo una consulta a la base de datos utilizando la variable `pool`. Realiza una inserción en la tabla `usuarios` con los valores proporcionados.
     - Registra el resultado de la consulta en la variable `result` y lo imprime en la consola.

4. Controlador `signout`:
   ```javascript
   export const signout = (req, res) => res.send("Cerrando sesion");
   ```
   - Este es un controlador para la ruta de cierre de sesión. Cuando se accede a esta ruta, responde con un mensaje de "Cerrando sesión". Este mensaje generalmente se utilizaría para indicar que un usuario ha cerrado sesión en la aplicación.

5. Controlador `profile`:
   ```javascript
   export const profile = (req, res) => res.send("Perfil de usuario");
   ```
   - Este es un controlador para la ruta de perfil de usuario. Cuando se accede a esta ruta, responde con un mensaje "Perfil de usuario". Esto podría utilizarse para mostrar el perfil del usuario una vez que ha iniciado sesión en la aplicación.

Los controladores realizan diversas acciones, como el registro de usuarios en una base de datos, el inicio de sesión, el cierre de sesión y la visualización de perfiles de usuarios. Las respuestas en forma de mensajes de texto son solo ejemplos y normalmente se personalizarían según las necesidades de la aplicación.

# Agustin Gutierrez

@@ -2,7 +2,7 @@ import app from "./app.js";
import {pool} from "./db.js"

pool.query("SELECT NOW()", (err,res) => {
    console.log(err,res.rows);
    console.log(err,res);
    app.listen(3000);
    console.log('server on port',3000)
    pool.end();
});

Vamos a analizar este código paso a paso:

1. Importación de módulos y archivos:
   ```javascript
   import app from "./app.js";
   import { pool } from "./db.js";
   ```
   - Se importa un módulo llamado `app` desde un archivo llamado `"app.js"`. Esto sugiere que `app` contiene la lógica para configurar el servidor web.
   - También se importa una variable llamada `pool` desde un archivo llamado `"db.js"`. La variable `pool` probablemente se refiere a una conexión de base de datos.

2. Consulta a la base de datos:
   ```javascript
   pool.query("SELECT NOW()", (err, res) => {
       console.log(err, res.rows);
       console.log(err, res);
   });
   ```
   - Se utiliza la variable `pool` (que es una conexión a la base de datos) para ejecutar una consulta SQL. En este caso, la consulta es `"SELECT NOW()"`, que se utiliza para obtener la fecha y hora actual de la base de datos.
   - Se proporciona una función de devolución de llamada `(err, res)` para manejar el resultado de la consulta. La función de devolución de llamada recibe dos argumentos: `err` (para errores) y `res` (para resultados).
   - Dentro de la función de devolución de llamada, se imprime en la consola tanto los posibles errores como los resultados de la consulta. Esto permite verificar si la consulta se ha ejecutado con éxito.

3. Inicio del servidor web:
   ```javascript
   app.listen(3000);
   console.log('server on port', 3000);
   ```
   - Se inicia el servidor web utilizando el método `listen` en la variable `app`. El servidor escuchará en el puerto 3000.
   - Se muestra un mensaje en la consola indicando que el servidor se ha iniciado correctamente en el puerto 3000.

4. Cierre de la conexión a la base de datos:
   ```javascript
   pool.end();
   ```
   - Se llama al método `end()` en la variable `pool` para cerrar la conexión a la base de datos. Esto se realiza después de ejecutar la consulta y antes de que el servidor web esté completamente en funcionamiento.

En resumen, este código realiza las siguientes acciones:

1. Conecta a una base de datos PostgreSQL utilizando la variable `pool`.
2. Ejecuta una consulta para obtener la fecha y hora actual desde la base de datos y registra cualquier error o resultado en la consola.
3. Inicia un servidor web en el puerto 3000 utilizando la variable `app`.
4. Cierra la conexión a la base de datos utilizando `pool.end()`.

# Matias Ivan

@@ -1,15 +1,19 @@
import {pool} from "../db.js"
import bcrypt from "bcrypt";

export const signin = (req, res) => res.send("ingresando");

export const signup = async(req, res) => {
    const {name , email, password} = req.body;

    try {   
        const result = await pool.query("INSERT INTO usuarios (name, email, password) VALUES ($1, $2, $3) RETURNING *", [name, email, password]);
    try {  
        const hashedPassword = await bcrypt.hash(password, 10);ç
        console.log(hashedPassword);

        const result = await pool.query("INSERT INTO usuarios (name, email, password) VALUES ($1, $2, $3) RETURNING *", [name, email, hashedPassword]);

        console.log(result);
         return res.json(result.rows[0]));
         return res.json(result.rows[0]);
    } catch (error) {
        if(error.code ==="23505"){
            return res.status(400).json({message: "El correo ya esta registrado"});
        }
    }
};
export const signout = (req, res) => res.send("Cerrando sesion");                                           
export const profile = (req, res) => res.send("Perfil de usuario");

El código se encarga de manejar la autenticación de usuarios, y se utiliza una base de datos PostgreSQL y la biblioteca `bcrypt` para el almacenamiento seguro de contraseñas. A continuación, explicaré cada parte paso a paso:

1. Importación de módulos y archivos:
   ```javascript
   import { pool } from "../db.js";
   import bcrypt from "bcrypt";
   ```
   - Se importa una variable `pool` desde un archivo `"../db.js"`. Esto sugiere que `pool` es una conexión a una base de datos PostgreSQL.
   - También se importa la biblioteca `bcrypt` para el almacenamiento seguro de contraseñas.

2. Controlador `signin`:
   ```javascript
   export const signin = (req, res) => res.send("ingresando");
   ```
   - Este es un controlador para la ruta de inicio de sesión (`signin`). Cuando se accede a esta ruta, el servidor responde con el mensaje "ingresando". Normalmente, este controlador se utilizaría para mostrar una página de inicio de sesión o para indicar que el usuario ha iniciado sesión con éxito.

3. Controlador `signup`:
   ```javascript
   export const signup = async (req, res) => {
       const { name, email, password } = req.body;
    ```
   - Este es un controlador para la ruta de registro de usuarios (`signup`). Cuando se accede a esta ruta, el servidor responde con el mensaje "Registrando".
   - Luego, el código espera recibir datos (`name`, `email`, `password`) del cuerpo de la solicitud (`req.body`).

4. Hashing de la contraseña:
   ```javascript
   const hashedPassword = await bcrypt.hash(password, 10);
   console.log(hashedPassword);
   ```
   - Utiliza la biblioteca `bcrypt` para realizar el hash (función de hash) de la contraseña proporcionada (`password`) con un factor de trabajo de 10. El hash resultante es más seguro que almacenar la contraseña en texto plano.
   - El hash de la contraseña se almacena en la variable `hashedPassword`, y se muestra en la consola con `console.log`.

5. Inserción de usuario en la base de datos con contraseña hash:
   ```javascript
   const result = await pool.query("INSERT INTO usuarios (name, email, password) VALUES ($1, $2, $3) RETURNING *", [name, email, hashedPassword]);
   console.log(result);
   return res.json(result.rows[0]);
   ```
   - Se utiliza la variable `pool` para ejecutar una consulta SQL que inserta un nuevo usuario en la tabla `usuarios` de la base de datos.
   - La contraseña almacenada en `hashedPassword` se inserta en lugar de la contraseña en texto plano.
   - El resultado de la consulta se almacena en la variable `result`, y luego se envía el primer registro insertado como respuesta en formato JSON.

6. Controlador `signout`:
   ```javascript
   export const signout = (req, res) => res.send("Cerrando sesion");
   ```
   - Este es un controlador para la ruta de cierre de sesión (`signout`). Cuando se accede a esta ruta, el servidor responde con el mensaje "Cerrando sesión". Normalmente, este controlador se utilizaría para cerrar la sesión del usuario.

7. Controlador `profile`:
   ```javascript
   export const profile = (req, res) => res.send("Perfil de usuario");
   ```
   - Este es un controlador para la ruta de perfil de usuario (`profile`). Cuando se accede a esta ruta, el servidor responde con el mensaje "Perfil de usuario". Este controlador generalmente se usaría para mostrar el perfil del usuario que ha iniciado sesión.

En resumen, el código proporciona controladores para las rutas de inicio de sesión, registro, cierre de sesión y perfil de usuario. Además, el código utiliza la biblioteca `bcrypt` para almacenar las contraseñas de los usuarios de manera segura mediante la función de hash.

# Ludmila Rossi

@@ -1,5 +1,6 @@
import {pool} from "../db.js"
import bcrypt from "bcrypt";
import {createAccsessToken} from "../libs/jwt.js"

export const signin = (req, res) => res.send("ingresando");

@@ -12,8 +13,13 @@ export const signup = async(req, res) => {

        const result = await pool.query("INSERT INTO usuarios (name, email, password) VALUES ($1, $2, $3) RETURNING *", [name, email, hashedPassword]);

        const token = await createAccsessToken({id: result.rows[0].id});
        console.log(result);
         return res.json(result.rows[0]);
         //return res.json(result.rows[0]);
         return res.json({
            token: token,

         });
    } catch (error) {
        if(error.code ==="23505"){
            return res.status(400).json({message: "El correo ya esta registrado"});
        }
    }
};
export const signout = (req, res) => res.send("Cerrando sesion");                                           
export const profile = (req, res) => res.send("Perfil de usuario");

El código  es una extensión del código anterior que maneja la autenticación de usuarios y ahora incluye la generación y envío de tokens de acceso utilizando JSON Web Tokens (JWT). Vamos a analizar este código paso a paso:

1. Importación de módulos y archivos:
   ```javascript
   import { pool } from "../db.js";
   import bcrypt from "bcrypt";
   import { createAccsessToken } from "../libs/jwt.js";
   ```
   - Se importan los módulos y archivos necesarios, incluyendo `pool` para la base de datos, `bcrypt` para el hashing de contraseñas y `createAccsessToken` desde `"../libs/jwt.js"` para generar tokens JWT.

2. Controlador `signin`:
   ```javascript
   export const signin = (req, res) => res.send("ingresando");
   ```
   - Este controlador para la ruta de inicio de sesión (`signin`) aún responde con el mensaje "ingresando". Sin embargo, es probable que en esta etapa se realice la autenticación real del usuario y se genere un token JWT para la sesión.

3. Controlador `signup`:
   ```javascript
   export const signup = async(req, res) => {
       const { name, email, password } = req.body;
       try {
           const hashedPassword = await bcrypt.hash(password, 10);
           const result = await pool.query("INSERT INTO usuarios (name, email, password) VALUES ($1, $2, $3) RETURNING *", [name, email, hashedPassword]);
           const token = await createAccsessToken({ id: result.rows[0].id });
           return res.json({ token: token });
       } catch (error) {
           if (error.code === "23505") {
               return res.status(400).json({ message: "El correo ya está registrado" });
           }
       }
   };
   ```
   - Este controlador para la ruta de registro de usuarios (`signup`) ha sido extendido para incluir la generación de un token JWT.
   - Después de hacer el hash de la contraseña, se realiza una inserción en la base de datos con la contraseña hasheada.
   - Luego, se genera un token de acceso (JWT) utilizando la función `createAccsessToken` y se incluye en la respuesta en formato JSON.

4. Controlador `signout`:
   ```javascript
   export const signout = (req, res) => res.send("Cerrando sesión");
   ```
   - Este controlador para la ruta de cierre de sesión (`signout`) sigue respondiendo con el mensaje "Cerrando sesión". Normalmente, se utilizaría para cerrar la sesión del usuario, pero en este fragmento, no se realiza ninguna acción específica de cierre de sesión.

5. Controlador `profile`:
   ```javascript
   export const profile = (req, res) => res.send("Perfil de usuario");
   ```
   - Este controlador para la ruta de perfil de usuario (`profile`) continúa respondiendo con el mensaje "Perfil de usuario". Por lo general, se usaría para mostrar el perfil del usuario una vez que ha iniciado sesión.

En resumen, el código extiende la funcionalidad del registro de usuarios para incluir la generación y envío de tokens de acceso JWT. Los tokens JWT se utilizan comúnmente para autenticar y autorizar a los usuarios en una aplicación web o API.

# Alejo Hernan Gutierrez

      const token = await createAccsessToken({id: result.rows[0].id});
        console.log(result);
         //return res.json(result.rows[0]);
         return res.json({
            token: token,

         });
        res.cookie("token", token, {
            httpOnly: true,
            sameSite: "none",
            maxAge: 60 * 60 * 24 * 1000,}) // 1 day
         return res.json(result.rows[0]);
    } catch (error) {
        if(error.code ==="23505"){
            return res.status(400).json({message: "El correo ya esta registrado"});
        }
    }
};
export const signout = (req, res) => res.send("Cerrando sesion");                                           
export const profile = (req, res) => res.send("Perfil de usuario");

El código que has proporcionado continúa la extensión de los controladores de inicio de sesión y registro de usuarios, incluyendo la generación de un token JWT y su almacenamiento en una cookie. A continuación, se explica paso a paso:

1. Generación de un token JWT:
   ```javascript
   const token = await createAccsessToken({ id: result.rows[0].id });
   ```
   - Se genera un token de acceso (JWT) utilizando la función `createAccsessToken`, que se espera que cree un token JWT basado en el ID del usuario recién registrado en la base de datos. El token se almacena en la variable `token`.

2. Impresión del resultado de la inserción en la base de datos:
   ```javascript
   console.log(result);
   ```
   - Se imprime el resultado de la inserción en la base de datos en la consola. Esto permite verificar si la operación de inserción se realizó correctamente.

3. Almacenamiento del token en una cookie:
   ```javascript
   res.cookie("token", token, {
       httpOnly: true,
       sameSite: "none",
       maxAge: 60 * 60 * 24 * 1000,
   });
   ```
   - Se almacena el token en una cookie llamada "token" utilizando `res.cookie`. La cookie se configura con varias opciones:
     - `httpOnly: true`: Esto asegura que la cookie solo sea accesible a través de HTTP y no esté disponible para JavaScript en el cliente.
     - `sameSite: "none"`: Esto controla cómo se envía la cookie en las solicitudes de terceros. "None" significa que la cookie se enviará en todas las solicitudes, incluyendo las de dominios de terceros.
     - `maxAge: 60 * 60 * 24 * 1000`: La cookie tiene un tiempo de vida máximo de 24 horas (1 día), especificado en milisegundos.

4. Respuesta con el token y los datos del usuario:
   ```javascript
   return res.json({
       token: token,
   });
   ```
   - Se responde con un objeto JSON que contiene el token generado. Esto permite al cliente utilizar el token para futuras solicitudes y autenticación.

5. Controlador `signout`:
   ```javascript
   export const signout = (req, res) => res.send("Cerrando sesión");
   ```
   - Este controlador para la ruta de cierre de sesión (`signout`) continúa respondiendo con el mensaje "Cerrando sesión". No se realiza ninguna acción específica de cierre de sesión en este fragmento.

6. Controlador `profile`:
   ```javascript
   export const profile = (req, res) => res.send("Perfil de usuario");
   ```
   - Este controlador para la ruta de perfil de usuario (`profile`) continúa respondiendo con el mensaje "Perfil de usuario". Por lo general, se utilizaría para mostrar el perfil del usuario una vez que ha iniciado sesión.

En resumen, el código extiende la funcionalidad del registro de usuarios para incluir la generación de un token JWT y su almacenamiento en una cookie. El token JWT se utiliza comúnmente para autenticar a los usuarios en una aplicación web o API, y su almacenamiento en una cookie facilita la gestión de la sesión del usuario.

# Juan Valladares

import app from "./app.js";

app.listen(3000);

console.log("server on port", 3000);

El fragmento de código que has proporcionado es relativamente sencillo y se encarga de iniciar un servidor web utilizando la aplicación (app) definida en otro archivo llamado "app.js". A continuación, te explicaré paso a paso lo que hace este código:

1. Importación del módulo "app":
   ```javascript
   import app from "./app.js";
   ```
   - Se importa el módulo "app" desde el archivo "app.js". El archivo "app.js" es donde se ha definido y configurado la aplicación del servidor web.

2. Inicio del servidor web:
   ```javascript
   app.listen(3000);
   ```
   - Se inicia el servidor web llamando al método `listen` en el objeto "app". El servidor escuchará en el puerto 3000.

3. Mensaje de confirmación en la consola:
   ```javascript
   console.log("server on port", 3000);
   ```
   - Se muestra un mensaje en la consola que indica que el servidor se ha iniciado correctamente en el puerto 3000. Esto es útil para que el desarrollador sepa que el servidor está en funcionamiento y listo para recibir solicitudes.

En resumen, este código importa la aplicación del servidor web desde otro archivo y la inicia en el puerto 3000. Luego, muestra un mensaje en la consola para confirmar que el servidor está en funcionamiento y escuchando en el puerto especificado. Este es un paso común en la puesta en marcha de una aplicación web o API utilizando Node.js y frameworks como Express.

import jwt from "jsonwebtoken";

export const createAccessToken = (paylod) => {
    return new Promise((resolve, reject) => {
        jwt.sign(paylod, "xyz123", { expiresIn: "1d" },
        (err, token) => {
            if (err) reject(err);
            resolve(token);
    });
    });
};

Es una función que crea un token de acceso utilizando la biblioteca "jsonwebtoken" (JWT) en JavaScript. A continuación, explicaré paso a paso lo que hace este código:

1. Importación del módulo "jsonwebtoken":
   ```javascript
   import jwt from "jsonwebtoken";
   ```
   - Se importa el módulo "jsonwebtoken". Esta biblioteca se utiliza para generar y verificar tokens JWT, que son comunes en la autenticación y autorización de aplicaciones web y API.

2. Definición de la función `createAccessToken`:
   ```javascript
   export const createAccessToken = (payload) => {
       return new Promise((resolve, reject) => {
           // ... Código ...
       });
   };
   ```
   - Se define una función llamada `createAccessToken` que toma un argumento llamado `payload`. El `payload` generalmente contiene información que se codificará en el token JWT, como datos del usuario o información relacionada con la autenticación.

3. Creación de un token JWT:
   ```javascript
   jwt.sign(payload, "xyz123", { expiresIn: "1d" }, (err, token) => {
       if (err) reject(err);
       resolve(token);
   });
   ```
   - Dentro de la función `createAccessToken`, se llama a la función `jwt.sign`. Esta función se utiliza para crear un token JWT.
   - Se pasan tres argumentos a `jwt.sign`:
     - `payload`: El contenido que se incluirá en el token JWT. En este caso, es el `payload` que se pasó como argumento a la función `createAccessToken`.
     - `"xyz123"`: Esta es la clave secreta que se utiliza para firmar (encriptar) el token. Esta clave debe ser secreta y segura para garantizar la integridad del token.
     - `{ expiresIn: "1d" }`: Esta opción especifica que el token expirará después de un día ("1d") desde su emisión.
   - La función de devolución de llamada `(err, token)` se ejecuta después de crear el token. Si se crea el token con éxito, se llama a `resolve(token)` para resolver la promesa con el token. Si se produce un error, se llama a `reject(err)` para rechazar la promesa con el error.

4. Devolución de una promesa:
   ```javascript
   return new Promise((resolve, reject) => {
       // ... Código ...
   });
   ```
   - La función `createAccessToken` devuelve una promesa. Esto permite que el código que llama a esta función espere a que se cree el token y luego actúe en consecuencia.

En resumen, este código define una función `createAccessToken` que utiliza la biblioteca "jsonwebtoken" para crear un token JWT basado en un `payload` y una clave secreta. El token generado tiene un tiempo de expiración de un día y se devuelve en una promesa que resuelve con el token o se rechaza con un error en caso de problemas.

{
  "name": "pern-stack",
  "version": "1.0.0",
  "description": "",
  "main": "src/index.js",
  "type": "module",
  "scripts": {
    "dev": "nodemon .",
    "start": "node ."
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "bcrypt": "^5.1.1",
    "cookie-parser": "^1.4.6",
    "cors": "^2.8.5",
    "express": "^4.18.2",
    "express-promise-router": "^4.1.1",
    "jsonwebtoken": "^9.0.2",
    "md5": "^2.3.0",
    "morgan": "^1.10.0",
    "pg": "^8.11.3",
    "zod": "^3.22.2"
  },
  "devDependencies": {
    "eslint": "^8.49.0",
    "nodemon": "^3.0.1"
  }
}

Es un archivo `package.json`, que es un archivo de configuración utilizado en proyectos de Node.js para especificar información sobre el proyecto, sus dependencias y scripts personalizados. A continuación, te explicaré paso a paso el contenido de este archivo:

1. **Nombre del proyecto (`name`)**:
   - `"name": "pern-stack"`
   - Define el nombre del proyecto, que en este caso es "pern-stack". Esto es útil para identificar el proyecto y suele coincidir con el nombre de la carpeta en la que se encuentra.

2. **Versión del proyecto (`version`)**:
   - `"version": "1.0.0"`
   - Especifica la versión actual del proyecto. La convención generalmente sigue el formato "X.Y.Z", donde "X" es la versión principal, "Y" es la versión secundaria y "Z" es la revisión.

3. **Descripción del proyecto (`description`)**:
   - `"description": ""`
   - Puede proporcionar una breve descripción del proyecto, aunque en este caso está en blanco.

4. **Archivo principal (`main`)**:
   - `"main": "src/index.js"`
   - Indica el archivo principal del proyecto que se debe ejecutar cuando se inicia la aplicación. En este caso, el archivo principal es "src/index.js", que se encuentra en la carpeta "src".

5. **Tipo de módulo (`type`)**:
   - `"type": "module"`
   - Especifica que el proyecto utiliza el sistema de módulos ECMAScript (ES6). Esto permite la importación y exportación de módulos utilizando la sintaxis ES6.

6. **Scripts personalizados (`scripts`)**:
   - `"scripts": { "dev": "nodemon .", "start": "node ." }`
   - Define dos scripts personalizados:
     - `"dev"`: Utiliza el paquete `nodemon` para reiniciar la aplicación cuando se detectan cambios en los archivos del proyecto. Esto es útil durante el desarrollo para una recarga automática de la aplicación.
     - `"start"`: Inicia la aplicación utilizando el comando `node .`.

7. **Palabras clave (`keywords`)**:
   - `"keywords": []`
   - Puedes especificar palabras clave que describan el proyecto, pero en este caso, el campo está vacío.

8. **Autor (`author`)**:
   - `"author": ""`
   - Puede indicar el nombre del autor del proyecto, aunque en este caso no se ha proporcionado ninguna información.

9. **Licencia (`license`)**:
   - `"license": "ISC"`
   - Define la licencia bajo la cual se distribuirá el proyecto. En este caso, se utiliza la Licencia Pública de Internet de IBM (ISC).

10. **Dependencias (`dependencies`)**:
    - Enumera las dependencias del proyecto, es decir, los paquetes de Node.js que se utilizan en el proyecto. Cada dependencia se enumera con su nombre y versión específica. Por ejemplo, `bcrypt` versión 5.1.1, `express` versión 4.18.2, etc.

11. **Dependencias de desarrollo (`devDependencies`)**:
    - Enumera las dependencias que son necesarias solo durante el desarrollo del proyecto. Por ejemplo, `nodemon` se utiliza para reiniciar automáticamente la aplicación durante el desarrollo.



# Juana Natalia Gutierrez

import Router from "express-promise-router";
import { actualizarTarea, crearTarea, eliminarTarea, listarTarea, listarTareas} from "../controllers/tareas.controller.js";
import {isAuth} from "../middlewares/auth.middlewares.js"
const router = Router();

router.get('/tareas',isAuth, listarTareas );

router.get('/tareas/:id', listarTarea );

router.post('/tareas',crearTarea );

router.put('/tareas/:id', actualizarTarea );

router.delete('/tareas/:id', eliminarTarea );

export default router;

A continuación, te explicaré paso a paso lo que hace este código:

1. **Importación de módulos y controladores**:
   ```javascript
   import Router from "express-promise-router";
   import { actualizarTarea, crearTarea, eliminarTarea, listarTarea, listarTareas } from "../controllers/tareas.controller.js";
   import { isAuth } from "../middlewares/auth.middlewares.js";
   ```
   - Se importa el módulo `express-promise-router`, que se utiliza para crear un enrutador de Express. Luego, se importan varias funciones de controladores y middleware desde otros archivos. Los controladores son responsables de manejar las solicitudes HTTP, y el middleware `isAuth` se utiliza para autenticar a los usuarios.

2. **Creación del enrutador (`router`)**:
   ```javascript
   const router = Router();
   ```
   - Se crea un objeto de enrutador utilizando la función `Router()` proporcionada por el módulo `express-promise-router`.

3. **Definición de rutas**:
   Se definen varias rutas y se especifica qué controladores manejarán las solicitudes HTTP para esas rutas. Cada ruta está asociada a una acción específica, como crear, actualizar, listar o eliminar tareas. Aquí están las rutas definidas:

   - Ruta `GET /tareas`:
     ```javascript
     router.get('/tareas', isAuth, listarTareas);
     ```
     - Esta ruta se asocia al controlador `listarTareas`. Requiere autenticación ya que se incluye el middleware `isAuth`. Cuando se hace una solicitud GET a "/tareas", se ejecuta el controlador `listarTareas`.

   - Ruta `GET /tareas/:id`:
     ```javascript
     router.get('/tareas/:id', listarTarea);
     ```
     - Esta ruta se asocia al controlador `listarTarea`. Cuando se hace una solicitud GET a "/tareas/{id}", se ejecuta el controlador `listarTarea`. La variable `id` se utiliza para identificar una tarea específica.

   - Ruta `POST /tareas`:
     ```javascript
     router.post('/tareas', crearTarea);
     ```
     - Esta ruta se asocia al controlador `crearTarea`. Cuando se hace una solicitud POST a "/tareas", se ejecuta el controlador `crearTarea`. Esta ruta se utiliza para crear una nueva tarea.

   - Ruta `PUT /tareas/:id`:
     ```javascript
     router.put('/tareas/:id', actualizarTarea);
     ```
     - Esta ruta se asocia al controlador `actualizarTarea`. Cuando se hace una solicitud PUT a "/tareas/{id}", se ejecuta el controlador `actualizarTarea`. La variable `id` se utiliza para identificar la tarea que se actualizará.

   - Ruta `DELETE /tareas/:id`:
     ```javascript
     router.delete('/tareas/:id', eliminarTarea);
     ```
     - Esta ruta se asocia al controlador `eliminarTarea`. Cuando se hace una solicitud DELETE a "/tareas/{id}", se ejecuta el controlador `eliminarTarea`. La variable `id` se utiliza para identificar la tarea que se eliminará.

4. **Exportación del enrutador (`router`)**:
   ```javascript
   export default router;
   ```
   - El enrutador `router` se exporta como el valor predeterminado de este módulo. Esto permite importar y utilizar este enrutador en otros archivos, como el archivo principal de la aplicación.

En resumen, este código configura un enrutador Express que define varias rutas y asocia controladores específicos para manejar las solicitudes HTTP en una API. También incluye un middleware de autenticación (`isAuth`) para proteger ciertas rutas.

# Tatiana Gimenez Rios

import express from 'express';
import morgan from 'morgan';
import tareasRoutes from "./router/tareas.routes.js"
import authRoutes from "./router/auth.routes.js"
import cookieParser from "cookie-parser";

const app = express();
//Middlewares
app.use(morgan("dev"));
app.use(cookieParser());
app.use(express.json());
app.use(express.urlencoded({ extended: false }));

app.get('/',(req,res) => res.json({ message: "Bienvenidos a mi primer proyecto" }));
app.use('/api',tareasRoutes);
app.use('/api',authRoutes)
//Manejando errores
app.use((err,req,res,next) => {
    res.status(500).json({
        status:'error',
        message: err.message
    });
});

export default app;

Aquí se configuran rutas, middleware y se define la lógica de manejo de errores. A continuación, se explica paso a paso lo que hace este código:

1. **Importación de módulos**:
   ```javascript
   import express from 'express';
   import morgan from 'morgan';
   import tareasRoutes from "./router/tareas.routes.js";
   import authRoutes from "./router/auth.routes.js";
   import cookieParser from "cookie-parser";
   ```
   - Se importan varios módulos necesarios para la aplicación:
     - `express`: Importa el módulo Express, que es un framework web para Node.js.
     - `morgan`: Importa el módulo "morgan", que se utiliza para registrar las solicitudes HTTP en la consola.
     - `tareasRoutes` y `authRoutes`: Importan los enrutadores definidos en otros archivos. Cada enrutador maneja rutas específicas de la aplicación.
     - `cookieParser`: Importa el módulo "cookie-parser", que se utiliza para analizar las cookies en las solicitudes HTTP.

2. **Creación de una instancia de Express (`app`)**:
   ```javascript
   const app = express();
   ```
   - Se crea una instancia de la aplicación Express llamada `app`. Esta instancia se utiliza para configurar y manejar las rutas y middleware de la aplicación.

3. **Configuración de middleware**:
   ```javascript
   app.use(morgan("dev"));
   app.use(cookieParser());
   app.use(express.json());
   app.use(express.urlencoded({ extended: false }));
   ```
   - Se configuran varios middleware en la aplicación Express:
     - `morgan("dev")`: Se utiliza el middleware "morgan" con el formato "dev" para registrar las solicitudes HTTP en la consola. Esto es útil para el registro y seguimiento de las solicitudes entrantes.
     - `cookieParser()`: Se utiliza el middleware "cookie-parser" para analizar y gestionar las cookies en las solicitudes HTTP.
     - `express.json()`: Se habilita el análisis de datos JSON en las solicitudes. Esto permite que la aplicación reciba datos en formato JSON.
     - `express.urlencoded({ extended: false })`: Se habilita el análisis de datos codificados en URL en las solicitudes. El parámetro `extended` se establece en `false`.

4. **Manejo de rutas**:
   ```javascript
   app.get('/', (req, res) => res.json({ message: "Bienvenidos a mi primer proyecto" }));
   app.use('/api', tareasRoutes);
   app.use('/api', authRoutes);
   ```
   - Se definen varias rutas y se asocian con diferentes enrutadores:
     - La primera ruta es una ruta raíz ("'/'") que responde con un mensaje de bienvenida cuando se accede a la raíz del servidor.
     - Se utiliza `app.use` para asociar dos enrutadores a rutas específicas. Las rutas asociadas a `tareasRoutes` comienzan con "/api" y se manejan en el enrutador de tareas. Las rutas asociadas a `authRoutes` también comienzan con "/api" y se manejan en el enrutador de autenticación.

5. **Manejo de errores**:
   ```javascript
   app.use((err, req, res, next) => {
       res.status(500).json({
           status: 'error',
           message: err.message
       });
   });
   ```
   - Se define un manejador de errores utilizando `app.use`. Este manejador se ejecutará cuando se produzca un error en la aplicación. En caso de error, responde con un objeto JSON que indica un estado de error y proporciona un mensaje de error.

6. **Exportación de la aplicación (`app`)**:
   ```javascript
   export default app;
   ```
   - La aplicación Express se exporta como el valor predeterminado de este módulo. Esto permite importar y utilizar esta aplicación en otros archivos, como el archivo principal de la aplicación.

En resumen, este código configura una aplicación Express, define rutas, aplica middleware para el manejo de solicitudes y errores, y exporta la aplicación para su uso en otros archivos. Esta configuración es común en aplicaciones web y API desarrolladas con Node.js y Express.

# Agustin Gutierrez

import jwt from "jsonwebtoken";

export const isAuth = (req, res, next) => {
    const token = req.cookies.token;

    if (!token) {
        return res.status(401).json({
            message: 'No estas autorizado'
        });
    }
    jwt.verify(token, "xyz123", (err, decoded) => {
        if (err) {
            return res.status(401).json({
                message: 'No estas autorizado'
            });
        }
        req.usuarioId = decoded.id; //req.usuarioId luego req.userId
    }); 
};

El fragmento de código que proporcionado define un middleware de autenticación llamado `isAuth` en una aplicación Node.js. El middleware se encarga de verificar la autenticación del usuario utilizando tokens JWT. A continuación, se explica paso a paso lo que hace este código:

1. **Importación del módulo `jsonwebtoken`**:
   ```javascript
   import jwt from "jsonwebtoken";
   ```
   - Se importa el módulo "jsonwebtoken," que se utiliza para verificar y descifrar tokens JWT.

2. **Definición del middleware `isAuth`**:
   ```javascript
   export const isAuth = (req, res, next) => {
       // ... Código ...
   };
   ```
   - Se exporta una función llamada `isAuth` que actuará como middleware de autenticación. Esta función toma tres parámetros: `req` (solicitud), `res` (respuesta) y `next` (siguiente middleware o función).

3. **Obtención del token JWT desde las cookies**:
   ```javascript
   const token = req.cookies.token;
   ```
   - El middleware intenta obtener el token JWT desde las cookies de la solicitud. Esto asume que el token se almacena en una cookie llamada "token."

4. **Verificación de la existencia del token**:
   ```javascript
   if (!token) {
       return res.status(401).json({
           message: 'No estás autorizado'
       });
   }
   ```
   - El middleware verifica si no se encontró ningún token en las cookies. Si no se encuentra ningún token, responde con un código de estado 401 (No autorizado) y un mensaje que indica que el usuario no está autorizado.

5. **Verificación del token JWT**:
   ```javascript
   jwt.verify(token, "xyz123", (err, decoded) => {
       if (err) {
           return res.status(401).json({
               message: 'No estás autorizado'
           });
       }
       req.usuarioId = decoded.id; // req.usuarioId luego req.userId
   });
   ```
   - Si se encuentra un token en las cookies, el middleware utiliza la función `jwt.verify` para verificar la autenticidad del token. La función `jwt.verify` toma tres argumentos:
     - `token`: El token JWT que se verificará.
     - `"xyz123"`: La clave secreta que se utilizará para verificar el token. Debe coincidir con la clave utilizada para firmar el token.
     - Una función de devolución de llamada que manejará el resultado de la verificación.
   - Si el token es válido y se verifica correctamente, no se produce un error. En ese caso, el token se descifra y se almacena en la variable `decoded`. Luego, el middleware agrega la propiedad `usuarioId` al objeto `req` (solicitud), que se utilizará posteriormente en otras partes de la aplicación.

6. **Llamada a la siguiente función middleware**:
   ```javascript
   next();
   ```
   - Si el token es válido, se llama a la función `next()` para permitir que la solicitud continúe hacia los siguientes middleware o rutas de la aplicación.

En resumen, este middleware `isAuth` se utiliza para verificar la autenticación de un usuario utilizando tokens JWT almacenados en cookies. Si el token no está presente o es inválido, responde con un estado 401 (No autorizado). Si el token es válido, permite que la solicitud continúe y agrega el ID del usuario decodificado a la solicitud para su uso posterior en la aplicación.