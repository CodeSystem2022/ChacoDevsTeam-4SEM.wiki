<p align="center" width="100%">
    <img width="23%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
    <img width="23%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/5d11f639-51f4-446d-b490-27cfb8908e7d">
</p>

# Clase Libro en Java con Anotaciones JPA y Lombok:

Esta clase representa un modelo de datos para libros y utiliza anotaciones JPA junto con Lombok para simplificar su implementación.
**@Entity:** Marca la clase como una entidad JPA, permitiendo su mapeo a una tabla de base de datos.

**@Id:** Anota el campo idLibro como la clave primaria de la entidad.

**@GeneratedValue:** Especifica la estrategia de generación de claves primarias (en este caso, GenerationType.IDENTITY).

**@Data:** Genera automáticamente métodos toString, equals, hashCode, getters, y setters para los campos de la clase.

**@NoArgsConstructor:** Genera un constructor sin argumentos.

**@AllArgsConstructor:** Genera un constructor que acepta todos los campos de la clase.

**@ToString:** Genera un método toString para representar la entidad como una cadena.

Esta combinación de anotaciones y Lombok simplifica el código y mejora la legibilidad, reduciendo la necesidad de escribir manualmente métodos comunes y facilitando el uso de la entidad en una base de datos a través de JPA.

# LibroRepositorio:

**Se define una interfaz llamada LibroRepositorio, que se utiliza para interactuar con la capa de persistencia de datos y realizar operaciones de lectura y escritura en la entidad Libro.**

**package utn.tienda_libros.repositorio;:** Establece el paquete en el que se encuentra la interfaz LibroRepositorio.

**import org.springframework.data.jpa.repository.JpaRepository;:** Importa la interfaz JpaRepository proporcionada por Spring Data JPA. Esta interfaz proporciona métodos predefinidos para realizar operaciones CRUD (Crear, Leer, Actualizar, Borrar) en una entidad JPA.

**import utn.tienda_libros.modelo.Libro;:** Importa la clase Libro que representa la entidad que se va a gestionar en este repositorio.

**public interface LibroRepositorio extends JpaRepository<Libro, Integer> {:** Declara la interfaz LibroRepositorio y la hace extender de JpaRepository, parametrizado con la entidad Libro y el tipo de datos de la clave primaria (Integer en este caso).

**Libro:** Es la entidad que se gestionará en este repositorio.

**Integer:** Es el tipo de datos de la clave primaria de la entidad Libro.

**Dentro de esta interfaz, no es necesario proporcionar métodos personalizados para operaciones CRUD, ya que JpaRepository proporciona automáticamente métodos como save, findById, findAll, delete, entre otros, que se utilizan para interactuar con la base de datos y la entidad Libro. Esto simplifica la interacción con la base de datos y reduce la necesidad de escribir consultas SQL manualmente.**

# ILibroServicio:

**public List<Libro> listarLibros();:** Este método listarLibros es una declaración de un método en la interfaz ILibroServicio.
Devuelve una lista de objetos Libro (una colección de libros). Este método se utilizaría para obtener una lista de todos los libros disponibles en algún servicio o componente de la aplicación.

**public Libro buscarLibroPorId(Integer idLibro);:** Este método buscarLibroPorId es una declaración de un método en la interfaz ILibroServicio. Toma un parámetro idLibro de tipo Integer que representa el identificador único de un libro. Devuelve un objeto Libro que corresponde al libro encontrado con el ID proporcionado. Este método se utilizaría para buscar un libro específico por su ID.

**public void guardarLibro(Libro libro);:** Este método guardarLibro es una declaración de un método en la interfaz ILibroServicio. Toma un parámetro libro de tipo Libro que representa el libro que se va a guardar.No devuelve ningún valor (void). Este método se utilizaría para guardar un nuevo libro o actualizar un libro existente en algún servicio o componente de la aplicación.

**public void eliminarLibro(Libro libro);:** Este método eliminarLibro es una declaración de un método en la interfaz ILibroServicio. Toma un parámetro libro de tipo Libro que representa el libro que se va a eliminar.No devuelve ningún valor (void). Este método se utilizaría para eliminar un libro específico de algún servicio o componente de la aplicación.


La interfaz ILibroServicio define un contrato que debe ser implementado por cualquier clase que desee proporcionar servicios relacionados con la gestión de libros en la aplicación. Cada uno de los métodos en la interfaz representa una operación específica que se puede realizar en libros, como listar, buscar, guardar y eliminar. Las implementaciones concretas de esta interfaz proporcionarán la lógica real para llevar a cabo estas operaciones.

# LibroServicio:

**Este código representa una implementación de la interfaz ILibroServicio.**

**@Service:** Anota la clase LibroServicio como un componente de servicio de Spring, lo que significa que Spring gestionará su ciclo de vida y la instanciará automáticamente.

**@Autowired:** Anota el campo libroRepositorio para inyectar automáticamente una instancia de LibroRepositorio en la clase.

**@Override:** Indica que los métodos en esta clase están anulando (sobrescribiendo) los métodos definidos en la interfaz ILibroServicio.

**listarLibros():** Implementa el método para listar todos los libros utilizando el método findAll() proporcionado por libroRepositorio.

**buscarLibroPorId(Integer idLibro):** Implementa el método para buscar un libro por su ID utilizando el método findById() proporcionado por libroRepositorio.

**guardarLibro(Libro libro):** Implementa el método para guardar un libro utilizando el método save() proporcionado por libroRepositorio.

**eliminarLibro(Libro libro):** Este método se encuentra vacío en la implementación actual y debería ser completado para eliminar un libro utilizando el método delete() proporcionado por libroRepositorio.

En resumen, la clase LibroServicio es una implementación concreta de la interfaz ILibroServicio que utiliza el repositorio LibroRepositorio para realizar operaciones de lectura y escritura en la entidad Libro en la base de datos.

# TiendaLibrosApplication:

**Este código representa la clase principal de una aplicación Spring Boot:**

**@SpringBootApplication:** Anota la clase como una aplicación Spring Boot. Esta anotación combina varias anotaciones, incluyendo @Configuration, @EnableAutoConfiguration, y @ComponentScan, para configurar y escanear automáticamente componentes de la aplicación.

**public static void main(String[] args):** El método main es el punto de entrada de la aplicación. Cuando se ejecuta, inicia la aplicación Spring Boot llamando a SpringApplication.run(TiendaLibrosApplication.class, args);.

**SpringApplication.run(TiendaLibrosApplication.class, args);:** Inicia la aplicación Spring Boot, utilizando la clase TiendaLibrosApplication como la clase principal y los argumentos proporcionados en args.

En resumen, este código es el punto de entrada de una aplicación Spring Boot que configura y ejecuta la aplicación, permitiéndote iniciarla y desplegarla fácilmente.

# Logback-spring.xml:

**Este archivo XML se utiliza para configurar la salida del registro (logs) en la consola.**

**appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender":** Define un "appender" (destino de registro) llamado "STDOUT" que registra en la consola.

**pattern[%thread] %-5level: %logger - %msg%n</pattern>:** Define el patrón de registro que determina cómo se verá cada entrada de registro en la consola. Incluye información como la fecha, el nivel de registro, el nombre del registrador y el mensaje.

**root level="info":** Configura el nivel de registro raíz como "info". Esto significa que se registrarán todos los mensajes con nivel "info" o superior.

**appender-ref ref="STDOUT"/:** Asocia el appender "STDOUT" al nivel de registro raíz. Esto significa que todos los registros con nivel "info" o superior se enviarán a la consola.

En resumen, este archivo XML configura el registro de la aplicación para mostrar mensajes en la consola con un formato específico y controla el nivel de registro que se debe mostrar en función de la gravedad del mensaje.

URL: https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/tree/master/JAVA