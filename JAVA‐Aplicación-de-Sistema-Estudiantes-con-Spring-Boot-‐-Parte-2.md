<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/5d11f639-51f4-446d-b490-27cfb8908e7d">
</p>

Se define una clase llamada "Estudiante" que representa a un estudiante en un sistema. Cada estudiante tiene un ID único, nombre, apellido, teléfono y correo electrónico. Estos detalles se utilizan para almacenar información sobre los estudiantes.

El código utiliza anotaciones especiales para indicar que esta clase se puede guardar en una base de datos. como  el atributo "idEstudiante" se marca como la clave principal y se genera automáticamente, lo que significa que la base de datos se encargará de asignar un valor único a este atributo cuando se guarde un estudiante.

Utilizamos  una biblioteca llamada Lombok para ahorrar tiempo escribiendo código repetitivo. Las anotaciones de Lombok generan automáticamente métodos que son útiles, como un método para convertir un estudiante en una cadena de texto ("toString") y constructores para crear estudiantes sin necesidad de escribir mucho código adicional. buscando  simplificar la creación y gestión de objetos de estudiantes en un sistema.
  















Creamos el Paquete (package utn.estudiantes.servicio;): Este código pertenece al paquete utn.estudiantes.servicio. Los paquetes en Java son una forma de organizar y agrupar clases relacionadas. En este caso, parece que este código se refiere a un servicio relacionado con estudiantes en una universidad.
se realizan dos importaciones

import utn.estudiantes.modelo.Estudiante;: Esto importa la clase Estudiante desde el paquete utn.estudiantes.modelo. Esto significa que este código podría estar relacionado con el manejo de objetos de tipo Estudiante.

import java.util.List;: Esto importa la interfaz List del paquete java.util. Esta importación indica que se utilizarán listas en algún lugar de este código.

Declaración de la clase (public class EstudianteServicio implements iEstudianteServicio { ... }): Aquí se define una clase llamada EstudianteServicio que implementa la interfaz iEstudianteServicio. 

public class EstudianteServicio: Esto declara la clase EstudianteServicio como pública, lo que significa que esta clase puede ser utilizada desde otros paquetes y clases.

implements iEstudianteServicio: Esto indica que la clase EstudianteServicio implementa la interfaz iEstudianteServicio. Esto significa que la clase debe proporcionar implementaciones para todos los métodos definidos en la interfaz iEstudianteServicio.
