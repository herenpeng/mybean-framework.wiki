MyBean框架可以通过注解、xml配置文件、properties配置文件三种方式注册一个Bean实例，也可以通过三种不同的方式获取一个Bean实例对象。

    注解

Application application = new AnnotationApplication(this.getClass());
Student student = application.getBean("student");
student.study();

    xml配置

Application application = new XmlApplication();
Student student = application.getBean("student");
student.study();

    properties配置

Application application = new PropertiesApplication();
Student student = application.getBean("student");
student.study();