## 简介
easy-dev提供了logback日志系统的默认配置文件，可通过`cn.tac.framework:logging-logback-support`包下的logback-spring.xml查看默认配置的情况。

以下内容仅供参考，实际内容应以框架为准  
**logback-spring.xml**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration debug="true">
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>
    <include resource="cn/tac/framework/easydev/logging/support/logstash/logstash-appender.xml"/>

    <springProfile name="local">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>
    <springProfile name="dev">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
            <appender-ref ref="REDIS-ASYNC"/>
        </root>
    </springProfile>
    <springProfile name="test">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
            <appender-ref ref="REDIS-ASYNC"/>
        </root>
    </springProfile>
    <springProfile name="prod">
        <root level="INFO">
            <appender-ref ref="REDIS-ASYNC"/>
        </root>
    </springProfile>
</configuration>
```

如果框架提供的默认配置不满足要求，也可以自行在项目中创建`logback-spring.xml`来覆盖掉默认配置。

## 如何使用
easy-dev对日志框架的支持默认没有包括在easy-starter中，所以需要通过额外的依赖来引入

**pom.xml**
```xml
        <dependency>
            <groupId>cn.tac.framework</groupId>
            <artifactId>easy-logging</artifactId>
            <version>${easy-dev.version}</version>
        </dependency>
```

### 快速集成elk
在包`logging-logstash-support`中提供了快速集成elk的方案（写日志到redis，然后交由elk读取），可通过以下配置快速集成elk。

**application.yml**
```yaml
logging:
  redis:
    host: localhost
    port: 6379
    key: app
    source: app
    type: app
    password: 123456
```

**注意事项：**
  - 由于某些原因，elk集成中的redis配置必须填写密码，否则会报异常
  - `logging-logback-support`中已经默认依赖了`logging-logstash-support`，所以不需要额外引入此依赖

