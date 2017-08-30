# FAQ
## How to build the project?
Use maven 3.3.9. Go to the root and execute `mvn clean install`. The build will fail because the api-server generates a maven project that has to be build with maven too (also just `mvn clean install`) and installed into the local repository before the main module can be build. Yes this sucks and I will try to fix this.

## How to configure Log4j.xml?

The main/src/main/webapp/WEB-INF/web.xml file specifies the location of the log4j.xml config file. By default this is `file:/C:/log4j.xml`. Change it to wherever you like. Here is an example of a valid log4j.xml:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE log4j:configuration SYSTEM
        "http://logging.apache.org/log4j/1.2/apidocs/org/apache/log4j/xml/doc-files/log4j.dtd">
<log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/"
                     debug="false">
    <appender name="console" class="org.apache.log4j.ConsoleAppender">
        <param name="Target" value="System.out"/>
        <layout class="org.apache.log4j.PatternLayout">
            <param name="ConversionPattern" value="%d{ABSOLUTE} %-5p %C{1} -> %M:%L %x - %m%n"/>
        </layout>
    </appender>

    <appender name="file" class="org.apache.log4j.DailyRollingFileAppender">
        <param name="File" value="C:\\JavaWebServiceTemplate.log"/>
        <param name="datePattern" value="yyyy-MM-dd"/>
        <layout class="org.apache.log4j.PatternLayout">
            <param name="ConversionPattern" value="%d{DATE} %-5p %C{1} -> %M:%L %x - %m%n"/>
        </layout>
    </appender>

    <logger name="org.apache.commons.httpclient.auth.AuthChallengeProcessor">
        <level value="WARN"/>
    </logger>
    <logger name="net.leejjon.javawebservice">
        <level value="DEBUG"/>
    </logger>
    <root>
        <priority value="INFO"/>
        <appender-ref ref="console"/>
    </root>
</log4j:configuration>
```


