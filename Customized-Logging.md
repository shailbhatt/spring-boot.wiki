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
***



Printing Logs into a File:
By default, Spring Boot will only log to the console and will not write log files. If you want to write log files in addition to the console output you need to set a logging.file or logging.path property in your application.properties.

There are following cases for logging property:

* If No logging.path and No logging.file then Console only logging.
* If No logging.path and Specify logging.file then writes to the specified log file. Names can be an exact location or relative to the current directory.
* If Specify logging.path and No logging.file then writes spring.log to the specified directory. Names can be an exact location or relative to the current directory.

_Log files will rotate when they reach 10 Mb and as with console output, ERROR, WARN and INFO level messages are logged by default._

Now let’s see the following changes we are made in the logback.xml as below

***
`<?xml version="1.0" encoding="UTF-8"?>`
`<configuration>`
  `<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">`
    `<!-- Log message format -->`
    `<encoder>`
      `<pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>`
    `</encoder>`
  `</appender>`
  `<!-- Need appender to write to file -->`
  `<appender name="FILE" class="ch.qos.logback.core.FileAppender">`
    `<!-- Name of the file where the log messages are written -->`
    `<file>MySpringBootApp.log</file>`
    `<encoder>`
      `<pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>`
    `</encoder>`
  `</appender>`
  `<logger name="com.dineshonjava.service" level="warn">`
    `<appender-ref ref="FILE" />`
  `</logger>`

  `<!-- Setting the root level of logging to INFO -->`
  `<root level="info">`
    `<appender-ref ref="FILE" />`
  `</root>`
`</configuration>`

***
