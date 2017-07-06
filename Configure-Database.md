## Production Database
For production environment we can use any database like MySQL, DB2, Oracle, PostgreSQL etc. Production database connections can also be auto-configured using a pooling DataSource. Here’s the algorithm for choosing a specific implementation:

1. First we prefer the Tomcat pooling DataSource for its performance and concurrency, so if that is available we always choose it.
2. Otherwise, if HikariCP is available we will use it.
3. If Tomcat pooling datasource and HikariCP are not available then we can choose Commons DBCP, but we don’t recommend it in production.
4. Lastly, if Commons DBCP2 is available we will use it.

_We can configure the database properties in application.properties file so that SpringBoot will use those jdbc parameters to configure DataSource bean._

***

spring.datasource.url=jdbc:mysql://localhost:3306/dojdb
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.jdbc.Driver``

***
You could also customize many additional settings for connection pooling either tomcat connection pooling (spring.datasource.tomcat.*) as following:

`# Number of ms to wait before throwing an exception if no connection is available.`
`spring.datasource.tomcat.max-wait=10000`
`# Maximum number of active connections that can be allocated from this pool at the same time.`
`spring.datasource.tomcat.max-active=50`
`# Validate the connection before borrowing it from the pool.`
`spring.datasource.tomcat.test-on-borrow=true`

***
### Maven Configurations for MySQL Dependencies
`<dependency>`
 `<groupId>mysql</groupId>`
 `<artifactId>mysql-connector-java</artifactId>`
`</dependency>`

