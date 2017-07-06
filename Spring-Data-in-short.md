## Spring Data short understanding 
Spring Data will generate everything dynamically at run-time by creating the proxy instances of your abstract repositories and perform the required operations.

There are several sub projects provided by Spring Data like Spring Data JPA, Spring Data Solr, Spring Data MongoDB, Spring Data REST etc. Here we are going to discuss one of them Spring Data JPA.
## Spring Data JPA _easy man..!!_

The Java Persistence API is a standard technology that allows you to ‘map’ objects to relational databases. The spring-boot-starter-data-jpa POM provides a quick way to get started. It provides the following key dependencies:
*  Hibernate — One of the most popular JPA implementations.
*  Spring Data JPA — Makes it easy to implement JPA-based repositories.
*  Spring ORMs — Core ORM support from the Spring Framework

## Required maven dependencies.
* spring-boot-starter-data-jpa dependency will download the files required for spring data jpa.
* spring-boot-starter-web is required because it is web based application to expose the REST endpoints.
* mysql-connector-java dependency will download the files required for mysql database

## Configuration for application.properties

###  Keep the connection alive if idle for a long time (needed in production)
spring.datasource.testWhileIdle = true
spring.datasource.validationQuery = SELECT 1

###  Show or not log for each sql query
spring.jpa.show-sql = true

### Hibernate ddl auto (create, create-drop, update)
spring.jpa.hibernate.ddl-auto = create
