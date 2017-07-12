Welcome to the spring-boot wiki!
# Essentials and Internals of Spring Boot
* Spring Boot Starters
* Spring Boot AutoConfigurator
* Spring Boot CLI
* Spring Boot Actuator


## Spring Boot Starters

* Spring Boot Starter reduces defining many dependencies simplify project build dependencies.
* Spring Boot Starter simplifies project build dependencies.
* Spring Boot Starter sync version compatibility of dependencies.
##  Spring Boot AutoConfigurator
1. @SpringBootApplication = @Configuration + @ComponentScan + @EnableAutoConfiration.
### Spring Boot Starter reduces build’s dependencies and Spring Boot AutoConfigurator reduces the Spring Configuration.

## Spring Boot CLI
 When we run Spring Boot applications using CLI, then it internally uses Spring Boot Starter and Spring Boot AutoConfigurate components to resolve all dependencies and execute the application.
Spring Boot’s CLI is an optional piece of Spring Boot’s power. Although it provides tremendous power and simplicity for Spring development, it also introduces a rather unconventional development model.

## Spring Boot Actuator

The final key component of the Spring Boot is the Actuator. Where the other parts of Spring Boot simplify Spring development, the Actuator instead offers the ability to inspect the internals of your application at runtime. Spring Boot Actuator components gives many features, but two major features are

* Providing Management EndPoints to Spring Boot Applications.
* Spring Boot Applications Metrics. 
The Actuator exposes this information in two ways: via web endpoints or via a shell interface.

We inspect the inner workings of your application with Actuator as below:

What beans have been configured in the Spring application context
What decisions were made by Spring Boot’s auto-configuration
What environment variables, system properties, configuration properties, and command-line arguments are available to your application
The current state of the threads in and supporting your application
A trace of recent HTTP requests handled by your application
Various metrics pertaining to memory usage, garbage collection, web requests, and data source usage


When we run our Spring Boot Web Application using CLI, Spring Boot Actuator automatically provides hostname as “localhost” and default port number as “8080”. We can access this application using “http://localhost:8080/” end point.

We actually use HTTP Request methods like GET and POST to represent Management EndPoints using Spring Boot Actuator.


 ### To check mappings to your application context , you can test it through postman as below
1. http://localhost:port/server.contextPath/mappings

2. http://localhost:port/server.contextPath/health

{
    "status": "UP",
    "diskSpace": {
        "status": "UP",
        "total": 395172638720,
        "free": 339066585088,
        "threshold": 10485760
    },
    "db": {
        "status": "UP",
        "database": "MySQL",
        "hello": 1
    }
}

## CORS support
Cross-origin resource sharing (CORS) is a W3C specification that allows you to specify in a flexible way what kind of cross domain requests are authorized. Actuator’s MVC endpoints can be configured to support such scenarios.

* endpoints.cors.allowed-origins=http://example.com
* endpoints.cors.allowed-methods=GET,POST





