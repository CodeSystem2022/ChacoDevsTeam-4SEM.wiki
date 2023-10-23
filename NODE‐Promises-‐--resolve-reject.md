<p align="center" width="100%">
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/9bec383a-e8d7-419e-a404-7de5dec34ad7"> 
</p>

# Funciones hola, hablar y adios:

**_hola(nombre):_** Esta función toma un argumento nombre y devuelve una promesa. Dentro de la promesa, hay un temporizador que espera 1 segundo (setTimeout) antes de imprimir "Hola [nombre]" en la consola y resolver la promesa con el mismo nombre.

**_hablar(nombre):_** Similar a hola, esta función también toma un argumento nombre y devuelve una promesa. Después de un segundo de espera, imprime "bla bla bla bla" en la consola y resuelve la promesa con el mismo nombre.

**_adios(nombre):_** Al igual que las anteriores, toma un argumento nombre y devuelve una promesa. Después de un segundo de espera, imprime "Adios [nombre]" en la consola y rechaza la promesa con el mensaje de error "Hay un error".

### **Uso de Promesas:**
console.log('Iniciando el proceso... ');: Imprime "Iniciando el proceso..." en la consola.

hola('Ariel'): Se llama a la función hola con el argumento "Ariel". Como hola devuelve una promesa, puedes encadenar métodos then para manejar el resultado de la promesa.

.then(hablar): Después de que la promesa devuelta por hola se resuelve, se llama a la función hablar (sin ejecutarla, solo se pasa como referencia). Esto es posible porque hablar también devuelve una promesa.

.then(hablar): Similar al paso anterior, después de que la promesa devuelta por la primera llamada a hablar se resuelve, se llama a la función hablar nuevamente.

.then(hablar): Una vez más, se llama a hablar después de que la segunda llamada se resuelve.

.then(adios): Después de que la tercera llamada a hablar se resuelve, se llama a la función adios.

.then((nombre) => {...}): Después de que la promesa devuelta por adios se rechaza, el método catch no se ejecuta porque el error es manejado en el reject de adios. En su lugar, se ejecuta este bloque then y se imprime "Terminando el proceso".

.catch(error => {...}): En caso de que se produzca un error (cuando la promesa devuelta por adios se rechaza), este bloque catch se ejecuta y muestra el mensaje de error en la consola.

En resumen, este código demuestra cómo usar promesas para realizar operaciones asíncronas en secuencia y cómo manejar los resultados y errores de esas operaciones de forma estructurada. Las promesas permiten un manejo más claro y eficiente de las operaciones asíncronas en JavaScript.