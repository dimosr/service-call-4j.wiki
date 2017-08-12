ServiceCall4j comes with the corresponding logging, so that you can audit your application logs and understand what happened exactly for each request. The library emits logs using the [SLF4j](https://www.slf4j.org/) facade, so that it can be easily integrated with any logging framework you might be using in your application.

You can refer the the SLF4j's documentation to see how you can enable the library's logging, depending on what framework you are using in your application. Below you can find a brief documentation of how to do this for the [logback](https://logback.qos.ch/) framework and a demo project, where this integration has been put in place.

## How to use
* First, include the dependency of logback in your project. If you're using Maven, add the following your pom.xml:
```xml
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>${logback.version}</version>
</dependency>
```
* Then, edit the corresponding `logback.xml` file, enabling logging for the library for the desired level. The library emits the biggest part of its logs in INFO level, while it emits a small part of logs in DEBUG level for troubleshooting issues:
```java
<!-- Enable INFO-level and DEBUG-level logging of ServiceCall4j library -->
<logger name="com.dimosr.service" level="info,debug" additivity="false">
    <appender-ref ref="STDOUT" />
</logger>
```

To see a demo project, where this configuration is completed, check this [repo](https://github.com/dimosr/service-call4j-demo).