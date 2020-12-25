mybean-jdbc是MyBean框架的持久层部分，封装了MyBean框架对持久层的操作。
其中mybean-jdbc默认使用MySQL驱动，并内置了druid连接池。

## DataSource

在使用mybean-jdbc之前，需要在application.xml配置文件中配置数据源。

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<mybean>
    <data-source>
        <driver-name>com.mysql.cj.jdbc.Driver</driver-name>
        <url>jdbc:mysql://localhost:3306/mybean?serverTimezone=Asia/Shanghai&amp;useSSL=false&amp;characterEncoding=UTF-8</url>
        <username>root</username>
        <password>admin</password>
    </data-source>
</mybean>
```