@RequestPath为一个MVC层的注解，可以注解在类和方法上，有两个属性：
- value：value属性为请求路径，使用该属性可以将对应的类或方法映射到注解的类和方法上。
- type：type属性为一个ResponseTypeEnum枚举类型，该属性在类上无效，在方法上可以映射为响应数据的类型，该属性默认为ResponseTypeEnum.VIEW，默认解析返回值为视图。

例：
```java
@MyBean
@RequestPath("user")
public class UserController {

    @RequestPath("index")
    public String index(HttpServletRequest request, HttpServletResponse response) {
        String username = request.getParameter("username");
        return "index.html";
    }
}
```