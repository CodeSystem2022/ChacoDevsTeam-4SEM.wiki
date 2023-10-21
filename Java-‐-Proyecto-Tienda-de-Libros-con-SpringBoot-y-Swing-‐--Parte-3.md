<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/5d11f639-51f4-446d-b490-27cfb8908e7d">
</p>

# Balbuena, Fernando Nicolas

1. El primer fragmento de código se encuentra en el método `main` de una clase. Este método es el punto de entrada de la aplicación Java. En este caso, es una aplicación de Spring Boot. Aquí está lo que hace:

   ```java
   public static void main(String[] args) {
       SpringApplication.run(TiendaLibrosApplication.class, args);
   }
   ```

   - Se inicia la aplicación Spring Boot utilizando `SpringApplication.run()`. La clase `TiendaLibrosApplication.class` es la clase principal de la aplicación Spring Boot.

2. El segundo fragmento de código muestra un intento de crear un objeto `SpringApplicationBuilder`, pero falta código para completar esta parte. La declaración `ConfigurableApplicationContext contextoSpring=` no está seguida por ninguna instrucción. Podría ser parte de una sección de configuración de la aplicación Spring.

3. El tercer fragmento de código muestra una clase llamada `LibroFrom`, que parece ser una ventana de GUI basada en la clase `JFrame`. Aquí está lo que hace:

   ```java
   @Component
   public class LibroFrom extends JFrame {
       utn.tienda_libros.servicio.LibroServicio libroServicio;
       private JPanel panel;

       private void iniciarForma(){
           setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
           setVisible(true);
           setSize(900, 700);
           // Para obtener las dimensiones de la pantalla
           Toolkit toolkit = Toolkit.getDefaultToolkit();
           Dimension tamanioPantalla = toolkit.getScreenSize();
           int x = (tamanioPantalla.width - getWidth() / 2);
           int y = (tamanioPantalla.height - getHeight() / 2);
           setLocation(x, y);
       }
   }
   ```

   - Esta clase es una subclase de `JFrame`, lo que sugiere que se utiliza para crear una ventana de GUI.
   - La variable `libroServicio` es de algún tipo de servicio relacionado con libros.
   - El método `iniciarForma()` configura la ventana:
     - Establece la operación de cierre de la ventana en `EXIT_ON_CLOSE`.
     - La hace visible y le establece un tamaño de 900x700 píxeles.
     - Luego, utiliza la clase `Toolkit` para obtener las dimensiones de la pantalla y centrar la ventana en la pantalla.


# Iván, Matías

Aplicación Spring Boot que configura y ejecuta una ventana de GUI basada en Swing. A continuación, se detalla el paso a paso del código:

1. Importaciones:
   ```java
   import org.springframework.boot.SpringApplication;
   import org.springframework.boot.WebApplicationType;
   import org.springframework.boot.autoconfigure.SpringBootApplication;
   import org.springframework.boot.builder.SpringApplicationBuilder;
   import org.springframework.context.ConfigurableApplicationContext;
   import utn.tienda_libros.vista.LibroFrom;
   import java.awt.EventQueue;
   ```
   Se importan las clases y paquetes necesarios, incluyendo las clases de Spring Boot y `LibroFrom`, que es la ventana de GUI que se utilizará.

2. Anotación `@SpringBootApplication`:
   ```java
   @SpringBootApplication
   ```
Esta anotación se coloca en la clase principal `TiendaLibrosApplication` para indicar que esta es la clase principal de la aplicación Spring Boot y que se debe escanear el paquete y sus subpaquetes para buscar componentes y configuraciones de Spring.

3. Método `main`:
   ```java
   public static void main(String[] args) {
       ConfigurableApplicationContext contextoSpring =
               new SpringApplicationBuilder(TiendaLibrosApplication.class)
                   .headless(false)
                   .web(WebApplicationType.NONE)
                   .run(args);
   ```
   - Se inicia la aplicación Spring Boot configurando un contexto de aplicación. Se utiliza `SpringApplicationBuilder` para configurar la aplicación.
   - `headless(false)` indica que la aplicación no se ejecuta en modo "headless", lo que permite la interacción con la interfaz gráfica de usuario.
   - `web(WebApplicationType.NONE)` indica que no se está ejecutando una aplicación web.
   - Se inicia la aplicación con los argumentos pasados a través de la línea de comandos.

4. EventQueue.invokeLater:
   ```java
   EventQueue.invokeLater(() -> {
       LibroFrom libroFrom = contextoSpring.getBean(LibroFrom.class);
       libroFrom.setVisible(true);
   });
   ```
   - `EventQueue.invokeLater()` se utiliza para asegurarse de que la creación y visualización de la ventana de GUI se realice en el hilo de despacho de eventos de Swing, lo que garantiza que la GUI sea segura.
   - Se obtiene un bean de `LibroFrom` del contexto de Spring, que es la ventana de GUI que se ha configurado previamente.
   - Se establece la ventana como visible.

Este código configura y ejecuta una aplicación Spring Boot que incluye una ventana de GUI Swing. La ventana de GUI se inicia de manera segura en un hilo de eventos de Swing después de que la aplicación Spring Boot se haya inicializado. La anotación `@SpringBootApplication` escanea los componentes y configuraciones de Spring en la aplicación.

# Alejo Hernan Gutierrez

El fragmento de código es un archivo XML que esta relacionado con el diseño de una interfaz gráfica de usuario (GUI) de una aplicación Java. Este archivo XML se utiliza en combinación con una herramienta de diseño de GUI, como IntelliJ IDEA's GUI Designer, para definir la estructura y la disposición de los componentes en la interfaz gráfica. Vamos a analizar el código paso a paso:

1. Declaración XML:
   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <form xmlns="http://www.intellij.com/uidesigner/form/" version="1" bind-to-class="main.java.utn.tienda_libros.vista.LibroFrom">
   ```
   - La declaración XML define la versión y la codificación del documento XML.
   - `xmlns` especifica el espacio de nombres del formulario y la versión del formulario.

2. Contenedor de Diseño:
   ```xml
   <grid id="27dc6" binding="panel" layout-manager="GridLayoutManager" row-count="2" column-count="1" same-size-horizontally="false" same-size-vertically="false" hgap="-1" vgap="-1">
   ```
   - Se crea un contenedor de diseño con el nombre `27dc6`.
   - `binding="panel"` indica que este contenedor está vinculado al componente Java `panel` en la clase `LibroFrom`.
   - `layout-manager` especifica el tipo de administrador de diseño utilizado, en este caso, `GridLayoutManager`.
   - `row-count` y `column-count` definen el número de filas y columnas en el diseño.
   - `same-size-horizontally` y `same-size-vertically` controlan si los componentes deben tener el mismo tamaño en horizontal y vertical, respectivamente.
   - `hgap` y `vgap` establecen los espaciados horizontal y vertical entre los componentes.

3. Configuración de Margen:
   ```xml
   <margin top="0" left="0" bottom="0" right="0"/>
   ```
   - Establece los márgenes del contenedor a 0 en todas las direcciones (arriba, izquierda, abajo, derecha).

4. Restricciones de Ubicación:
   ```xml
   <constraints>
      <xy x="20" y="20" width="500" height="400"/>
   </constraints>
   ```
- Define las restricciones de ubicación y tamaño del contenedor en la ventana. Establece la posición inicial (x=20, y=20) y el tamaño (ancho=500, alto=400) del contenedor en la ventana.

5. Varios Componentes y Controles:
- El archivo XML contiene definiciones de varios componentes y controles que se utilizan en la interfaz de usuario. Esto incluye elementos como `vspacer`, `scrollpane`, y `javax.swing.JTable`. Estos elementos contienen restricciones de posición y tamaño, así como propiedades personalizadas para cada uno de ellos.

Este archivo XML es una descripción de la estructura y diseño de una interfaz gráfica de usuario. Se utiliza en combinación con una herramienta de diseño de GUI (como IntelliJ IDEA's GUI Designer) para crear y diseñar la interfaz de usuario de una aplicación Java. El archivo XML define cómo se colocan y dimensionan los componentes en la ventana de la aplicación.

# Juana Natalia Gutierrez

El código proporcionado es una extensión del código anterior y es parte de la clase `LibroFrom`, que es una ventana de interfaz gráfica de usuario (GUI) basada en Swing en Java. Vamos a analizar el código adicional paso a paso:

1. Método `iniciarForma`:
   ```java
   private void iniciarForma(){
       int x = (tamanioPantalla.width - getWidth()/2);
       int y = (tamanioPantalla.height - getHeight()/2);
       setLocation(x, y);
   }
   ```
   - Este método se encarga de configurar la ubicación de la ventana en el centro de la pantalla. Calcula las coordenadas (x, y) para centrar la ventana con respecto al tamaño de la pantalla.

2. Método `createUIComponents`:
   ```java
   private void createUIComponents() {
       // TODO: place custom component creation code here
       this.tablaModeloLibros = new DefaultTableModel(0, 5);
       String[] cabecera = {"Id", "Libro", "Autor", "Precio", "Existencias"};
       this.tablaModeloLibros.setColumnIdentifiers(cabecera);
       // Instanciar el objeto de Jtable
       this.tablaLibros = new JTable(tablaModeloLibros);
   }
   ```
   - Este método se utiliza para crear componentes de la interfaz gráfica personalizados.
   - Se crea un modelo de tabla (`DefaultTableModel`) llamado `tablaModeloLibros` con 0 filas y 5 columnas, lo que prepara la estructura para una tabla con cinco columnas.
   - Se define un arreglo de cadenas llamado `cabecera` que contiene los encabezados de las columnas de la tabla.
   - Se establece la cabecera de la tabla utilizando `setColumnIdentifiers` del modelo de tabla.
   - Se instancia un objeto `JTable` llamado `tablaLibros` y se le asigna el modelo de tabla `tablaModeloLibros`. Esto crea una tabla vacía con la estructura y encabezados definidos anteriormente.

Esencialmente, estos fragmentos de código se utilizan para configurar la ventana de GUI de la aplicación y crear una tabla personalizada con una estructura específica y encabezados. La ventana se posiciona en el centro de la pantalla utilizando las dimensiones de la pantalla, y la tabla se prepara con un modelo de tabla vacío pero definido.

# Valdez, Carlos Federico

El código proporcionado es una extensión de la clase `LibroFrom` que esta diseñada para mostrar una tabla de libros en una ventana de interfaz gráfica de usuario (GUI) basada en Swing. A continuación, se detalla el paso a paso del código adicional:

1. Declaración de variables:
   ```java
   private JTable tablaLibros;
   private DefaultTableModel tablaModeloLibros;
   ```
   - Se declaran dos variables miembro: `tablaLibros`, que será la tabla donde se mostrarán los libros, y `tablaModeloLibros`, que será el modelo de datos para la tabla.

2. Anotación `@Autowired`:
   ```java
   @Autowired
   ```
   - Esta anotación indica que se está utilizando la inyección de dependencias de Spring. En particular, se está inyectando una instancia de la clase `LibroServicio` en el objeto `libroServicio`. Esto sugiere que `LibroServicio` es un componente administrado por Spring que proporciona servicios relacionados con libros.

3. Método `createUIComponents`:
   ```java
   private void createUIComponents() {
       this.tablaModeloLibros = new DefaultTableModel(0, 5);
       String[] cabecera = {"Id", "Libro", "Autor", "Precio", "Existencias"};
       this.tablaModeloLibros.setColumnIdentifiers(cabecera);
       this.tablaLibros = new JTable(tablaModeloLibros);
       listarLibros();
   }
   ```
   - Se configuran los componentes de la interfaz gráfica en este método.
   - Se crea un modelo de tabla (`DefaultTableModel`) llamado `tablaModeloLibros` con 0 filas y 5 columnas, lo que prepara la estructura para una tabla con cinco columnas.
   - Se define un arreglo de cadenas llamado `cabecera` que contiene los encabezados de las columnas de la tabla.
   - Se establece la cabecera de la tabla utilizando `setColumnIdentifiers` del modelo de tabla.
   - Se instancia un objeto `JTable` llamado `tablaLibros` y se le asigna el modelo de tabla `tablaModeloLibros`. Esto crea una tabla vacía con la estructura y encabezados definidos anteriormente.
   - Se llama al método `listarLibros()` para cargar la tabla con datos.

4. Método `listarLibros`:
   ```java
   private void listarLibros(){
       //Limpiar la tabla
       tablaModeloLibros.setRowCount(0);
       //Obtener los libros de la BD
       var libros = libroServicio.listarLibros();
       //Iteramos cada libro
       libros.forEach((libro) -> {
           //Creamos cada registro para agregarlos a la tabla
           Object[] renglonLibro = {
               libro.getIdLibro(),
               libro.getNombre(),
               libro.getAutor(),
               libro.getExistencias()
           };
       });
   }
   ```
   - Se llama a este método para obtener y mostrar los libros en la tabla.
   - Primero, se limpia la tabla estableciendo el número de filas a cero con `tablaModeloLibros.setRowCount(0)`.
   - Luego, se obtienen los libros de la base de datos a través del servicio `libroServicio`.
   - Se itera sobre la lista de libros y se crea un registro (`renglonLibro`) con los datos de cada libro.
   - Sin embargo, falta la lógica para agregar estos registros a la tabla; esta parte del código está incompleta.

# Rossi, Ludmila

El código  completa la lógica para agregar los registros de libros a la tabla en la ventana de GUI. A continuación, se detalla el paso a paso de este código adicional:

1. Método `listarLibros` (continuación):
   ```java
   private void listarLibros(){
       // Limpiar la tabla
       tablaModeloLibros.setRowCount(0);
       // Obtener los libros de la BD
       var libros = libroServicio.listarLibros();
       // Iteramos cada libro
       libros.forEach((libro) -> {
           // Creamos cada registro para agregarlos a la tabla
           Object[] renglonLibro = {
               libro.getIdLibro(),
               libro.getNombre(),
               libro.getAutor(),
               libro.getExistencias()
           };
           this.tablaModeloLibros.addRow(renglonLibro);
       });
   }
   ```
   - Este código continúa en el método `listarLibros`, que se encarga de listar y mostrar los libros en la tabla.
   - Después de limpiar la tabla con `tablaModeloLibros.setRowCount(0)`, se obtienen los libros de la base de datos a través del servicio `libroServicio`.
   - Luego, se itera sobre la lista de libros utilizando un bucle `forEach`.
   - Dentro del bucle, se crea un arreglo de objetos llamado `renglonLibro` que contiene los datos de cada libro, como el ID, el nombre, el autor y la cantidad en existencia.
   - Finalmente, se agrega el `renglonLibro` a la tabla utilizando `tablaModeloLibros.addRow(renglonLibro)`, lo que agrega cada registro como una nueva fila en la tabla.

En resumen, este código completa la funcionalidad de `listarLibros` al agregar los registros de libros a la tabla en la ventana de GUI. Cada vez que se llama a este método, la tabla se limpia y se llenará con los datos actualizados de la base de datos, mostrando así la lista de libros en la interfaz gráfica de usuario.

