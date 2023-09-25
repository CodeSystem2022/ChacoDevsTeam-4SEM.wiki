<p align="center">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
    <img width="33%" src="https://www.freecodecamp.org/news/content/images/size/w2000/2020/03/PERN.png">
</p>

Este es el comienzo de un proyecto backend en Node.js que utiliza el framework Express para manejar solicitudes HTTP relacionadas con la autenticación de usuarios y las tareas. Los archivos de controladores manejan la lógica de negocio y las respuestas a las solicitudes, mientras que los archivos de rutas definen las rutas y asignan las funciones de controlador correspondientes. El archivo app.js es el punto de entrada del servidor y define los middlewares necesarios, mientras que el archivo index.js inicia el servidor en el puerto 3000.
<p>A continuación se describe el propósito de cada archivo y su función en el proyecto:</p>

# `auth.controller.js`

```javascript
export const signin = (req, res) => res.send("ingresando");

export const signup = (req, res) => res.send("registrando");

export const signout = (req, res) => res.send("Cerrando sesion");

export const profile = (req, res) => res.send("Perfil de usuario");
```

Este archivo contiene cuatro funciones que manejan las solicitudes relacionadas con la autenticación de usuarios. Cada función envía una respuesta al cliente con un mensaje diferente. Estas funciones son exportadas para ser utilizadas en otros archivos.

# `tareas.controller.js`
```javascript
export const listarTareas = (req, res) => res.send('obteniendo tareas');

export const listarTarea = (req, res ) => res.send('obteniendo tarea unica');

export const crearTarea = (req, res) => res.send('creando tarea');

export const actualizarTarea = (req, res) => res.send('actualizando tarea unica');

export const eliminarTarea = (req, res) => res.send('eliminando tarea unica');
```

Este archivo contiene cinco funciones que manejan las solicitudes relacionadas con las tareas. Cada función envía una respuesta al cliente con un mensaje diferente. Estas funciones son exportadas para ser utilizadas en otros archivos.

# `auth.routes.js`
```javascript
import { Router } from "express";
import { signin, signup, signout, profile } from "../controllers/auth.controller.js";
const router = Router();

router.post("/signin", signin );

router.post("/signup", signup );

router.post("/signout", signout );

router.get("/profile", profile );

export default router; 
```
Este archivo define las rutas relacionadas con la autenticación de usuarios. Importa las funciones del archivo auth.controller.js y las asigna a las rutas correspondientes utilizando el objeto Router de Express. Luego, exporta el objeto Router para ser utilizado en otros archivos.

# `tareas.routes.js`
```javascript
import { Router } from "express";
import { actualizarTarea, crearTarea, eliminarTarea, listarTarea, listarTareas} from "../controllers/tareas.controller.js";

const router = Router();

router.get('/tareas', listarTareas );

router.get('/tareas/:id', listarTarea );

router.post('/tareas',crearTarea );

router.put('/tareas/:id', actualizarTarea );

router.delete('/tareas/:id', eliminarTarea );

export default router;
```
Este archivo define las rutas relacionadas con las tareas. Importa las funciones del archivo tareas.controller.js y las asigna a las rutas correspondientes utilizando el objeto Router de Express. Luego, exporta el objeto Router para ser utilizado en otros archivos.

# `app.js`
```javascript
import express from 'express';
import morgan from 'morgan';
import tareasRoutes from "./router/tareas.routes.js"
import authRoutes from "./router/auth.routes.js"

const app = express();
//Middlewares
app.use(morgan("dev"));
app.use(express.json());
app.use(express.urlencoded({ extended: false }));

app.get('/',(req,res) => res.json({ message: "Bienvenidos a mi primer proyecto" }));
app.use('/api',tareasRoutes);
app.use('/api',authRoutes)
//Manejando errores
app.use((err,req,res,next) => {
    res.status(500).json({
        status:'error',
        message:'err .message'
    });
});

export default app;
```
Este archivo es el punto de entrada del servidor. Importa los módulos necesarios, incluyendo los archivos de rutas, y define los middlewares necesarios. También define una ruta de inicio y utiliza las rutas definidas en los archivos auth.routes.js y tareas.routes.js. Finalmente, define un middleware para manejar errores y exporta la aplicación de Express.

# `index.js`
```javascript
import app from "./app.js";

app.listen(3000);

console.log('server on port',3000)
```
Este archivo importa la aplicación de Express desde app.js y la inicia en el puerto 3000.