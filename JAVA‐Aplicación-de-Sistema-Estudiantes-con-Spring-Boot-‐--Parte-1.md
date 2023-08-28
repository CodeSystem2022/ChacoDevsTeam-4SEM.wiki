<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
    <img width="33%" src="https://github.com/CodeSystem2022/ChacoDevsTeam-4SEM/assets/103543709/5d11f639-51f4-446d-b490-27cfb8908e7d">
</p>

# Introducción:
Spring Boot es un marco de trabajo (framework) de desarrollo de aplicaciones en Java que facilita la creación de aplicaciones empresariales robustas y eficientes de manera rápida y con un mínimo esfuerzo de configuración. Está basado en el popular marco de trabajo Spring, pero se enfoca en simplificar la configuración y el proceso de inicio de proyectos.

Simplifica el proceso de desarrollo de aplicaciones en Java al proporcionar un marco de trabajo que facilita la configuración y el inicio de proyectos, lo que permite a los desarrolladores concentrarse en la lógica de negocio y las funcionalidades de alto nivel en lugar de preocuparse por detalles de configuración y aspectos técnicos.

## Comenzamos a crear un proyecto en spring boot:
1. Abrimos la url start.spring.io
2. Seleccionamos las siguientes opciones 
2.a Project: Maven
2.b Languaje: Java
2.c Spring Boot: la versión estable en uso (3.1.3)
2.d Project Metadata: estructura de nuestro proyecto.
2.e Packaging: Jar 
2.f Java: 20
2.g Dependencies: Lombok, Spring Data JPA, MySQL Driver.

### Generamos y nos descargará un archivo comprimido con nuestro proyecto en spring boot listo para usar.

#### Configuramos el archivo application.properties de la siguiente manera:
Configurando los detalles de conexión a la base de datos MySQL:

spring.datasource.url: Es la URL de conexión a la base de datos MySQL. En este caso, se está conectando a una base de datos llamada "estudiantes" en el localhost a través del puerto 3306.

spring.datasource.username y spring.datasource.password: Son las credenciales (nombre de usuario y contraseña) utilizadas para autenticarse en la base de datos.

spring.datasource.driver-class-name: Es el nombre de la clase del controlador JDBC que se utilizará para establecer la conexión. En este caso, se está utilizando el controlador para MySQL.

spring.jpa.hibernate.ddl-auto: Controla el comportamiento de la generación de esquemas por parte de Hibernate (ORM utilizado en Spring Boot). En este caso, se establece en "none" para que Hibernate no cree ni modifique el esquema de la base de datos automáticamente. Esto es útil si deseas tener control total sobre el esquema de la base de datos.

spring.jpa.show-sql: Se establece en "true" para mostrar las consultas SQL generadas por Hibernate en la consola. Esto puede ser útil para fines de depuración y análisis.

spring.jpa.show-sql: Se establecspring.main.web-application-type: Define el tipo de aplicación web que Spring Boot debe iniciar. Al establecerlo en "none", se está indicando que no se debe iniciar un servidor web integrado (como Tomcat) al arrancar la aplicación. Esto podría ser útil si la aplicación no es una aplicación web y solo se utiliza para procesamiento en segundo plano u otros propósitos.e en "true" para mostrar las consultas SQL generadas por Hibernate en la consola. Esto puede ser útil para fines de depuración y análisis.

`Conexion MySQL`
`spring.datasource.url=jdbc:mysql://localhost:3306/estudiantes`
`spring.datasource.username=root`
`spring.datasource.password=ADMIN`
`spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver`

`Evitar que se cree el esquema nuevamente`
`spring.jpa.hibernate.ddl-auto=none`
`spring.jpa.show-sql=true`

`Desactivar el tomcat`
`spring.main.web-application-type=none`

#### Agregamos el archivo logback-spring.xml

El fragmento de código que proporcionaste es una configuración en XML para el marco de registro (logging) Logback. Logback es una biblioteca de registro en Java que proporciona una configuración altamente flexible y potente para la generación y administración de registros en aplicaciones.

`<?xml version="1.0" encoding="UTF-8"?>`: Declara que el archivo es un documento XML con versión 1.0 y codificación UTF-8.

`<configuration>`: Elemento raíz que engloba toda la configuración de Logback.

`<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">:`

Define un "appender" con nombre "STDOUT".
Utiliza la clase ConsoleAppender, lo que significa que se mostrarán los registros en la consola.
`<encoder>`: Define cómo se formatearán los registros antes de mostrarlos.

`<pattern>`: Define el patrón de formato para los registros:
[%thread] %-5level: %logger - %msg%n: Cada registro incluirá el nombre del hilo, el nivel de registro, el nombre del logger y el mensaje.
`</encoder>`: Finaliza la configuración del formato de registro.

`</appender>`: Finaliza la configuración del appender.

`<root level="info">`:

Establece el nivel de registro raíz para la aplicación en "info".
Solo se registrarán mensajes con nivel "info" o superior.
<appender-ref ref="STDOUT"/>: Hace referencia al appender definido ("STDOUT") como destino para los registros de nivel "info" y superior.

`</root>`: Finaliza la configuración del nivel de registro raíz.

`</configuration>`: Cierra el elemento raíz de la configuración de Logback.

Este archivo de configuración Logback define cómo se formatearán y mostrarán los registros de una aplicación Java en la consola. Los registros con nivel "info" y superior se mostrarán en un formato específico que incluye detalles como el nombre del hilo, el nivel de registro, el nombre del logger y el mensaje.

`<?xml version="1.0" encoding="UTF-8"?>`
`<configuration>`

    `<!-- Appender for logging within the console -->`
    `<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">`
        `<encoder>`
            `<!-- Pattern of the console logging -->`

            `<!-- %d - Date and time -->`
            `<!-- %thread - Thread name -->`
            `<!-- %level - Log level (%p also works) -->`
            `<!-- %logger - Logger name -->`
            `<!-- %msg - Log message (%m also works) -->`
            `<!-- %n - Line separator -->`

            `<!-- %d{yyyy-MMM-dd HH:mm:ss} - Custom Date/Time format -->`
            `<!-- %-5level - Left justification flag - Use spaces for right padding if characters < 5 -->`
            `<!-- %logger{36} - Abbreviate -->`

            `<!-- [Date and time] [Thread] LoggingLevel : LoggerName - Logging message -->`
            `<pattern>[%thread] %-5level: %logger - %msg%n</pattern>`
        `</encoder>`
    `</appender>`

    `<!-- Logging levels are, in order of precedence -> TRACE, DEBUG, INFO, WARN and ERROR -->`
    `<root level="info">`
        `<appender-ref ref="STDOUT"/>`
    `</root>`

`</configuration>`

