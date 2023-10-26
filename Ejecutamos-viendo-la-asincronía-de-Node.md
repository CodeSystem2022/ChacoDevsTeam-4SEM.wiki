<p align="center" width="100%">
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/9bec383a-e8d7-419e-a404-7de5dec34ad7"> 
</p>

## _Integrantes_

### `Nicolas Balbuena y Tatiana Giménez Ríos`

## _Explicacion_

Este código es JavaScript y se ejecuta en un entorno de navegador o en un entorno de tiempo de ejecución de JavaScript como Node.js. Aquí tienes una explicación línea por línea:

1. `console.log('Hola a todo el grupo de Chaco Devs Team')`: Esta línea imprime en la consola el mensaje "Hola a todo el grupo de Chaco Devs Team". Es un mensaje simple que se muestra en la consola del navegador o en la consola de Node.js.

2. `var i = 0;`: Aquí se declara e inicializa una variable llamada `i` con el valor 0. Esta variable se utilizará para llevar un contador que se imprimirá en la consola en intervalos regulares.

3. `setInterval(function() { ... }, 1000);`: Esta línea inicia un bucle que ejecutará la función anónima proporcionada cada 1000 milisegundos (1 segundo). Dentro de la función anónima se realiza lo siguiente:

   a. `console.log(i);`: Imprime el valor actual de `i` en la consola.
   
   b. `i++;`: Incrementa el valor de `i` en 1 unidad en cada iteración.

   c. Comentario: Hay un bloque de comentario que está actualmente deshabilitado con `//`. Si descomentas estas líneas (eliminas las barras dobles), se generaría un error en la línea `var a = 3 + z;`, ya que `z` no está definido. Esto mostraría un mensaje de error en la consola si `i` llega a 5.

4. `console.log('Segunda instrucción');`: Finalmente, después de configurar el bucle con `setInterval`, se muestra el mensaje "Segunda instrucción" en la consola. Esto se ejecuta inmediatamente después de la configuración del intervalo, por lo que se mostrará antes de que comiencen las impresiones del contador.

En resumen, este código muestra un mensaje inicial, inicia un bucle que imprime un contador en la consola cada segundo y luego muestra un mensaje final. El valor de `i` se incrementa en cada iteración, y puedes descomentar el bloque de código para forzar un error si lo deseas.


## _CODIGO_ 

    console.log('Hola a todo el grupo de Chaco Devs Team')

    var i = 0;
     setInterval(function() {
    console.log(i);
    i++;

    //if(i === 5){
    //    console.log('Forzamos un error');
    //    var a = 3 + z;
    //}
    }, 1000);
    console.log('Segunda instrucción');

# URL: https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/blob/master/Node/01-Hola-Mundo/monohilo.js