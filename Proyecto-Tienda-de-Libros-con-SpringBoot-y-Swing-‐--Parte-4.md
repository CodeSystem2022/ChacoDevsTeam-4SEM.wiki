<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/5d11f639-51f4-446d-b490-27cfb8908e7d">
</p>

## _Integrantes_

### _`Renzo Alejo Espinola, Ludmila Rossi, Gutierrez Agustin, Juan Carlos Gutierrez`_

# _Explicacion_ 


Este código es una aplicación Java que utiliza el framework Spring Boot para gestionar un sistema de estudiantes. La aplicación ofrece una interfaz de línea de comandos (CLI) que permite realizar diversas operaciones relacionadas con estudiantes, como listar estudiantes, buscar estudiantes por ID, agregar, modificar y eliminar estudiantes. Aquí está el análisis del código:

1. **Imports**: Importa las clases y paquetes necesarios para el funcionamiento de la aplicación, incluyendo clases de Spring Boot, clases de manejo de registros de registro (logging), y clases personalizadas.

2. **@SpringBootApplication**: Esta anotación se usa para marcar la clase `EstudiantesApplication` como una clase de aplicación Spring Boot. Indica que esta es la clase principal de la aplicación.

3. **CommandLineRunner**: Esta interfaz es implementada por la clase `EstudiantesApplication`, lo que significa que la aplicación tendrá un método `run` que se ejecutará después de que la aplicación se inicie. En este método se implementa la lógica principal de la aplicación.

4. **Autowired**: Se utiliza para inyectar la dependencia `EstudianteServicio` en la clase `EstudiantesApplication`. Esto permite que la clase acceda a los servicios proporcionados por `EstudianteServicio`.

5. **Logger**: Se define un objeto `Logger` para el registro de eventos y mensajes de la aplicación.

6. **main()**: El método `main` es el punto de entrada de la aplicación. Aquí se inicia la aplicación Spring Boot utilizando `SpringApplication.run()`. Esto levanta el contexto de Spring y pone en marcha la aplicación. También se registran mensajes informativos antes y después de iniciar la aplicación.

7. **run()**: Este método es implementado como parte de la interfaz `CommandLineRunner`. Se ejecuta después de iniciar la aplicación y contiene el bucle principal de la aplicación, que muestra un menú y permite al usuario seleccionar diferentes opciones.

8. **mostrarMenu()**: Muestra un menú de opciones en la consola para que el usuario elija una operación.

9. **ejecutarOpciones()**: Este método toma la entrada del usuario, procesa su elección y realiza la operación correspondiente, como listar, buscar, agregar, modificar o eliminar un estudiante. Las opciones se manejan mediante un bloque `switch`.

En resumen, este código es una aplicación Java basada en Spring Boot que ofrece funcionalidades para gestionar estudiantes a través de una interfaz de línea de comandos. La aplicación utiliza inyección de dependencias para acceder a los servicios proporcionados por `EstudianteServicio` y utiliza el registro de eventos para proporcionar información sobre las operaciones realizadas.

## _CODIGO_ 

 package utn.estudiantes;

import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.slf4j.Logger;
import utn.estudiantes.modelo.Estudiante2022;
import utn.estudiantes.servicio.EstudianteServicio;

import java.util.List;
import java.util.Scanner;

@SpringBootApplication
public class EstudiantesApplication implements CommandLineRunner {
	@Autowired
	private EstudianteServicio estudianteServicio;
	private static final Logger logger = LoggerFactory.getLogger(EstudiantesApplication.class);
	String nl = System.lineSeparator();

	public static void main(String[] args) {
		logger.info("iniciando la aplicacion ...");
		//Levantar la fabrica de Spring
		SpringApplication.run(EstudiantesApplication.class, args);
		logger.info("Aplicacion Finalizada!");
	}
	@Override
	public void run(String... args) throws Exception {
		logger.info(nl+"Ejecutando el metodo Run de Spring..."+nl);
		var salir = false;
		var consola = new Scanner(System.in);
		while (!salir){
			mostrarMenu();
			salir= ejecutarOpciones(consola);
			logger.info(nl);
		}// Fin ciclo while
	}

	private void mostrarMenu(){
		//logger.info(nl);
		logger.info("""
				******* Sistema de Estudiantes *******
				1. Listar Estudiantes
				2. Buscar Estudiante
				3. Agregar Estudiante
				4. Modificar Estudiante
				5. Eliminar Estudiante
				6. Salir
				Elija una opcion:""");
	}

	private boolean ejecutarOpciones(Scanner consola){
	var opcion = Integer.parseInt(consola.nextLine());
	var salir = false;
	switch (opcion) {
		case 1 -> {//Listar estudiantes
			logger.info(nl + "Listado de estudiantes: " + nl);
			List<Estudiante2022> estudiantes = estudianteServicio.listarEstudiantes();
			estudiantes.forEach((estudiante -> logger.info(estudiante.toString() + nl)));
		}
		case 2 -> { // Buscar estudiante en id
			logger.info("Digite el idd estudiante a buscar: ");
			var idEstudiante = Integer.parseInt(consola.nextLine());
			Estudiante2022 estudiante =
					estudianteServicio.buscarEstudiantePorId((idEstudiante));
			if (estudiante != null)
				logger.info("Estudiante encontrado: " + estudiante + nl);
			else
				logger.info("Estudiante NO encontrado: " + estudiante + nl);
		}
		case 3 -> { // Agregar Estudiante
			logger.info("Agregar estudiante: " + nl);
			logger.info("Nombre: ");
			var nombre = consola.nextLine();
			logger.info("Apellido: ");
			var apellido = consola.nextLine();
			logger.info("Telefono: ");
			var telefono = consola.nextLine();
			logger.info("Email: ");
			var email = consola.nextLine();
			//crear el objeto estudiante sin el id
			var estudiante = new Estudiante2022();
			estudiante.setNombre(nombre);
			estudiante.setApellido(apellido);
			estudiante.setTelefono(telefono);
			estudiante.setEmail(email);
			estudianteServicio.guardarEstudiante((estudiante));
			logger.info("Estudiante agregado: " + estudiante + nl);
		}
		case 4 -> { // Modificar Estudiante
			logger.info("Modificar estudiante: " + nl);
			logger.info("Ingrese el id estudiante: ");
			var idEstudiante = Integer.parseInt(consola.nextLine());
			//Buscamos estudiante a modificar
			Estudiante2022 estudiante =
					estudianteServicio.buscarEstudiantePorId(idEstudiante);
			if (estudiante != null){
				logger.info("Nombre: ");
			var nombre = consola.nextLine();
			logger.info("Apellido: ");
			var apellido = consola.nextLine();
			logger.info("Telefono: ");
			var telefono = consola.nextLine();
			logger.info("Email: ");
			var email = consola.nextLine();
			estudiante.setNombre(nombre);
			estudiante.setApellido(apellido);
			estudiante.setTelefono(telefono);
			estudiante.setEmail(email);
			estudianteServicio.guardarEstudiante(estudiante);
			logger.info("Estudiante Modificado: " + estudiante + nl);
		}
		else
		logger.info("Estudiante NO encontrado con el id: " + idEstudiante + nl);
		}
		case 5 -> { //Eliminar estudiante
		    logger.info("Eliminar estudiante: "+nl);
			logger.info("Digite el id estudiante: ");
			var idEstudiante = Integer.parseInt(consola.nextLine());
			// Buscamos el id estudiante a eliminar
			var estudiante = estudianteServicio.buscarEstudiantePorId(idEstudiante);
			if(estudiante != null){
				estudianteServicio.eliminarEstudiante(estudiante);
				logger.info("Estudiante eliminado: "+estudiante+nl);
			}
			else 
			    logger.info("Estudiante NO encontrado con id: "+idEstudiante+nl);
		}
		case 6 -> { //Salir
		    logger.info("Hasta pronto!"+nl+nl);
			salir = true;
		}
		default -> logger.info("Opción no reconocida: "+ opcion+nl);
	}//fin Switch
	return salir;
       } //Fin método ejecutarOpciones
       } // Fin clase EstudiantesApplication


# URL: https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/blob/master/JAVA/Leccion01/estudiantes/src/main/java/utn/estudiantes/EstudiantesApplication.java