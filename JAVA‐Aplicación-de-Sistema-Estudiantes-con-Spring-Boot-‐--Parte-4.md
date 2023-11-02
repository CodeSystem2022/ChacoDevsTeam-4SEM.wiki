<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/5d11f639-51f4-446d-b490-27cfb8908e7d">
</p>

# _Integrantes_

## _Renzo Espinola, Juan Carlos Gutierrez, Ludmila Rossi y Gutierrez Agustin_

# Renzo Espinola

`Se encargo de Agregar los siguientes paneles dentro del archivo "LibroFrom.form" Para lo que es "Tienda Libros"
Paneles Agregados:`

-> Jpanel 
-> JTextField 
-> Jlabel

`En este caso se agregaron esos paneles para la parte de "Libro", "Autor", "Precio" y "Existencias" dentro del archivo 
LibroFrom.form. Ademas Cada vez que se fue agregando un panel tambien se fueron asignando los atributos correspondientes dentro de la clase "LibroFrom.Java" `


# Juan Carlos Gutierrez

`Se encargo de agregar los siguiente separadores y botones dentro del archivo "LibroFrom.form" para lo que es "Tienda Libros"
Separadores y Botones Agregados: `

-> HSpacer
-> JButton

`En este caso, se agregaron botones para Modificar y eliminar, ademas tambien se dio un formato mas vistual para lo que es Tienda Libros `


# Agustin Gutierrez


`Esta modificacion se realizo con el fin de poder utilizar los botones, dentro de lo que es "Tienda Libros" Ademas se agrego codigo.`

Codigo Modificado: 

->  agregarButton.addActionListener(e -> {
});

->  agregarButton.addActionListener(e -> agregarLibro());


Codigo Agregado: 

private void mostrarMensaje(String mensaje){
	JOptionPane.showMessageDialog(this, mesaje);
}

Private void agregarLibro(){

	//Leer los valores del formulario

	if(libroTexto.getText().equals("")){

		mostrarMensaje("Ingrese el nombre del libro");

		libroTexto.requestFocusInWindow();

		return;
}

	var nombreLibro = libroTexto.getText();

	var autor = autorTexto.getText();

	var precio = Double.parseDouble(precioTexto.getTexto());

	var existencias = Integer.parseInt(existenciasTexto.getText());

	//Creamos el objeto libro

	var libro = new Libro();

	libro.setNombreLibro(nombreLibro);

	libro.setAutor(autor);

	libro.setPrecio(precio);

	libro.setExistencias(existencias);

}


# Ludmila Rossi

`En este caso, se modifico el codigo anterior y se agrego nuevo codigo.` 

codigo: 

var libro = new Libro();

libro.setNombreLibro(nombreLibro);

libro.setAutor(autor);

libro.setPrecio(precio);

libro.setExistencias(existencias);


codigo modificado: 

var libro = new Libro(null, nombreLibro, autor, precio, existencias);

 //libro.setNombreLibro(nombreLibro);

//libro.setAutor(autor);

//libro.setPrecio(precio);

//libro.setExistencias(existencias);


codigo agregado: 

this.libroServicio.guardarLibro(libro);

mostrarMensaje("Se agrego el libro...");

limpiarFormulario();

listarLibros();

private void limpiarFormulario(){

libroTexto.setText("");

autorTexto.setText("");

precioTexto.setText("");

existenciaTexto.setText("");

}


## Url:https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/tree/master/JAVA/Leccion03/tienda_libros/src/main/java/utn/tienda_libros/vista

