<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/5d11f639-51f4-446d-b490-27cfb8908e7d">
</p>


# `Integrantes`

## `Federico valdez,Juan Carlos Gutierrez,Alejo Gutierrez,Natalia Gutierrez`

# `CODIGO`


    public class EstudianteServicio implements  iEstudianteServicio{
    @Autowired
    private EstudianteRepositorio estudianteRepositorio;

    @Override
    public List<Estudiante> ListarEstudiantes() {
        List<Estudiante> estudiantes = estudianteRepositorio.findAll();
        return estudiantes;
    }

    @Override
    public Estudiante buscarEstudaintePorId(Integer idEstudainte) {
        Estudiante estudiante = estudianteRepositorio.findById(idEstudainte).orElse(null);
        return estudiante;
    }

    @Override
    public void guardarEstudiante(Estudiante estudiante) {

    }

    @Override
    public void eliminarEstudiante(Estudiante estudiante) {

    }
    }package utn.estudiantes;

    import org.springframework.boot.CommandLineRunner;
    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.SpringBootApplication;
 
    @SpringBootApplication
    public class EstudiantesApplication {
    public class EstudiantesApplication implements CommandLineRunner {

	public static void main(String[] args) {
		SpringApplication.run(EstudiantesApplication.class, args);
	}

	@Override
	public void run(String... args) throws Exception {

	}
      }

    public Estudiante buscarEstudaintePorId(Integer idEstudainte) {

    @Override
    public void guardarEstudiante(Estudiante estudiante) {

        estudianteRepositorio.save(estudiante);
    }

    @Override
    public void eliminarEstudiante(Estudiante estudiante) {

        estudianteRepositorio.delete(estudiante);
    }
     }
     import org.springframework.boot.CommandLineRunner;
     import org.springframework.boot.SpringApplication;
     import org.springframework.boot.autoconfigure.SpringBootApplication;
     import org.slf4j.Logger;
     import org.slf4j.Logger.Factory;
     import org.springframework.beans.factory.annotatio.Autowired;
     import utn.estudiantes.servicio.EstudianteServicio;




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
		logger.info("Aolicacion Finalizada!");
	}

	@Override
	public void run(String... args) throws Exception {

		logger.info("Ejecutando el metodo Run de Spring...");
		logger.info("Ejecutando el metodo Run de Spring...");
	}
        }
		logger.info("iniciando la aplicacion ...");
		//Levantar la fabrica de Spring
		SpringApplication.run(EstudiantesApplication.class, args);
		logger.info("Aolicacion Finalizada!");
		logger.info("Aplicacion Finalizada!");
	}

	@Override
	public void run(String... args) throws Exception {
		logger.info("Ejecutando el metodo Run de Spring...");
		logger.info("Ejecutando el metodo Run de Spring...");
		logger.info(nl+"Ejecutando el metodo Run de Spring..."+nl);
	}
        }



        #Evitar que se cree el esquema nuevamente
        spring.jpa.hibernate.ddl-auto=none
        spring.jpa.show-sql=true
        spring.jpa.show-sql=false
        #Desactivar el tomcat
        spring.main.web-application-type=none
  
            <!-- %logger{36} - Abbreviate -->

            <!-- [Date and time] [Thread] LoggingLevel : LoggerName - Logging message -->
            <pattern>[%thread] %-5level: %logger - %msg%n</pattern>
            <!-- <pattern>[%thread] %-5level: %logger - %msg%n</pattern>-->
            <pattern>%msg</pattern>
           </encoder>
           </appender>

## `EXPLICACION`

clase EstudianteServicio:
Esta clase es un servicio de Spring que proporciona métodos para trabajar con objetos de tipo Estudiante. Algunos detalles clave son:

Anotaciones:

@Service: Indica que esta clase es un servicio de Spring y debe ser administrada por el contenedor de Spring.
@Autowired: Inyecta una instancia de EstudianteRepositorio en esta clase.
Métodos:

ListarEstudiantes(): Consulta y devuelve una lista de objetos Estudiante utilizando el método findAll() del repositorio. Luego, retorna la lista de estudiantes.
buscarEstudaintePorId(Integer idEstudainte): Busca un estudiante por su identificador y lo retorna. Si no se encuentra ningún estudiante con el ID especificado, retorna null.
guardarEstudiante(Estudiante estudiante): Este método está vacío en el código proporcionado. Debería guardar un objeto Estudiante en la base de datos utilizando el método save() del repositorio.
eliminarEstudiante(Estudiante estudiante): Este método también está vacío en el código proporcionado. Debería eliminar un objeto Estudiante de la base de datos utilizando el método delete() del repositorio.
Clase EstudiantesApplication:
Esta clase es la clase principal de la aplicación Spring Boot y se utiliza para iniciar la aplicación. Algunos detalles clave son:

Anotaciones:

@SpringBootApplication: Indica que esta clase es la clase principal de la aplicación Spring Boot. Esta anotación combina varias anotaciones de Spring en una sola, incluyendo @Configuration, @EnableAutoConfiguration, y @ComponentScan.
Métodos:

main(String[] args): Es el punto de entrada de la aplicación. Inicia la aplicación Spring Boot utilizando SpringApplication.run().
run(String... args): Este método se ejecuta después de que la aplicación se inicia y es parte de la interfaz CommandLineRunner. En el código proporcionado, simplemente imprime algunos mensajes de registro.
Además, el código realiza configuraciones relacionadas con la base de datos en el archivo application.properties y configuraciones de registro en el archivo logback-spring.xml. En el archivo de propiedades, se establece spring.jpa.show-sql en false, lo que significa que no se mostrarán las consultas SQL en la consola. En el archivo de registro, se configura el formato de registro.

En resumen, este código define un servicio de Spring para trabajar con objetos Estudiante y una aplicación Spring Boot que inicia la aplicación y realiza configuraciones de base de datos y registro. Los métodos para guardar y eliminar estudiantes en el servicio están vacíos y deben implementarse para que la aplicación funcione correctamente.