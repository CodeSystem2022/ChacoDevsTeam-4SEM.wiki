<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/5d11f639-51f4-446d-b490-27cfb8908e7d">
</p>

# Finalizacion de la clase LibroFrom.java


## Método agregarLibro():

Este método se activa cuando el usuario hace clic en el botón "Agregar". Lee los valores ingresados en los campos del formulario (nombre del libro, autor, precio y existencias), crea un nuevo objeto Libro con estos valores y lo guarda en la base de datos a través del servicio libroServicio. Después de agregar el libro, se limpian los campos del formulario y se actualiza la tabla de libros.

## Método cargarLibroSeleccionado():

Cuando el usuario hace clic en un libro en la tabla, este método se activa y carga los detalles del libro seleccionado en los campos correspondientes del formulario. Esto permite que el usuario vea y modifique la información del libro seleccionado.

## Método modificarLibro():

Este método se ejecuta cuando el usuario hace clic en el botón "Modificar". Primero, verifica si se ha seleccionado un libro en la tabla. Si no se ha seleccionado ningún libro, muestra un mensaje de advertencia. Si se ha seleccionado un libro, verifica que el campo del nombre del libro no esté vacío. Luego, lee los valores modificados en los campos del formulario, crea un objeto Libro con estos valores y lo actualiza en la base de datos a través del servicio libroServicio. Después de modificar el libro, se limpian los campos del formulario y se actualiza la tabla de libros.

## Método eliminarLibro():

Cuando el usuario hace clic en el botón "Eliminar", este método se activa. Primero, verifica si se ha seleccionado un libro en la tabla. Si no se ha seleccionado ningún libro, muestra un mensaje de advertencia. Si se ha seleccionado un libro, obtiene el ID del libro seleccionado, crea un objeto Libro con este ID y lo elimina de la base de datos a través del servicio libroServicio. Después de eliminar el libro, se limpian los campos del formulario y se actualiza la tabla de libros.

## Método limpiarFormulario():

Este método simplemente limpia los campos del formulario, estableciéndolos en valores vacíos o predeterminados después de agregar, modificar o eliminar un libro.

## Método mostrarMensaje(String mensaje):

Este método muestra un mensaje de alerta en una ventana emergente utilizando la clase JOptionPane. Se utiliza para proporcionar retroalimentación al usuario en forma de mensajes informativos o de advertencia.

## Método createUIComponents():

Este método se encarga de configurar los componentes de la interfaz gráfica. Específicamente, configura la JTable llamada tablaLibro con un modelo de tabla personalizado (tablaModeloLibros) que evita la edición de celdas. Además, define las columnas de la tabla ("Id", "Libro", "Autor", "Precio", "Existencias") y configura la tabla para permitir la selección de un solo registro a la vez.

## Método listarLibros():

Este método se utiliza para actualizar la tabla de libros. Primero, limpia el modelo de la tabla (tablaModeloLibros) y luego obtiene la lista de libros desde la base de datos a través del servicio libroServicio. Itera a través de la lista de libros y agrega cada libro como una fila en la tabla. Cada fila contiene el ID del libro, su nombre, autor, precio y existencias.

En resumen, esta clase proporciona una interfaz gráfica para que los usuarios agreguen, modifiquen y eliminen libros de una base de datos utilizando un servicio de libros (libroServicio). Los métodos se encargan de manejar las interacciones del usuario y las operaciones en la base de datos.

GIT URL : https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/tree/master/JAVA/Leccion03/tienda_libros