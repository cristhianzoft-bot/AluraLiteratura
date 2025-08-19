Challenge Literatura

Este proyecto es una aplicación en Java con Spring Boot que permite
gestionar y consultar información relacionada con autores y libros. El
sistema utiliza una base de datos PostgreSQL y aprovecha JPA/Hibernate
para el mapeo objeto-relacional.

------------------------------------------------------------------------

🚀 Instrucciones de Uso

1.  Clone este repositorio en su máquina local.
2.  Configure la conexión a la base de datos en el archivo
    application.properties.
3.  Compile y ejecute el proyecto utilizando su IDE preferido (por
    ejemplo IntelliJ IDEA) o mediante línea de comandos: ./mvnw
    spring-boot:run
4.  Acceda a la aplicación desde: http://localhost:8080

------------------------------------------------------------------------

📋 Requisitos

-   Java JDK 17 o superior
-   Maven 3.9+
-   PostgreSQL instalado y corriendo
-   Acceso a internet (para dependencias Maven)

------------------------------------------------------------------------

⚙️ Configuración

En el archivo src/main/resources/application.properties configure sus
credenciales de base de datos:

spring.application.name=literatura
spring.datasource.url=jdbc:postgresql://localhost:5432/literatura
spring.datasource.username=postgres
spring.datasource.password=SU_PASSWORD
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.hibernate.ddl-auto=update spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

------------------------------------------------------------------------

📚 Funcionalidades Principales

-   Registro y consulta de autores
-   Registro y consulta de libros
-   Búsquedas personalizadas con Spring Data JPA
-   Exposición de endpoints REST (controladores con Spring Boot)

------------------------------------------------------------------------

🤝 Contribución

Si desea contribuir a este proyecto:

1.  Haga un fork del repositorio.
2.  Cree una nueva rama con su funcionalidad o corrección: git checkout
    -b mi-nueva-funcionalidad
3.  Realice los cambios y haga commit: git commit -m “Agrego nueva
    funcionalidad”
4.  Suba los cambios a su repositorio: git push origin
    mi-nueva-funcionalidad
5.  Abra un Pull Request en este repositorio con una descripción clara.

------------------------------------------------------------------------

📩 Contacto

Para cualquier pregunta o comentario, puede escribirme a:
✉️ cristhianzoft@gmail.com

O dejar un issue directamente en el repositorio.
