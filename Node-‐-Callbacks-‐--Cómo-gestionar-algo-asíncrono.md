<p align="center" width="100%">
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/9bec383a-e8d7-419e-a404-7de5dec34ad7"> 
</p>


# Nico Balbuena 

## (Video 1) 

function soyAsincrona(){
        
           console.log('Hola,soy una funcion asincrona');

}

console.log('Iniciando el proceso...'); 

soyAsincrona();

console.log('Terminando el proceso...');


## Explicación Paso a Paso:

function soyAsincrona() {...}: Se define la función soyAsincrona, que simplemente imprime en la consola el mensaje 'Hola, soy una función asincrónica'.

console.log('Iniciando el proceso...');: Imprime en la consola el mensaje 'Iniciando el proceso...'. Esta es la primera línea de código fuera de la función soyAsincrona.

soyAsincrona();: Llama a la función soyAsincrona. Dentro de esta función, se ejecuta console.log('Hola, soy una función asincrónica');, lo que imprime 'Hola, soy una función asincrónica' en la consola.

console.log('Terminando el proceso...');: Imprime en la consola el mensaje 'Terminando el proceso...'. Esta es la última línea de código fuera de la función soyAsincrona.

Flujo de ejecución:

El programa comienza ejecutando console.log('Iniciando el proceso...'), mostrando el mensaje 'Iniciando el proceso...' en la consola.

Luego, se llama a soyAsincrona();, lo que provoca la impresión del mensaje 'Hola, soy una función asincrónica'.

Finalmente, se ejecuta console.log('Terminando el proceso...'), imprimiendo 'Terminando el proceso...' en la consola.



## (Video 2) 

function soyAsincrona(){
	setTimeout(function (miCallback)){
        console.log('Hola,soy una funcion asincrona');
}, 1000);
}

console.log('Iniciando el proceso...');
soyAsincrona(function(){
	console.log('Terminando el proceso...'); 
});

## # Explicación paso a paso:

Definición de la función soyAsincrona: Se crea una función llamada soyAsincrona que toma un argumento miCallback. Esta función usa setTimeout para simular una operación asincrónica.

setTimeout: Dentro de soyAsincrona, se llama a setTimeout con una función anónima. Esta función anónima se ejecutará después de un retraso de 1000 milisegundos (1 segundo).

Ejecución del código: Al ejecutar el programa, primero se muestra en la consola el mensaje 'Iniciando el proceso...'.

Llamada a soyAsincrona: Se llama a la función soyAsincrona con un callback. El código dentro de la función soyAsincrona espera 1 segundo antes de ejecutar la función anónima que imprime 'Hola, soy una función asincrónica' y luego llama al miCallback.

Callback de finalización: Cuando finaliza el setTimeout (después de 1 segundo), se llama al miCallback, lo que imprime 'Terminando el proceso...' en la consola. Esto ocurre después de que haya transcurrido el segundo de espera del setTimeout.

En resumen, el código simula una función asincrónica usando setTimeout, que permite que ciertas operaciones se realicen después de un retraso, y hace uso de un callback para ejecutar un proceso específico una vez que esa operación asincrónica se completa.


# Valdes Federico

## (Video 3) 

function soyAsincrona(miCallback){
	setTimeout(function (){
        console.log('Hola,soy una funcion asincrona');
		miCallback();
}, 1000);
}

console.log('Iniciando el proceso...');
soyAsincrona(function(){
	console.log('Terminando el proceso...'); 
});

Explicación paso a paso:

Definición de la función soyAsincrona:

Se declara la función soyAsincrona que toma un argumento miCallback.
Uso de setTimeout:

Dentro de soyAsincrona, se emplea la función setTimeout. Esta función de temporización se encarga de ejecutar el código proporcionado después de un cierto tiempo (en este caso, 1000 milisegundos o 1 segundo).
Función anónima dentro de setTimeout:

Dentro de setTimeout, hay una función anónima que imprime 'Hola, soy una función asincrónica' en la consola.
Luego, se ejecuta miCallback(). Esto es esencial para simular el final de una operación asincrónica.
Inicio del proceso:

Se muestra en la consola el mensaje 'Iniciando el proceso...'.
Llamada a soyAsincrona:

soyAsincrona se invoca con un callback como argumento.
Cuando se llama a soyAsincrona, se inicia el temporizador para una operación ficticia que dura 1 segundo.
Espera de 1 segundo:

Durante el tiempo de espera de 1 segundo del setTimeout, se muestra el mensaje 'Hola, soy una función asincrónica'.
Finalización del proceso:

Tras finalizar el tiempo de espera (1 segundo), se ejecuta el código del miCallback.
En este caso, el miCallback es una función anónima que imprime 'Terminando el proceso...' en la consola. Esta acción representa el final de la operación asincrónica simulada.

## (Video 4) 

function hola(nombre, miCallback){
	setTimeout(function (){
        console.log('Hola '+nombre);
		miCallback();
}, 1000);
}

function adios(nombre, otroCallback){
	setTimeout(function(){
	console.log('Adios', nombre);
	otroCallback();	
}, 1000);
}
console.log('Iniciando el proceso...');
hola('Carlos', function(){
	adios('Carlos', function(){
	console.log('Terminando el proceso...');
});	 
});

Explicacion Paso a Paso:

Definición de la función hola:

La función hola toma dos parámetros: nombre y miCallback.
Dentro de esta función, se usa setTimeout para simular una operación que toma 1 segundo.
Cuando finaliza el temporizador de 1 segundo, se ejecuta la función anónima dentro de setTimeout.
Definición de la función adios:

Similar a la función hola, adios toma dos parámetros: nombre y otroCallback.
Utiliza setTimeout para simular otra operación que también toma 1 segundo.
Al igual que en la función hola, cuando el temporizador de 1 segundo finaliza, se ejecuta la función anónima dentro de setTimeout.
Inicio del proceso:

Se muestra en la consola el mensaje 'Iniciando el proceso...'.
Llamada a hola:

Se llama a la función hola con el nombre 'Carlos' y un callback anónimo como segundo argumento.
Dentro de hola, se muestra 'Hola Carlos' después de 1 segundo.
Una vez que finaliza este setTimeout, se ejecuta el callback anónimo que se pasó como argumento a la función hola.
Llamada a adios:

Dentro del callback de hola, se llama a la función adios con el nombre 'Carlos' y otro callback anónimo como segundo argumento.
adios muestra 'Adios Carlos' en la consola después de 1 segundo.
Tras finalizar este setTimeout, se ejecuta el segundo callback anónimo que se pasó como argumento a la función adios.
Finalización del proceso:

Dentro del segundo callback anidado, se muestra 'Terminando el proceso...'.
Este mensaje indica que ambas operaciones asincrónicas (hola y adios) han finalizado.

# Agustin Gutierrez

## (Video 5) 

function hola(nombre, miCallback){
	setTimeout(function (){
        console.log('Hola '+nombre);
		miCallback(nombre);
}, 1000);
}

function adios(nombre, otroCallback){
	setTimeout(function(){
	console.log('Adios'+ nombre);
	otroCallback();	
}, 1000);
}
console.log('Iniciando el proceso...');
hola('Carlos', function(nombre){
	adios(nombre, function(){
	console.log('Terminando el proceso...');
});	 
});

//hola('Carlos', function(){});
//adios('Carlos', function(){});

Explicacion Paso a Paso:

Definición de la función hola:

La función hola toma dos argumentos: nombre y miCallback.
Dentro de esta función, se utiliza setTimeout para simular una operación que toma 1 segundo.
Al finalizar el temporizador de 1 segundo, se ejecuta la función anónima dentro de setTimeout.
Definición de la función adios:

Similar a hola, adios toma dos argumentos: nombre y otroCallback.
Utiliza setTimeout para simular otra operación que también toma 1 segundo.
Al completarse el temporizador de 1 segundo, se ejecuta la función anónima dentro de setTimeout.
Inicio del proceso:

Se muestra en la consola el mensaje 'Iniciando el proceso...'.
Llamada a hola:

Se llama a la función hola con el nombre 'Carlos' y un callback anónimo como segundo argumento.
Dentro de hola, se muestra 'Hola Carlos' en la consola después de 1 segundo.
Una vez que finaliza este setTimeout, se ejecuta el callback anónimo que se pasó como argumento a la función hola. Este callback toma el parámetro nombre.
Llamada a adios desde el callback de hola:

Dentro del callback de hola, se llama a la función adios con el nombre (nombre) recibido del primer callback y otro callback anónimo como segundo argumento.
adios muestra 'Adios Carlos' en la consola después de 1 segundo.
Al completarse este setTimeout, se ejecuta el segundo callback anónimo, que se pasó como argumento a la función adios.
Finalización del proceso:

Dentro del segundo callback anidado, se muestra 'Terminando el proceso...'.
Este mensaje indica que ambas operaciones asincrónicas (hola y adios) han finalizado, y el proceso ha llegado a su fin.
Las dos líneas comentadas al final (hola('Carlos', function(){}); y adios('Carlos', function(){});) son llamadas individuales a las funciones hola y adios sin callbacks, y no se ejecutarán porque están comentadas


URL: https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/tree/master/Node
