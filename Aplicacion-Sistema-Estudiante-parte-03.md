<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/5d11f639-51f4-446d-b490-27cfb8908e7d">
</p>


# `Integrantes`

## `Renzo Espinola, Agustin Gutierrez, Juan Carlos Gutierrez, Tatiana Giménez Ríos`

# `CODIGO`

        public boolean eliminarEstudiante(Estudiante estudiante){
        PreparedStatement ps;
        Connection con = getConnection();
        String sql = "DELETE FROM estudiantes2022 WHERE idestudiantes2022=?";
        try{
            ps = con.prepareStatement(sql);
            ps.setInt(1,estudiante.getIdEstudiante());
            ps.execute();
            return true;
        }catch (Exception e){
            System.out.println("Error al eliminar estudiante: "+e.getMessage());
        }//Fin catch
        finally {
            try {
                con.close();
            }catch (Exception e){
                System.out.println("Error al cerrar la conexión: "+e.getMessage());
            }//Fin catch
        }//Fin finally
        return false;
    }//Fin metodo eliminarEstudiante

    public static void main(String[] args) {
        var estudianteDao = new EstudianteDAO();
        //Modificar estudiante
        /*var estudianteModificado = new Estudiante(1, "Juan Carlos", "Juarez", "5544663321", "juan@mail.com");
        var modificado =estudianteDao.modificarEstudiante(estudianteModificado);
        if(modificado)
            System.out.println("Estudiante modificado: "+estudianteModificado);
        else
            System.out.println("No se modifico el estudiante: "+estudianteModificado);*/
        //Eliminar estudiante con id 3
        /*var estudianteEliminar = new Estudiante(4);
        var eliminado = estudianteDao.eliminarEstudiante(estudianteEliminar);
        if(eliminado)
            System.out.println("Estudiante Eliminado: "+estudianteEliminar);
        else
            System.out.println("No se elimino estudiante: "+estudianteEliminar);*/

        //Listar los estudiantes
        var estudianteDao1 = new EstudianteDAO();
        System.out.println("Listado de estudiantes: ");
        List<Estudiante> estudiantes = estudianteDao1.listarEstudiantes();
        estudiantes.forEach(System.out::println); // Funcion lamda para imporimir
        //Buscar por id
        /*var estudiante1 = new Estudiante(2);
        System.out.println("Estudiantes antes de la busqueda: "+estudiante1);
        var encontrado = estudianteDao.buscarEstudiantePorId(estudiante1);
        if(encontrado)
            System.out.println("Estudiante encontado: "+estudiante1);
        else
            System.out.println("no se encontro el estudiante: "+estudiante1.getIdEstudiante());*/
        //Agregar estudiante
        //var nuevoEstudiante = new Estudiante("Carlos", "Lara", "5499544223", "carlos@gmail.com");
        //var agregado = estudianteDao.agregarEstudiante(nuevoEstudiante);
        //if(agregado)
        //    System.out.println("Estudiante agregado: "+nuevoEstudiante);
        //else
        //    System.out.println("No se ha agregado estudiante: "+nuevoEstudiante);
    }
    }

## `EXPLICACION`

Este código es una muestra de una clase en Java que parece estar relacionada con la manipulación de datos de estudiantes en una base de datos. La clase contiene varios métodos para realizar operaciones CRUD (Crear, Leer, Actualizar y Eliminar) en una tabla llamada "estudiantes2022". Aquí está la explicación del código:

public boolean eliminarEstudiante(Estudiante estudiante): Este método toma un objeto Estudiante como parámetro y trata de eliminar el estudiante correspondiente de la base de datos. Aquí hay un resumen de lo que hace:

Se obtiene una conexión a la base de datos utilizando el método getConnection() que se presume está definido en algún lugar para establecer una conexión con la base de datos.

Se crea una consulta SQL de eliminación que se basa en el ID del estudiante (idestudiantes2022) proporcionado en el objeto Estudiante.

Se prepara la declaración SQL utilizando un objeto PreparedStatement.

Se establece el valor del parámetro en la consulta SQL utilizando ps.setInt(1, estudiante.getIdEstudiante()) para especificar el ID del estudiante que se va a eliminar.

Se ejecuta la consulta SQL con ps.execute() para eliminar el estudiante de la base de datos.

Si la eliminación tiene éxito, el método devuelve true. Si ocurre algún error, se captura la excepción y se imprime un mensaje de error. Luego, se cierra la conexión a la base de datos en un bloque finally para asegurarse de que se cierre adecuadamente.

Si la eliminación tiene éxito, se devuelve true. De lo contrario, se devuelve false.

public static void main(String[] args): Este es el método principal (main) de la clase, que se utiliza para probar los métodos de la clase EstudianteDAO. Dentro de este método, se crean instancias de la clase EstudianteDAO y se realizan varias operaciones de prueba relacionadas con estudiantes, como modificar, eliminar, listar y buscar estudiantes. Sin embargo, la mayoría de estas operaciones están comentadas, por lo que no se ejecutarán a menos que se descomenten manualmente.

En resumen, esta clase Java parece ser parte de un programa que interactúa con una base de datos para realizar operaciones CRUD en una tabla de estudiantes. El código proporcionado muestra principalmente la lógica para eliminar estudiantes de la base de datos, y se incluyen fragmentos comentados para otras operaciones como agregar, modificar, listar y buscar estudiantes.


# `CODIGO`

         package UTN.presentacion;

         import UTN.conexion.Conexion;
         import UTN.datos.EstudianteDAO;
         import UTN.dominio.Estudiante;

         import java.util.Scanner;

         public class SistemaEstudiantesApp {
         public static void main(String[] args) {
         var salir = false;
         var consola = new Scanner(System.in); // Para leer informacion de la consola
         // se crea una instancia de la clase servicio , esto lo hacemos fuera del ciclo
         var estudianteDao = new EstudianteDAO(); // esta instancia debe hacerse una vez
         while (!salir) {
             try {
                 mostrarMenu(); //Mostramos el menu
                 // Este sera el metodo ejecutarOpciones que devolvera un booleano
                 salir = ejecutarOpciones(consola, estudianteDao); // este arroja una excepcion
             } catch (Exception e) {
                 System.out.println("Ocurrió un error al ejecutar la operación: " + e.getMessage());
             }
             //Fin While
         }//Fin clase
     }

     private static void mostrarMenu() {
         System.out.print("""
                 ******* Sistema de Estudiantes *******
                 1. Listar Estudiante
                 2. Buscar Estudiante
                 3. Agregar Estudiante
                 4. Modificar Estudiante
                 5. Eliminar Estudiante
                 6. Salir
                 Elige una opcion: 
                 """);
     }

     //Método para ejecutar las opciones, va a regresar un valor booleano, ya que es el que
     //puede modificar el valor de la variable salir, si es verdadero termina el ciclo while
     private static boolean ejecutarOpciones(Scanner consola, EstudianteDAO estudianteDAO){
        var opcion = Integer.parseInt(consola.nextLine());
        var salir = false;
        switch(opcion){
            case 1 -> { //Listar estudiantes
                System.out.println("Listado de Estudiantes...");
                //no muestra la información, solo recupera la info y regresa una lista
                var estudiantes = estudianteDAO.listarEstudiantes();//recibe el listado
                //vamos a iterar cada objeto de tipo estudiante
                estudiantes.forEach(System.out::println);//para imprimir la lista
            }//Fin caso 1
            case 2 -> { //Buscar estudiante por id
                System.out.println("Introduce el id_estudiante a buscar: ");
                var idEstudiante = Integer.parseInt(consola.nextLine());
                var estudiante = new Estudiante(idEstudiante);
                var encontrado = estudianteDAO.buscarEstudiantePorId(estudiante);
                if (encontrado)
                    System.out.println("Estudiante encontrado: "+estudiante);
                else
                    System.out.println("Estudiante NO encontrado: "+estudiante);
            }//Fin caso 2
            case 3 -> { //Agregar estudiante
                System.out.println("Agregar estudiante: ");
                System.out.print("Nombre: ");
                var nombre = consola.nextLine();
                System.out.print("Apellido: ");
                var apellido = consola.nextLine();
                System.out.print("Telefono: ");
                var telefono = consola.nextLine();
                System.out.print("Email: ");
                var email = consola.nextLine();
                //crear objeto estudiante (sin id)
                var estudiante = new Estudiante(nombre, apellido, telefono, email);
                var agregado = estudianteDAO.agregarEstudiante(estudiante);
                if (agregado)
                    System.out.println("Estudiante agregado: "+estudiante);
                else
                    System.out.println("Estudiante NO agregado: "+estudiante);

            }//fin caso 3
            case 4 -> { //Modificar estudiante
                System.out.println("Modificar estudiante: ");
                // Aqui lo primero es especificar cuál es el id del objeto a modificar
                System.out.println("Id Estudiante: ");
                var idEstudiante = Integer.parseInt(consola.nextLine());
                System.out.print("Nombre: ");
                var nombre = consola.nextLine();
                System.out.print("Apellido: ");
                var apellido = consola.nextLine();
                System.out.print("Telefono: ");
                var telefono = consola.nextLine();
                System.out.print("Email: ");
                var email = consola.nextLine();
                //Crea el objeto estudiante a modificar
                var estudiante =
                        new Estudiante(idEstudiante, nombre, apellido, telefono, email);
                var modificado = estudianteDAO.modificarEstudiante(estudiante);
                if(modificado)
                    System.out.println("Estudiante modificado: "+estudiante);
                else
                    System.out.println("Estudiante NO modificado: "+estudiante);
            }//Fin caso 4
            case 5-> { //Eliminar estudiante
                System.out.println("Eliminar estudiante: ");
                System.out.println("Id estudiante: ");
                var idEstudiante = Integer.parseInt(consola.nextLine());
                var estudiante = new Estudiante(idEstudiante);
                var eliminado = estudianteDAO.eliminarEstudiante(estudiante);
                if(eliminado)
                    System.out.println("Estudiante eliminado: "+estudiante);
                else
                    System.out.println("Estudiante NO eliminado: "+estudiante);

            }//Fin caso 5
            case 6-> { //salir
                System.out.println("Adios!!!");
                salir = true;
            }//fin caso 6
            default -> System.out.println("Opcion no reconocida, ingrese otra opción");
        }//fin switch
         return salir;
      }
     }// Fin clase


## `EXPLICACION`
Este código Java representa una aplicación de consola que interactúa con una base de datos de estudiantes. Aquí tienes una explicación de las principales partes y funcionalidades del código:

Paquetes e importaciones:

package UTN.presentacion;: Esto declara que esta clase se encuentra en el paquete UTN.presentacion.
Importaciones de clases y paquetes relacionados con la aplicación, incluyendo UTN.conexion.Conexion, UTN.datos.EstudianteDAO, UTN.dominio.Estudiante y java.util.Scanner.
Clase SistemaEstudiantesApp:

Esta es la clase principal de la aplicación, donde se encuentra el método main que se ejecutará cuando se inicie el programa.
Variables:

var salir = false;: Una variable booleana que controla si la aplicación debe salir o continuar ejecutándose.
var consola = new Scanner(System.in);: Una instancia de la clase Scanner que se utiliza para leer la entrada del usuario desde la consola.
var estudianteDao = new EstudianteDAO();: Una instancia de la clase EstudianteDAO, que se utiliza para realizar operaciones relacionadas con estudiantes en la base de datos.
Bucle while:

La aplicación utiliza un bucle while para mostrar un menú de opciones y ejecutar diferentes acciones según la elección del usuario. El bucle continúa hasta que la variable salir se establece en true.
Métodos:

mostrarMenu(): Muestra un menú de opciones en la consola para que el usuario seleccione una acción.
ejecutarOpciones(Scanner consola, EstudianteDAO estudianteDAO): Este método recibe la entrada del usuario y ejecuta la acción seleccionada según la opción ingresada.
Switch-Case:

Se utiliza un switch-case para manejar las diferentes opciones del menú. Cada opción realiza una operación diferente, como listar estudiantes, buscar estudiante por ID, agregar estudiante, modificar estudiante, eliminar estudiante y salir de la aplicación.
Entrada de Usuario:

Se utiliza consola.nextLine() para obtener la entrada del usuario, y se realiza un análisis para determinar la opción seleccionada y ejecutar la operación correspondiente.
Llamadas a Métodos del DAO:

Se llaman a métodos del objeto estudianteDao para realizar operaciones en la base de datos. Por ejemplo, se utilizan métodos como listarEstudiantes, buscarEstudiantePorId, agregarEstudiante, modificarEstudiante y eliminarEstudiante para interactuar con la base de datos.
Manejo de Excepciones:

Se utiliza un bloque try-catch para manejar excepciones que puedan ocurrir durante la ejecución de las operaciones en la base de datos. Si se produce una excepción, se imprime un mensaje de error.
En resumen, este código Java representa una aplicación de consola que permite al usuario realizar operaciones CRUD en una base de datos de estudiantes a través de un menú interactivo. Utiliza una instancia de Scanner para obtener la entrada del usuario y una instancia de EstudianteDAO para interactuar con la base de datos. Las operaciones disponibles incluyen listar, buscar, agregar, modificar y eliminar estudiantes. La aplicación se ejecuta en un bucle hasta que el usuario decide salir.

URL: https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/tree/master/JAVA/SistemaEstudiantes