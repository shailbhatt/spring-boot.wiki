By adding logback.xml file to the application we can override the default logging configuration providing by the Spring Boot. This file place in the classpath (src/main/resources) of the application for Spring Boot to pick the custom configuration.
Logback.xml

***
`<?xml version="1.0" encoding="UTF-8"?>`
`<configuration>`
`  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">`
   ` <!-- Log message format -->`
    `<encoder>`
  `    <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n`
      `</pattern>`
    `</encoder>`
  `</appender>`

`  <!-- Setting the root level of logging to INFO -->`
  `<root level="info">`
    `<appender-ref ref="STDOUT" />`
  `</root>`
`</configuration>`

***
There are following things we have note:

* We are using a appender STDOUT using ConsoleAppender which prints to the console
* We are giving pattern to the appender to build the log message
* Set up a root logger which logs any message above INFO level using the STDOUT appender
