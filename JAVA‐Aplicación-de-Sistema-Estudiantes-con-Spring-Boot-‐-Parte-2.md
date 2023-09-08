<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/5d11f639-51f4-446d-b490-27cfb8908e7d">
</p>

Paquete Modelo - Entidad Estudiante #51

Se define una clase llamada "Estudiante" que representa a un estudiante en un sistema. Cada estudiante tiene un ID único, nombre, apellido, teléfono y correo electrónico. Estos detalles se utilizan para almacenar información sobre los estudiantes.

El código utiliza anotaciones especiales para indicar que esta clase se puede guardar en una base de datos. como  el atributo "idEstudiante" se marca como la clave principal y se genera automáticamente, lo que significa que la base de datos se encargará de asignar un valor único a este atributo cuando se guarde un estudiante.

Utilizamos  una biblioteca llamada Lombok para ahorrar tiempo escribiendo código repetitivo. Las anotaciones de Lombok generan automáticamente métodos que son útiles, como un método para convertir un estudiante en una cadena de texto ("toString") y constructores para crear estudiantes sin necesidad de escribir mucho código adicional. buscando  simplificar la creación y gestión de objetos de estudiantes en un sistema.

Paquete Repositorio y la Interface #52

Este código define una interfaz llamada "EstudianteRepositorio". Esta interfaz forma parte de una aplicación que utiliza el framework Spring y se utiliza para interactuar con una base de datos.

La interfaz extiende "JpaRepository", que es parte de Spring Data JPA. Spring Data JPA proporciona una forma conveniente de realizar operaciones de base de datos relacionales en aplicaciones Spring.

La interfaz "EstudianteRepositorio" está parametrizada con dos tipos:

"Estudiante": Esto indica que esta interfaz manejará entidades de tipo "Estudiante", que generalmente se refieren a objetos de la clase "Estudiante" definidos en otra parte del código.

"Integer": Esto indica que el tipo de dato de la clave primaria de la entidad es un entero.

Se crea  esta interfaz para proporcionar métodos predefinidos y útiles para realizar operaciones comunes en la base de datos relacionada con objetos "Estudiante", como crear, leer, actualizar y eliminar registros. Simplifica la interacción con la base de datos y es una parte fundamental de una aplicación Spring que trabaja con datos de estudiantes.

Paquete Servicio y la Interface #53

Este código define una clase llamada "EstudianteServicio" que implementa la interfaz "iEstudianteServicio". 

La clase "EstudianteServicio" esta destinada a proporcionar funcionalidades relacionadas con la gestión de estudiantes, como la creación, lectura, actualización y eliminación de estudiantes. 

se define una interfaz llamada "iEstudianteServicio" que establece un conjunto de métodos que un servicio relacionado con estudiantes debe implementar. 

ListarEstudiantes(): Este método define una operación para obtener una lista de estudiantes. La implementación de este método debería devolver una lista de objetos de tipo "Estudiante" que representen a todos los estudiantes.

buscarEstudaintePorId(Integer idEstudainte): Este método define una operación para buscar un estudiante por su ID. Toma un parámetro de tipo entero que representa el ID del estudiante que se desea buscar. La implementación de este método debería devolver un objeto "Estudiante" que coincida con el ID proporcionado.

guardarEstudiante(Estudiante estudiante): Este método define una operación para guardar un estudiante en algún tipo de almacenamiento o base de datos. Toma un parámetro de tipo "Estudiante" que representa al estudiante que se desea guardar.

eliminarEstudiante(Estudiante estudiante): Este método define una operación para eliminar un estudiante. Toma un parámetro de tipo "Estudiante" que representa al estudiante que se desea eliminar.










